# Chapter 6: The Optimizer and Index Selection

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [MySQL Optimizer Overview](https://dev.mysql.com/doc/refman/8.4/en/select-optimization.html)
- [InnoDB Index Condition Pushdown](https://dev.mysql.com/doc/refman/8.4/en/index-condition-pushdown-optimization.html)
- [Optimizer Statistics](https://dev.mysql.com/doc/refman/8.4/en/innodb-persistent-stats.html)
- [PostgreSQL Planner/Optimizer](https://www.postgresql.org/docs/18/planner-optimizer.html)
**Primary References:**
- *High Performance MySQL*, 4th Edition, Chapter 7
- *Database Internals* by Alex Petrov, Chapter 4

---

## Problem Statement

You have designed the perfect composite index for your examination platform dashboard. The index on `(exam_id, question_id, time_spent_seconds)` should make the query fast.

But one morning, the query that normally runs in 40ms starts taking 8 seconds. Nothing changed. No deployments. No schema changes. Same data. Same query.

You check EXPLAIN. Yesterday it showed `Using index` (covering index scan). Today it shows `Using where` with a full table scan. The optimizer stopped using your index.

**Why?**

The optimizer makes decisions based on **statistics** — estimates of data distribution. Those statistics changed. The optimizer's cost model now estimates that a full table scan is cheaper than the index scan.

To debug this, you need to understand how the optimizer thinks.

---

## Motivation

Chapters 3-5 taught you how indexes work. But knowing how they work is not enough. You also need to know how the optimizer chooses between them.

Every MySQL query goes through the optimizer. The optimizer's decision determines your query performance. If the optimizer makes a bad decision, your perfectly designed index is useless.

Understanding the optimizer explains:
- Why queries suddenly get slower without code changes
- Why the same query performs differently on different data
- Why EXPLAIN says "possible_keys" includes your index but "key" is NULL
- Why `FORCE INDEX` exists and when to use it
- Why statistics matter and when to run `ANALYZE TABLE`

---

## Mental Model

The optimizer is an economist. It does not know the perfect plan. It **estimates** the cost of each plan and picks the cheapest.

```
  Query arrives
       |
       v
  Generate candidate plans
  ┌──────────────────────────────────────┐
  │ Plan A: Full table scan              │ Cost: 50,000
  │ Plan B: Index on exam_id             │ Cost: 12,000
  │ Plan C: Index on (exam_id, q_id)     │ Cost: 3,500
  │ Plan D: Covering index               │ Cost: 800
  └──────────────────────────────────────┘
       |
       v
  Pick lowest cost: Plan D
       |
       v
  Execute Plan D
```

The cost estimates are based on:
1. **Cardinality** — How many distinct values a column has
2. **Selectivity** — What percentage of rows a filter eliminates
3. **I/O cost** — How many pages must be read (sequential vs. random)
4. **CPU cost** — How much computation (comparison, sorting, aggregation)

If ANY of these estimates are wrong, the optimizer may choose a bad plan.

---

## Internal Mechanism

### How the Optimizer Gets Statistics

InnoDB maintains **persistent statistics** for each index. These statistics include:

1. **Table row count** — Estimated total rows in the table
2. **Index cardinality** — Estimated number of distinct values for each index prefix
3. **Page count** — Number of pages in the table and each index

InnoDB estimates these statistics by **sampling** — it reads a subset of index pages and extrapolates. It does NOT read the entire index.

```sql
-- View statistics for a table
SELECT * FROM mysql.innodb_table_stats WHERE table_name = 'exam_responses';

-- View index statistics
SELECT * FROM mysql.innodb_index_stats WHERE table_name = 'exam_responses';

-- View cardinality in SHOW INDEX
SHOW INDEX FROM exam_responses;
```

The sampling behavior is controlled by:
- `innodb_stats_persistent = ON` (default since MySQL 5.6) — Statistics survive server restarts
- `innodb_stats_persistent_sample_pages = 20` (default) — Number of pages sampled per index
- `innodb_stats_auto_recalc = ON` (default) — Recalculate when >10% of rows change

**Key insight:** Because statistics are based on sampling, they can be wrong. A sample of 20 pages from a 100,000-page index might not be representative, especially for skewed data distributions.

### Cardinality and Selectivity

**Cardinality** is the estimated number of distinct values in a column (or column combination).

**Selectivity** is cardinality divided by total rows. A selectivity of 1.0 means every value is unique (perfect). A selectivity of 0.0001 means very few distinct values.

```
  Column          Distinct Values   Total Rows   Selectivity
  ──────          ───────────────   ──────────   ───────────
  response_id     200,000,000       200,000,000  1.0 (unique)
  exam_id         5,000             200,000,000  0.000025
  student_id      500,000           200,000,000  0.0025
  question_id     100               200,000,000  0.0000005
  status          3                 200,000,000  0.000000015
```

The optimizer uses selectivity to estimate how many rows a WHERE clause will return:

```
  Estimated rows = Total rows × (1 / Cardinality)
  
  WHERE exam_id = 1042:
  Estimated rows = 200,000,000 / 5,000 = 40,000
  
  WHERE student_id = 7891:
  Estimated rows = 200,000,000 / 500,000 = 400
```

**The assumption:** The optimizer assumes **uniform distribution**. It estimates that each distinct `exam_id` has approximately the same number of rows. This assumption is often wrong.

### When Statistics Lie

Consider your examination platform. Most exams have 500-5,000 responses. But a national exam has 5 million responses.

The optimizer estimates `WHERE exam_id = ?` returns ~40,000 rows (200M / 5,000 exams). This is correct for most exams. But for the national exam, the actual count is 5 million. The optimizer underestimates by 125x.

For most exams, the index scan + 40,000 bookmark lookups is efficient. For the national exam, 5 million bookmark lookups would be catastrophic—a full table scan would be faster.

If the optimizer uses the average estimate, it will choose the index scan for the national exam. This is the wrong plan. The query will be 10x slower than a full table scan.

**MySQL 8.4 improvements:** Histogram statistics (`ANALYZE TABLE ... UPDATE HISTOGRAM`) provide the optimizer with data distribution information beyond simple cardinality. Histograms show the optimizer that `exam_id` has a skewed distribution, allowing it to estimate 5 million rows for the national exam.

```sql
-- Create a histogram on exam_id
ANALYZE TABLE exam_responses UPDATE HISTOGRAM ON exam_id WITH 256 BUCKETS;
```

**PostgreSQL advantage:** PostgreSQL has maintained detailed column statistics (including most-common-values and histograms) for far longer than MySQL. PostgreSQL's optimizer generally makes better cardinality estimates for skewed data out of the box.

### The Cost Model

The optimizer assigns costs using two categories:

**I/O cost:**
- Sequential page read: 1.0 (baseline)
- Random page read: 4.0 (on HDD — this ratio is historical and less relevant with SSDs)
- Buffer pool cached page: 0.25

MySQL 8.4 uses a configurable cost model that can be adjusted for SSDs:

```sql
-- View current cost model
SELECT * FROM mysql.server_cost;
SELECT * FROM mysql.engine_cost;

-- Adjust for SSDs (reduce random I/O cost)
UPDATE mysql.engine_cost 
SET cost_value = 1.0 
WHERE cost_name = 'io_block_read_cost';
FLUSH OPTIMIZER_COSTS;
```

**CPU cost:**
- Row evaluation: 0.1
- Key comparison: 0.05

The optimizer computes total cost as:

```
  Total Cost = (pages_to_read × io_cost_per_page) + (rows_to_evaluate × cpu_cost)
```

**Full table scan cost:**
```
  pages_in_table × sequential_io_cost + total_rows × row_eval_cost
  = 500,000 × 1.0 + 200,000,000 × 0.1
  = 500,000 + 20,000,000
  = 20,500,000
```

**Index scan + bookmark lookups cost:**
```
  index_pages × sequential_io_cost + matching_rows × random_io_cost + matching_rows × row_eval_cost
  = 100 × 1.0 + 40,000 × 4.0 + 40,000 × 0.1
  = 100 + 160,000 + 4,000
  = 164,100
```

The index scan wins (164,100 < 20,500,000). But if the optimizer estimates 5 million matching rows instead of 40,000:

```
  = 100 + 5,000,000 × 4.0 + 5,000,000 × 0.1
  = 100 + 20,000,000 + 500,000
  = 20,500,100
```

Almost the same as the full table scan. And with random I/O, the actual wall clock time would be worse. The optimizer correctly chooses the full table scan.

### Index Condition Pushdown (ICP)

This optimization (available since MySQL 5.6) changes WHERE the filtering happens for secondary index scans.

**Without ICP:**

```
  1. Storage engine reads index entry
  2. Storage engine does bookmark lookup to get full row
  3. Server layer evaluates remaining WHERE conditions
  4. If conditions fail, the row was fetched for nothing
```

**With ICP:**

```
  1. Storage engine reads index entry
  2. Storage engine evaluates WHERE conditions using columns IN the index
  3. If conditions fail, skip bookmark lookup entirely
  4. Only do bookmark lookup for entries that pass the check
```

Example:

```sql
-- Index: (exam_id, question_id, time_spent_seconds)
-- Query: WHERE exam_id = 1042 AND time_spent_seconds > 30

-- Without ICP:
-- Scan all exam_id=1042 entries (50,000)
-- Bookmark lookup each one
-- Then filter time_spent_seconds > 30 in server layer
-- Result: 50,000 bookmark lookups, only 5,000 rows returned

-- With ICP:
-- Scan all exam_id=1042 entries (50,000)
-- Check time_spent_seconds > 30 in storage engine (it's in the index!)
-- Only bookmark lookup entries where time > 30 (5,000)
-- Result: 5,000 bookmark lookups
```

ICP reduces bookmark lookups from 50,000 to 5,000. You see `Using index condition` in EXPLAIN when ICP is active.

**Important:** ICP only works with columns that are IN the index but NOT used for the leftmost prefix navigation. The column must be "available but not part of the key lookup." This is why including extra columns in a composite index helps even when they are beyond the range condition in the prefix — they enable ICP.

### Join Optimization

For multi-table queries, the optimizer must also decide:

1. **Join order:** Which table to access first
2. **Join algorithm:** Nested Loop, Hash Join (MySQL 8.0.18+), or Block Nested Loop

The optimizer evaluates different join orders and picks the one with the lowest estimated cost. For n tables, there are n! possible join orders. MySQL limits the evaluation to a manageable number using heuristics and pruning.

**Key principle:** The optimizer generally starts with the table that produces the fewest rows (most restrictive WHERE clause) and joins outward.

```sql
-- Consider:
SELECT o.order_id, c.name, p.product_name
FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN products p ON o.product_id = p.id
WHERE o.created_at > '2026-01-01' AND c.country = 'IN';

-- The optimizer might choose:
-- 1. Start with customers WHERE country = 'IN' (100,000 rows)
-- 2. Join to orders using customer_id index (nested loop)
-- 3. Filter created_at > '2026-01-01'
-- 4. Join to products using product_id index (nested loop)

-- OR:
-- 1. Start with orders WHERE created_at > '2026-01-01' (5,000,000 rows)
-- 2. Join to customers (filter country = 'IN')
-- 3. Join to products

-- The first plan is much cheaper if the customer filter is more selective.
```

---

## Production Example

**Payments Platform: The Optimizer Regression**

A payments company had this query running at 50ms for months:

```sql
SELECT transaction_id, merchant_id, amount, created_at
FROM transactions
WHERE merchant_id = 4521
AND status = 'COMPLETED'
AND created_at > '2026-06-01'
ORDER BY created_at DESC
LIMIT 50;
```

Index: `(merchant_id, status, created_at)`

This was optimal:
- `merchant_id = 4521` → equality prefix ✓
- `status = 'COMPLETED'` → equality prefix continues ✓
- `created_at > '2026-06-01'` → range on third column ✓
- `ORDER BY created_at DESC` → index is in `created_at` order after prefix ✓
- `LIMIT 50` → stop after 50 entries ✓

**The regression:** Merchant 4521 grew from 1% to 40% of all transactions. When `ANALYZE TABLE` ran, the cardinality of `merchant_id` dropped from 10,000 to an effective cardinality that made the index less selective. The optimizer re-estimated the cost:

Before: 50,000 estimated rows (index scan efficient)
After: 4,000,000 estimated rows (optimizer thinks full table scan is competitive)

The optimizer switched to a full table scan. Latency jumped to 30 seconds.

**Diagnosis:**

```sql
EXPLAIN SELECT ... WHERE merchant_id = 4521 ...;
-- type: ALL (full table scan)
-- possible_keys: idx_merchant_status_date
-- key: NULL
-- rows: 10000000
```

**Fix options:**

1. **Histogram:** `ANALYZE TABLE transactions UPDATE HISTOGRAM ON merchant_id` — tells optimizer about the skewed distribution
2. **Force index:** `FROM transactions FORCE INDEX (idx_merchant_status_date)` — overrides optimizer
3. **Partition by merchant_id range** — reduces the effective table size for large merchants
4. **Redesign:** Separate the hot merchant into its own table or shard

The team used histograms as a short-term fix and implemented merchant-based sharding for the long term.

---

## Failure Story

A social media platform ran `ANALYZE TABLE` on their `posts` table (800 million rows) during a traffic spike. The `ANALYZE TABLE` took 45 seconds and, during that time, acquired metadata locks that blocked DDL operations. Worse, the new statistics caused 12 different queries to change execution plans simultaneously.

Three of those plan changes were regressions—queries that went from 10ms to 2 seconds. The cascading effect of slower queries caused connection pool exhaustion, which caused the application servers to fail health checks, which triggered auto-scaling events, which caused a thundering herd against the database.

**Root cause:** `innodb_stats_auto_recalc = ON` triggered automatic recalculation during a bulk import that changed >10% of rows. The recalculation happened at the worst possible time.

**Fix:** 
- Disabled `innodb_stats_auto_recalc` for critical tables
- Scheduled `ANALYZE TABLE` during low-traffic windows
- Added `FORCE INDEX` hints for the three most critical queries as a safety net
- Increased `innodb_stats_persistent_sample_pages` from 20 to 100 for more accurate estimates

**Lesson:** Statistics updates are not free. They can change optimizer plans globally. Treat `ANALYZE TABLE` as a deployment event, not a maintenance task.

---

## Common Mistakes

**Mistake 1: Assuming the optimizer always uses your index.**

The optimizer uses cost estimates, not rules. If it estimates a full table scan is cheaper, it ignores your index. Check EXPLAIN for every critical query.

**Mistake 2: Using `FORCE INDEX` as a first resort.**

`FORCE INDEX` overrides the optimizer permanently. If data distribution changes, the forced plan might become suboptimal. Use it as a last resort or a temporary fix while you address the root cause (usually statistics or data model issues).

**Mistake 3: Not creating histograms for skewed columns.**

If a column has highly skewed data (e.g., one value appears 10,000x more than others), the optimizer's uniform distribution assumption fails. Histograms fix this. In MySQL 8.0+, use `ANALYZE TABLE ... UPDATE HISTOGRAM`.

**Mistake 4: Not understanding the random I/O cost multiplier.**

The optimizer multiplies random I/O reads by ~4x compared to sequential reads (on HDD). On SSDs, random I/O is much cheaper. If you are on SSDs and the optimizer is choosing full table scans over index scans for moderately selective queries, consider adjusting `mysql.engine_cost` to reduce the random I/O cost factor.

**Mistake 5: Ignoring join order.**

For complex queries with multiple joins, the join order often matters more than individual index selection. A bad join order can turn a 10ms query into a 10-second query. Use `EXPLAIN FORMAT=TREE` or `EXPLAIN ANALYZE` (MySQL 8.0.18+) to see the actual join order and row estimates at each step.

---

## Interview Translation

**Question: "A query suddenly becomes slow without any code changes. How do you investigate?"**

**Junior answer:** "I'd check if the database has too many connections or if there's a lock. Maybe add an index."

**Senior answer:** "I'd start with EXPLAIN to see if the execution plan changed. The most common cause of sudden regressions is a statistics update that caused the optimizer to switch plans. I'd compare the current plan with the expected plan, check if ANALYZE TABLE ran recently, and verify cardinality estimates against actual data distribution. If the optimizer is making a bad decision, I'd consider histograms or, as a temporary measure, FORCE INDEX."

**Principal answer:** "Sudden regressions without code changes are almost always optimizer plan changes driven by statistics recalculation. I'd check `EXPLAIN ANALYZE` to compare estimated vs. actual rows at each step—a large discrepancy reveals where the cardinality estimate failed. I'd look at `innodb_stats_auto_recalc` to determine if automatic recalculation was triggered by a bulk operation that changed >10% of rows. For the fix, I'd use histograms to give the optimizer accurate distribution data for skewed columns, adjust `innodb_stats_persistent_sample_pages` if the sample size is too small, and evaluate whether the data model needs partitioning to keep statistics accurate for each partition independently. I'd also set up a system to capture EXPLAIN plans periodically and alert on plan changes for critical queries—catching the regression before users do."

**Keywords interviewers expect:** cost-based optimizer, cardinality, selectivity, statistics, histogram, ANALYZE TABLE, execution plan regression, FORCE INDEX, Index Condition Pushdown

---

## Summary Diagram

```
  Optimizer Decision Flow
  
  ┌─────────────┐
  │ Query Input  │
  └──────┬──────┘
         v
  ┌──────────────────────────────────┐
  │ Enumerate candidate plans         │
  │  - Full table scan                │
  │  - Index A scan                   │
  │  - Index B scan                   │
  │  - Index A + bookmark lookups     │
  │  - Covering index C               │
  └──────────────┬───────────────────┘
                 v
  ┌──────────────────────────────────┐
  │ Estimate cost of each plan        │
  │                                   │
  │ Uses:                             │
  │  - Cardinality (SHOW INDEX)       │
  │  - Histograms (if available)      │
  │  - I/O cost model                 │
  │  - CPU cost model                 │
  │  - Buffer pool hit rate estimate  │
  └──────────────┬───────────────────┘
                 v
  ┌──────────────────────────────────┐
  │ Pick plan with lowest cost        │
  │                                   │
  │ ⚠ If statistics are wrong,       │
  │   the "cheapest" plan may be      │
  │   the slowest in reality          │
  └──────────────┬───────────────────┘
                 v
  ┌──────────────────────────────────┐
  │ Execute chosen plan               │
  └──────────────────────────────────┘
  
  
  Index Condition Pushdown (ICP):
  
  Without ICP                    With ICP
  ┌──────────┐                  ┌──────────┐
  │ Index    │                  │ Index    │
  │ Scan     │                  │ Scan     │
  │ (all     │                  │ + Filter │ ← evaluate conditions
  │  entries)│                  │ (in SE)  │   using index columns
  └────┬─────┘                  └────┬─────┘
       │ ALL                         │ FILTERED
       v                             v
  ┌──────────┐                  ┌──────────┐
  │ Bookmark │ 50,000           │ Bookmark │ 5,000
  │ Lookups  │ lookups          │ Lookups  │ lookups
  └────┬─────┘                  └────┬─────┘
       v                             v
  ┌──────────┐                  ┌──────────┐
  │ Server   │                  │ Server   │
  │ Filter   │                  │ (no more │
  │ (discard │                  │ filtering│
  │  90%)    │                  │  needed) │
  └──────────┘                  └──────────┘
```

---

## Revision Box

- The optimizer is **cost-based**: it estimates the cheapest plan, not the "correct" plan
- Cost = I/O cost (pages × sequential or random) + CPU cost (rows × evaluation)
- **Cardinality** = distinct values in a column; used to estimate rows returned by a filter
- Statistics are based on **sampling** (default 20 pages) — can be inaccurate for skewed data
- **Histograms** (MySQL 8.0+) provide distribution data for skewed columns — always create for known skewed columns
- `innodb_stats_auto_recalc` triggers recalculation when >10% of rows change — can cause plan regressions
- **Index Condition Pushdown (ICP)**: evaluates WHERE conditions at the storage engine using index columns, reducing bookmark lookups
- The optimizer may ignore your index if it estimates >15-30% of rows will match
- Sudden performance regressions without code changes → check for optimizer plan changes via EXPLAIN
- `FORCE INDEX` overrides the optimizer — use as a last resort, not a standard practice

---

## Connections

We now understand how the optimizer chooses execution plans, and how statistics drive those decisions. But we have been reading EXPLAIN output without fully understanding it. When the optimizer shows `type: ref` vs `type: range` vs `type: ALL`, what do these mean? What exactly is `rows` vs `filtered`? What does `Extra: Using filesort` mean?

The next chapter provides a complete guide to reading EXPLAIN — the primary diagnostic tool for understanding what the optimizer decided and why.

**Next: [EXPLAIN and Query Analysis →](ch07-explain.md)**
