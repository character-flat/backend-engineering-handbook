# Chapter 9: Transactions and MVCC

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.4/en/innodb-multi-versioning.html)
- [InnoDB Transaction Model](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-model.html)
- [PostgreSQL MVCC](https://www.postgresql.org/docs/18/mvcc.html)
**Primary References:**
- *Designing Data-Intensive Applications*, Chapter 7
- *Database Internals* by Alex Petrov, Part II
- *High Performance MySQL*, 4th Edition, Chapter 1

---

## Problem Statement

Your examination platform has 50,000 students taking an exam simultaneously. Consider two operations running at the same time:

**Operation A:** A student saves their answer
```sql
BEGIN;
UPDATE exam_responses SET selected_option = 'C' 
WHERE student_id = 7891 AND question_id = 42 AND exam_id = 1042;
COMMIT;
```

**Operation B:** The admin dashboard reads statistics
```sql
SELECT question_id, COUNT(*), AVG(time_spent_seconds)
FROM exam_responses WHERE exam_id = 1042
GROUP BY question_id;
```

What should Operation B see? The old answer or the new answer?

If Operation B runs while Operation A is mid-transaction (after the UPDATE but before the COMMIT), should it see uncommitted data? If it reads the row at the beginning of the dashboard query and that row changes mid-query, should subsequent reads of the same row show the old or new value?

These questions define **transaction isolation**. And InnoDB's answer is **Multi-Version Concurrency Control (MVCC)** — a mechanism that lets readers see a consistent snapshot of the database without blocking writers.

---

## Motivation

Without MVCC, databases have two choices:

1. **Lock everything:** Readers block writers, writers block readers. Simple but terrible for concurrency. A dashboard query that takes 5 seconds would block all writes for 5 seconds.

2. **No consistency:** Readers see whatever is current at each moment. A query scanning a million rows might see some rows as they were at the start and others as modified mid-scan. This is called a **dirty read** or **non-repeatable read** and leads to incorrect aggregations.

MVCC is the third way: **readers see a consistent snapshot without blocking writers.** This is why InnoDB can handle thousands of concurrent reads and writes. Understanding MVCC is essential because:

- It explains why long-running transactions are dangerous
- It explains why `REPEATABLE READ` (MySQL's default) behaves differently from `READ COMMITTED`
- It connects to the undo log we discussed in Chapter 2
- It is the foundation of every isolation-level question in database interviews

---

## Mental Model

Imagine every row in the database has a history timeline:

```
  Time ────────────────────────────────────────────→
  
  Row (student=7891, question=42):
  
  t=100: option='A'    (inserted by trx 80)
  t=150: option='B'    (updated by trx 95)
  t=200: option='C'    (updated by trx 100)
  
  Transaction 97 starts at t=160.
  It sees: option='B' (the version at t=150, created by trx 95)
  It does NOT see: option='C' (created by trx 100, which started after 97)
```

MVCC keeps old versions of rows alive so that each transaction can read the version that was "current" when it started (or when its statement started, depending on isolation level).

**Readers never block writers. Writers never block readers.** Only writers block writers (on the same row).

---

## Internal Mechanism

### Transaction IDs

Every InnoDB transaction gets a unique, monotonically increasing **transaction ID (trx_id)**. When a transaction modifies a row, InnoDB stores the `trx_id` in a hidden column of that row.

Every row in InnoDB has three hidden columns:

| Column | Size | Purpose |
|--------|------|---------|
| `DB_TRX_ID` | 6 bytes | Transaction ID of last modification |
| `DB_ROLL_PTR` | 7 bytes | Pointer to undo log (previous version) |
| `DB_ROW_ID` | 6 bytes | Auto-generated row ID (only if no primary key) |

### The Undo Log Version Chain

When a transaction updates a row:

1. InnoDB writes the **old version** of the row to the undo log
2. Updates the row in the B+ Tree page
3. Sets the row's `DB_TRX_ID` to the current transaction's ID
4. Sets `DB_ROLL_PTR` to point to the old version in the undo log

This creates a **version chain** — a linked list of row versions going back in time:

```
  B+ Tree (current version)
  ┌─────────────────────────────────────────┐
  │ student=7891, q=42, option='C'          │
  │ DB_TRX_ID = 100                         │
  │ DB_ROLL_PTR ──→ undo log entry 1        │
  └─────────────────────────────────────────┘
                          │
                          v
  Undo Log Entry 1
  ┌─────────────────────────────────────────┐
  │ student=7891, q=42, option='B'          │
  │ DB_TRX_ID = 95                          │
  │ DB_ROLL_PTR ──→ undo log entry 2        │
  └─────────────────────────────────────────┘
                          │
                          v
  Undo Log Entry 2
  ┌─────────────────────────────────────────┐
  │ student=7891, q=42, option='A'          │
  │ DB_TRX_ID = 80                          │
  │ DB_ROLL_PTR ──→ NULL (original insert)  │
  └─────────────────────────────────────────┘
```

### The Read View

When a transaction performs a consistent read (SELECT in REPEATABLE READ), InnoDB creates a **Read View** — a snapshot of which transactions are visible.

A Read View contains:

1. **`m_low_limit_id`** — The next transaction ID at snapshot time. Any trx_id >= this is invisible.
2. **`m_up_limit_id`** — The smallest active (uncommitted) transaction ID at snapshot time. Any trx_id < this is visible (if committed).
3. **`m_ids`** — List of active (uncommitted) transaction IDs at snapshot time. These are invisible.
4. **`m_creator_trx_id`** — The current transaction's own ID. Its own changes are visible.

**Visibility algorithm:**

When reading a row with `DB_TRX_ID = T`:

```
  if T == m_creator_trx_id:
      VISIBLE (my own changes)
  
  if T < m_up_limit_id:
      VISIBLE (committed before snapshot)
  
  if T >= m_low_limit_id:
      INVISIBLE (started after snapshot)
  
  if T in m_ids:
      INVISIBLE (active/uncommitted at snapshot time)
  
  else:
      VISIBLE (committed before snapshot, not in active list)
```

If a row's current version is invisible, InnoDB follows the `DB_ROLL_PTR` to the undo log and checks the previous version. It continues down the version chain until it finds a visible version.

### REPEATABLE READ vs. READ COMMITTED

The difference between these two isolation levels is **when the Read View is created:**

**REPEATABLE READ (MySQL default):**
- Read View is created at the **first read** in the transaction
- All subsequent reads in the same transaction see the same snapshot
- Even if other transactions commit changes, this transaction sees the same data

**READ COMMITTED:**
- A **new Read View** is created for **each statement**
- Each SELECT sees the latest committed data at the time it executes
- Within a single transaction, two identical SELECTs can return different results

```
  Timeline:
  
  Transaction A (REPEATABLE READ)    Transaction B
  ─────────────────────────────      ─────────────
  BEGIN;
  SELECT * WHERE id=1; → option='A'
                                     BEGIN;
                                     UPDATE SET option='B' WHERE id=1;
                                     COMMIT;
  SELECT * WHERE id=1; → option='A'  ← Still sees 'A' (same Read View)
  COMMIT;
  
  
  Transaction A (READ COMMITTED)     Transaction B
  ─────────────────────────────      ─────────────
  BEGIN;
  SELECT * WHERE id=1; → option='A'
                                     BEGIN;
                                     UPDATE SET option='B' WHERE id=1;
                                     COMMIT;
  SELECT * WHERE id=1; → option='B'  ← Sees 'B' (new Read View)
  COMMIT;
```

### ACID Properties and MVCC

| Property | How InnoDB Implements It |
|----------|------------------------|
| **Atomicity** | Undo log: can roll back all changes |
| **Consistency** | Constraints + isolation levels |
| **Isolation** | MVCC (Read Views + version chains) |
| **Durability** | Redo log (WAL) + doublewrite buffer |

### PostgreSQL MVCC: A Different Implementation

PostgreSQL implements MVCC differently. Instead of keeping old versions in a separate undo log, PostgreSQL stores **all versions directly in the heap pages:**

```
  PostgreSQL Heap Page:
  ┌─────────────────────────────────────────────────┐
  │ (xmin=80, xmax=95)  option='A'  ← old version  │
  │ (xmin=95, xmax=100) option='B'  ← old version  │
  │ (xmin=100, xmax=0)  option='C'  ← current      │
  └─────────────────────────────────────────────────┘
  
  xmin = transaction that created this version
  xmax = transaction that deleted/updated this version (0 = current)
```

**Tradeoffs:**
- **PostgreSQL advantage:** No separate undo log to manage. Rollback is cheaper (just mark the new version as aborted).
- **PostgreSQL disadvantage:** Dead tuples accumulate in heap pages, causing **table bloat**. The `VACUUM` process must clean up dead tuples. Heavy UPDATE workloads can cause significant bloat if VACUUM cannot keep up.
- **InnoDB advantage:** Dead versions are in the undo log, not in the main data pages. The purge thread cleans up undo entries. The main tablespace does not bloat from updates.
- **InnoDB disadvantage:** Long undo chains for very old Read Views can slow down reads (traversing the chain) and prevent undo purging.

---

## Production Example

**Payment System: The Long Transaction Problem**

A payment reconciliation system runs a transaction that reads millions of rows:

```sql
BEGIN;  -- Transaction starts at trx_id 500

-- Step 1: Read all pending payments (takes 2 minutes)
SELECT * FROM payments WHERE status = 'PENDING';

-- Step 2: Process each payment (takes 10 minutes)
-- ... application logic ...

-- Step 3: Update statuses
UPDATE payments SET status = 'RECONCILED' WHERE ...;

COMMIT;  -- 12 minutes after BEGIN
```

This transaction holds a Read View for 12 minutes. During those 12 minutes:

1. **Undo log cannot be purged.** Every row modified by other transactions during these 12 minutes keeps its old version in the undo log because this transaction might need to read it.

2. **Undo log grows.** If 100,000 rows are updated per minute by other transactions, that is 1.2 million undo log entries preserved.

3. **MVCC reads become slower.** Other transactions that start after trx_id 500 need to traverse version chains that include entries preserved for the long transaction.

4. **History list length grows.** Monitor with `SHOW ENGINE INNODB STATUS` — look for "History list length." A growing history list means undo purging is falling behind.

**Impact:** A long-running transaction can cause the entire database to slow down, even for unrelated queries, because:
- Undo segments grow, using more buffer pool memory
- Version chain traversal adds latency to reads
- Purge thread backs up, causing further growth

**Fix:** 
- Break long transactions into batches
- Use `READ COMMITTED` for reporting queries (each statement gets a fresh Read View, allowing undo purging between statements)
- Set `innodb_undo_log_truncate = ON` for automatic undo tablespace truncation
- Monitor `Innodb_history_list_length` and alert when it exceeds thresholds

---

## Failure Story

An e-commerce platform had a background job that ran `BEGIN` and then forgot to `COMMIT` for 8 hours due to a bug in error handling (an exception was caught but the transaction was never rolled back or committed).

During those 8 hours, the undo log grew to 50GB. The buffer pool was 64GB. The undo log pages displaced data pages from the buffer pool. The buffer pool hit ratio dropped from 99.9% to 60%.

Every query on the database slowed down 10-100x. The monitoring system showed "buffer pool hit ratio drop" but the on-call engineer did not connect it to the undo log. It took 3 hours to diagnose.

**Root cause:** `BEGIN` without `COMMIT` in an error path. The connection remained open, keeping the transaction active.

**Fixes applied:**
1. Connection pool idle timeout (60 seconds)
2. Application-level transaction timeout (`SET innodb_lock_wait_timeout = 10`)
3. Monitoring alert on `Innodb_history_list_length > 10000`
4. Code review policy: every BEGIN must have a matching COMMIT/ROLLBACK in a finally/defer block

**In PostgreSQL:** The equivalent problem causes table bloat instead of undo log growth. Long-running transactions prevent VACUUM from removing dead tuples, causing tables and indexes to grow indefinitely. The symptom is different (disk usage growth instead of buffer pool pressure), but the cause is the same: a transaction holding open a snapshot for too long.

---

## Common Mistakes

**Mistake 1: Holding transactions open during application processing.**

```python
# WRONG
conn.begin()
rows = conn.execute("SELECT * FROM orders WHERE status = 'NEW'")
for row in rows:
    process_order(row)      # Takes 5 seconds per order
    send_email(row.user)    # Takes 2 seconds
conn.execute("UPDATE orders SET status = 'PROCESSED' WHERE ...")
conn.commit()
```

The transaction is open for potentially minutes. Move the processing outside the transaction:

```python
# RIGHT
rows = conn.execute("SELECT * FROM orders WHERE status = 'NEW'")  # autocommit
for row in rows:
    process_order(row)
    send_email(row.user)
conn.begin()
conn.execute("UPDATE orders SET status = 'PROCESSED' WHERE ...")
conn.commit()
```

**Mistake 2: Not understanding REPEATABLE READ vs. READ COMMITTED.**

MySQL defaults to REPEATABLE READ. Most PostgreSQL users and many application frameworks default to READ COMMITTED. This causes subtle bugs when engineers switch databases or make assumptions about visibility.

**Mistake 3: Expecting MVCC to prevent all concurrency issues.**

MVCC prevents dirty reads and non-repeatable reads (in REPEATABLE READ). It does NOT prevent:
- Lost updates (two transactions read the same row, both update it, one overwrites the other)
- Write skew (two transactions read overlapping data and make conflicting writes based on what they read)

These require explicit locking (`SELECT ... FOR UPDATE`) or serializable isolation.

**Mistake 4: Not monitoring undo log / history list length.**

The history list length is a critical metric. If it grows continuously, you have a long-running transaction or the purge thread cannot keep up with the write rate.

---

## Interview Translation

**Question: "Explain MVCC."**

**Junior answer:** "MVCC lets multiple transactions read data concurrently without locking."

**Senior answer:** "InnoDB's MVCC uses undo logs to maintain old row versions and Read Views to determine visibility. When a row is updated, the old version is written to the undo log and linked via a roll pointer. A Read View is a snapshot of active transaction IDs at a point in time—it determines which row versions are visible to the reading transaction. In REPEATABLE READ, the Read View is created once per transaction; in READ COMMITTED, it's created per statement."

**Principal answer:** "MVCC decouples readers from writers by maintaining version chains through the undo log. Each row stores a trx_id and a roll pointer to its previous version. A Read View captures the set of active transaction IDs at snapshot time, with m_up_limit_id and m_low_limit_id as bounds for quick visibility checks. The visibility algorithm checks if a row's trx_id was committed before the snapshot—if not, it follows the version chain. The key operational concern is that long-running transactions prevent undo purging, causing history list growth that degrades all queries through version chain traversal and buffer pool pollution. PostgreSQL's approach is architecturally different—old versions live in the heap, requiring VACUUM for cleanup—which trades undo log management for table bloat management. In a high-throughput system, I'd use READ COMMITTED for reporting queries to minimize undo retention, monitor Innodb_history_list_length, and ensure all transactions have timeouts."

**Keywords interviewers expect:** Read View, undo log, version chain, trx_id, roll pointer, REPEATABLE READ, READ COMMITTED, history list length, snapshot isolation

---

## Summary Diagram

```
  MVCC Version Chain
  
  B+ Tree Page (current versions)
  ┌──────────────────────────────────────────────┐
  │ Row: id=1, value='C', trx_id=100            │
  │      DB_ROLL_PTR ──────────────────────┐     │
  │                                        │     │
  │ Row: id=2, value='Y', trx_id=98       │     │
  │      DB_ROLL_PTR ──────────────────┐   │     │
  └────────────────────────────────────┼───┼─────┘
                                       │   │
                                       v   v
  Undo Log (old versions)
  ┌──────────────────────────────────────────────┐
  │ id=1, value='B', trx_id=95  ←──────────┘    │
  │      DB_ROLL_PTR ──────────────────┐         │
  │                                    │         │
  │ id=2, value='X', trx_id=90  ←─────┘         │
  │      DB_ROLL_PTR ──→ NULL                    │
  │                                              │
  │ id=1, value='A', trx_id=80                  │
  │      DB_ROLL_PTR ──→ NULL                    │
  └──────────────────────────────────────────────┘
  
  
  Read View (Transaction 97, REPEATABLE READ)
  ┌──────────────────────────────────────────────┐
  │ m_creator_trx_id = 97                        │
  │ m_up_limit_id = 93  (oldest active at start) │
  │ m_low_limit_id = 101 (next to be assigned)   │
  │ m_ids = [93, 96]    (active at snapshot time) │
  │                                              │
  │ Row id=1, trx_id=100:                        │
  │   100 >= 101? No.                            │
  │   100 in [93,96]? No.                        │
  │   100 >= 93? Yes, but 100 < 101 and not      │
  │   in m_ids → need to check if committed      │
  │   100 started after snapshot → INVISIBLE      │
  │   Follow roll_ptr → trx_id=95                │
  │   95 < 101, 95 not in [93,96] → VISIBLE     │
  │   Sees value='B'                             │
  └──────────────────────────────────────────────┘
```

---

## Revision Box

- **MVCC** = Multi-Version Concurrency Control — readers don't block writers, writers don't block readers
- InnoDB stores old row versions in the **undo log**, linked by `DB_ROLL_PTR`
- Each row has a hidden `DB_TRX_ID` column identifying the last modifying transaction
- A **Read View** is a snapshot of active transaction IDs that determines row visibility
- **REPEATABLE READ**: Read View created at first read — same snapshot for entire transaction
- **READ COMMITTED**: New Read View per statement — each SELECT sees latest committed data
- Long-running transactions prevent undo purging → **history list growth** → performance degradation
- Monitor `Innodb_history_list_length` in production
- PostgreSQL stores versions in heap (no separate undo) → requires VACUUM to clean up
- MVCC does NOT prevent lost updates or write skew — those need explicit locking

---

## Connections

MVCC handles the read side of concurrency: how to see consistent data without blocking. But what about the write side? When two transactions try to update the same row, one must wait. When transactions read and write ranges of rows, how does InnoDB prevent phantom rows from appearing mid-transaction?

This brings us to InnoDB's locking mechanisms: **gap locks**, **next-key locks**, and the dreaded **deadlock**.

**Next: [Isolation Levels and Locking →](ch10-isolation-locking.md)**
