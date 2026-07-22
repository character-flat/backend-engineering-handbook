# Chapter 1: The Query Execution Pipeline

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), MySQL 9.7.1 (Innovation), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [MySQL Query Execution](https://dev.mysql.com/doc/refman/8.4/en/select-optimization.html)
- [PostgreSQL Query Processing](https://www.postgresql.org/docs/18/query-path.html)
**Primary References:**
- *High Performance MySQL*, 4th Edition, Chapter 7
- *Database Internals* by Alex Petrov, Part I

---

## Problem Statement

Your online examination platform processes 50,000 concurrent students taking exams. Each student's browser polls the server every 3 seconds to save answers. The writes are fast—single-row UPDATEs to an `exam_responses` table.

Then you add a feature: a live dashboard for exam administrators showing real-time statistics. The dashboard runs a query like:

```sql
SELECT question_id, COUNT(*) as answered, AVG(time_spent_seconds) as avg_time
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id
ORDER BY avg_time DESC;
```

This query takes 12 seconds. The students' 3-second polling is unaffected. The dashboard is the only thing that is slow.

You add an index on `exam_id`. The query drops to 800ms. Then you add a composite index on `(exam_id, question_id)`. It drops to 200ms. Then you include `time_spent_seconds` in the index. It drops to 40ms.

**Why does each change help? What exactly is happening between your SQL and the disk?**

To answer that, you need to understand how a query executes from end to end.

---

## Motivation

Most engineers debug slow queries by guessing. They add random indexes. They rewrite queries. They move to a bigger instance. Sometimes it works. Usually it makes things worse in a different way.

The engineers who consistently fix performance problems are the ones who understand the pipeline. They know where time is spent. They know which stage is the bottleneck. They know what the optimizer decided and why.

This chapter gives you the complete map. Every subsequent chapter in this volume zooms into one stage of this pipeline.

---

## Mental Model

Think of a SQL query as passing through a factory assembly line. Each station does one job and passes the result to the next station.

```
   SQL String
       |
       v
  +-----------+
  |  Parser   |  "Is this valid SQL?"
  +-----------+
       |
       v
  +-----------+
  | Resolver  |  "Do these tables and columns exist?"
  +-----------+
       |
       v
  +-----------+
  | Optimizer |  "What is the fastest way to get this data?"
  +-----------+
       |
       v
  +-----------+
  | Executor  |  "Execute the chosen plan, row by row"
  +-----------+
       |
       v
  +-----------+
  |  Storage  |  "Read/write actual data from pages on disk"
  |  Engine   |
  +-----------+
       |
       v
    Result Set
```

This is the MySQL architecture. PostgreSQL has a similar pipeline but integrates the storage engine directly rather than using a pluggable interface. The key insight is the same: **the optimizer is where performance is decided, but the storage engine is where time is spent.**

---

## Internal Mechanism

### Stage 1: Parser

The parser transforms your SQL string into an Abstract Syntax Tree (AST). This is purely syntactic validation. It checks that your SQL is grammatically correct. It does not check whether the tables exist.

```
SELECT a, b FROM t WHERE a > 5

                SELECT
               /      \
          COLUMNS      FROM
          /    \         |
         a      b        t
                         |
                       WHERE
                         |
                        a > 5
```

If you write `SELCT` instead of `SELECT`, the parser rejects it. If you reference a table that does not exist, the parser does not care—that is the resolver's job.

The parser is fast. It is almost never your bottleneck. But it matters because the AST is what every subsequent stage works with.

**MySQL-specific note:** MySQL 8.4 uses a Bison-generated parser. The parser has historically been one of the harder parts of MySQL to extend, which is why some SQL features arrive in MySQL years after PostgreSQL. The parser directly builds an internal query structure called `LEX`.

### Stage 2: Resolver (Semantic Analysis)

The resolver takes the AST and validates it against the database catalog:

- Does table `exam_responses` exist?
- Does column `question_id` exist in that table?
- Does the user have SELECT permission on these columns?
- Are the data types compatible in the WHERE clause?

This stage also resolves:
- Aliases
- Implicit joins
- View definitions (expands them inline)
- Subquery correlation

After the resolver, the query is semantically valid and all references are resolved to internal table and column identifiers.

### Stage 3: Optimizer

This is where performance is determined. The optimizer's job is to find the **cheapest execution plan** for the semantically valid query.

Consider our dashboard query:

```sql
SELECT question_id, COUNT(*), AVG(time_spent_seconds)
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id
ORDER BY avg_time DESC;
```

The optimizer must decide:

1. **Access method:** Full table scan? Index scan on `exam_id`? Index scan on `(exam_id, question_id)`?
2. **Join order:** (Not applicable here, but critical for multi-table queries)
3. **Join algorithm:** Nested loop? Hash join? Sort-merge?
4. **Aggregation strategy:** Sort-based GROUP BY? Hash-based GROUP BY? Index-ordered GROUP BY?
5. **Sort strategy:** Filesort? Index-ordered scan that avoids sorting?

The optimizer estimates the **cost** of each possible plan using:

- **Cardinality estimates:** How many rows will the WHERE clause filter produce?
- **Index statistics:** How selective is each index?
- **I/O cost model:** How many disk pages must be read?
- **CPU cost model:** How expensive is sorting, hashing, comparison?

The optimizer then picks the plan with the lowest estimated cost.

This is a **cost-based optimizer (CBO)**. It does not pick the "correct" plan. It picks the **cheapest estimated** plan. If the statistics are wrong, the optimizer makes bad decisions. This is the single most common cause of mysterious performance regressions.

We will dedicate an entire chapter (Chapter 6) to the optimizer. For now, understand that this is the decision point.

**MySQL vs PostgreSQL:**
- MySQL's optimizer historically had significant limitations (no hash joins until 8.0.18, limited join reordering). MySQL 8.4 has improved substantially.
- PostgreSQL's optimizer is generally considered more sophisticated, with better join ordering, hash aggregation, and parallel query support.
- Both are cost-based. Both can make wrong decisions when statistics are stale.

### Stage 4: Executor

The executor takes the optimizer's plan and runs it. It is a **pull-based iterator model** in both MySQL and PostgreSQL.

The execution plan is a tree of operators. Each operator implements a simple interface:

```
open()    — Initialize the operator
next()    — Return the next row
close()   — Clean up
```

The top of the tree calls `next()` on its child, which calls `next()` on its child, all the way down to the storage engine access operator at the bottom.

```
  Output (send rows to client)
       |
       v
    Sort (ORDER BY avg_time DESC)
       |
       v
    Aggregate (GROUP BY question_id, compute COUNT/AVG)
       |
       v
    Index Scan (exam_id = 1042)
       |
       v
    InnoDB (read pages from buffer pool or disk)
```

Each `next()` call propagates down the tree. When the Index Scan operator needs a row, it asks InnoDB. InnoDB checks the buffer pool first. If the page is not in memory, it reads from disk. The row travels back up through the aggregate operator, the sort operator, and finally to the output.

**Important:** This is why a query that returns 10 rows can still be slow. The executor might have to scan 1,000,000 rows through the aggregation operator, even though only 10 groups come out.

### Stage 5: Storage Engine

In MySQL, the storage engine is a pluggable layer. The executor communicates with the storage engine through a **handler API**. This API defines operations like:

```
ha_read_first()      — Read the first row matching a condition
ha_read_next()       — Read the next row
ha_write_row()       — Insert a row
ha_update_row()      — Update a row
ha_delete_row()      — Delete a row
```

InnoDB implements this interface. So did MyISAM (now effectively deprecated). So does NDB Cluster.

This pluggable design is both MySQL's greatest strength and its greatest limitation:
- **Strength:** You can swap storage engines for different workloads.
- **Limitation:** The optimizer cannot always understand storage engine internals. It communicates through a limited API.

PostgreSQL does not have a pluggable storage engine layer (though experimental support exists via the Table Access Method API since PostgreSQL 12). The optimizer and storage engine are tightly integrated, which allows for better optimization decisions.

InnoDB is where the real work happens. It manages:
- B+ Tree indexes
- Buffer pool (memory cache)
- Transaction isolation (MVCC)
- Crash recovery (WAL/redo log)
- Locking

Every subsequent chapter in this volume dives into one of these responsibilities.

---

## Production Example

Back to our examination platform. Let us trace what happens when the dashboard query executes:

```sql
SELECT question_id, COUNT(*) as answered, AVG(time_spent_seconds) as avg_time
FROM exam_responses
WHERE exam_id = 1042
GROUP BY question_id
ORDER BY avg_time DESC;
```

**Without any index on exam_id:**

1. Parser: Valid SQL. ✓
2. Resolver: `exam_responses` exists, all columns exist. ✓
3. Optimizer: No useful index. Chooses full table scan. Cost estimate: read all 5 million rows.
4. Executor: Calls `next()` on the table scan operator 5 million times. For each row, checks `exam_id = 1042`. Keeps ~50,000 matching rows. Aggregates into groups. Sorts by avg_time.
5. InnoDB: Reads every 16KB page of the table from the buffer pool (or disk).

**Result: 12 seconds.** Most of the time is spent reading pages that contain rows with `exam_id != 1042`.

**With an index on (exam_id):**

3. Optimizer: Uses the index on `exam_id`. Cost estimate: look up `exam_id = 1042` in the index, follow pointers to the actual rows.
4. Executor: Reads ~50,000 index entries. For each entry, performs a **bookmark lookup** (goes back to the main table to get `question_id` and `time_spent_seconds`).
5. InnoDB: Reads the index pages (sequential), then the data pages (random I/O for bookmark lookups).

**Result: 800ms.** The index scan is faster, but the bookmark lookups cause random I/O.

**With a composite index on (exam_id, question_id, time_spent_seconds):**

3. Optimizer: Uses the covering index. All needed columns are in the index. No bookmark lookups needed.
4. Executor: Reads ~50,000 index entries. All data is available in the index itself. Groups are already partially ordered.
5. InnoDB: Reads only the index pages (sequential I/O).

**Result: 40ms.** No random I/O. No bookmark lookups. Index-only scan.

Every optimization here corresponds to a chapter in this volume. You cannot make these decisions systematically without understanding the full pipeline.

---

## Failure Story

A payments company had a query that ran in 50ms for two years. One Monday morning it started taking 30 seconds. Nothing changed. No deployments. No schema changes. No traffic spike.

The root cause: MySQL's optimizer statistics were recalculated over the weekend by an automated `ANALYZE TABLE` job. The new statistics showed that a key column's cardinality had changed (due to a data distribution shift—a single merchant had grown from 1% to 40% of transactions). The optimizer switched from an index scan to a full table scan because it estimated the index was no longer selective enough.

The fix was not "add an index." The index already existed. The fix was understanding that the optimizer makes cost-based decisions using statistics, and those statistics can change. The team added index hints as a short-term fix, then redesigned the data model to partition by merchant.

**Lesson:** The query did not get slower. The optimizer's *plan* changed. You cannot debug this without understanding the pipeline.

---

## Common Mistakes

**Mistake 1: Blaming the database when the problem is the application.**

A query that runs in 1ms but is called 10,000 times per request is not a slow query problem—it is an N+1 problem. The pipeline executes correctly each time. The application is the bottleneck.

**Mistake 2: Adding indexes without understanding the optimizer.**

Engineers add an index and assume the optimizer will use it. The optimizer might not use it if it estimates a full table scan is cheaper (e.g., when the query returns more than ~20-30% of the table). Adding the index just wastes write performance.

**Mistake 3: Confusing parsing with optimization.**

"MySQL is parsing my query slowly" — almost never true. The parser is microseconds. If your query is slow to prepare, it is usually the resolver checking permissions or the optimizer evaluating plans for a complex query with many joins.

**Mistake 4: Ignoring the storage engine layer.**

Tuning the query and the optimizer is only half the picture. If the buffer pool is too small and every read goes to disk, no amount of query optimization will help. The storage engine configuration matters as much as the query.

---

## Interview Translation

**Question: "Walk me through what happens when you execute a SELECT query."**

**Junior answer:** "MySQL parses the query, finds the right table, and returns the data."

**Senior answer:** "The query goes through parsing, semantic analysis, optimization, and execution. The optimizer picks an execution plan based on available indexes and cost estimates. The executor pulls rows through the plan tree, and the storage engine handles the actual I/O. If I see a slow query, I first check EXPLAIN to see what plan the optimizer chose."

**Principal answer:** "The parser builds an AST, the resolver validates against the catalog, and the cost-based optimizer evaluates candidate plans using cardinality estimates derived from index statistics. The executor uses a pull-based iterator model—each operator calls next() on its child. In MySQL, the storage engine is accessed through the handler API, which creates an abstraction boundary the optimizer cannot always see through—this is why InnoDB-specific optimizations like Index Condition Pushdown exist to push evaluation past that boundary. The key insight is that query performance is determined at the optimizer stage but experienced at the storage engine stage, so you need to understand both to diagnose production issues."

**Keywords interviewers expect:** cost-based optimizer, execution plan, cardinality, iterator model, handler API, buffer pool

---

## Summary Diagram

```
  +----------------------------------------------------------+
  |                    MySQL Server                           |
  |                                                          |
  |  SQL String ──> [Parser] ──> [Resolver] ──> [Optimizer]  |
  |                                                 |        |
  |                                          Execution Plan  |
  |                                                 |        |
  |                                           [Executor]     |
  |                                                 |        |
  +----------------------------------------------------------+
                                                    |
                                          Handler API
                                                    |
  +----------------------------------------------------------+
  |                  InnoDB Storage Engine                    |
  |                                                          |
  |  [Buffer Pool] <──> [B+ Tree Indexes]                    |
  |       |                    |                              |
  |  [Redo Log]          [Undo Log]                          |
  |       |                    |                              |
  |  [Tablespace Files on Disk]                              |
  +----------------------------------------------------------+
```

---

## Revision Box

- A SQL query passes through five stages: parse → resolve → optimize → execute → storage engine
- The parser validates syntax; the resolver validates semantics (tables, columns, permissions)
- The optimizer is cost-based: it estimates the cheapest plan using statistics, not rules
- The executor uses a pull-based iterator model (open/next/close)
- MySQL separates the server layer from the storage engine via the handler API
- PostgreSQL integrates the optimizer and storage engine more tightly
- Most performance problems originate in the optimizer's plan choice or the storage engine's I/O
- Statistics-driven plan changes can cause sudden performance regressions without any code changes

---

## Connections

The optimizer chose between a full table scan and an index scan. But what exactly is an index scan scanning? What is the data structure that makes lookups fast? And why does the choice of primary key affect everything?

That requires understanding the foundational data structure of every modern relational database: the B+ Tree.

**Next chapter: [B+ Trees and Clustered Indexes →](ch03-btree-clustered-indexes.md)**

But first, we need to understand where InnoDB stores data and how the storage engine is organized.

**Next: [Storage Engines and InnoDB Architecture →](ch02-storage-engines.md)**
