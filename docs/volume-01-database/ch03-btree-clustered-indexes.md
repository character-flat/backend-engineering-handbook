# Chapter 3: B+ Trees and Clustered Indexes

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [InnoDB Index Types](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)
- [PostgreSQL B-Tree Indexes](https://www.postgresql.org/docs/18/btree.html)
**Primary References:**
- *Database Internals* by Alex Petrov, Chapter 2
- *High Performance MySQL*, 4th Edition, Chapter 8
- Comer, D. (1979). "The Ubiquitous B-Tree." *ACM Computing Surveys*.

---

## Problem Statement

Your online examination platform has grown. The `exam_responses` table has 200 million rows. You have three types of queries:

```sql
-- Query A: Look up a single student's answer (point lookup)
SELECT * FROM exam_responses WHERE response_id = 839271;

-- Query B: Get all responses for an exam (range scan)
SELECT * FROM exam_responses WHERE exam_id = 1042;

-- Query C: Get the latest 50 responses (ordered range scan)
SELECT * FROM exam_responses ORDER BY created_at DESC LIMIT 50;
```

You need a data structure that handles all three efficiently:
- **Point lookups** in O(log n)
- **Range scans** without visiting unrelated data
- **Ordered access** without sorting

A hash table gives you O(1) point lookups but cannot do range scans. A sorted array gives you O(log n) lookups and range scans but cannot handle inserts efficiently. A binary search tree gives you O(log n) everything but does not optimize for disk I/O.

The B+ Tree solves all of these constraints simultaneously. It is the foundational data structure of virtually every relational database in production today.

---

## Motivation

In the previous chapter, we learned that InnoDB stores data in 16KB pages. The B+ Tree is how those pages are organized. Understanding B+ Trees is not academic—it directly explains:

- Why your primary key choice matters (auto-increment vs. UUID)
- Why range queries on indexed columns are fast
- Why some queries cause "random I/O" and others cause "sequential I/O"
- Why `LIMIT` on an indexed column is nearly free but `LIMIT` on an unindexed column is not
- Why `INSERT` performance degrades as tables grow (page splits)
- Why `DELETE` does not reclaim space immediately (page merge)

If you understand B+ Trees, you understand indexes. If you understand indexes, you understand 90% of query performance.

---

## Mental Model

### Why Not a Binary Search Tree?

A balanced binary search tree (like a Red-Black tree) has O(log₂ n) height. For 200 million rows, that is about 28 levels. Each level might be on a different disk page.

28 disk reads per query. At 0.1ms per SSD read, that is 2.8ms just for tree traversal. Unacceptable.

### Why Not a Hash Table?

A hash table gives O(1) lookups. But:
- No range scans (`WHERE exam_id BETWEEN 1000 AND 2000`)
- No ordered access (`ORDER BY created_at`)
- No prefix matching (`WHERE name LIKE 'Joh%'`)

Most real-world queries need more than point lookups.

### The B+ Tree Insight

A B+ Tree is a balanced tree with a very high **branching factor**. Instead of 2 children per node (binary tree), a B+ Tree node might have 500-1000 children.

This means:
- **200 million rows** → **3-4 levels deep** (not 28)
- **3-4 disk reads** per lookup (not 28)
- The top 2 levels almost certainly fit in the buffer pool → **1-2 actual disk reads** per lookup

```
  Binary Search Tree (height 28):
  
       28 levels of nodes
       28 potential disk reads
  
  B+ Tree (branching factor ~500):
  
  Level 0 (root):        1 node     →     500 pointers
  Level 1:             500 nodes    →   250,000 pointers
  Level 2:         250,000 nodes    →  125,000,000 pointers
  Level 3 (leaves): 125,000,000 leaf entries → actual rows
  
  Only 3-4 levels. Root + Level 1 cached in buffer pool.
  Typical lookup: 1-2 disk reads.
```

---

## Internal Mechanism

### B+ Tree Structure

A B+ Tree has two types of nodes:

**Internal nodes** (non-leaf): Contain keys and pointers to child nodes. They guide the search but do NOT contain row data.

**Leaf nodes**: Contain keys and the actual data (or pointers to the actual data). Leaf nodes are linked together in a doubly-linked list for efficient range scans.

```
                        [Internal Node - Root]
                    ┌────[10 | 20 | 30]────┐
                    │       │       │       │
                    v       v       v       v
                 [<10]  [10-19] [20-29]  [≥30]
                
                      [Internal Nodes - Level 1]
                  ┌────[12 | 15]────┐
                  │       │         │
                  v       v         v
               [10,11] [12,13,14] [15,16,17,18,19]
               
                      [Leaf Nodes - Doubly Linked]
  ... ←→ [10,11] ←→ [12,13,14] ←→ [15,16,17,18,19] ←→ ...
              ↓          ↓              ↓
           Row data   Row data       Row data
```

**Key properties:**

1. **All data lives in leaf nodes.** Internal nodes are just signposts.
2. **Leaf nodes are linked.** Range scans follow the linked list without going back to the root.
3. **The tree is always balanced.** Every leaf is at the same depth.
4. **Nodes correspond to pages.** Each node is one 16KB page.

### How a Point Lookup Works

Let us trace `SELECT * FROM exam_responses WHERE response_id = 839271`:

```
  Step 1: Read root page (almost certainly in buffer pool)
          Root contains: [100000 | 200000 | 300000 | ... | 900000]
          839271 > 800000 and < 900000
          Follow pointer to child node
  
  Step 2: Read internal page (likely in buffer pool)
          Contains: [810000 | 820000 | 830000 | 840000 | ...]
          839271 > 830000 and < 840000
          Follow pointer to child node
  
  Step 3: Read internal page (might be in buffer pool)
          Contains: [839000 | 839100 | 839200 | 839300 | ...]
          839271 > 839200 and < 839300
          Follow pointer to leaf page
  
  Step 4: Read leaf page (might need disk read)
          Contains: [839200, 839201, ..., 839271, ..., 839299]
          Binary search within the page for 839271
          Return row data
```

4 page reads. The root and first internal level are almost always in the buffer pool. So this is **1-2 actual disk reads** in practice.

### How a Range Scan Works

`SELECT * FROM exam_responses WHERE exam_id = 1042` (assuming a secondary index on `exam_id` — we will cover this in Chapter 4):

```
  Step 1-3: Navigate tree to find the first leaf page with exam_id = 1042
            (same as point lookup)
  
  Step 4: Read leaf page. Find first entry with exam_id = 1042.
  
  Step 5: Follow the leaf node's "next" pointer to the next leaf page.
          Continue reading entries with exam_id = 1042.
  
  Step 6: Keep following "next" pointers until exam_id > 1042.
          Stop.
```

This is why range scans are efficient: once you find the starting point, you just follow the linked list. No more tree traversal. The data is physically ordered.

### The Clustered Index

In InnoDB, the **primary key index IS the table**. The leaf nodes of the primary key's B+ Tree contain the **actual row data**—not pointers to rows stored elsewhere.

This is called a **clustered index**. The term "clustered" means the rows are physically stored in primary key order.

```
  InnoDB Clustered Index (Primary Key = response_id)
  
  Root (internal node)
  [100000 | 200000 | 300000 | ...]
      |        |        |
      v        v        v
  
  Internal nodes
  [110000 | 120000 | ...]
      |        |
      v        v
  
  Leaf nodes (contain ACTUAL ROW DATA)
  ┌──────────────────────────────────────────────┐
  │ response_id=110001 | exam_id=500 | option='A' │
  │ response_id=110002 | exam_id=500 | option='C' │
  │ response_id=110003 | exam_id=501 | option='B' │
  │ ...                                           │
  └──────────────────────────────────────────────┘
         ←→ next leaf page ←→ ...
```

**There is no separate "heap" or "data file."** The `.ibd` file for a table IS the clustered index B+ Tree. Every row lives in a leaf page of this tree.

**PostgreSQL comparison:** PostgreSQL does NOT use clustered indexes by default. PostgreSQL stores rows in a heap file, and all indexes (including the primary key index) contain pointers (TIDs — tuple identifiers) to the heap. PostgreSQL has a `CLUSTER` command that physically reorders the heap to match an index, but this is a one-time operation that is not maintained on subsequent writes.

### Why Primary Key Selection Matters

Because the clustered index determines the physical order of rows on disk, the primary key choice has massive implications:

**Auto-increment integer:**

```
  New rows always go to the END of the B+ Tree.
  
  Leaf pages fill left to right, in order:
  [1,2,3,4,...,450] → [451,452,...,900] → [901,...]
  
  Sequential inserts. No page splits. Minimal write amplification.
```

**Random UUID (UUIDv4):**

```
  New rows go to RANDOM positions in the B+ Tree.
  
  Insert UUID "a3f2..." → middle of tree
  Insert UUID "17b9..." → beginning of tree
  Insert UUID "e8c1..." → end of tree
  
  Every insert potentially touches a different leaf page.
  Pages split frequently as random insertions fill them unevenly.
  Buffer pool thrashes because you're touching many different pages.
```

The performance difference is dramatic at scale:

| Primary Key | Insert Rate (at 100M rows) | Write Amplification |
|------------|---------------------------|-------------------|
| Auto-increment | 30,000 inserts/sec | Low (sequential) |
| Random UUID | 5,000 inserts/sec | High (random page splits) |

**UUIDv7 / ULID:** These ordered UUID formats (UUIDv7 was standardized in RFC 9562, May 2024) embed a timestamp in the most significant bits, giving roughly sequential ordering. They provide the benefits of UUIDs (globally unique, no coordination needed) with the insert performance of auto-increment integers.

```
  UUIDv4: a3f2b1c4-d5e6-4f7a-8b9c-0d1e2f3a4b5c  (random)
  UUIDv7: 019013fc-6580-7def-8000-1a2b3c4d5e6f  (time-ordered)
           ^^^^^^^^^^^^^^^^
           timestamp prefix → sequential inserts
```

**Recommendation:** If you need globally unique IDs (e.g., distributed systems), use UUIDv7 or ULID. If you are running a single database and do not need globally unique IDs, use auto-increment.

### Page Splits and Merges

When a leaf page is full and a new row must be inserted into it, InnoDB performs a **page split**:

```
  Before split:
  [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]  ← full page
  
  Insert 5.5:
  
  After split:
  [1, 2, 3, 4, 5, 5.5]  [6, 7, 8, 9, 10]
  
  The parent internal node gets a new entry pointing to the new page.
  If the parent is also full, it splits too (cascading up).
```

Page splits are expensive:
1. Allocate a new page
2. Copy half the records to the new page
3. Update the parent node
4. Update the linked list pointers

With auto-increment keys, splits happen only at the rightmost edge (where new rows are appended). With random keys, splits happen throughout the tree.

When enough records are deleted from adjacent pages, InnoDB can **merge** them back into one page. This is handled by a background process and is generally less impactful than splits.

### Internal Page Capacity

How many keys fit in an internal node? Let us calculate:

- Page size: 16,384 bytes (16KB)
- Page header and trailer: ~120 bytes
- Usable space: ~16,264 bytes
- Each entry in an internal node: key (e.g., 8 bytes for BIGINT) + pointer (6 bytes) + overhead (~5 bytes) ≈ 19 bytes
- Keys per internal node: ~16,264 / 19 ≈ **~856 entries**

So a BIGINT primary key gives a branching factor of ~856.

For a table with 1 billion rows:
- Level 0 (root): 1 page, 856 children
- Level 1: 856 pages, 856² = 732,736 children
- Level 2: 732,736 pages, 856³ = 627 million children
- Level 3 (leaves): ~627 million leaf pages

**3 levels of internal nodes + 1 leaf level = 4 total levels.** The root and level 1 (857 pages = ~13MB) easily fit in the buffer pool. So 1 billion rows requires **at most 2 disk reads** for a point lookup.

This is why B+ Trees are the universal choice for database indexes.

---

## Production Example

**Examination platform: response_id as primary key**

Your `exam_responses` table uses `response_id BIGINT AUTO_INCREMENT` as the primary key:

```sql
CREATE TABLE exam_responses (
    response_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    exam_id INT NOT NULL,
    student_id INT NOT NULL,
    question_id INT NOT NULL,
    selected_option CHAR(1),
    time_spent_seconds INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

With auto-increment, inserts are always at the end of the B+ Tree. During a live exam with 50,000 students, all writes go to the rightmost leaf pages. This is optimal for InnoDB because:

1. Only the rightmost pages are being modified → minimal buffer pool pages are dirty
2. No page splits in the middle of the tree → no reorganization overhead
3. Sequential disk writes when dirty pages are flushed
4. The rightmost pages are hot in the buffer pool → writes are in-memory

But there is a subtle problem. When 50,000 students all insert at the same time, they all contend on the rightmost leaf page. InnoDB handles this with an optimization called the **insert buffer** and page-level locking, but at very high concurrency, the rightmost page becomes a contention point.

This is one reason some teams shard by `exam_id` — to spread the write contention across multiple rightmost leaf pages.

---

## Failure Story

A fintech company migrated from an auto-increment BIGINT primary key to UUIDv4 for their `transactions` table. The reasoning was sound: they were preparing for a multi-region architecture and needed globally unique IDs without coordination.

After migration, their insert throughput dropped from 15,000 to 2,000 transactions per second. The buffer pool hit ratio dropped from 99.8% to 92%. Disk I/O tripled.

**Root cause:** Random UUIDs caused random page inserts across the entire B+ Tree. Instead of touching only the rightmost pages (which were always in the buffer pool), every insert potentially touched a different page. The working set exploded from "the rightmost 100 pages" to "random pages throughout the tree." The buffer pool could not keep up.

**The fix:** They switched to UUIDv7, which is time-ordered. Insert throughput recovered to 12,000/sec — not quite as fast as auto-increment (UUIDv7 keys are 16 bytes vs. 8 bytes for BIGINT, so fewer keys fit per page), but acceptable for their requirements.

**Additional finding:** The wider primary key (16 bytes vs. 8 bytes) also increased the size of every secondary index, because secondary indexes store the primary key as a pointer (Chapter 4). Their secondary indexes grew by ~30% in size.

---

## Common Mistakes

**Mistake 1: Using UUIDv4 as primary key without understanding the consequences.**

This is the most common B+ Tree mistake. It causes page splits, buffer pool thrashing, and secondary index bloat. Use UUIDv7, ULID, or auto-increment instead.

**Mistake 2: Using a very wide primary key.**

Every secondary index stores the primary key. A `VARCHAR(255)` primary key means every secondary index entry includes up to 255 bytes of primary key data. This wastes space and reduces the number of index entries per page.

**Mistake 3: Not understanding that the clustered index IS the table.**

"I'll add a primary key index AND keep the data in a heap." No. In InnoDB, there is no heap. The primary key IS the physical organization. If you `SELECT *` and scan the clustered index, you are reading all the data in primary key order. This is why `SELECT * ... ORDER BY primary_key` does not need a sort.

**Mistake 4: Creating a table without an explicit primary key.**

If you do not define a primary key, InnoDB uses the first `UNIQUE NOT NULL` index. If none exists, InnoDB creates a hidden 6-byte row ID (called `GEN_CLUST_INDEX`). This hidden key cannot be used in queries, and you lose the ability to control the physical organization of your data.

Always define an explicit primary key.

**Mistake 5: Expecting B+ Tree height to be a problem.**

Engineers sometimes worry about the tree being "too deep." With a branching factor of ~500-1000, even a table with trillions of rows is only 5-6 levels. The root and top internal levels are cached. Tree height is almost never the bottleneck.

---

## Interview Translation

**Question: "Why does InnoDB use a B+ Tree instead of a hash table for indexes?"**

**Junior answer:** "B+ Trees support range queries. Hash tables only support exact lookups."

**Senior answer:** "B+ Trees support point lookups in O(log n), range scans by following the leaf linked list, and ordered access without sorting. Hash tables only support O(1) exact match lookups. Since most real queries involve ranges, ordering, or prefix matching, B+ Trees are the better general-purpose data structure. Additionally, B+ Trees have a high branching factor that minimizes disk I/O—typically 3-4 levels for billions of rows."

**Principal answer:** "The choice is about I/O optimization. B+ Trees pack hundreds of keys per node, mapping each node to a disk page. This gives a branching factor of ~500-1000, so a billion-row table is only 3-4 levels deep, with the top levels cached in the buffer pool—typically 1-2 disk reads per lookup. Range scans follow the leaf node linked list sequentially, which is optimal for both SSD and HDD I/O patterns. The clustered index variant stores row data in the leaf nodes, eliminating an indirection for primary key lookups. Hash indexes exist in InnoDB as the Adaptive Hash Index (AHI), which InnoDB builds automatically for frequently accessed pages—but this is an optimization on top of the B+ Tree, not a replacement. The tradeoffs of B+ Trees are write amplification from page splits (mitigated by sequential keys) and space overhead from partially-filled pages after splits (~50-70% average page fill factor)."

**Follow-up trap:** "What about LSM Trees?" LSM Trees (used by RocksDB, Cassandra, LevelDB) optimize for writes by buffering in memory and writing sorted runs. The tradeoff is slower reads (must check multiple levels) and write amplification during compaction. B+ Trees optimize for reads at the cost of write performance on random inserts. InnoDB chose B+ Trees because OLTP workloads are typically read-heavy (10:1 to 100:1 read:write ratio).

**Keywords interviewers expect:** branching factor, leaf nodes, internal nodes, page split, clustered index, sequential I/O, range scan, write amplification

---

## Summary Diagram

```
  B+ Tree Index (InnoDB Clustered Index)
  
  ┌─────────────────────────────────────────────────────────┐
  │  Root Node (Internal)                                   │
  │  [Key₁ | Ptr₁ | Key₂ | Ptr₂ | ... | Keyₙ | Ptrₙ₊₁]  │
  │   ~500-1000 keys per node (= per 16KB page)            │
  └───────────┬──────────────┬──────────────┬───────────────┘
              │              │              │
              v              v              v
  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐
  │Internal Node  │  │Internal Node  │  │Internal Node  │
  │(more pointers)│  │(more pointers)│  │(more pointers)│
  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘
          │                  │                  │
          v                  v                  v
  ┌──────────────────────────────────────────────────────┐
  │                   LEAF NODES                          │
  │  [Row₁|Row₂|Row₃]←→[Row₄|Row₅|Row₆]←→[Row₇|Row₈]  │
  │                                                      │
  │  In clustered index: leaf nodes contain               │
  │  ACTUAL ROW DATA, not pointers                        │
  │                                                      │
  │  Doubly linked list for range scans                   │
  └──────────────────────────────────────────────────────┘
  
  
  Primary Key Choice Impact:
  
  AUTO_INCREMENT          RANDOM UUID (v4)         ORDERED UUID (v7)
  ──────────────          ────────────────         ─────────────────
  Insert at end           Insert everywhere        Insert near end
  Minimal splits          Many page splits         Minimal splits
  Sequential I/O          Random I/O               ~Sequential I/O
  Small key (8B)          Large key (16B)          Large key (16B)
  ✓ Recommended           ✗ Avoid                 ✓ When UUIDs needed
```

---

## Revision Box

- B+ Trees have a high branching factor (~500-1000), giving O(log n) with only 3-4 levels for billions of rows
- Internal nodes contain keys and pointers; leaf nodes contain actual data (clustered) or pointers (secondary)
- Leaf nodes are doubly linked for efficient range scans
- In InnoDB, the **clustered index IS the table** — rows are physically stored in primary key order
- Auto-increment keys insert sequentially at the tree's end → optimal write performance
- Random UUIDv4 keys cause random inserts → page splits, buffer pool thrashing, 3-6x slower writes
- UUIDv7 (RFC 9562) provides time-ordered UUIDs with near-sequential insert performance
- Page splits occur when a full page needs a new entry; cascading splits are rare but expensive
- Always define an explicit primary key; prefer BIGINT for single-instance, UUIDv7 for distributed
- A wider primary key increases secondary index size (secondary indexes store the primary key)

---

## Connections

We now understand how InnoDB organizes data: rows live in leaf pages of the clustered index B+ Tree, ordered by primary key. Point lookups and primary key range scans are fast.

But what happens when you query by a column that is NOT the primary key? Our examination platform needs to find all responses for a specific `exam_id`. That column is not the primary key. How does InnoDB find those rows efficiently?

This is the problem that secondary indexes solve — and the reason they introduce a new performance concern: the **bookmark lookup**.

**Next: [Secondary Indexes and Bookmark Lookups →](ch04-secondary-indexes.md)**
