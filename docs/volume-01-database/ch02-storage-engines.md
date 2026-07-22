# Chapter 2: Storage Engines and InnoDB Architecture

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), MySQL 9.7.1 (Innovation)
**Common Production Versions:** MySQL 8.0.x / 8.4.x
**Official Documentation:**
- [InnoDB Architecture](https://dev.mysql.com/doc/refman/8.4/en/innodb-architecture.html)
- [InnoDB In-Memory Structures](https://dev.mysql.com/doc/refman/8.4/en/innodb-in-memory-structures.html)
- [InnoDB On-Disk Structures](https://dev.mysql.com/doc/refman/8.4/en/innodb-on-disk-structures.html)
**Primary References:**
- *Database Internals* by Alex Petrov, Chapters 2-3
- *High Performance MySQL*, 4th Edition, Chapter 1

---

## Problem Statement

You are running a DRM video streaming platform. You have two tables that behave very differently under load:

1. **`content_metadata`** — Millions of rows. Read-heavy. Serves catalog browsing. Needs fast reads by primary key and secondary indexes. Rarely updated.

2. **`playback_sessions`** — Hundreds of millions of rows per month. Write-heavy. Every play/pause/seek/buffer event generates a write. Must survive server crashes without losing data. Needs transactional consistency because you use this data for royalty calculations.

Both tables are in MySQL. Both use InnoDB. But you need to understand **what InnoDB actually does** to understand why your catalog queries are fast (hitting the buffer pool), why your playback writes are fast (sequential redo log writes), and what will break when you scale.

---

## Motivation

In the previous chapter, we learned that the query execution pipeline ends at the storage engine. The executor calls into InnoDB through the handler API. But what happens inside?

If you do not understand the storage engine architecture, you will:

- Set `innodb_buffer_pool_size` to a random number
- Wonder why your writes are fast but your crash recovery takes 30 minutes
- Not understand why `ALTER TABLE` on a 100GB table locks writes for hours
- Miss the connection between your transaction isolation level and your query performance

InnoDB is not a simple key-value store. It is a sophisticated system with in-memory caches, on-disk structures, a write-ahead log, undo logs for MVCC, and a complex concurrency control mechanism. Understanding this architecture is the foundation for everything else in this volume.

---

## Mental Model

Think of InnoDB as having two worlds: **memory** and **disk**. Every operation tries to happen in memory first. Disk is involved only when necessary.

```
                    InnoDB Architecture
  
  ╔═══════════════════ MEMORY ════════════════════╗
  ║                                               ║
  ║  [Buffer Pool]     [Log Buffer]               ║
  ║   - Data pages      - Redo log entries        ║
  ║   - Index pages      before flushing          ║
  ║   - Undo pages                                ║
  ║   - Change buffer                             ║
  ║   - Adaptive hash                             ║
  ║                                               ║
  ╚═══════════════════════════════════════════════╝
           |                    |
           v                    v
  ╔═══════════════════ DISK ══════════════════════╗
  ║                                               ║
  ║  [System Tablespace]   [Redo Log Files]       ║
  ║  [File-per-table .ibd] [Undo Tablespaces]     ║
  ║  [Doublewrite Buffer]  [Binary Log]           ║
  ║                                               ║
  ╚═══════════════════════════════════════════════╝
```

The golden rule: **reads should hit memory. Writes should be sequential to disk.** Everything in InnoDB's architecture exists to make this possible.

---

## Internal Mechanism

### The Page: InnoDB's Unit of Storage

InnoDB does not read or write individual rows. It reads and writes **pages**. A page is 16KB by default (configurable with `innodb_page_size`, but changing this requires reinitializing the entire instance).

Every page has:

```
  +------------------------------------------+
  |  Page Header (38 bytes)                  |
  |  - Page number                           |
  |  - Page type                             |
  |  - Checksum                              |
  |  - Previous/Next page pointers           |
  +------------------------------------------+
  |  Infimum Record (smallest virtual row)   |
  +------------------------------------------+
  |  User Records (actual row data)          |
  |  - Stored as a singly linked list        |
  |  - Ordered by primary key within page    |
  +------------------------------------------+
  |  Free Space                              |
  +------------------------------------------+
  |  Page Directory (slot array for binary   |
  |   search within the page)               |
  +------------------------------------------+
  |  Page Trailer (8 bytes, checksum)        |
  +------------------------------------------+
```

Why 16KB? It is a compromise between:
- **Too small (4KB):** More tree levels, more I/O operations for range scans
- **Too large (64KB):** Wasted space for small updates, longer read times for point lookups

16KB aligns well with modern SSD page sizes and OS page sizes. It typically holds 200-500 rows depending on row size.

### Tablespaces

Pages are organized into **tablespaces**. In modern MySQL (8.0+), each InnoDB table has its own `.ibd` file (file-per-table mode, enabled by default). This means:

```
  /var/lib/mysql/exam_platform/
      exam_responses.ibd      ← Data + indexes for exam_responses
      content_metadata.ibd    ← Data + indexes for content_metadata
      playback_sessions.ibd   ← Data + indexes for playback_sessions
```

Each `.ibd` file contains:
- The clustered index (primary key B+ Tree, which holds the actual row data)
- All secondary indexes (separate B+ Trees)
- Undo log pointers for MVCC
- Metadata pages

**Important:** The clustered index IS the table data. There is no separate "data file" and "index file." In InnoDB, the table data is stored inside the primary key's B+ Tree. This is fundamentally different from MyISAM and from PostgreSQL (which stores heap data separately from indexes).

### The System Tablespace

The system tablespace (`ibdata1`) contains:
- InnoDB data dictionary (internal metadata, migrated to MySQL data dictionary in 8.0)
- Doublewrite buffer (until MySQL 8.0.20, now in separate files)
- Change buffer
- Undo logs (can be moved to separate tablespace files)

In MySQL 8.4, Oracle has continued moving components out of the system tablespace to improve manageability. The trend is clear: the system tablespace is becoming smaller as components get their own dedicated files.

### Buffer Pool

The buffer pool is InnoDB's most critical in-memory structure. It is a cache of data and index pages in RAM.

```
  Buffer Pool (e.g., 128GB)
  +---+---+---+---+---+---+---+---+---+---+
  | P | P | P | P | P | P | P | P | P | P |  ← 16KB pages
  | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |10|
  +---+---+---+---+---+---+---+---+---+---+
    |       |                       |
    v       v                       v
  Data    Index                   Undo
  Page    Page                    Page
```

When you read a row:
1. InnoDB computes which page contains the row
2. Checks if that page is in the buffer pool
3. If yes → **buffer pool hit** → return data from memory (microseconds)
4. If no → **buffer pool miss** → read the page from disk into the buffer pool, evict an old page if needed (milliseconds)

**The buffer pool hit ratio is the single most important InnoDB metric.** If it is below 99%, you are reading from disk, and your queries will be slow. In a well-configured production system, the hit ratio should be 99.9%+.

```sql
-- Check buffer pool hit ratio in MySQL
SHOW STATUS LIKE 'Innodb_buffer_pool_read_requests';  -- logical reads (from pool)
SHOW STATUS LIKE 'Innodb_buffer_pool_reads';          -- physical reads (from disk)

-- Hit ratio = 1 - (physical_reads / logical_reads)
```

**Sizing rule of thumb:** Set `innodb_buffer_pool_size` to 70-80% of available RAM on a dedicated database server. On a 64GB server, set it to ~50GB. Leave the rest for the OS page cache, connection threads, sort buffers, and the redo log buffer.

We dedicate Chapter 12 to buffer pool internals, including the LRU eviction policy, buffer pool instances, and the adaptive hash index.

### Redo Log (Write-Ahead Log)

When you execute an UPDATE:

```sql
UPDATE exam_responses SET selected_option = 'C' WHERE response_id = 42;
```

InnoDB does NOT immediately write the changed page to the `.ibd` file. That would be random I/O (the page could be anywhere in the file). Instead:

1. Modify the page **in the buffer pool** (in memory). This page is now "dirty."
2. Write a **redo log record** describing the change to the redo log files. This is **sequential I/O** — always appending to the end of the log.
3. Return success to the client.

The actual dirty page is flushed to the `.ibd` file later, asynchronously, by background threads.

```
  Client
    |
    | UPDATE
    v
  Buffer Pool                    Redo Log
  [Page 42: modified in memory]  [Record: "Page 42, offset 128, 
    (dirty page)                   old='B', new='C'"]
    |                                |
    | (later, background flush)      | (immediate, sequential write)
    v                                v
  exam_responses.ibd              ib_redo/ files
  (random I/O, deferred)          (sequential I/O, synchronous)
```

This is the **Write-Ahead Log (WAL)** protocol. The log is written *before* (ahead of) the actual data pages. This is how InnoDB guarantees durability: if the server crashes after step 2 but before the dirty page is flushed, InnoDB can replay the redo log during recovery.

**Why is this faster?** Because the redo log is sequential I/O (appending to the end of a file), while updating the actual data page in the `.ibd` file is random I/O (seeking to an arbitrary position). Sequential writes to an SSD or HDD are dramatically faster than random writes.

We will explore WAL and crash recovery in detail in Chapter 11.

### Undo Log

The undo log serves a completely different purpose from the redo log:

- **Redo log:** Ensures durability. Records what *will* change. Used for crash recovery.
- **Undo log:** Enables MVCC. Records what *was* before the change. Used for transaction rollback and consistent reads.

When you update a row:

1. InnoDB writes the **old version** of the row to the undo log
2. Updates the row in the buffer pool
3. The new row version contains a pointer to the old version in the undo log

This creates a **version chain:**

```
  Current Row (in B+ Tree)
  [response_id=42, option='C', trx_id=100]
       |
       | undo pointer
       v
  Undo Log Entry
  [response_id=42, option='B', trx_id=95]
       |
       | undo pointer
       v
  Undo Log Entry
  [response_id=42, option='A', trx_id=90]
```

When another transaction reads this row with REPEATABLE READ isolation, it might need to see an older version. InnoDB follows the undo pointer chain until it finds a version that is visible to that transaction's read view.

This is the foundation of **Multi-Version Concurrency Control (MVCC)**, which we cover in Chapter 9. For now, understand that the undo log is what allows readers to not block writers.

### Log Buffer

Redo log records are not immediately written to disk. They are first written to the **log buffer** in memory (default 16MB, configurable with `innodb_log_buffer_size`).

The log buffer is flushed to disk:
- When a transaction commits (controlled by `innodb_flush_log_at_trx_commit`)
- When the log buffer is more than half full
- Every second by a background thread

**`innodb_flush_log_at_trx_commit` settings:**

| Value | Behavior | Durability | Performance |
|-------|----------|------------|-------------|
| 1 | Flush and fsync on every commit | Full ACID | Slowest |
| 2 | Flush on every commit, fsync every second | Lose ~1 second on OS crash | Faster |
| 0 | Flush and fsync every second | Lose ~1 second on any crash | Fastest |

**Production recommendation:** Use `1` for anything involving money, legal compliance, or data you cannot regenerate. Use `2` for high-write-throughput systems where losing 1 second of data on an OS crash is acceptable (most application databases). Never use `0` in production.

---

## Production Example

Let us trace what happens when a student saves an answer on your examination platform:

```sql
BEGIN;
UPDATE exam_responses 
SET selected_option = 'C', updated_at = NOW() 
WHERE student_id = 7891 AND question_id = 42 AND exam_id = 1042;
COMMIT;
```

Step by step:

1. **BEGIN:** InnoDB assigns a transaction ID (e.g., trx_id=500).

2. **UPDATE execution:**
   - The optimizer picks an index to find the row (e.g., composite index on `(exam_id, student_id, question_id)`)
   - InnoDB navigates the B+ Tree index to locate the page containing this row
   - If the page is in the buffer pool → use it. If not → read from disk into the buffer pool.
   - InnoDB acquires an **exclusive (X) lock** on the row
   - Writes the old row version to the **undo log** (for MVCC and potential rollback)
   - Modifies the row **in the buffer pool** (marks the page as dirty)
   - Writes a **redo log record** to the log buffer

3. **COMMIT:**
   - InnoDB writes the log buffer to the redo log files on disk (sequential write)
   - Calls `fsync()` to ensure the data is on stable storage (if `innodb_flush_log_at_trx_commit = 1`)
   - Releases the X lock on the row
   - Returns success to the client

4. **Later (background):**
   - The dirty page is eventually flushed from the buffer pool to the `.ibd` file
   - The undo log entry is eventually purged once no active transaction needs it

Notice: the `.ibd` file (the actual data file) is NOT updated during the transaction. Only the redo log is written to disk synchronously. This is why writes are fast.

---

## Failure Story

A video streaming company stored DRM license tokens in an InnoDB table. The table held 2 billion rows and was 800GB on disk. They set `innodb_buffer_pool_size` to 64GB on a 128GB machine.

The buffer pool hit ratio was 94%. That sounds good. It is not. That means 6% of page reads went to disk. With 50,000 queries per second, each touching ~3 pages, that was 9,000 disk reads per second. Their SSDs could handle it, but barely.

Then they added a new reporting dashboard that ran large sequential scans over historical data. These scans read pages into the buffer pool, evicting the hot pages that served real-time DRM validation queries. The buffer pool hit ratio dropped to 85%. DRM validation latency spiked from 5ms to 200ms. Users could not play videos.

The fix: buffer pool instances (`innodb_buffer_pool_instances = 16` to reduce contention), and more importantly, routing the reporting queries to a **read replica** so they would not pollute the primary's buffer pool.

**Lesson:** The buffer pool is shared memory. A single bad query pattern can evict pages that serve your most critical workload. Understanding the buffer pool's LRU policy (Chapter 12) is how you prevent this.

---

## Common Mistakes

**Mistake 1: Treating InnoDB like a flat file.**

"The database stores data in files, so faster disks = faster database." This ignores the buffer pool. If your working set fits in the buffer pool, disk speed barely matters for reads. If it does not fit, no amount of SSD performance compensates for the architectural mismatch.

**Mistake 2: Setting `innodb_buffer_pool_size` too small.**

The default is 128MB. This is absurdly small for any production workload. The first thing you should do on any production MySQL server is set this to 70-80% of available RAM.

**Mistake 3: Confusing redo log and binary log.**

They are different systems with different purposes:
- **Redo log:** InnoDB-internal. Used for crash recovery. Circular file. Overwritten.
- **Binary log:** Server-level. Used for replication and point-in-time recovery. Append-only. Archived.

We cover both in Chapters 11 and 13.

**Mistake 4: Not understanding that the clustered index IS the table.**

In InnoDB, if you have a primary key, the rows are physically stored in the primary key's B+ Tree. There is no separate heap file. This means the primary key choice affects the physical layout of every row on disk. This is why random UUIDs as primary keys cause performance problems (Chapter 3).

---

## Interview Translation

**Question: "Describe the InnoDB storage engine architecture."**

**Junior answer:** "InnoDB supports transactions and foreign keys. It stores data in .ibd files."

**Senior answer:** "InnoDB uses a buffer pool to cache data and index pages in memory, a redo log (WAL) for crash recovery, and undo logs for MVCC. Writes are fast because they modify pages in memory and append to the sequential redo log, deferring the actual data file update to background threads. The buffer pool hit ratio is the key metric to monitor."

**Principal answer:** "InnoDB's architecture is optimized around two principles: reads should come from memory, and writes should be sequential. The buffer pool caches 16KB pages using a modified LRU with a midpoint insertion strategy to resist scan pollution. The redo log implements WAL—ensuring durability by writing change records sequentially before committing, while dirty pages are flushed asynchronously by page cleaner threads coordinated with checkpoints. The undo log enables MVCC by maintaining version chains, allowing consistent reads without blocking writes. The clustered index means the table data IS the primary key's B+ Tree, which has profound implications for primary key selection, secondary index design, and write amplification. The interaction between the redo log, the buffer pool's dirty page flushing, and checkpointing determines crash recovery time and is the key tuning axis for write-heavy workloads."

**Keywords interviewers expect:** buffer pool, write-ahead log, MVCC, undo log, redo log, clustered index, dirty pages, checkpoint, page, fsync

---

## Summary Diagram

```
  ┌─────────────────────────────────────────────────────────────┐
  │                     InnoDB Architecture                     │
  │                                                             │
  │  ┌─────────── IN MEMORY ──────────────────────────────┐    │
  │  │                                                     │    │
  │  │  Buffer Pool (70-80% of RAM)                       │    │
  │  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐    │    │
  │  │  │ Data │ │ Index│ │ Undo │ │Change│ │ AHI  │    │    │
  │  │  │ Page │ │ Page │ │ Page │ │Buffer│ │      │    │    │
  │  │  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘    │    │
  │  │                                                     │    │
  │  │  Log Buffer (16MB default)                         │    │
  │  │  [redo log entries awaiting flush]                  │    │
  │  └─────────────────────────────────────────────────────┘    │
  │                    |                 |                       │
  │              (background)      (on commit)                  │
  │                    |                 |                       │
  │  ┌─────────── ON DISK ────────────────────────────────┐    │
  │  │                                                     │    │
  │  │  Tablespace Files (.ibd)     Redo Log Files         │    │
  │  │  [clustered index pages]     [WAL records]          │    │
  │  │  [secondary index pages]                            │    │
  │  │                              Undo Tablespaces       │    │
  │  │  Doublewrite Buffer          [old row versions]     │    │
  │  │  [torn page protection]                             │    │
  │  │                              Binary Log             │    │
  │  │  System Tablespace           [replication stream]   │    │
  │  │  [metadata, change buffer]                          │    │
  │  └─────────────────────────────────────────────────────┘    │
  └─────────────────────────────────────────────────────────────┘
```

---

## Revision Box

- InnoDB operates on **16KB pages**, not individual rows
- The **buffer pool** is InnoDB's page cache—aim for 99.9%+ hit ratio
- Set `innodb_buffer_pool_size` to 70-80% of RAM on dedicated servers
- The **redo log** (WAL) makes writes fast by converting random I/O to sequential I/O
- The **undo log** enables MVCC by storing old row versions
- `innodb_flush_log_at_trx_commit = 1` for full durability, `2` for acceptable tradeoff
- In InnoDB, the **clustered index IS the table data** — there is no separate heap file
- Each table gets its own `.ibd` file (file-per-table mode, default since MySQL 5.6)
- Dirty pages are flushed asynchronously; only the redo log is written synchronously on commit
- The buffer pool is shared — bad query patterns can evict hot pages

---

## Connections

We now know that InnoDB stores data in pages, organized as a B+ Tree indexed by the primary key. We know that the buffer pool caches pages in memory, and the redo log ensures durability.

But we glossed over the most important detail: the B+ Tree itself. Why is it a B+ Tree and not a hash table or a binary tree? How does the structure of the B+ Tree determine which queries are fast and which are slow? And why does the choice of primary key affect the performance of *everything*?

**Next: [B+ Trees and Clustered Indexes →](ch03-btree-clustered-indexes.md)**
