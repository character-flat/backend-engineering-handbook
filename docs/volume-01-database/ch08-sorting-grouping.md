# Chapter 8: ORDER BY, GROUP BY, and Filesort

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [MySQL ORDER BY Optimization](https://dev.mysql.com/doc/refman/8.4/en/order-by-optimization.html)
- [MySQL GROUP BY Optimization](https://dev.mysql.com/doc/refman/8.4/en/group-by-optimization.html)
- [MySQL Internal Temporary Tables](https://dev.mysql.com/doc/refman/8.4/en/internal-temporary-tables.html)
**Primary References:**
- *High Performance MySQL*, 4th Edition, Chapters 7-8

---

## Problem Statement

Your examination dashboard query has two performance-sensitive operations:

```sql
SELECT question_id, COUNT(*) as answered, AVG(time_spent_seconds) as avg_time
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id
ORDER BY avg_time DESC;
```

The `GROUP BY question_id` aggregates 50,000 rows into 100 groups. The `ORDER BY avg_time DESC` sorts those 100 groups.

With your covering index on `(exam_id, question_id, time_spent_seconds)`, the GROUP BY is "free" — the data arrives in `question_id` order after the `exam_id` filter. But the ORDER BY requires a sort because `avg_time` is a computed value, not an indexed column.

How does MySQL sort? What is "filesort"? When does it spill to disk? And how can you design queries and indexes to avoid sorting entirely?

---

## Motivation

`Using filesort` in EXPLAIN causes panic among junior engineers. But filesort is not inherently slow — a filesort on 100 rows takes microseconds. Understanding when filesort matters (and when it does not) prevents both unnecessary optimization and missed real problems.

This chapter covers:
- How MySQL internally implements sorting (filesort)
- When sorting can be eliminated by index order
- How GROUP BY interacts with sorting
- The sort buffer and when sorts spill to disk
- Practical index design to eliminate sorts

---

## Internal Mechanism

### What Is Filesort?

"Filesort" is MySQL's internal sorting algorithm. The name is misleading — it does NOT necessarily use files. It is called filesort for historical reasons (original MySQL code). A more accurate name would be "sort operation."

MySQL's filesort uses two algorithms:

**Two-pass (original) algorithm:**
1. Read row pointers and sort key values from the result
2. Sort them in memory (or on disk if too large)
3. Read the actual rows in sorted order using the pointers

**Single-pass (optimized) algorithm:**
1. Read all needed columns along with the sort key
2. Sort them in memory (or on disk)
3. Return rows directly from the sorted buffer

MySQL 8.4 uses the single-pass algorithm by default when the total row size is below `max_sort_length` (default 1024 bytes). For wider rows, it falls back to two-pass.

### Sort Buffer

Sorting happens in the **sort buffer** (`sort_buffer_size`, default 256KB). If the data fits:

```
  Sort buffer (256KB in memory)
  ┌────────────────────────────────────┐
  │ [Row 45, avg=12.3] [Row 12, avg=8.1] [Row 99, avg=44.2] │
  │ Sort in memory → quicksort                                │
  │ [Row 12, avg=8.1] [Row 45, avg=12.3] [Row 99, avg=44.2] │
  └────────────────────────────────────┘
  
  Fast. No disk I/O.
```

If the data does NOT fit:

```
  Sort buffer (256KB)             Temp files on disk
  ┌──────────────────┐
  │ Batch 1: sort    │ ──write──→ [sorted run 1]
  │ Batch 2: sort    │ ──write──→ [sorted run 2]
  │ Batch 3: sort    │ ──write──→ [sorted run 3]
  └──────────────────┘
         │
         v
  Merge sorted runs ──→ Final sorted result
  
  Slow. Multiple disk reads and writes.
```

This is an external **merge sort**. It writes sorted runs to temporary files, then merges them. You can see this in `SHOW STATUS`:

```sql
SHOW STATUS LIKE 'Sort_merge_passes';  -- > 0 means disk-based sort
SHOW STATUS LIKE 'Sort_rows';          -- rows sorted
```

**When to worry:** If `Sort_merge_passes` is consistently > 0, your sorts are spilling to disk. Consider:
1. Increasing `sort_buffer_size` (but do not set it too high — it is per-connection)
2. Reducing the data being sorted (fewer columns, better filtering)
3. Eliminating the sort with an index

### Eliminating ORDER BY with Indexes

If the index already provides data in the required order, MySQL skips the sort entirely.

**Rule:** An ORDER BY is eliminated if:
1. The ORDER BY columns are a suffix of the index columns being used for the lookup
2. The ORDER BY direction matches the index direction (or is the exact reverse)

**Example:**

```sql
-- Index: (exam_id, question_id, time_spent_seconds)

-- Query 1: ORDER BY eliminated ✓
SELECT * FROM exam_responses 
WHERE exam_id = 1042 
ORDER BY question_id;
-- After filtering exam_id=1042, data is already in question_id order

-- Query 2: ORDER BY eliminated ✓
SELECT * FROM exam_responses 
WHERE exam_id = 1042 AND question_id = 5 
ORDER BY time_spent_seconds;
-- After fixing exam_id and question_id, data is in time_spent_seconds order

-- Query 3: ORDER BY NOT eliminated ✗
SELECT * FROM exam_responses 
WHERE exam_id = 1042 
ORDER BY time_spent_seconds;
-- After exam_id filter, data is in question_id order, NOT time_spent_seconds
-- MySQL must filesort

-- Query 4: ORDER BY eliminated ✓
SELECT * FROM exam_responses 
WHERE exam_id = 1042 
ORDER BY question_id DESC;
-- Reverse scan of the index — MySQL supports backward index scans
```

**Mixed ASC/DESC in MySQL 8.0+:**

```sql
-- Index: (exam_id, question_id ASC, time_spent_seconds DESC)
CREATE INDEX idx_mixed ON exam_responses (exam_id, question_id ASC, time_spent_seconds DESC);

-- This eliminates ORDER BY:
SELECT * FROM exam_responses 
WHERE exam_id = 1042 
ORDER BY question_id ASC, time_spent_seconds DESC;
```

MySQL 8.0+ supports descending indexes. Before 8.0, DESC in index definitions was accepted but ignored — all indexes were ascending only.

### GROUP BY Optimization

MySQL has three strategies for GROUP BY:

**1. Loose Index Scan (best)**

When the GROUP BY columns are a prefix of the index, and the query only uses MIN/MAX aggregates:

```sql
-- Index: (exam_id, question_id)
SELECT exam_id, question_id, MIN(time_spent_seconds)
FROM exam_responses
GROUP BY exam_id, question_id;
```

MySQL can jump from one group to the next in the index without reading all entries. EXPLAIN shows `Using index for group-by`.

**2. Tight Index Scan (good)**

When the GROUP BY columns are a prefix of the index (or the index provides the right order after equality conditions):

```sql
-- Index: (exam_id, question_id, time_spent_seconds)
SELECT question_id, COUNT(*), AVG(time_spent_seconds)
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id;
```

After fixing `exam_id = 1042`, the data is in `question_id` order. MySQL reads entries sequentially and computes the aggregate using a **streaming aggregate** — it processes each group as it encounters it without buffering all rows.

No temporary table needed. No sorting needed.

**3. Temporary Table (worst)**

When the GROUP BY columns are NOT in index order:

```sql
-- Index: (exam_id, question_id)
SELECT time_spent_seconds, COUNT(*)
FROM exam_responses
WHERE exam_id = 1042
GROUP BY time_spent_seconds;  -- Not in index order!
```

MySQL must read all matching rows, store them in a temporary table, group by `time_spent_seconds`, and compute aggregates. EXPLAIN shows `Using temporary`.

**Temporary table types:**
- In-memory (TempTable engine in MySQL 8.0+, limited by `temptable_max_ram`, default 1GB)
- On-disk (InnoDB internal temporary tables when memory limit exceeded)

### The ORDER BY + GROUP BY Interaction

When GROUP BY and ORDER BY require different orderings:

```sql
SELECT question_id, COUNT(*) as cnt
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id      -- needs question_id order
ORDER BY cnt DESC;        -- needs cnt order (different!)
```

MySQL must:
1. Scan index in `question_id` order (streaming aggregate, no temp table)
2. Filesort the 100 result groups by `cnt DESC`

The filesort here is on 100 rows — microseconds. This is the `Using filesort` you should NOT worry about.

But if you have:

```sql
SELECT status, COUNT(*) 
FROM transactions
GROUP BY status       -- 5 values, no index order
ORDER BY COUNT(*) DESC;  -- different order
```

With 100 million rows and no useful index: full table scan + temporary table + two sorts. This is the `Using filesort` you should worry about.

---

## Production Example

**Notification Platform: Pagination with Sorting**

A notification platform shows a user's notifications sorted by recency:

```sql
SELECT notification_id, title, created_at, is_read
FROM notifications
WHERE user_id = 7891
ORDER BY created_at DESC
LIMIT 20 OFFSET 0;
```

**Index: (user_id, created_at)**

This is optimal:
- `user_id = 7891` → equality prefix
- `ORDER BY created_at DESC` → backward index scan (eliminated)
- `LIMIT 20` → stop after 20 entries

InnoDB reads at most 20 entries from the index. No filesort. No scan of all user's notifications.

**But with OFFSET pagination:**

```sql
-- Page 50 of notifications
SELECT notification_id, title, created_at, is_read
FROM notifications
WHERE user_id = 7891
ORDER BY created_at DESC
LIMIT 20 OFFSET 980;
```

InnoDB must read 1,000 entries (skip 980, return 20). With OFFSET 10,000, it reads 10,020 entries. This gets progressively slower.

**Fix: Cursor-based (keyset) pagination:**

```sql
-- "Give me the next 20 after this timestamp"
SELECT notification_id, title, created_at, is_read
FROM notifications
WHERE user_id = 7891 AND created_at < '2026-07-20 14:30:00'
ORDER BY created_at DESC
LIMIT 20;
```

Now the index navigates directly to `(user_id=7891, created_at<'2026-07-20...')` and reads exactly 20 entries. Constant time regardless of page number.

---

## Failure Story

A reporting system had a query that aggregated sales data:

```sql
SELECT product_category, region, SUM(amount)
FROM sales
WHERE created_at BETWEEN '2026-01-01' AND '2026-06-30'
GROUP BY product_category, region
ORDER BY SUM(amount) DESC;
```

The table had 2 billion rows. The index was on `(created_at)`. The query filtered to 800 million rows (6 months of data). MySQL:

1. Index range scan on `created_at` — 800 million rows
2. Bookmark lookups for `product_category`, `region`, `amount` — 800 million random I/O operations
3. Temporary table for GROUP BY (800 million rows → spilled to disk)
4. Filesort on SUM(amount) — 50,000 groups

The query took 45 minutes. The temporary table consumed 200GB of disk.

**The real fix was architectural:** This query does not belong on the OLTP database. It should be:
1. An ETL job that pre-aggregates data into a summary table nightly
2. A read replica configured for analytical workloads
3. An OLAP system (ClickHouse, BigQuery) for arbitrary analytical queries

Not every performance problem is an index problem. Sometimes the query does not fit the database's design point.

---

## Common Mistakes

**Mistake 1: Panicking about `Using filesort`.**

A filesort on 100 rows takes < 1ms. A filesort on 10 million rows takes seconds. Check the row count before optimizing. Many `Using filesort` entries are on small result sets from GROUP BY and are completely fine.

**Mistake 2: Using OFFSET for deep pagination.**

`LIMIT 20 OFFSET 100000` reads 100,020 rows and discards 100,000. Use cursor-based pagination (keyset pagination) for user-facing pagination. Offset pagination is acceptable for back-office tools with small datasets.

**Mistake 3: Using `ORDER BY RAND()` on large tables.**

```sql
SELECT * FROM products ORDER BY RAND() LIMIT 5;
```

This generates a random number for EVERY row, sorts ALL rows, and returns 5. On a million-row table, this is a full table scan + filesort on a million rows. Use application-level randomization instead.

**Mistake 4: Not aligning GROUP BY column order with the index.**

If your index is `(a, b, c)` and you write `GROUP BY c, b, a`, MySQL may not recognize that the data is in the right order. Write GROUP BY in index column order: `GROUP BY a, b, c`.

**Mistake 5: Using `SELECT *` with ORDER BY on large tables.**

`SELECT *` with filesort means sorting wide rows. The sort buffer fills faster, causing disk-based mergesort. Select only the columns you need.

---

## Interview Translation

**Question: "How would you optimize a query with ORDER BY on a large table?"**

**Junior answer:** "Add an index on the ORDER BY column."

**Senior answer:** "I'd design a composite index where the ORDER BY column follows the equality conditions in the WHERE clause. For example, `WHERE user_id = ? ORDER BY created_at DESC` needs an index on `(user_id, created_at)`. This eliminates the filesort because the data is already in the right order after the equality filter. I'd also ensure the query uses LIMIT and, for pagination, cursor-based (keyset) pagination instead of OFFSET."

**Principal answer:** "Sort elimination is an index design problem: the ORDER BY column must be the next column after all equality conditions in the composite index prefix. For `WHERE a = ? AND b = ? ORDER BY c`, the index is `(a, b, c)`. But this only works when all preceding conditions are equalities—a range condition on `b` breaks the ordering guarantee for `c`. For GROUP BY + ORDER BY on different columns, I'd accept the filesort on the aggregated result (usually small) and focus on making the GROUP BY use a streaming aggregate via index order. For large-scale analytics requiring sorts on hundreds of millions of rows, the question is whether the query belongs on the OLTP system at all—sort-heavy analytical queries should be routed to OLAP systems or pre-materialized summary tables."

**Keywords interviewers expect:** filesort, sort buffer, streaming aggregate, loose index scan, keyset pagination, covering index, sort elimination

---

## Summary Diagram

```
  ORDER BY Optimization Decision Tree
  
  Is ORDER BY column in index after WHERE equality columns?
       │
       ├── Yes ──→ Sort eliminated by index order ✓
       │            EXPLAIN shows NO "Using filesort"
       │
       └── No ──→ Filesort required
                    │
                    ├── How many rows to sort?
                    │     │
                    │     ├── < 1000 ──→ Microseconds, don't worry
                    │     │
                    │     ├── 1000 - 100,000 ──→ Check sort_buffer_size
                    │     │                       Check Sort_merge_passes
                    │     │
                    │     └── > 100,000 ──→ Redesign query or use OLAP
                    │
                    └── Is this user-facing with pagination?
                          │
                          ├── Yes ──→ Use keyset pagination
                          │           Not OFFSET
                          │
                          └── No ──→ Acceptable for batch/reporting
  
  
  GROUP BY Optimization:
  
  ┌──────────────────────────────────────────────────┐
  │ Loose Index Scan    │ MIN/MAX only, index prefix │
  │ (Using index for    │ Best case, skips groups    │
  │  group-by)          │                            │
  ├─────────────────────┤────────────────────────────┤
  │ Tight Index Scan    │ Index provides group order │
  │ (streaming agg)     │ No temp table needed       │
  ├─────────────────────┤────────────────────────────┤
  │ Temporary Table     │ No index order for groups  │
  │ (Using temporary)   │ Buffering required         │
  └──────────────────────────────────────────────────┘
```

---

## Revision Box

- **Filesort** is MySQL's sort algorithm — not necessarily file-based; in-memory when data fits in sort buffer
- Sort buffer (`sort_buffer_size`) is per-connection — default 256KB, increase cautiously
- `Sort_merge_passes > 0` indicates disk-based sorting — increase buffer or reduce data
- ORDER BY is eliminated when the column follows equality conditions in the index prefix
- MySQL 8.0+ supports **descending indexes** for mixed ASC/DESC ordering
- GROUP BY uses: **loose index scan** (best, skips groups), **tight index scan** (streaming), or **temporary table** (worst)
- GROUP BY column order should match index column order
- **OFFSET pagination** reads and discards rows — O(offset) cost; use **keyset pagination** for large datasets
- `ORDER BY RAND()` on large tables is always a full table scan + sort — avoid
- Not all sort problems are index problems — analytical queries may belong on OLAP systems

---

## Connections

We have spent eight chapters on how data is stored, indexed, found, and sorted. All of this assumes a single query running in isolation.

But production databases handle hundreds of concurrent queries. What happens when two transactions modify the same row simultaneously? How does one transaction see a consistent snapshot of data while another transaction is changing it?

This brings us to the heart of database correctness: **transactions**, **isolation levels**, and the mechanism that makes concurrent access possible without constant locking: **Multi-Version Concurrency Control (MVCC)**.

**Next: [Transactions and MVCC →](ch09-transactions-mvcc.md)**
