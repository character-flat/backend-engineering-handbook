# Chapter 4: Secondary Indexes and Bookmark Lookups

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [InnoDB Index Types](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)
- [How Secondary Indexes Relate to the Clustered Index](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)
**Primary References:**
- *High Performance MySQL*, 4th Edition, Chapter 8
- *Database Internals* by Alex Petrov, Chapter 6

---

## Problem Statement

Your examination platform needs to find all responses for a specific exam:

```sql
SELECT student_id, question_id, selected_option, time_spent_seconds
FROM exam_responses
WHERE exam_id = 1042;
```

The table's clustered index is on `response_id` (auto-increment). The rows are physically ordered by `response_id`. Rows for `exam_id = 1042` are scattered throughout the table—they were inserted at different times, interleaved with responses from other exams.

Without an index on `exam_id`, InnoDB must read every page of the table to find matching rows. That is a full table scan of 200 million rows.

You add an index:

```sql
CREATE INDEX idx_exam_id ON exam_responses (exam_id);
```

The query drops from 12 seconds to 800ms. But 800ms still feels slow for 50,000 rows. Something is happening between the index lookup and the result set that costs time.

That something is the **bookmark lookup**.

---

## Motivation

The clustered index stores rows in primary key order. But you rarely query by primary key alone. You query by `exam_id`, by `student_id`, by `created_at`. Each of these needs its own index.

Secondary indexes are separate B+ Trees that map non-primary-key columns to the primary key. They are essential for query performance. But they introduce a cost that is invisible if you do not understand the underlying mechanism: the **bookmark lookup** (also called a **table lookup**, **random I/O lookup**, or **key lookup** in some systems).

Understanding bookmark lookups is the key to understanding:
- Why index-only queries are dramatically faster
- Why adding columns to an index helps (covering indexes, Chapter 5)
- Why the optimizer sometimes ignores your index and does a full table scan instead
- Why secondary indexes make writes slower

---

## Mental Model

Think of a library:

- The **clustered index** is the shelves where books are physically stored, ordered by a unique book ID.
- A **secondary index** is a card catalog. It maps "author name" → book ID.

To find a book by author:
1. Look up the author in the card catalog → get the book ID
2. Walk to the shelf and find the book by its ID

Step 2 is the bookmark lookup. It is cheap for one book. It is expensive for 50,000 books, because each book is on a different shelf (random location).

If the card catalog also included the information you needed (say, the title), you would not need to walk to the shelf at all. That is a **covering index** (Chapter 5).

---

## Internal Mechanism

### Secondary Index Structure

A secondary index in InnoDB is a **separate B+ Tree**. The leaf nodes of this tree contain:

1. The indexed column value(s)
2. The **primary key** value (used to look up the actual row in the clustered index)

The leaf nodes do NOT contain the full row data. This is fundamentally different from the clustered index, where leaf nodes contain the full row.

```
  Secondary Index on exam_id
  (separate B+ Tree)
  
  Root Node
  [exam_id=500 | exam_id=1000 | exam_id=1500 | ...]
       |              |              |
       v              v              v
  
  Leaf Nodes
  ┌──────────────────────────────────────┐
  │ exam_id=1042, response_id=110005    │
  │ exam_id=1042, response_id=239871    │
  │ exam_id=1042, response_id=389412    │
  │ exam_id=1042, response_id=502198    │
  │ exam_id=1042, response_id=612033    │
  │ ...                                  │
  └──────────────────────────────────────┘
  
  Within each exam_id group, entries are 
  ordered by response_id (the primary key).
```

**Key insight:** The secondary index leaf entries are sorted by `(exam_id, response_id)`. Within each group of the same `exam_id`, entries are ordered by the primary key. This is not something you configured—InnoDB does this automatically.

### The Bookmark Lookup

When you execute:

```sql
SELECT student_id, question_id, selected_option, time_spent_seconds
FROM exam_responses
WHERE exam_id = 1042;
```

Here is what happens:

```
  Step 1: Navigate secondary index B+ Tree
          Find first leaf entry with exam_id = 1042
          Result: response_id = 110005
  
  Step 2: BOOKMARK LOOKUP
          Take response_id = 110005
          Navigate clustered index B+ Tree
          Find the leaf page containing response_id = 110005
          Read the full row (student_id, question_id, selected_option, ...)
          
  Step 3: Return to secondary index
          Read next leaf entry: response_id = 239871
  
  Step 4: BOOKMARK LOOKUP
          Navigate clustered index for response_id = 239871
          Read full row
  
  ... repeat for all 50,000 matching rows ...
```

Each bookmark lookup is a **separate B+ Tree traversal** of the clustered index. And because `response_id` values for `exam_id = 1042` are scattered (110005, 239871, 389412...), each lookup hits a **different leaf page** in the clustered index.

This is **random I/O**. 50,000 bookmark lookups means potentially 50,000 different pages.

```
  Clustered Index Leaf Pages:
  
  Page 1: [resp 1-450]
  Page 2: [resp 451-900]         ← bookmark lookup for resp 502
  ...
  Page 244: [resp 109801-110250] ← bookmark lookup for resp 110005
  ...
  Page 533: [resp 239601-240050] ← bookmark lookup for resp 239871
  ...
  Page 865: [resp 389201-389650] ← bookmark lookup for resp 389412
  
  Each bookmark lookup jumps to a different page.
  This is random I/O, not sequential I/O.
```

### The Cost

Let us quantify:

- Secondary index scan: Read ~100 leaf pages sequentially (50,000 entries / ~500 per page)
- Bookmark lookups: Up to 50,000 random page reads from the clustered index

If the buffer pool can hold all these pages → fast (microseconds per lookup).
If some pages are not in the buffer pool → disk reads at ~0.1ms each.

With a 50% buffer pool hit rate on the bookmark lookups:
- 25,000 disk reads × 0.1ms = 2.5 seconds

This is why the query took 800ms (most pages were cached) instead of 40ms (no bookmark lookups needed). And 800ms is the *good* case—with a cold buffer pool, it would be much worse.

### PostgreSQL: Heap Lookups

PostgreSQL has a similar concept but different mechanics. PostgreSQL secondary indexes store a **TID (Tuple ID)** — a physical pointer `(page_number, offset)` directly to the heap page where the row lives. This means:

**Advantage:** PostgreSQL bookmark lookups are one page read (direct pointer), not a B+ Tree traversal. Slightly faster per lookup.

**Disadvantage:** When PostgreSQL's `VACUUM` or `HOT` (Heap-Only Tuples) updates move rows, the index entries need to be updated. InnoDB avoids this because the secondary index points to the primary key value (logical pointer), not a physical location.

In practice, the performance characteristics are similar. Both suffer from random I/O when fetching many rows through a secondary index.

### When the Optimizer Skips the Index

Here is the non-obvious consequence: if the query returns a large percentage of the table, the optimizer will **ignore** the secondary index and do a full table scan instead.

Why? Because:
- Full table scan: Read pages sequentially. Predictable. ~0.01ms per page.
- Secondary index + bookmark lookups: Random I/O. ~0.1ms per lookup.

If you are returning 30% of a 200 million row table (60 million rows), the bookmark lookups would be 60 million random I/O operations. A full table scan reads every page but sequentially. The full table scan wins.

The crossover point is typically around **15-30% of the table**. If the optimizer estimates you are reading more than ~20% of rows, it will often ignore the index.

This is why adding an index does not always help. If your `WHERE` clause is not selective enough, the index is worse than no index.

---

## Production Example

**DRM Streaming Platform: License Validation**

A streaming platform validates DRM licenses with:

```sql
SELECT license_key, expiry_date, device_limit
FROM content_licenses
WHERE user_id = 8891 AND content_id = 5502;
```

The table has 500 million rows. There is a secondary index on `(user_id)`.

**With index on (user_id) only:**
1. Index lookup finds ~200 entries for user 8891 (one user has ~200 licenses)
2. 200 bookmark lookups to the clustered index
3. Filter `content_id = 5502` from the fetched rows → 1 row returned

200 bookmark lookups to return 1 row. InnoDB fetched 199 unnecessary full rows from the clustered index.

**With index on (user_id, content_id):**
1. Index lookup finds exactly 1 entry for user 8891 AND content_id 5502
2. 1 bookmark lookup to the clustered index
3. Return the row

1 bookmark lookup. But we still do the lookup—we still need `license_key`, `expiry_date`, and `device_limit` from the clustered index.

**With index on (user_id, content_id, license_key, expiry_date, device_limit):**
1. Index lookup finds exactly 1 entry with ALL needed columns
2. **No bookmark lookup** — all data is in the index
3. Return the row directly from the index

Zero bookmark lookups. This is a **covering index** (Chapter 5).

---

## Failure Story

An e-commerce company added an index on `order_date` to speed up their daily sales report:

```sql
SELECT customer_id, product_id, amount, status
FROM orders
WHERE order_date = '2026-07-21';
```

In development (10,000 orders/day), the index worked great. In production (500,000 orders/day), the query was slower WITH the index than without it.

**Root cause:** With 500,000 matching rows per day in a 100 million row table, that is 0.5% of the table—seems selective. But 500,000 bookmark lookups, each to a random clustered index page, overwhelmed the buffer pool. The optimizer should have chosen a full table scan but was tricked by cardinality estimates that assumed `order_date` was more selective (based on historical data with fewer orders per day).

**Fix:** A covering index on `(order_date, customer_id, product_id, amount, status)` eliminated all bookmark lookups. The query dropped from 8 seconds to 150ms.

**Lesson:** The number of bookmark lookups matters more than the number of rows returned. 500,000 lookups hitting random pages is expensive even on fast SSDs.

---

## Common Mistakes

**Mistake 1: Not knowing that secondary indexes store the primary key.**

Every secondary index entry includes the primary key. A `VARCHAR(255)` primary key makes every secondary index entry larger. More entries per page → more pages → more I/O. This compounds: if you have 5 secondary indexes, the storage overhead applies to all 5.

**Mistake 2: Creating too many secondary indexes.**

Each secondary index is a separate B+ Tree that must be maintained on every INSERT, UPDATE (of indexed columns), and DELETE. A table with 10 secondary indexes does ~10x the write work of a table with 1 index. Write-heavy tables should have minimal indexes.

**Mistake 3: Not understanding the bookmark lookup cost.**

Engineers see "index scan" in EXPLAIN and assume the query is optimized. But an index scan with 100,000 bookmark lookups can be slower than a full table scan.

**Mistake 4: Adding an index on a low-cardinality column.**

An index on a `status` column with 5 possible values is rarely useful. With 20% of rows matching each value, the optimizer will (correctly) prefer a full table scan. The exceptions are heavily skewed distributions (e.g., `status = 'FRAUD'` matches 0.01% of rows).

---

## Interview Translation

**Question: "Explain how secondary indexes work in InnoDB."**

**Junior answer:** "A secondary index is like a separate lookup table that helps find rows faster."

**Senior answer:** "A secondary index is a separate B+ Tree whose leaf nodes store the indexed column values and the primary key. To read non-indexed columns, InnoDB must do a bookmark lookup—navigating the clustered index using the primary key. This is random I/O and can be expensive for large result sets. A covering index avoids this by including all needed columns in the secondary index."

**Principal answer:** "InnoDB secondary indexes store (indexed_columns, primary_key) tuples in a separate B+ Tree. The primary key serves as a logical pointer—unlike PostgreSQL which uses physical TIDs. This logical pointer means secondary indexes survive row movements (e.g., page splits in the clustered index) without updates, but it means bookmark lookups require a full clustered index traversal rather than a direct page read. The cost of bookmark lookups is O(k × log n) where k is rows matched and n is total rows—each lookup is a root-to-leaf traversal. The optimizer's decision to use a secondary index vs. a full table scan depends on estimated selectivity: below ~15-30% of rows, the index wins; above that, sequential scan wins. The inflection point depends on whether pages are cached, which is why the same query can use different plans on a cold start vs. warm buffer pool."

**Keywords interviewers expect:** bookmark lookup, covering index, random I/O, selectivity, cardinality, logical pointer, TID (PostgreSQL)

---

## Summary Diagram

```
  Secondary Index Lookup with Bookmark Lookups
  
  Query: SELECT name, email FROM users WHERE city = 'Mumbai'
  
  1. SECONDARY INDEX (city)          2. CLUSTERED INDEX (user_id)
     B+ Tree                            B+ Tree
     
     [Leaf: city='Mumbai', id=42]  ───→  [Leaf: id=42, name='Raj', 
     [Leaf: city='Mumbai', id=187] ───→        email='raj@...', ...]
     [Leaf: city='Mumbai', id=591] ───→  [Leaf: id=187, name='Priya',
     [Leaf: city='Mumbai', id=923] ───→        email='priya@...', ...]
                                         [Leaf: id=591, ...]
                                         [Leaf: id=923, ...]
     
     Sequential scan                    Random I/O (each id on
     (leaf pages linked)                different page)
  
  
  Cost breakdown:
  ┌────────────────────────────────────────────────────────┐
  │ Secondary index scan:  Sequential, fast (~100 pages)  │
  │ Bookmark lookups:      Random I/O, expensive           │
  │                        (up to 1 page per row)          │
  │ Total cost dominated by bookmark lookups               │
  └────────────────────────────────────────────────────────┘
```

---

## Revision Box

- Secondary indexes are **separate B+ Trees** whose leaf nodes store (indexed_column, primary_key)
- A **bookmark lookup** is the process of reading the clustered index to fetch columns not in the secondary index
- Bookmark lookups cause **random I/O** — each lookup may hit a different page
- The cost of an index scan is dominated by bookmark lookups, not the index scan itself
- If too many rows match (>15-30% of table), the optimizer prefers a full table scan over index + bookmarks
- Every secondary index stores the primary key → wider primary keys make all secondary indexes larger
- Each additional secondary index adds write overhead (separate B+ Tree to maintain)
- PostgreSQL uses physical TIDs instead of logical primary key pointers → different tradeoffs
- The solution to bookmark lookup cost is the **covering index** (next chapter)

---

## Connections

Bookmark lookups are the dominant cost when reading through secondary indexes. For our examination platform, the dashboard query fetching 50,000 rows with `exam_id = 1042` does 50,000 bookmark lookups. Each one fetches columns that are NOT in the index.

What if we could include those columns in the index itself? Then InnoDB could answer the query entirely from the secondary index, without ever touching the clustered index.

This is the **covering index** — and its design involves the **composite index** and the **leftmost prefix rule**.

**Next: [Covering Indexes and Composite Indexes →](ch05-covering-composite-indexes.md)**
