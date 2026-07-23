# Chapter 13: Binary Log and Two-Phase Commit

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS)
**Common Production Versions:** MySQL 8.0.x / 8.4.x
**Official Documentation:**
- [The Binary Log](https://dev.mysql.com/doc/refman/8.4/en/binary-log.html)
- [Binary Log Formats](https://dev.mysql.com/doc/refman/8.4/en/binary-log-formats.html)
- [InnoDB Two-Phase Commit](https://dev.mysql.com/doc/refman/8.4/en/innodb-two-phase-locking.html)
**Primary References:**
- *High Performance MySQL*, 4th Edition, Chapter 16

---

## Problem Statement

You have a MySQL primary and two replicas. The primary processes writes. Replicas serve reads. Replication works by shipping the primary's changes to the replicas.

But MySQL has TWO logs that record changes:
1. **InnoDB redo log** — records physical page changes for crash recovery
2. **Binary log (binlog)** — records logical data changes for replication

When a transaction commits, both logs must agree. If the redo log records the commit but the binlog does not (or vice versa), the primary and replicas diverge. The primary has the data, but replicas never receive it. Or worse: the primary crashes after writing the binlog but before committing InnoDB, so replicas have data that the primary lost after recovery.

This coordination problem is solved by MySQL's internal **two-phase commit (2PC)** protocol.

---

## Internal Mechanism

### Binary Log vs. Redo Log

| | Binary Log | Redo Log |
|---|-----------|----------|
| **Level** | MySQL server | InnoDB storage engine |
| **Content** | Logical changes (SQL or row images) | Physical page changes |
| **Purpose** | Replication, point-in-time recovery | Crash recovery |
| **Lifecycle** | Append-only, archived | Circular, overwritten |
| **Scope** | All storage engines | InnoDB only |

### Binary Log Formats

MySQL supports three binlog formats:

**STATEMENT (legacy):** Logs the SQL statement.
```
UPDATE exam_responses SET selected_option = 'C' WHERE response_id = 42;
```
- Compact, but non-deterministic functions (`NOW()`, `RAND()`, `UUID()`) cause replica drift
- Triggers, stored procedures may execute differently on replica
- Largely deprecated for replication

**ROW (recommended):** Logs the before/after image of each changed row.
```
Table: exam_responses
Type: UPDATE
Before: {response_id=42, selected_option='B', ...}
After:  {response_id=42, selected_option='C', ...}
```
- Deterministic — replica applies exact same changes
- Larger log volume (especially for bulk updates)
- Default in MySQL 8.0+ (`binlog_format = ROW`)

**MIXED:** Uses STATEMENT by default, switches to ROW for non-deterministic operations.

**MySQL 8.4:** `binlog_format` is deprecated. Row-based replication is the only supported format going forward. New deployments should use ROW exclusively.

### MySQL Internal Two-Phase Commit

When a transaction commits, MySQL must coordinate the InnoDB redo log and the binary log. This uses an internal 2PC protocol (not to be confused with distributed 2PC in Chapter 7 — Volume II):

```
  Transaction COMMIT sequence:
  
  Phase 1: PREPARE
  ┌─────────────────────────────────────────────────────┐
  │ 1. InnoDB writes redo log records for all changes   │
  │ 2. InnoDB marks transaction as PREPARED in redo log │
  │    (not yet COMMITTED)                              │
  │ 3. InnoDB flushes redo log to disk                  │
  └─────────────────────────────────────────────────────┘
  
  Phase 2: COMMIT
  ┌─────────────────────────────────────────────────────┐
  │ 4. MySQL server writes the transaction to binary log │
  │ 5. MySQL server flushes binary log to disk          │
  │ 6. InnoDB marks transaction as COMMITTED in redo log│
  └─────────────────────────────────────────────────────┘
```

**Crash scenarios:**

- **Crash before step 3:** Redo log has no PREPARE record. Transaction is rolled back. Binary log has nothing. ✓ Consistent.

- **Crash after step 3, before step 5:** Redo log has PREPARE but no COMMIT. Binary log has nothing. During recovery, InnoDB checks the binary log — transaction not there → roll back. ✓ Consistent.

- **Crash after step 5, before step 6:** Redo log has PREPARE, binary log has the transaction. During recovery, InnoDB finds the transaction in the binary log → commit it. ✓ Consistent.

- **Crash after step 6:** Everything is committed on disk. ✓ Consistent.

The binary log is the **decision point**. If the transaction is in the binary log, it is committed. If not, it is rolled back. This ensures the redo log and binary log never disagree.

### Group Commit

The 2PC protocol requires two `fsync()` calls per transaction (redo log and binlog). On a rotational disk, each `fsync()` takes ~10ms. That limits throughput to ~50 transactions/second. Even on SSDs, individual fsync per transaction is expensive.

**Group commit** batches multiple transactions into a single fsync:

```
  Without group commit:
  Trx 1: prepare → fsync(redo) → write binlog → fsync(binlog) → commit
  Trx 2: prepare → fsync(redo) → write binlog → fsync(binlog) → commit
  Trx 3: prepare → fsync(redo) → write binlog → fsync(binlog) → commit
  = 6 fsync calls
  
  With group commit:
  Trx 1,2,3: prepare all → fsync(redo once) → write binlog for all → fsync(binlog once) → commit all
  = 2 fsync calls for 3 transactions
```

Group commit happens in three stages:

1. **Flush stage:** Leader collects group, writes all to binlog
2. **Sync stage:** Leader fsyncs the binlog (one fsync for all)
3. **Commit stage:** All transactions marked committed in InnoDB

**Tuning group commit:**

```sql
-- How long to wait to collect more transactions before fsync
binlog_group_commit_sync_delay = 0        -- microseconds (default: 0)
binlog_group_commit_sync_no_delay_count = 0  -- commit after N transactions (default: 0)
```

Setting `binlog_group_commit_sync_delay = 1000` (1ms) allows more transactions to batch into each fsync, increasing throughput at the cost of 1ms additional latency. For high-throughput systems, this is almost always worthwhile.

### GTID (Global Transaction Identifier)

MySQL 5.6+ supports **GTIDs** — globally unique identifiers for each transaction:

```
server_uuid:transaction_number
e.g., 3E11FA47-71CA-11E1-9E33-C80AA9429562:42
```

GTIDs solve several replication problems:
- **Failover:** A replica knows exactly which transactions it has applied. When promoted to primary, other replicas can catch up using GTIDs.
- **Duplicate detection:** A replica can detect if it has already applied a transaction, preventing double-application.
- **Topology changes:** Adding or removing replicas is simpler because GTID positions are universal, not file-and-offset based.

```sql
-- Enable GTIDs
gtid_mode = ON
enforce_gtid_consistency = ON
```

**MySQL 8.4:** GTIDs are strongly recommended for all replication topologies. File-and-offset positioning (`CHANGE MASTER TO MASTER_LOG_FILE=..., MASTER_LOG_POS=...`) is deprecated in favor of GTID-based positioning.

---

## Production Example

**Examination Platform: Point-in-Time Recovery**

An admin accidentally runs:

```sql
DELETE FROM exam_responses WHERE exam_id = 1042;
-- Oops, deleted all responses for a live exam!
```

The binary log enables **point-in-time recovery (PITR):**

1. Restore the most recent full backup (e.g., from last night)
2. Replay the binary log from the backup time up to the moment BEFORE the DELETE
3. The database is restored to exactly the state before the accident

```bash
# Find the binary log position of the accidental DELETE
mysqlbinlog --start-datetime="2026-07-22 14:00:00" \
            --stop-datetime="2026-07-22 14:05:00" \
            binlog.000042 | grep -B5 "DELETE FROM exam_responses"

# Restore backup and replay binlog up to the DELETE
mysqlbinlog --stop-position=48732916 binlog.000042 | mysql -u root
```

Without the binary log, you can only restore to the backup time and lose all changes since then.

---

## Failure Story

A company disabled the binary log (`skip-log-bin`) for "performance" on their primary database. They had three replicas using the binary log for replication — but the primary was not writing one.

Wait — that does not work. They actually had binlog enabled but set `sync_binlog = 0` (do not fsync the binlog on commit). This made commits faster but meant the binlog could lose recent transactions on crash.

The primary crashed. The most recent 2 seconds of the binlog were lost (in the OS write cache). InnoDB recovered those transactions from the redo log — so the primary had the data. But the replicas never received those 2 seconds of transactions.

**Primary and replicas diverged.** Thousands of rows were different. They spent 3 days reconciling data.

**The fix:** `sync_binlog = 1` (fsync binlog on every commit). Combined with group commit, the performance impact is minimal. This is the only correct setting for production.

```sql
-- The only correct production settings for data safety:
innodb_flush_log_at_trx_commit = 1  -- fsync redo on commit
sync_binlog = 1                      -- fsync binlog on commit
```

---

## Common Mistakes

**Mistake 1: `sync_binlog = 0` in production.**

Loses binlog data on crash. Primary and replicas diverge. Always use `sync_binlog = 1`.

**Mistake 2: Not using GTIDs.**

File-and-offset positioning is fragile. Failover requires manual intervention. GTIDs make replication topology changes safe and automated.

**Mistake 3: Not archiving binary logs.**

Binary logs enable PITR. If you purge them too aggressively (`expire_logs_days` too short), you lose the ability to recover from accidental data destruction.

**Mistake 4: Not understanding the binlog's role in 2PC.**

The binlog is the commit decision point. If `sync_binlog = 0`, a crash can cause the redo log and binlog to disagree — InnoDB has committed data that the binlog (and therefore replicas) never received.

---

## Interview Translation

**Question: "How does MySQL coordinate the redo log and binary log during commit?"**

**Senior answer:** "MySQL uses an internal two-phase commit. In the prepare phase, InnoDB writes and flushes the redo log with a PREPARE status. In the commit phase, MySQL writes and flushes the binary log, then InnoDB marks the transaction as committed. If a crash occurs between prepare and commit, recovery checks the binary log: if the transaction is there, InnoDB commits it; if not, InnoDB rolls it back."

**Principal answer:** "The internal 2PC uses the binary log as the commit decision point — it is effectively the 2PC coordinator. InnoDB is the participant. The sequence is: prepare (write+fsync redo with PREPARE marker), commit (write+fsync binlog, then mark COMMITTED in redo). Group commit batches the fsync calls — flush, sync, and commit stages pipeline concurrent transactions. With sync_binlog=1 and innodb_flush_log_at_trx_commit=1, you get exactly two fsync calls per group, ensuring both logs agree through any crash. GTIDs build on this by giving each transaction a globally unique identity, enabling replica failover without manual log position tracking. The group commit optimization is critical: without it, you are limited to one fsync per commit; with it, hundreds of transactions share a single fsync, and the binlog_group_commit_sync_delay parameter lets you trade latency for throughput."

---

## Revision Box

- The **binary log** records logical changes for replication and PITR; the **redo log** records physical changes for crash recovery
- MySQL uses **internal 2PC** to coordinate: prepare (redo) → commit (binlog → redo committed)
- The binary log is the **commit decision point**: present in binlog = committed; absent = rolled back
- `sync_binlog = 1` is mandatory in production — `0` risks primary-replica divergence
- **Group commit** batches fsync calls, making 2PC efficient (2 fsyncs per group, not per transaction)
- Use **ROW format** (default in 8.0+) — STATEMENT is deprecated
- **GTIDs** provide globally unique transaction identifiers for safe failover and topology changes
- Binary logs enable **point-in-time recovery (PITR)** — archive them appropriately

---

## Connections

The binary log records changes that can be shipped to other servers. This is the foundation of **replication** — having multiple copies of the database on different servers.

Replication solves read scaling (send reads to replicas) but creates new problems: **replication lag** and **read-after-write consistency**. A user writes to the primary and immediately reads from a replica — but the replica is 500ms behind. The user does not see their own write.

This is the bridge to Volume II. Replication is a single-leader distributed system, and the consistency problems it creates are exactly the problems that distributed systems theory addresses.

**Next: [Replication and Read-After-Write Consistency →](ch14-replication.md)**
