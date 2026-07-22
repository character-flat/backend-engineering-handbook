# Chapter 10: Isolation Levels and Locking

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [InnoDB Locking](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html)
- [InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
**Primary References:**
- *Designing Data-Intensive Applications*, Chapter 7
- *High Performance MySQL*, 4th Edition, Chapter 1

---

## Problem Statement

Your examination platform has a race condition. Two requests arrive simultaneously:

```sql
-- Request A: Student submits answer
BEGIN;
UPDATE exam_responses SET selected_option = 'C'
WHERE student_id = 7891 AND question_id = 42 AND exam_id = 1042;
COMMIT;

-- Request B: Admin ends the exam
BEGIN;
UPDATE exam_responses SET is_locked = TRUE
WHERE exam_id = 1042;
COMMIT;
```

What happens if Request A's UPDATE reads the row before Request B locks it, but commits after? Does the student's answer get locked?

And consider a more insidious problem — the exam registration system:

```sql
-- Two students try to register for the last seat simultaneously
BEGIN;
SELECT COUNT(*) FROM exam_registrations WHERE exam_id = 1042;
-- Returns 99 (capacity is 100)
INSERT INTO exam_registrations (exam_id, student_id) VALUES (1042, 7891);
COMMIT;
```

Both transactions see 99 registrations. Both insert. Now there are 101 registrations. The capacity check was useless because both transactions read the same snapshot.

This is a **write skew** problem, and MVCC alone does not prevent it. You need locking.

---

## Motivation

Chapter 9 explained MVCC — how readers see consistent snapshots without blocking writers. But MVCC only solves the read-side concurrency problem. The write side requires locks.

This chapter covers:
- The four SQL isolation levels and what anomalies each allows
- InnoDB's locking mechanisms: row locks, gap locks, next-key locks
- How REPEATABLE READ uses next-key locks to prevent phantom reads (partially)
- Deadlocks: why they happen and how InnoDB resolves them
- When and how to use explicit locking (`SELECT ... FOR UPDATE`)

These concepts appear in virtually every database interview and are essential for building correct concurrent systems.

---

## Internal Mechanism

### The Four Isolation Levels

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|-------|-----------|-------------------|-------------|-------------|
| READ UNCOMMITTED | Possible | Possible | Possible | Fastest |
| READ COMMITTED | Prevented | Possible | Possible | Fast |
| REPEATABLE READ | Prevented | Prevented | Prevented* | Moderate |
| SERIALIZABLE | Prevented | Prevented | Prevented | Slowest |

*InnoDB's REPEATABLE READ prevents phantom reads for snapshot reads (plain SELECT) through MVCC, but does NOT prevent them for locking reads (SELECT FOR UPDATE, UPDATE, DELETE) without gap locks.

**Dirty Read:** Reading uncommitted data from another transaction.
**Non-Repeatable Read:** Reading the same row twice and getting different values because another transaction committed in between.
**Phantom Read:** A range query returns different rows on second execution because another transaction inserted/deleted rows in that range.

**MySQL default:** REPEATABLE READ
**PostgreSQL default:** READ COMMITTED
**Most application frameworks:** READ COMMITTED

### InnoDB Lock Types

#### 1. Row Locks (Record Locks)

Lock a specific index record. Two types:

- **Shared lock (S):** Allows other transactions to read but not modify
- **Exclusive lock (X):** Blocks both reads (locking reads) and writes from other transactions

```sql
-- Acquires S lock on the matching row
SELECT * FROM exam_responses WHERE response_id = 42 FOR SHARE;

-- Acquires X lock on the matching row
SELECT * FROM exam_responses WHERE response_id = 42 FOR UPDATE;

-- UPDATE/DELETE implicitly acquire X locks
UPDATE exam_responses SET option = 'C' WHERE response_id = 42;
```

**InnoDB locks indexes, not rows.** If you UPDATE without using an index, InnoDB must lock every row it examines (which can be the entire table in a full table scan). This is why proper indexes are critical for concurrency, not just performance.

#### 2. Gap Locks

A gap lock locks the **gap between** index records, preventing other transactions from inserting into that gap.

```
  Index entries:    [10]  [20]  [30]  [40]
  Gaps:           ^    ^     ^     ^     ^
                gap  gap   gap   gap   gap
                
  Gap lock on gap between 20 and 30:
  Prevents INSERT of values 21-29
  Does NOT lock rows 20 or 30 themselves
```

Gap locks exist ONLY in REPEATABLE READ and SERIALIZABLE. In READ COMMITTED, gap locks are disabled for non-unique index searches.

**Why gap locks exist:** To prevent phantom reads. Without gap locks, a `SELECT ... WHERE price BETWEEN 20 AND 30 FOR UPDATE` could miss rows inserted by concurrent transactions into that range.

#### 3. Next-Key Locks

A next-key lock is a **combination of a row lock and a gap lock** on the gap before that row.

```
  Index entries:    [10]  [20]  [30]  [40]
  
  Next-key lock on [30]:
  = Row lock on [30] + Gap lock on (20, 30)
  
  Locks: the gap (20, 30) AND the record 30
  Prevents: INSERT of values 21-30, UPDATE/DELETE of record 30
```

Next-key locks are InnoDB's **default locking strategy in REPEATABLE READ**. When a query scans an index range, InnoDB acquires next-key locks on each record it examines.

This is how InnoDB prevents most phantom reads without serializable isolation.

#### 4. Insert Intention Locks

A special gap lock that allows multiple transactions to INSERT into the same gap (at different positions) without blocking each other:

```
  Gap between [10] and [20]:
  
  Transaction A: INSERT value 12 → Insert intention lock on gap, row lock on 12
  Transaction B: INSERT value 15 → Insert intention lock on gap, row lock on 15
  
  Both succeed concurrently. They don't conflict because they target different records.
  
  But if Transaction C holds a gap lock on (10, 20):
  Both A and B must wait — gap lock blocks insert intention locks.
```

### Locking in Practice

**Scenario: Unique index exact match**

```sql
-- REPEATABLE READ
SELECT * FROM exam_responses WHERE response_id = 42 FOR UPDATE;
```

InnoDB acquires: **row lock only** on response_id = 42. No gap lock needed because the unique index guarantees no other row can have response_id = 42.

**Scenario: Non-unique index range scan**

```sql
-- REPEATABLE READ
SELECT * FROM exam_responses WHERE exam_id = 1042 FOR UPDATE;
```

If the exam_id index has entries: ..., 1041, 1042, 1042, 1042, 1043, ...

InnoDB acquires:
- Next-key locks on all records with exam_id = 1042
- Gap lock on the gap after the last 1042 entry (before 1043)

This prevents:
- Other transactions from modifying existing rows with exam_id = 1042
- Other transactions from inserting new rows with exam_id = 1042 (gap lock)

**Scenario: Non-existent record**

```sql
-- REPEATABLE READ
SELECT * FROM exam_responses WHERE response_id = 999999 FOR UPDATE;
-- response_id 999999 does not exist
```

InnoDB acquires a **gap lock** on the gap where 999999 would be. This prevents another transaction from inserting response_id = 999999, ensuring that if you check-and-insert, no one else can insert between your check and your insert.

### Deadlocks

A deadlock occurs when two transactions each hold a lock that the other needs:

```
  Transaction A                    Transaction B
  ─────────────                    ─────────────
  BEGIN;                           BEGIN;
  
  UPDATE orders SET ... 
    WHERE id = 1;
  (acquires X lock on id=1)
                                   UPDATE orders SET ...
                                     WHERE id = 2;
                                   (acquires X lock on id=2)
  
  UPDATE orders SET ...
    WHERE id = 2;
  (WAITS for X lock on id=2)
                                   UPDATE orders SET ...
                                     WHERE id = 1;
                                   (WAITS for X lock on id=1)
  
  *** DEADLOCK ***
```

Both transactions wait forever. Neither can proceed.

**InnoDB's deadlock detection:**

InnoDB maintains a **wait-for graph**. When a transaction waits for a lock, InnoDB checks if this creates a cycle. If yes → deadlock detected.

InnoDB resolves deadlocks by **rolling back the transaction with the fewest undo log records** (the "cheaper" one). The rolled-back transaction receives error 1213 (`ER_LOCK_DEADLOCK`).

```
  Wait-for graph:
  
  Trx A ──waits for──→ Trx B
    ↑                    │
    └───waits for────────┘
    
  Cycle detected → Deadlock!
  Roll back the cheaper transaction.
```

**Deadlock detection cost:** The wait-for graph check is O(n²) in the worst case, where n is the number of waiting transactions. In systems with thousands of concurrent transactions, deadlock detection itself can become a bottleneck. MySQL 8.4 has `innodb_deadlock_detect = ON` (default). For very high concurrency systems, some teams disable deadlock detection and rely on `innodb_lock_wait_timeout` instead.

### The Exam Registration Problem (Write Skew)

Back to our problem:

```sql
BEGIN;
SELECT COUNT(*) FROM exam_registrations WHERE exam_id = 1042;
-- Returns 99
INSERT INTO exam_registrations (exam_id, student_id) VALUES (1042, 7891);
COMMIT;
```

MVCC at REPEATABLE READ does not prevent this. Two transactions see 99 and both insert.

**Solution: Locking read**

```sql
BEGIN;
SELECT COUNT(*) FROM exam_registrations 
WHERE exam_id = 1042 FOR UPDATE;
-- Acquires next-key locks on all exam_id=1042 rows + gap lock
-- Returns 99

INSERT INTO exam_registrations (exam_id, student_id) VALUES (1042, 7891);
-- Succeeds (gap lock prevents concurrent inserts)
COMMIT;
```

`FOR UPDATE` acquires locks, which serializes access. The second transaction must wait for the first to commit before it can read the count.

**Alternative: SERIALIZABLE isolation**

At SERIALIZABLE, all reads are implicitly `FOR SHARE`. This detects write skew but with higher lock contention.

**Better alternative: Application-level constraint**

```sql
ALTER TABLE exam_registrations 
ADD CONSTRAINT max_capacity CHECK (
    (SELECT COUNT(*) FROM exam_registrations WHERE exam_id = exam_id) <= 100
);
```

Or better yet: use an atomic counter:

```sql
UPDATE exams SET seats_remaining = seats_remaining - 1 
WHERE exam_id = 1042 AND seats_remaining > 0;
-- If affected rows = 0, exam is full
```

This uses the database's own locking on the UPDATE to serialize access without explicit locking reads.

---

## Production Example

**Ride-Sharing Platform: Driver Assignment**

A ride-sharing platform assigns drivers to ride requests. Multiple dispatchers compete:

```sql
-- BAD: Write skew
BEGIN;
SELECT driver_id FROM drivers 
WHERE status = 'AVAILABLE' AND region = 'downtown'
ORDER BY distance LIMIT 1;
-- Returns driver_id = 42

UPDATE drivers SET status = 'ASSIGNED' WHERE driver_id = 42;
UPDATE rides SET driver_id = 42 WHERE ride_id = 789;
COMMIT;
```

Two dispatchers both select driver 42 (same snapshot), both assign it. One ride gets no driver.

**FIX: Locking read**

```sql
BEGIN;
SELECT driver_id FROM drivers 
WHERE status = 'AVAILABLE' AND region = 'downtown'
ORDER BY distance LIMIT 1
FOR UPDATE SKIP LOCKED;
-- Locks the selected row; SKIP LOCKED skips already-locked rows
-- Returns different drivers for concurrent requests

UPDATE drivers SET status = 'ASSIGNED' WHERE driver_id = ?;
UPDATE rides SET driver_id = ? WHERE ride_id = 789;
COMMIT;
```

`FOR UPDATE SKIP LOCKED` (MySQL 8.0+, PostgreSQL 9.5+) is designed for exactly this pattern: concurrent workers claiming items from a queue.

---

## Failure Story

A fintech startup experienced a deadlock storm during their month-end batch processing. The batch job updated account balances for thousands of accounts. The job was parallelized: 10 workers, each processing a batch of accounts.

The workers updated accounts in arbitrary order. Worker A updated accounts [100, 200, 300] while Worker B updated [200, 100, 400]. Account 100 and 200 were deadlocking.

```
  Worker A: Lock(100), then Lock(200) — waits
  Worker B: Lock(200), then Lock(100) — waits
  DEADLOCK
```

The deadlock rate was 500/minute. Each deadlock caused a retry, which caused more deadlocks. The batch that normally took 10 minutes took 4 hours.

**Fix:** Sort the accounts before processing. Each worker sorts its batch by account_id and processes in order. If two workers need the same accounts, they always lock them in the same order.

```
  Worker A: Lock(100), Lock(200), Lock(300) — sequential
  Worker B: Lock(100), Lock(200), Lock(400) — sequential, waits for A on 100
  No deadlock — A always gets 100 first
```

**The universal deadlock prevention rule:** **Always acquire locks in a consistent, globally defined order.** Sort by primary key, sort by ID, sort alphabetically — the specific order does not matter. What matters is that ALL transactions use the SAME order.

---

## Common Mistakes

**Mistake 1: Not handling deadlock errors in application code.**

Deadlocks are normal in concurrent systems. Your application MUST catch error 1213 and retry the transaction. If you do not retry, the user sees an error for a transient condition.

```python
# Every transaction should have retry logic
for attempt in range(3):
    try:
        with db.transaction():
            # ... your operations ...
            break
    except DeadlockError:
        if attempt == 2:
            raise
        time.sleep(0.1 * (attempt + 1))
```

**Mistake 2: Using `SELECT ... FOR UPDATE` unnecessarily.**

Locking reads increase contention and deadlock risk. Use them only when you need to prevent write skew — not as a general "safety measure."

**Mistake 3: Not knowing that InnoDB locks index records, not table rows.**

If your UPDATE has no index on the WHERE clause, InnoDB scans every row and locks every row it examines. A `UPDATE ... WHERE status = 'ACTIVE'` without an index on `status` can lock the entire table.

**Mistake 4: Not understanding gap locks in REPEATABLE READ.**

Gap locks are a major source of unexpected blocking. An `INSERT` might block not because the row it inserts conflicts with anything, but because another transaction's range scan placed a gap lock on the gap where the new row would go.

**Mistake 5: Using SERIALIZABLE "to be safe."**

SERIALIZABLE acquires shared locks on all reads. On a read-heavy system, this causes massive contention. It is rarely the right choice. Use REPEATABLE READ with explicit `FOR UPDATE` where needed.

---

## Interview Translation

**Question: "How do you prevent phantom reads in InnoDB?"**

**Junior answer:** "Use SERIALIZABLE isolation."

**Senior answer:** "InnoDB's REPEATABLE READ prevents phantom reads for snapshot reads through MVCC — the Read View ensures a consistent snapshot. For locking reads (SELECT FOR UPDATE), InnoDB uses next-key locks, which lock both the index records and the gaps between them, preventing other transactions from inserting new rows in the scanned range."

**Principal answer:** "There are two dimensions: snapshot reads and locking reads. For snapshot reads (plain SELECT), REPEATABLE READ prevents phantoms through MVCC's Read View — new rows inserted by other transactions are invisible. For locking reads (SELECT FOR UPDATE, UPDATE, DELETE), InnoDB uses next-key locks (record lock + gap lock before the record) on all scanned index entries, plus a gap lock after the last entry. This prevents concurrent inserts into the scanned range. However, there's a subtle gap: if you mix snapshot reads and locking reads in the same transaction, the snapshot read can see a state that the locking read would prevent. The canonical example is the registration capacity check — a snapshot SELECT COUNT(*) followed by INSERT doesn't prevent concurrent inserts. You must use SELECT COUNT(*) FOR UPDATE to acquire the gap locks. In READ COMMITTED, gap locks are not used for non-unique index searches, so phantom reads are possible even for locking reads — this is a deliberate tradeoff for higher concurrency."

**Keywords interviewers expect:** gap lock, next-key lock, phantom read, write skew, deadlock, wait-for graph, FOR UPDATE, SKIP LOCKED, lock escalation (does not happen in InnoDB — MySQL locks individual records, not pages or tables)

---

## Summary Diagram

```
  InnoDB Lock Types
  
  Index:  [10]    [20]    [30]    [40]    [50]
  
  Record Lock:           [30]
  Locks only record 30.  X or S.
  
  Gap Lock:        (20, -----, 30)
  Locks gap between 20 and 30.  Prevents inserts.
  Does NOT lock 20 or 30.
  
  Next-Key Lock:   (20, -----, 30]
  Record lock on 30 + gap lock on (20, 30).
  InnoDB's default in REPEATABLE READ.
  
  Insert Intention Lock:  (20, ------, 30)
  Special gap lock for INSERT.
  Multiple inserts at different positions in same gap don't conflict.
  Blocked by gap locks or next-key locks.
  
  
  Deadlock Example:
  
  Trx A           Trx B
  ─────           ─────
  X-Lock(1) ✓     
                  X-Lock(2) ✓
  X-Lock(2) ⏳    
                  X-Lock(1) ⏳
  
  ┌──────────────────┐
  │ DEADLOCK DETECTED │
  │ Roll back cheaper │
  │ transaction        │
  └──────────────────┘
  
  Prevention: Always lock in consistent order (sorted by ID).
```

---

## Revision Box

- InnoDB uses **row-level locking on index records**, not table-level locking
- **Record lock**: locks a specific index record (S or X)
- **Gap lock**: locks the gap between two index records, preventing inserts
- **Next-key lock**: record lock + gap lock = InnoDB's default in REPEATABLE READ
- Gap locks exist only in REPEATABLE READ and SERIALIZABLE, not in READ COMMITTED
- **Write skew** requires explicit locking (`FOR UPDATE`) or SERIALIZABLE — MVCC alone is insufficient
- `FOR UPDATE SKIP LOCKED` enables concurrent queue consumption patterns
- **Deadlocks** are detected via wait-for graph; InnoDB rolls back the cheaper transaction
- **Prevent deadlocks** by always acquiring locks in a consistent order (e.g., sorted by primary key)
- Always implement deadlock retry logic in application code (error 1213)
- Missing indexes cause InnoDB to lock ALL examined rows — indexes are critical for concurrency

---

## Connections

We now understand both the read side (MVCC) and write side (locking) of concurrent access. Together, they form InnoDB's transaction model.

But we have been assuming the server stays running. What happens when the power goes out mid-transaction? The redo log we mentioned in Chapter 2 is responsible for crash recovery. How does InnoDB ensure that committed transactions survive a crash and uncommitted transactions are rolled back?

This brings us to the **Write-Ahead Log (WAL)**, the **redo log**, and the **checkpoint** mechanism.

**Next: [WAL, Redo Log, and Crash Recovery →](ch11-wal-redo-recovery.md)**
