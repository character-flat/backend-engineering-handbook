# Chapter 11: WAL, Redo Log, and Crash Recovery

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [InnoDB Redo Log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html)
- [InnoDB Checkpoints](https://dev.mysql.com/doc/refman/8.4/en/innodb-checkpoints.html)
- [PostgreSQL WAL](https://www.postgresql.org/docs/18/wal.html)
**Primary References:**
- *Database Internals* by Alex Petrov, Chapter 3
- ARIES: Mohan et al. (1992), "ARIES: A Transaction Recovery Method"

---

## Problem Statement

Your examination platform server loses power during a peak exam. At the moment of crash:

- 200 transactions committed but their dirty pages were NOT yet flushed to the tablespace files
- 15 transactions were mid-flight (neither committed nor rolled back)
- The buffer pool had 10,000 dirty pages waiting to be written

When the server restarts:
- The 200 committed transactions must be **recovered** — their data must appear in the database
- The 15 mid-flight transactions must be **rolled back** — their partial changes must be undone
- The database must be in a **consistent state** within seconds, not hours

How does InnoDB guarantee this? The **Write-Ahead Log (WAL)** protocol and the **redo log**.

---

## Motivation

In Chapter 2, we learned that InnoDB does not write dirty pages to disk immediately. It writes redo log records first, then flushes dirty pages later in the background. This makes writes fast.

But this creates a reliability problem: if the server crashes before dirty pages are flushed, the tablespace files are stale. The data that was committed exists only in the redo log on disk.

The WAL protocol guarantees: **if a transaction is committed (redo log flushed to disk), its changes will survive any crash.** The redo log is the source of truth during recovery.

Understanding WAL explains:
- Why `innodb_flush_log_at_trx_commit` matters so much
- Why redo log size affects both performance AND recovery time
- Why checkpoints exist and what they do
- How crash recovery works (and how long it takes)
- The connection between the redo log and the binary log (Chapter 13)

---

## Mental Model

Think of a financial ledger. You have a book of accounts (the tablespace files) and a journal of transactions (the redo log).

When you receive money, you first write it in the journal. Then, when convenient, you update the accounts book. If the building catches fire and you can only save one thing, save the journal — you can reconstruct the accounts from it.

The redo log IS the journal. The tablespace files ARE the accounts book. Crash recovery reconstructs the accounts from the journal.

```
  ┌──────────────────────────────────────────┐
  │ THE WAL PROTOCOL GUARANTEE               │
  │                                          │
  │ Before any dirty page is flushed         │
  │ to the tablespace file,                  │
  │ its redo log record MUST be              │
  │ flushed to disk first.                   │
  │                                          │
  │ → If a crash occurs before data flush:   │
  │   Redo log has the change ✓              │
  │   Recovery replays it ✓                  │
  │                                          │
  │ → If a crash occurs after data flush:    │
  │   Data file has the change ✓             │
  │   Redo record is idempotent ✓            │
  └──────────────────────────────────────────┘
```

---

## Internal Mechanism

### Redo Log Structure

InnoDB's redo log is a set of files that acts as a **circular buffer**. Prior to MySQL 8.0.30, you configured it explicitly with `innodb_log_file_size` and `innodb_log_files_in_group`. Starting with MySQL 8.0.30, InnoDB manages redo log capacity automatically with `innodb_redo_log_capacity` (default: 100MB per buffer pool GB, up to a minimum of 100MB).

```
  Redo Log (circular buffer)
  
  ┌───────────────────────────────────────────────────────┐
  │  [Written + Flushed]  [Written]  [Available Space]    │
  │  ████████████████████ ██████████ ░░░░░░░░░░░░░░░     │
  │  ^                    ^          ^               ^    │
  │  Checkpoint LSN    Flush LSN   Write LSN      End    │
  └───────────────────────────────────────────────────────┘
  
  Checkpoint LSN: All pages with changes up to this point
                  have been flushed to tablespace files.
                  Redo records before this can be overwritten.
  
  Flush LSN:      Redo records up to here are on disk.
  
  Write LSN:      Redo records up to here are in the log buffer.
```

**LSN (Log Sequence Number):** A monotonically increasing number that uniquely identifies a position in the redo log. Every redo log record has an LSN. Every data page has an LSN indicating the latest redo record applied to it.

### Redo Log Records

Each redo log record describes a **physical change** to a page:

```
  Redo Record:
  ┌──────────────────────────────────────────────┐
  │ LSN: 1000005                                 │
  │ Type: MLOG_COMP_REC_UPDATE                   │
  │ Space ID: 42 (tablespace)                    │
  │ Page No: 8891                                │
  │ Offset: 250                                  │
  │ Data: [old_column_bytes → new_column_bytes]  │
  └──────────────────────────────────────────────┘
```

Redo records are **physical** (they describe changes to specific bytes on specific pages), not logical (they don't describe SQL operations). This makes recovery fast — just apply byte-level changes to pages without re-executing SQL.

### The Write Path (Revisited)

Let us trace a complete write, including the redo log:

```sql
UPDATE exam_responses SET selected_option = 'C' WHERE response_id = 42;
```

```
  1. Executor calls InnoDB handler
  
  2. InnoDB finds the page containing response_id=42
     (B+ Tree traversal, buffer pool lookup)
  
  3. InnoDB acquires X lock on the row
  
  4. InnoDB writes old row version to UNDO LOG
     (for MVCC rollback — Chapter 9)
  
  5. InnoDB modifies the row IN MEMORY (buffer pool)
     Page is now "dirty" (modified but not flushed)
     Page's LSN updated to current LSN
  
  6. InnoDB writes REDO LOG RECORD to log buffer
     Record: "Page 8891 at offset 250: change 'B' to 'C'"
  
  7. On COMMIT:
     - Log buffer flushed to redo log files on disk
     - fsync() called (if innodb_flush_log_at_trx_commit = 1)
     - Transaction is now DURABLE
  
  8. LATER (background):
     - Page cleaner threads flush dirty page to .ibd file
     - Checkpoint advances
     - Redo space before checkpoint becomes reusable
```

### Checkpoints

A **checkpoint** marks the point up to which all dirty pages have been flushed to tablespace files. Redo log records before the checkpoint are no longer needed for crash recovery.

```
  Without checkpoints:
  - Redo log grows forever
  - Crash recovery must replay ALL redo records since the beginning of time
  - Recovery takes hours
  
  With checkpoints:
  - Redo log is circular; records before checkpoint are overwritten
  - Crash recovery only replays records AFTER the last checkpoint
  - Recovery takes seconds to minutes
```

InnoDB uses **fuzzy checkpointing** — dirty pages are flushed continuously by background threads, not in a single blocking operation. The checkpoint LSN advances as pages are flushed.

**The checkpoint age problem:** If dirty pages are created faster than they can be flushed, the checkpoint falls behind. The redo log fills up. When the redo log is full, InnoDB BLOCKS all writes until enough dirty pages are flushed to advance the checkpoint.

This is the dreaded **redo log stall**. Symptoms:
- Writes suddenly stop for seconds
- `SHOW ENGINE INNODB STATUS` shows "Log sequence number" far ahead of "Last checkpoint at"
- `Innodb_checkpoint_age` approaches `innodb_redo_log_capacity`

**Prevention:**
- Size the redo log appropriately: `innodb_redo_log_capacity` should be large enough to hold at least 1-2 hours of write volume
- Monitor checkpoint age: `Innodb_checkpoint_age` / `innodb_redo_log_capacity`
- Ensure I/O subsystem can handle the flush rate: page cleaner threads (`innodb_page_cleaners`, default = 4) need sufficient I/O bandwidth

### Crash Recovery

When MySQL restarts after a crash, InnoDB performs recovery in two phases:

**Phase 1: Redo (Roll Forward)**

Replay all redo log records from the last checkpoint to the end of the log.

```
  Tablespace files (stale)     Redo Log
  [Page 100: LSN 5000]        [LSN 5001: change page 100]
  [Page 200: LSN 4999]        [LSN 5002: change page 200]
  [Page 300: LSN 5003]        [LSN 5003: change page 300]
                               [LSN 5004: change page 100]
  
  After redo replay:
  [Page 100: LSN 5004] ✓ Updated
  [Page 200: LSN 5002] ✓ Updated
  [Page 300: LSN 5003] ✓ Already up to date (LSN matches, skip)
```

Redo replay is **idempotent** — if a page's LSN is already >= the redo record's LSN, the record is skipped. This means recovery is safe even if it is interrupted and restarted.

**Phase 2: Undo (Roll Back)**

After redo replay, the database is in the state it was at the moment of crash. This includes changes from uncommitted transactions. InnoDB identifies these transactions (their commit records are NOT in the redo log) and rolls them back using the undo log.

```
  After Redo phase:
  Transaction 100: COMMITTED   ← redo log has commit record → keep
  Transaction 101: COMMITTED   ← redo log has commit record → keep
  Transaction 102: ACTIVE      ← no commit record → ROLL BACK using undo log
  Transaction 103: ACTIVE      ← no commit record → ROLL BACK using undo log
```

**Recovery time depends on:**
1. Amount of redo log to replay (distance between checkpoint and end of log)
2. Number of uncommitted transactions to roll back
3. I/O speed

With proper checkpoint tuning, recovery typically takes 30 seconds to 5 minutes.

### The Doublewrite Buffer

There is one more problem: what if a crash occurs while InnoDB is writing a dirty page to the tablespace file? A 16KB page might be partially written (the OS might have written only 4KB of the 16KB page). This creates a **torn page**.

The redo log cannot fix a torn page because redo records describe changes to a valid page. If the page is torn, applying redo records produces garbage.

**The doublewrite buffer solves this:**

1. Before flushing dirty pages to their final location, InnoDB writes them to the **doublewrite buffer** (a reserved area on disk, in separate files since MySQL 8.0.20)
2. After the doublewrite is complete (fsync'd), InnoDB writes the pages to their final location
3. If a crash occurs during step 2, recovery reads the intact copy from the doublewrite buffer

```
  Dirty page flush:
  
  Buffer Pool          Doublewrite Buffer        Tablespace File
  [Page 100]  ──1──→  [Page 100 copy]   ──2──→  [Page 100]
                       (always intact)            (might be torn)
  
  On recovery:
  If tablespace page is torn → read from doublewrite buffer
  Then apply redo log records normally
```

**Performance cost:** The doublewrite buffer adds ~5-10% write overhead. On file systems with atomic 16KB writes (like ZFS with matching record size) or hardware with battery-backed write caches, you can disable it: `innodb_doublewrite = OFF`. But be sure your storage guarantees atomic page writes.

---

## Production Example

**Payment Processing: Recovery After Power Outage**

A payment system processes 5,000 transactions per second. Each transaction generates ~500 bytes of redo log data. The redo log capacity is 2GB.

**At time of crash:**
- Last checkpoint: 30 seconds ago
- Redo log generated since checkpoint: 5,000 × 500 × 30 = 75MB
- Uncommitted transactions: ~50 (average transaction duration 10ms)

**Recovery process:**
1. Redo replay: 75MB of redo records → ~2 seconds on SSD
2. Undo rollback: 50 transactions → ~1 second
3. **Total recovery time: ~3 seconds**

The payment system is back online in under 5 seconds. No committed transaction is lost.

**If the redo log were undersized (100MB) and the write rate were high:**
- Checkpoint must advance aggressively to prevent redo log stall
- More dirty page flushes = more I/O = higher latency during normal operations
- But recovery is faster (less redo to replay)

**If the redo log were oversized (50GB):**
- Checkpoint can lag significantly
- Normal operations are faster (less checkpoint pressure)
- But recovery could take 10+ minutes (more redo to replay)

**The tradeoff:** Larger redo log = better normal performance but slower recovery.

---

## Failure Story

A gaming company ran MySQL on a VM with a network-attached storage (NAS) volume. The NAS had a write cache that was NOT battery-backed. The application used `innodb_flush_log_at_trx_commit = 1`, which calls `fsync()` on every commit.

What they did not know: the NAS firmware acknowledged the `fsync()` before data was on stable storage. It was lying. Data was in the volatile write cache.

During a power outage, the NAS lost its write cache contents. The redo log was corrupted — the last 500ms of redo records were lost. InnoDB could not complete crash recovery. The database was unrecoverable without the most recent backup.

**They lost 500ms of committed transactions** — transactions that the application had told users were successful.

**Lessons:**
1. **`fsync()` is only as reliable as your storage.** Network storage, virtualized storage, and some SSDs may not honor `fsync()`. Test with tools like `diskchecker.pl`.
2. **Battery-backed write caches (BBU/BBWC)** make `fsync()` reliable and fast. Use them on production database servers.
3. **Do not run critical databases on storage that lies about fsync.** This includes some cloud VM instance storage and Docker volumes.
4. **Verify durability end-to-end.** From the application through the OS, file system, and storage hardware.

---

## Common Mistakes

**Mistake 1: Setting `innodb_flush_log_at_trx_commit = 0` or `2` for financial data.**

These settings sacrifice durability for performance. Setting `= 2` can lose up to 1 second of transactions on OS crash. Setting `= 0` can lose up to 1 second on ANY crash. Acceptable for analytics or caching layers. Never for payments, legal records, or irreplaceable data.

**Mistake 2: Not monitoring checkpoint age.**

If the redo log fills up, InnoDB stalls ALL writes. Monitor `Innodb_checkpoint_age` and alert when it exceeds 80% of capacity.

**Mistake 3: Undersizing the redo log.**

The default `innodb_redo_log_capacity` is often too small for write-heavy workloads. Size it to hold at least your peak write volume for 1-2 hours.

**Mistake 4: Disabling the doublewrite buffer on storage that does not guarantee atomic writes.**

Only disable `innodb_doublewrite` if your file system + storage hardware guarantees atomic 16KB writes.

**Mistake 5: Not testing crash recovery.**

Many teams have never tested what happens when their database crashes. Test it. Kill the MySQL process with `kill -9`. Verify it recovers correctly. Measure recovery time. Do this in a staging environment before production.

---

## Interview Translation

**Question: "Explain Write-Ahead Logging."**

**Junior answer:** "WAL writes changes to a log before writing them to the actual data files, so if the system crashes, the log can be used to recover."

**Senior answer:** "WAL guarantees durability by writing redo log records to disk before a transaction commits. The redo log describes physical changes to pages. On crash recovery, InnoDB replays redo records from the last checkpoint to restore committed changes, then uses the undo log to roll back uncommitted transactions. This allows fast commits (sequential log writes) while deferring expensive random page writes to background threads."

**Principal answer:** "WAL is the foundation of the ARIES recovery protocol. InnoDB writes physical redo log records (page-level changes, not logical SQL) to a sequential circular buffer. On commit, the log buffer is flushed and fsync'd — this is the durability guarantee. Dirty pages are flushed asynchronously by page cleaner threads, coordinated with checkpoints. The checkpoint LSN marks the point before which all pages are on disk; recovery only replays records after this LSN. Recovery is two-phase: redo (roll forward all changes since checkpoint, idempotently based on page LSN comparison) then undo (roll back uncommitted transactions using the undo log). The doublewrite buffer protects against torn pages during background flushes. The key operational tradeoffs are redo log capacity (larger = better throughput but slower recovery) and flush_log_at_trx_commit (1 = durable, 2 = ~1s loss window on OS crash). At scale, the interaction between checkpoint age, page cleaner throughput, and I/O bandwidth determines whether you hit redo log stalls."

**Keywords interviewers expect:** WAL, redo log, undo log, checkpoint, LSN, fsync, durability, crash recovery, doublewrite buffer, ARIES, idempotent replay

---

## Revision Box

- **WAL guarantee**: redo log is flushed to disk BEFORE dirty pages are flushed
- **Redo log**: physical page-level changes, sequential writes, circular buffer
- **LSN**: Log Sequence Number — monotonic position in the redo log
- **Checkpoint**: marks the LSN up to which all dirty pages are flushed; redo before this can be recycled
- **Recovery Phase 1 (Redo)**: replay redo records from checkpoint → end of log (idempotent via LSN comparison)
- **Recovery Phase 2 (Undo)**: roll back uncommitted transactions using undo log
- **Doublewrite buffer**: prevents torn pages by writing pages to a safe location before their final destination
- `innodb_flush_log_at_trx_commit = 1` → full durability; `= 2` → lose ~1s on OS crash
- Size `innodb_redo_log_capacity` for 1-2 hours of peak write volume
- Monitor `Innodb_checkpoint_age` — approaching capacity means redo log stall imminent
- Recovery time ∝ redo log to replay + uncommitted transactions to undo
- **fsync is only as reliable as your storage hardware** — verify end-to-end

---

## Connections

The redo log ensures crash recovery. The buffer pool is where dirty pages live before they are flushed. But how does the buffer pool manage which pages to keep and which to evict? How does it handle the tension between caching hot pages and accommodating large sequential scans that could evict everything useful?

The buffer pool's **LRU policy**, **adaptive hash index**, and **change buffer** are the in-memory mechanisms that determine InnoDB's read and write performance.

**Next: [Buffer Pool and Memory Management →](ch12-buffer-pool.md)**
