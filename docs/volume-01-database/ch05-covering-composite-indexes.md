# Chapter 5: Covering Indexes and Composite Indexes

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)
- [Covering Indexes](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_covering_index)
- [PostgreSQL Multicolumn Indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html)
- [PostgreSQL Index-Only Scans](https://www.postgresql.org/docs/18/indexes-index-only-scans.html)
**Primary References:**
- *High Performance MySQL*, 4th Edition, Chapter 8
- *Use The Index, Luke* by Markus Winand (use-the-index-luke.com)

---

## Problem Statement

Your examination dashboard is still too slow at 800ms. The query:

```sql
SELECT question_id, COUNT(*) as answered, AVG(time_spent_seconds) as avg_time
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id
ORDER BY avg_time DESC;
```

You have an index on `exam_id`. The secondary index scan finds 50,000 entries quickly. But each entry triggers a bookmark lookup to fetch `question_id` and `time_spent_seconds` from the clustered index.

50,000 bookmark lookups. That is the bottleneck.

What if you designed the index so that it contained ALL the columns the query needs? Then InnoDB could answer the entire query from the index alone, without ever touching the clustered index.

---

## Motivation

Chapter 4 showed that bookmark lookups dominate the cost of secondary index queries. The covering index eliminates bookmark lookups entirely. But designing effective covering indexes requires understanding composite indexes—how they are structured, why column order matters, and where they stop being useful.

This chapter teaches the three most practically important indexing concepts:

1. **Composite indexes** — Multiple columns in one index
2. **The leftmost prefix rule** — Which queries a composite index can serve
3. **Covering indexes** — All-inclusive indexes that eliminate bookmark lookups

Master these, and you can solve 90% of query performance problems in production.

---

## Mental Model

### Composite Index as a Phone Book

A phone book is sorted by (last_name, first_name). It is a composite index.

You can efficiently look up:
- `last_name = 'Sharma'` ✓ (leftmost column)
- `last_name = 'Sharma' AND first_name = 'Raj'` ✓ (both columns, left to right)

You CANNOT efficiently look up:
- `first_name = 'Raj'` ✗ (not the leftmost column)

The phone book is sorted by last name first. If you want to find all "Raj" regardless of last name, you must scan every page. The first name is only useful for narrowing within a last name.

This is the **leftmost prefix rule**.

### Covering Index as a Summary Card

Now imagine the phone book entry also includes the person's city and phone number. If someone asks "What is the phone number of Raj Sharma?", you can answer from the phone book alone without looking up anything else.

But if someone asks "What is Raj Sharma's email?", the phone book does not have it. You must look up their address and go to their house (bookmark lookup).

A **covering index** includes enough columns to answer the query without looking elsewhere.

---

## Internal Mechanism

### Composite Index Structure

A composite index on `(exam_id, question_id, time_spent_seconds)` creates a B+ Tree sorted by these columns in order:

```
  Composite Index B+ Tree: (exam_id, question_id, time_spent_seconds)
  
  Leaf Nodes (sorted by exam_id, then question_id, then time_spent_seconds):
  
  ┌──────────────────────────────────────────────────────────────┐
  │ exam_id=1041, question_id=99, time=45, response_id=389410  │
  │ exam_id=1041, question_id=100, time=30, response_id=389411 │
  │ exam_id=1042, question_id=1,  time=15, response_id=110005  │ ← start
  │ exam_id=1042, question_id=1,  time=22, response_id=239871  │
  │ exam_id=1042, question_id=1,  time=35, response_id=502198  │
  │ exam_id=1042, question_id=2,  time=10, response_id=110006  │
  │ exam_id=1042, question_id=2,  time=18, response_id=389412  │
  │ exam_id=1042, question_id=2,  time=44, response_id=612033  │
  │ exam_id=1042, question_id=3,  time=8,  response_id=110007  │
  │ ...                                                         │
  │ exam_id=1043, question_id=1,  time=12, response_id=502200  │ ← stop
  └──────────────────────────────────────────────────────────────┘
```

Notice:
1. All `exam_id = 1042` entries are contiguous (because `exam_id` is the first sort key)
2. Within `exam_id = 1042`, entries are sorted by `question_id`
3. Within each `(exam_id, question_id)` group, entries are sorted by `time_spent_seconds`
4. Each entry also includes the primary key (`response_id`) — InnoDB always appends this

### The Leftmost Prefix Rule

A composite index on `(A, B, C)` can efficiently serve these query patterns:

| Query Pattern | Uses Index? | Why |
|--------------|-------------|-----|
| `WHERE A = 1` | ✓ Full | Leftmost column |
| `WHERE A = 1 AND B = 2` | ✓ Full | Left two columns |
| `WHERE A = 1 AND B = 2 AND C = 3` | ✓ Full | All columns |
| `WHERE B = 2` | ✗ No | Skips leftmost column |
| `WHERE C = 3` | ✗ No | Skips leftmost two columns |
| `WHERE A = 1 AND C = 3` | ✓ Partial | Uses A, skips B, cannot use C for filtering |
| `WHERE A > 1 AND B = 2` | ✓ Partial | Range on A stops prefix matching at B |
| `WHERE A = 1 AND B > 2 AND C = 3` | ✓ Partial | Uses A and range on B, cannot use C |

**The rule:** The index is used left-to-right. It stops being useful at the first column that is either:
- Not present in the query
- Used with a range condition (`>`, `<`, `BETWEEN`, `LIKE 'abc%'`)

After a range condition, subsequent columns in the index cannot be used for filtering (though they may still be used for covering — more on this below).

**Example walkthrough:**

```sql
-- Index: (exam_id, question_id, time_spent_seconds)

-- Query 1: WHERE exam_id = 1042
-- Uses: exam_id ✓ (exact match, can continue)
-- Stops: question_id not in WHERE, but scans all entries with exam_id=1042

-- Query 2: WHERE exam_id = 1042 AND question_id = 5
-- Uses: exam_id ✓, question_id ✓
-- Scans: exact match on both, very selective

-- Query 3: WHERE exam_id = 1042 AND time_spent_seconds > 30
-- Uses: exam_id ✓ (exact match)
-- Skips: question_id (not in WHERE)
-- Cannot use: time_spent_seconds for range (prefix broken at question_id)
-- Result: scans all exam_id=1042 entries, filters time_spent_seconds in server layer

-- Query 4: WHERE question_id = 5
-- Uses: nothing (exam_id is leftmost, not in query)
-- Result: full index scan or table scan
```

### Covering Index

A **covering index** is any index that contains all columns needed by a query. The query can be answered entirely from the index without a bookmark lookup.

In MySQL's EXPLAIN output, a covering index shows `Using index` in the Extra column.

For our dashboard query:

```sql
SELECT question_id, COUNT(*), AVG(time_spent_seconds)
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id;
```

The columns needed are: `exam_id` (WHERE), `question_id` (SELECT, GROUP BY), `time_spent_seconds` (SELECT/AVG).

An index on `(exam_id, question_id, time_spent_seconds)` is a **covering index** for this query because all three columns are in the index. The primary key `response_id` is also implicitly included, but the query does not need it.

```
  Without covering index:
  
  Secondary Index           Clustered Index
  [exam_id=1042, id=X] ──→ [Full Row] ──→ Extract question_id, time_spent
  [exam_id=1042, id=Y] ──→ [Full Row] ──→ Extract question_id, time_spent
  [exam_id=1042, id=Z] ──→ [Full Row] ──→ Extract question_id, time_spent
  
  50,000 bookmark lookups. Random I/O.
  
  
  With covering index (exam_id, question_id, time_spent_seconds):
  
  Secondary Index
  [exam_id=1042, question_id=1, time=15] ──→ done, no lookup needed
  [exam_id=1042, question_id=1, time=22] ──→ done
  [exam_id=1042, question_id=1, time=35] ──→ done
  
  0 bookmark lookups. Sequential I/O only.
```

### Column Order in Composite Indexes

The order of columns in a composite index matters for three reasons:

**1. Filtering efficiency (leftmost prefix)**

Put the most selective equality column first. If `exam_id` narrows to 50,000 rows and `question_id` narrows within that to 500 rows, `(exam_id, question_id)` is better than `(question_id, exam_id)` for queries that filter on `exam_id` alone.

But if you always filter on both, either order works for filtering—the choice then depends on:

**2. Sort elimination**

If the query has `ORDER BY question_id`, and the index is `(exam_id, question_id)`, after filtering on `exam_id`, the remaining entries are already sorted by `question_id`. No sort needed.

If the index is `(question_id, exam_id)`, after filtering on `exam_id`, the entries are NOT in `question_id` order (they are in `exam_id` order within each `question_id` group). A sort is needed.

**3. Grouping optimization**

Similarly, `GROUP BY question_id` can use a streaming aggregate if the data arrives in `question_id` order. With index `(exam_id, question_id)` and `WHERE exam_id = 1042`, the data is already in `question_id` order.

### The Covering vs. Filtering Distinction

A subtle but important point: columns in a composite index serve two purposes:

1. **Filtering** — Using the leftmost prefix to navigate the B+ Tree
2. **Covering** — Being available in the index to avoid bookmark lookups

A column can be useful for covering even if it is NOT useful for filtering.

Example:

```sql
-- Index: (exam_id, question_id, time_spent_seconds)
-- Query: WHERE exam_id = 1042 AND time_spent_seconds > 30

-- exam_id: used for FILTERING (leftmost prefix, equality)
-- question_id: NOT used for filtering (not in WHERE), but maintains sort order
-- time_spent_seconds: NOT used for filtering (prefix broken at question_id)
--                     BUT used for COVERING (available in index, no bookmark lookup)
```

The index scans all entries with `exam_id = 1042` and evaluates `time_spent_seconds > 30` on each entry. This evaluation happens within the storage engine (Index Condition Pushdown, Chapter 6) or in the server layer. Either way, no bookmark lookup is needed because `time_spent_seconds` is in the index.

### PostgreSQL: INCLUDE Columns

PostgreSQL 11+ supports `INCLUDE` columns in indexes:

```sql
CREATE INDEX idx_exam ON exam_responses (exam_id, question_id) 
INCLUDE (time_spent_seconds);
```

`INCLUDE` columns are stored in the leaf nodes but are NOT part of the B+ Tree's sort key. They are purely for covering—they do not participate in tree navigation.

This is useful when you want to cover a query without affecting the sort order or when you need to include columns that are not appropriate as sort keys (like large text fields).

MySQL does not have `INCLUDE` columns as of MySQL 8.4. To achieve covering, you must add the column as part of the composite index key.

---

## Production Example

**Online Examination Platform: Optimizing the Dashboard**

Let us trace the performance evolution with different index designs:

```sql
-- The dashboard query
SELECT question_id, COUNT(*) as answered, AVG(time_spent_seconds) as avg_time
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id
ORDER BY avg_time DESC;
```

**Attempt 1: No index**
- Full table scan: reads all 200M rows
- Filters to 50,000 rows
- Groups, aggregates, sorts
- **Time: ~12 seconds**

**Attempt 2: Index on (exam_id)**
- Index scan: finds 50,000 entries for exam_id=1042
- 50,000 bookmark lookups to clustered index for question_id and time_spent_seconds
- Groups, aggregates, sorts
- **Time: ~800ms** (dominated by bookmark lookups)

**Attempt 3: Index on (exam_id, question_id)**
- Index scan: finds 50,000 entries for exam_id=1042, sorted by question_id
- GROUP BY question_id uses streaming aggregate (data already sorted) → no temp table
- Still needs bookmark lookups for time_spent_seconds
- **Time: ~400ms** (fewer bookmark lookups due to sorted group processing, but still random I/O)

**Attempt 4: Index on (exam_id, question_id, time_spent_seconds)**
- Covering index: all needed columns are in the index
- No bookmark lookups at all
- GROUP BY uses streaming aggregate (sorted by question_id after exam_id filter)
- ORDER BY avg_time DESC still needs a sort (computed value, not in index)
- **Time: ~40ms** (sequential I/O only, minimal data read)

The jump from 800ms to 40ms is entirely from eliminating bookmark lookups.

---

## Failure Story

A SaaS company had a composite index on `(tenant_id, created_at, status)` for a multi-tenant application. Their most common query was:

```sql
SELECT * FROM tasks WHERE tenant_id = ? AND status = 'PENDING' ORDER BY created_at ASC;
```

The index was `(tenant_id, created_at, status)`. They expected it to filter on `tenant_id`, use `created_at` order, and filter on `status`.

**What actually happened:** The index filtered on `tenant_id` (equality), then scanned in `created_at` order. But `status = 'PENDING'` could not use the index for filtering because `created_at` was a range column between `tenant_id` and `status` in the prefix. The leftmost prefix was broken at `created_at` (used for ordering, not equality).

InnoDB scanned ALL entries for the tenant in `created_at` order, checking `status = 'PENDING'` for each entry. For a tenant with 10 million tasks, this was slow.

**Fix:** Reorder the index to `(tenant_id, status, created_at)`:
- `tenant_id = ?` → equality, use prefix ✓
- `status = 'PENDING'` → equality, continue prefix ✓
- `created_at ASC` → data already sorted ✓

Now InnoDB navigates directly to `(tenant_id, 'PENDING')` and scans only pending tasks in `created_at` order. Scans 5,000 entries instead of 10 million.

**Lesson:** Column order in composite indexes follows a rule: **equality columns first, then one range or ordering column last.** This maximizes the usable prefix.

---

## Common Mistakes

**Mistake 1: Putting range columns before equality columns in a composite index.**

`(created_at, status)` is almost always wrong if you query `WHERE status = 'ACTIVE' AND created_at > '2026-01-01'`. The correct order is `(status, created_at)`: equality first, range second.

**Mistake 2: Creating separate indexes instead of one composite index.**

Two separate indexes on `(exam_id)` and `(question_id)` is NOT the same as one composite index on `(exam_id, question_id)`. MySQL can use at most one index per table per query (with exceptions for index merge). A composite index serves queries on both columns far more efficiently.

**Mistake 3: Adding too many columns to cover every query.**

A covering index on `(a, b, c, d, e, f, g)` covers many queries but is very wide. Each INSERT and UPDATE must maintain this large index. The write overhead may negate the read benefit. Design covering indexes for your critical queries, not for every possible query.

**Mistake 4: Forgetting that `SELECT *` defeats covering indexes.**

```sql
SELECT * FROM exam_responses WHERE exam_id = 1042;
```

This query needs ALL columns. Unless your index includes ALL columns (which makes it as large as the table), this cannot be a covering index scan. Be specific in SELECT lists to enable covering indexes.

**Mistake 5: Not knowing the primary key is implicit in every secondary index.**

Index on `(exam_id, question_id)` in InnoDB actually stores `(exam_id, question_id, response_id)`. If your query only needs `exam_id`, `question_id`, and `response_id`, this index is already covering without adding `response_id` explicitly.

---

## Interview Translation

**Question: "Design an index for this query."**

```sql
SELECT product_name, price 
FROM products 
WHERE category = 'Electronics' AND brand = 'Sony' 
ORDER BY price ASC 
LIMIT 20;
```

**Junior answer:** "I'd add an index on category and brand."

**Senior answer:** "I'd create a composite index on `(category, brand, price, product_name)`. Category and brand are equality conditions so they go first. Price is the ORDER BY column, so it goes next—this eliminates a filesort. Product_name is included last to make it a covering index, avoiding bookmark lookups. The LIMIT 20 means InnoDB can stop after reading 20 entries from the index."

**Principal answer:** "The optimal index is `(category, brand, price)` with `product_name` included for covering. The equality columns (`category`, `brand`) go first to maximize the leftmost prefix. `price` follows because after fixing category and brand, the remaining entries are sorted by price—this eliminates the filesort AND allows the LIMIT 20 to be pushed down to the index scan (InnoDB stops after 20 entries). Including `product_name` makes it covering. However, I'd validate this with EXPLAIN and check cardinality: if `brand = 'Sony'` within `category = 'Electronics'` matches only 50 rows, the covering index might be over-engineered—50 bookmark lookups are cheap. If it matches 500,000 rows, the covering index is essential. I'd also consider whether the extra index width impacts write performance for this table's write pattern."

**Keywords interviewers expect:** leftmost prefix rule, covering index, composite index, column order, equality before range, filesort elimination

---

## Summary Diagram

```
  Composite Index Column Ordering Strategy
  
  ┌──────────────────────────────────────────────────┐
  │           EQUALITY COLUMNS FIRST                 │
  │      (columns with = in WHERE clause)            │
  │                                                  │
  │  exam_id = 1042                                  │
  │  status = 'ACTIVE'                               │
  │  tenant_id = 55                                  │
  ├──────────────────────────────────────────────────┤
  │          THEN RANGE / ORDER COLUMN               │
  │     (one column with >, <, BETWEEN,              │
  │      or used in ORDER BY)                        │
  │                                                  │
  │  created_at > '2026-01-01'                       │
  │  ORDER BY price ASC                              │
  ├──────────────────────────────────────────────────┤
  │          THEN COVERING COLUMNS                   │
  │     (columns in SELECT that aren't               │
  │      already in the index)                       │
  │                                                  │
  │  product_name, email, amount                     │
  └──────────────────────────────────────────────────┘
  
  
  Index: (tenant_id, status, created_at, amount)
          ──────────  ──────  ──────────  ──────
          equality    equality   range    covering
  
  
  Leftmost Prefix Rule:
  
  Index: (A, B, C, D)
  
  WHERE A = 1                          → Uses A         ✓
  WHERE A = 1 AND B = 2                → Uses A, B      ✓
  WHERE A = 1 AND B = 2 AND C > 5      → Uses A, B, C   ✓
  WHERE A = 1 AND C = 3                → Uses A only    ⚠ (B skipped)
  WHERE B = 2                          → Uses nothing   ✗
  WHERE B = 2 AND C = 3                → Uses nothing   ✗
```

---

## Revision Box

- A **composite index** is a single B+ Tree sorted by multiple columns in the specified order
- The **leftmost prefix rule**: the index is used left-to-right; stops at the first missing or range column
- **Equality columns first, range/ordering column next, covering columns last**
- A **covering index** includes all columns needed by the query → no bookmark lookups → `Using index` in EXPLAIN
- Covering indexes turn random I/O (bookmark lookups) into sequential I/O (index-only scan)
- InnoDB automatically appends the primary key to every secondary index — it is implicitly available for covering
- PostgreSQL supports `INCLUDE` columns for covering without affecting sort order
- `SELECT *` defeats covering indexes — be specific in your column lists
- Over-wide covering indexes increase write cost — design for critical queries, not all queries
- Column order determines both filtering efficiency AND sort elimination

---

## Connections

We now know how to design indexes that are selective and avoid bookmark lookups. But we have been making decisions based on intuition — "this column is selective," "this order avoids sorting."

How does InnoDB actually make these decisions? What data does it use to decide between your index and a full table scan? When does it get it wrong, and why?

That is the domain of the **optimizer** — the component that chooses the execution plan. Understanding how the optimizer thinks about indexes is the difference between designing indexes that work and designing indexes that the optimizer actually *uses*.

**Next: [The Optimizer and Index Selection →](ch06-optimizer.md)**
