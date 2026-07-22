# Chapter 7: EXPLAIN and Query Analysis

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [MySQL EXPLAIN Output Format](https://dev.mysql.com/doc/refman/8.4/en/explain-output.html)
- [MySQL EXPLAIN ANALYZE](https://dev.mysql.com/doc/refman/8.4/en/explain.html#explain-analyze)
- [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/18/using-explain.html)
**Primary References:**
- *High Performance MySQL*, 4th Edition, Chapter 7
- *Use The Index, Luke* — use-the-index-luke.com

---

## Problem Statement

You have an index. You think the query should be fast. It is not. You need to see what the optimizer actually decided.

Or worse: a query runs fine on your development database (10,000 rows) and takes 30 seconds in production (200 million rows). You need to understand the plan without executing the query in production.

EXPLAIN is the diagnostic tool. It shows you the optimizer's chosen plan before (or after) execution. Reading EXPLAIN output is a non-negotiable skill for any engineer working with relational databases.

---

## Motivation

Every previous chapter in this volume has mentioned EXPLAIN. We talked about "the optimizer choosing a full table scan" or "bookmark lookups dominating cost." EXPLAIN is how you verify these claims against reality.

Without EXPLAIN, you are debugging blind. With EXPLAIN, you can see:
- Which index was chosen (or if no index was used)
- How many rows the optimizer estimates it will examine
- Whether a sort is needed (filesort)
- Whether a temporary table is used
- Whether the query is using a covering index
- The actual execution time and row counts (with EXPLAIN ANALYZE)

This chapter is a reference. You will come back to it repeatedly.

---

## Internal Mechanism

### EXPLAIN Output Columns (MySQL)

```sql
EXPLAIN SELECT question_id, COUNT(*), AVG(time_spent_seconds)
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id;
```

```
+----+-------------+----------------+------+---------------+---------+---------+-------+-------+-------------+
| id | select_type | table          | type | possible_keys | key     | key_len | ref   | rows  | Extra       |
+----+-------------+----------------+------+---------------+---------+---------+-------+-------+-------------+
|  1 | SIMPLE      | exam_responses | ref  | idx_exam_q_t  |idx_exam |    4    | const | 48562 | Using index |
+----+-------------+----------------+------+---------------+---------+---------+-------+-------+-------------+
```

Let us decode each column:

#### `id` — Query Step Number

For simple queries, this is 1. For subqueries or UNION, each component gets its own id. Higher ids execute first.

#### `select_type` — Query Type

| Value | Meaning |
|-------|---------|
| `SIMPLE` | No subqueries or UNION |
| `PRIMARY` | Outermost SELECT |
| `SUBQUERY` | Subquery in SELECT list or WHERE |
| `DERIVED` | Subquery in FROM clause (derived table) |
| `UNION` | Second or later SELECT in a UNION |

#### `type` — Access Method (CRITICAL)

This is the most important column. It tells you how InnoDB accesses the table:

| Type | Meaning | Speed |
|------|---------|-------|
| `system` | Table has exactly 1 row | Instant |
| `const` | Primary key or unique index, single row | Excellent |
| `eq_ref` | Join using primary key/unique index, one row per join | Excellent |
| `ref` | Non-unique index lookup, equality | Good |
| `range` | Index range scan (`BETWEEN`, `>`, `<`, `IN`) | Good |
| `index` | Full index scan (reads every entry in the index) | Moderate |
| `ALL` | Full table scan (reads every row) | **Bad** |

**Red flags:**
- `ALL` on a large table → full table scan → needs an index or query redesign
- `index` → full index scan → index exists but the query reads all entries (often means the index is only used for covering, not filtering)

**What you want to see:**
- `const` or `eq_ref` for primary key lookups
- `ref` for secondary index equality lookups
- `range` for bounded range scans with good selectivity

#### `possible_keys` — Indexes the Optimizer Considered

Lists all indexes that could potentially be used. If your expected index is not listed, the optimizer determined it was not applicable (wrong leftmost prefix, incompatible column types, etc.).

#### `key` — Index Actually Chosen

The index the optimizer decided to use. If NULL, no index is used. If your expected index is in `possible_keys` but not in `key`, the optimizer estimated another plan was cheaper.

#### `key_len` — Bytes of Index Used

This tells you how much of a composite index is being used:

```
  Index: (exam_id INT, question_id INT, time_spent_seconds INT)
  
  key_len = 4   → Only exam_id used
  key_len = 8   → exam_id + question_id used
  key_len = 12  → All three columns used
```

For nullable columns, add 1 byte for the NULL flag. For VARCHAR(n) with utf8mb4, it is `4*n + 2` bytes (4 bytes per character + 2 for length prefix).

**This is how you verify the leftmost prefix rule.** If you expected all three columns to be used but `key_len = 4`, only the first column is being used. Check your WHERE clause.

#### `ref` — What is Compared to the Index

Shows what is being compared to the index key:
- `const` → a constant value (`WHERE exam_id = 1042`)
- `schema.table.column` → a join column
- `NULL` → no comparison (range or full scan)

#### `rows` — Estimated Rows to Examine

The optimizer's estimate of how many rows this step will examine. This is an **estimate**, not an exact count.

**Critical for diagnosis:** Compare `rows` with the actual number of matching rows. If the estimate is off by 10x, the optimizer may be making a bad plan choice. This indicates stale statistics.

#### `Extra` — Additional Information (CRITICAL)

| Value | Meaning | Implication |
|-------|---------|-------------|
| `Using index` | Covering index — all data from index | Excellent, no bookmark lookups |
| `Using where` | Server filters rows after reading | Some rows fetched unnecessarily |
| `Using index condition` | Index Condition Pushdown active | Good, filtering at storage engine |
| `Using temporary` | Temporary table created | Often needed for GROUP BY on different column than sort |
| `Using filesort` | Sort operation required | Not necessarily bad, but avoidable with index order |
| `Using join buffer` | No index for join, using block nested loop | Bad for large joins |

### EXPLAIN FORMAT=TREE (MySQL 8.0+)

The traditional EXPLAIN is flat. `FORMAT=TREE` shows the actual execution tree:

```sql
EXPLAIN FORMAT=TREE
SELECT question_id, COUNT(*), AVG(time_spent_seconds)
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id
ORDER BY AVG(time_spent_seconds) DESC;
```

```
-> Sort: avg(time_spent_seconds) DESC
    -> Table scan on <temporary>
        -> Aggregate using temporary table
            -> Index lookup on exam_responses using idx_exam_q_t
               (exam_id=1042)  (cost=4862 rows=48562)
```

Read from bottom to top:
1. Index lookup finds entries with exam_id=1042
2. Aggregate using temporary table (GROUP BY)
3. Table scan on temporary table
4. Sort by avg(time_spent_seconds) DESC

### EXPLAIN ANALYZE (MySQL 8.0.18+)

The game changer. EXPLAIN ANALYZE **actually executes the query** and shows estimated vs. actual numbers:

```sql
EXPLAIN ANALYZE
SELECT question_id, COUNT(*), AVG(time_spent_seconds)
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id;
```

```
-> Group aggregate: count(*), avg(time_spent_seconds)
    (actual time=12.5..38.2 rows=100 loops=1)
    -> Index lookup on exam_responses using idx_exam_q_t
       (exam_id=1042)
       (cost=4862 rows=48562)
       (actual time=0.08..25.1 rows=50284 loops=1)
```

Now you see:
- **Estimated:** 48,562 rows
- **Actual:** 50,284 rows
- The estimate is close — good statistics
- **Actual time:** 0.08ms to first row, 25.1ms to all rows from index lookup
- **Total time:** 38.2ms including aggregation

**When estimated and actual diverge significantly, you have a statistics problem.** Update histograms or increase sample pages.

### PostgreSQL EXPLAIN

PostgreSQL's EXPLAIN is similar but uses different terminology:

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT question_id, COUNT(*), AVG(time_spent_seconds)
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id;
```

```
HashAggregate  (cost=5234.56..5235.56 rows=100 width=16)
               (actual time=42.1..42.3 rows=100 loops=1)
  Group Key: question_id
  Buffers: shared hit=4521 read=312
  -> Index Scan using idx_exam_id on exam_responses
     (cost=0.56..5134.56 rows=50000 width=8)
     (actual time=0.03..28.7 rows=50284 loops=1)
     Index Cond: (exam_id = 1042)
     Buffers: shared hit=4521 read=312
Planning Time: 0.15 ms
Execution Time: 42.5 ms
```

Key differences from MySQL:
- `BUFFERS` shows buffer pool hits vs. disk reads (invaluable for I/O analysis)
- Cost is shown as `startup_cost..total_cost`
- `HashAggregate` vs MySQL's sort-based grouping (PostgreSQL supports hash aggregation more broadly)

---

## Production Example

**Diagnosing the Slow Dashboard Query**

Your examination dashboard query is slow. Let us diagnose step by step:

```sql
EXPLAIN FORMAT=TREE
SELECT question_id, COUNT(*) as answered, AVG(time_spent_seconds) as avg_time
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id
ORDER BY avg_time DESC;
```

**Scenario 1: No useful index**

```
-> Sort: avg_time DESC
    -> Table scan on <temporary>
        -> Aggregate using temporary table
            -> Table scan on exam_responses  (cost=20500000 rows=200000000)
```

**Diagnosis:** Full table scan. No index on exam_id. Cost is enormous.
**Fix:** `CREATE INDEX idx_exam ON exam_responses (exam_id);`

**Scenario 2: Index on exam_id only**

```
-> Sort: avg_time DESC
    -> Table scan on <temporary>
        -> Aggregate using temporary table
            -> Index lookup on exam_responses using idx_exam
               (exam_id=1042)  (cost=164100 rows=48562)
```

**Diagnosis:** Using index, but no `Using index` (not covering). Bookmark lookups happening. Extra has `Using temporary; Using filesort` for the GROUP BY and ORDER BY.
**Fix:** Make it covering: `CREATE INDEX idx_exam_q_t ON exam_responses (exam_id, question_id, time_spent_seconds);`

**Scenario 3: Covering composite index**

```
-> Sort: avg_time DESC  (actual time=38.1..38.2 rows=100 loops=1)
    -> Table scan on <temporary>
        -> Aggregate using temporary table
            -> Covering index lookup on exam_responses using idx_exam_q_t
               (exam_id=1042)  (cost=800 rows=48562)
               (actual time=0.05..22.1 rows=50284 loops=1)
```

**Diagnosis:** Covering index scan (`Using index`). No bookmark lookups. Still doing filesort for ORDER BY avg_time DESC (computed column, cannot be index-ordered). Total time ~38ms. This is optimal for this query.

### The EXPLAIN Checklist

For every critical query in production, verify:

1. **type** ≠ ALL (unless you intentionally want a full scan)
2. **key** = your expected index
3. **key_len** covers the columns you expect
4. **rows** is close to reality (compare with EXPLAIN ANALYZE)
5. **Extra** does not have `Using filesort` or `Using temporary` unnecessarily
6. **Extra** has `Using index` for covering index queries

---

## Common Mistakes

**Mistake 1: Running EXPLAIN in development and trusting it for production.**

EXPLAIN uses the current database's statistics. If your development database has 10,000 rows and production has 200 million, the optimizer will make completely different decisions. Always EXPLAIN on production data (or a production replica).

**Mistake 2: Ignoring `rows` accuracy.**

If EXPLAIN says `rows=100` but actual rows are 1,000,000, the optimizer is working with bad information. The plan may be optimal for 100 rows but catastrophic for 1,000,000.

**Mistake 3: Fearing `Using filesort`.**

`Using filesort` does not mean "slow." It means the data requires sorting that cannot be avoided by index order. If the sort is on 100 rows, it takes microseconds. If it is on 10 million rows, it takes seconds. The `rows` estimate is what determines whether filesort is a problem.

**Mistake 4: Not using EXPLAIN ANALYZE.**

Traditional EXPLAIN shows estimates only. EXPLAIN ANALYZE shows actual numbers. Always use EXPLAIN ANALYZE for production diagnosis (but be aware it actually executes the query—do not run it on mutating queries).

**Mistake 5: Only checking EXPLAIN once.**

The optimizer can choose different plans for the same query depending on parameter values. `WHERE exam_id = 1042` (50,000 rows) may use an index while `WHERE exam_id = 9999` (5 million rows) may full-scan. Use `EXPLAIN ANALYZE` with representative parameter values.

---

## Interview Translation

**Question: "How do you diagnose a slow query?"**

**Junior answer:** "I'd look at the query and see if it needs an index. Maybe add LIMIT."

**Senior answer:** "I'd run EXPLAIN to see the execution plan. I'd check if the expected index is being used (key column), how many rows the optimizer estimates (rows column), and whether there are unnecessary filesorts or temporary tables (Extra column). If the plan looks wrong, I'd check statistics with SHOW INDEX and consider ANALYZE TABLE or histograms."

**Principal answer:** "I'd use EXPLAIN ANALYZE to compare estimated vs. actual row counts at each step, identifying where the optimizer's model diverges from reality. I'd check key_len to verify how much of the composite index is actually being used—a common issue is the leftmost prefix being shorter than expected due to implicit type casts or range conditions breaking the prefix. I'd examine the Extra column for `Using index condition` (ICP) vs. `Using where` to understand where filtering happens. If this is a join query, I'd examine the join order and look for nested loops with large inner tables—often the fix is providing a better index for the inner table rather than rewriting the query. I'd also check `SHOW STATUS LIKE 'Handler%'` before and after the query to see the actual storage engine operations—Handler_read_rnd_next indicates sequential scan while Handler_read_next indicates index scan."

**Keywords interviewers expect:** EXPLAIN, execution plan, type column, key_len, covering index (Using index), filesort, temporary table, EXPLAIN ANALYZE, estimated vs. actual rows

---

## Summary Diagram

```
  EXPLAIN Output Quick Reference
  
  ┌─────────────────────────────────────────────────────────┐
  │ CRITICAL COLUMNS                                        │
  │                                                         │
  │ type:    ALL → ref → range → const                     │
  │          ←── worse          better ──→                  │
  │                                                         │
  │ key:     NULL = no index used                           │
  │          <name> = index chosen                          │
  │                                                         │
  │ key_len: How much of composite index is used            │
  │          Shorter than expected = leftmost prefix issue   │
  │                                                         │
  │ rows:    Estimated rows to examine                      │
  │          Compare with EXPLAIN ANALYZE actual rows        │
  │                                                         │
  │ Extra:   "Using index" = covering index (best)          │
  │          "Using index condition" = ICP (good)           │
  │          "Using where" = server-side filtering          │
  │          "Using filesort" = sort needed                 │
  │          "Using temporary" = temp table needed          │
  └─────────────────────────────────────────────────────────┘
  
  
  Diagnosis Flow:
  
  Query slow?
       │
       ├── type = ALL? ──→ Need an index or query redesign
       │
       ├── key = NULL? ──→ Index exists but optimizer rejected it
       │                    Check selectivity / statistics
       │
       ├── key_len short? ──→ Leftmost prefix not fully used
       │                       Check WHERE clause / column order
       │
       ├── rows >> actual? ──→ Stale statistics
       │                        ANALYZE TABLE / histograms
       │
       ├── Using filesort on large set? ──→ Can index provide order?
       │
       └── No "Using index"? ──→ Can you add columns to make covering?
```

---

## Revision Box

- `EXPLAIN` shows the optimizer's chosen plan; `EXPLAIN ANALYZE` shows actual execution metrics
- The `type` column is the most important: `ALL` (worst) → `const` (best)
- `key_len` reveals how much of a composite index is used — essential for leftmost prefix diagnosis
- `rows` is an estimate — compare with `EXPLAIN ANALYZE` actual rows to validate statistics
- `Extra: Using index` = covering index, no bookmark lookups
- `Extra: Using index condition` = Index Condition Pushdown active
- `Extra: Using filesort` is not always bad — check the row count
- Always run EXPLAIN against production data or a replica — dev data gives different plans
- `EXPLAIN FORMAT=TREE` (MySQL 8.0+) shows the execution plan as a readable tree
- `EXPLAIN ANALYZE` actually executes the query — do not use on destructive queries

---

## Connections

EXPLAIN shows us `Using filesort` and `Using temporary` for queries with ORDER BY and GROUP BY. But what exactly is a filesort? When does MySQL sort in memory vs. on disk? Why does GROUP BY sometimes need a temporary table?

Understanding sort and group optimization is the key to eliminating these bottlenecks.

**Next: [ORDER BY, GROUP BY, and Filesort →](ch08-sorting-grouping.md)**
