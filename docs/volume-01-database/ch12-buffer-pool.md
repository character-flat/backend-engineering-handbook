# Chapter 12: Buffer Pool and Memory Management

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS)
**Common Production Versions:** MySQL 8.0.x / 8.4.x
**Official Documentation:**
- [InnoDB Buffer Pool](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html)
- [Adaptive Hash Index](https://dev.mysql.com/doc/refman/8.4/en/innodb-adaptive-hash.html)
- [Change Buffer](https://dev.mysql.com/doc/refman/8.4/en/innodb-change-buffer.html)
**Primary References:**
- *High Performance MySQL*, 4th Edition, Chapter 1
- *Database Internals* by Alex Petrov, Chapter 5

---

## Problem Statement

Your examination platform runs on a 128GB server with `innodb_buffer_pool_size = 96GB`. The database is 200GB. During normal operations, the buffer pool hit ratio is 99.95%. Queries are fast.

Then an admin runs a reporting query that scans 80GB of historical data. This scan reads page after page into the buffer pool. Your hot pages — the ones serving the live exam — get evicted to make room.

After the scan, the buffer pool is filled with historical data that will never be read again. Live exam queries now miss the buffer pool and go to disk. Latency spikes from 2ms to 200ms for the next 10 minutes while the buffer pool "warms up" again.

How does the buffer pool decide what to keep and what to evict? And how does InnoDB protect against exactly this kind of scan pollution?

---

## Motivation

The buffer pool is the single most important component of InnoDB performance. Every read either hits the buffer pool (microseconds) or goes to disk (milliseconds). The difference is 100-1000x.

Understanding the buffer pool explains:
- Why some queries are fast after the first execution (page cached)
- Why a single bad query can degrade the entire system (cache pollution)
- Why `innodb_buffer_pool_size` is the most important MySQL tuning parameter
- How the Adaptive Hash Index speeds up specific access patterns
- How the Change Buffer defers secondary index maintenance

---

## Internal Mechanism

### Buffer Pool LRU

InnoDB uses a modified **LRU (Least Recently Used)** list to manage buffer pool pages. The standard LRU algorithm has a well-known problem: a single sequential scan can flush all hot pages. InnoDB solves this with a **midpoint insertion strategy**.

```
  InnoDB Buffer Pool LRU List
  
  ┌─── Young Sublist (5/8 of list) ────┬── Old Sublist (3/8) ──┐
  │                                     │                       │
  │  [Hot] [Hot] [Hot] [Hot] [Hot]      │ [New] [New] [Scan]    │
  │  ← MRU end                         │  ↑                    │
  │                                     │  Midpoint             │
  │  Pages accessed multiple times      │  insertion            │
  │  are promoted to the young          │  point                │
  │  sublist head                       │                       │
  └─────────────────────────────────────┴───────────────────────┘
                                                          ↓
                                                     Eviction
                                                     (LRU end)
```

**How it works:**

1. When a page is read from disk, it is inserted at the **midpoint** (head of the old sublist), NOT at the head of the entire list.
2. The page stays in the old sublist.
3. If the page is accessed **again** after `innodb_old_blocks_time` milliseconds (default: 1000ms), it is promoted to the head of the **young sublist**.
4. Pages that are never accessed again age through the old sublist and are evicted from the LRU tail.

**Why this works for scan resistance:**

A sequential scan reads each page exactly once. The page enters at the midpoint, is never accessed again within 1000ms, ages through the old sublist, and is evicted — without ever touching the young sublist where hot pages live.

A point lookup or repeated access hits the page multiple times. After 1000ms in the old sublist, the second access promotes it to the young sublist. It stays cached.

```
  Sequential Scan (single access per page):
  Page enters midpoint → ages through old sublist → evicted
  Never reaches young sublist ✓
  
  Hot Page (repeated access):
  Page enters midpoint → accessed again after 1s → promoted to young
  Stays in buffer pool ✓
```

**Tuning:**

- `innodb_old_blocks_pct = 37` (default) — Percentage of buffer pool for the old sublist
- `innodb_old_blocks_time = 1000` (default) — Milliseconds before a page in the old sublist can be promoted. Increase for better scan resistance.

### Buffer Pool Instances

A single buffer pool with a single LRU list becomes a concurrency bottleneck on multi-core systems. Every page access requires acquiring the buffer pool mutex.

InnoDB supports **multiple buffer pool instances**:

```sql
innodb_buffer_pool_instances = 16  -- Split into 16 instances
```

Each instance has its own LRU list, free list, and mutex. Pages are assigned to instances using a hash on the page's space_id and page_number.

**Recommendation:**
- Buffer pool < 1GB: 1 instance (default)
- Buffer pool 1-64GB: 8 instances
- Buffer pool > 64GB: 16 instances
- Each instance should be at least 1GB

### Buffer Pool Warm-Up

After a MySQL restart, the buffer pool is empty (cold). All queries go to disk until the working set is cached. This can cause a performance dip lasting minutes to hours.

InnoDB provides buffer pool dump/load:

```sql
-- Dump buffer pool page list before shutdown
SET GLOBAL innodb_buffer_pool_dump_at_shutdown = ON;

-- Load buffer pool page list on startup
SET GLOBAL innodb_buffer_pool_load_at_startup = ON;
```

This saves the **list of page IDs** (not the actual data) to disk. On restart, InnoDB reads those pages back from disk into the buffer pool. This significantly reduces warm-up time.

**Manual control:**
```sql
-- Dump now (before maintenance)
SET GLOBAL innodb_buffer_pool_dump_now = ON;

-- Load now (after restart)
SET GLOBAL innodb_buffer_pool_load_now = ON;

-- Check progress
SHOW STATUS LIKE 'Innodb_buffer_pool_load_status';
```

### Adaptive Hash Index (AHI)

InnoDB's B+ Tree gives O(log n) lookups. For frequently accessed pages, InnoDB builds an **Adaptive Hash Index (AHI)** in memory that provides O(1) lookups.

```
  Without AHI:
  Query → B+ Tree traversal (3-4 levels) → Page
  
  With AHI:
  Query → Hash lookup → Page
  (if pattern is detected)
```

InnoDB automatically builds hash indexes for index prefixes that are accessed frequently with equality conditions. It monitors access patterns and decides which prefixes to hash.

```sql
-- Check AHI usage
SHOW ENGINE INNODB STATUS;
-- Look for "INSERT BUFFER AND ADAPTIVE HASH INDEX" section
-- Shows hash searches/s and non-hash searches/s

-- Disable if causing contention (high-concurrency workloads)
SET GLOBAL innodb_adaptive_hash_index = OFF;
```

**When AHI helps:** Read-heavy workloads with repetitive point lookups on the same index prefix. Common in web applications querying by user_id or session_id.

**When AHI hurts:** Write-heavy workloads where the hash index maintenance overhead exceeds the lookup savings. High-concurrency systems where AHI latch contention becomes a bottleneck (check `SEMAPHORES` section in `SHOW ENGINE INNODB STATUS`).

**Partitioned AHI (MySQL 8.0+):** `innodb_adaptive_hash_index_parts = 8` (default) — AHI is partitioned to reduce contention.

### Change Buffer

When you insert a row, InnoDB must update the clustered index (where the row is stored) and ALL secondary indexes. The clustered index update is usually fast (sequential insert for auto-increment). But secondary index updates require random I/O — each index page is at a different location.

The **Change Buffer** defers secondary index updates for pages that are NOT in the buffer pool:

```
  INSERT new row:
  
  Clustered index page in buffer pool → update immediately ✓
  
  Secondary index page:
    In buffer pool → update immediately ✓
    NOT in buffer pool → store change in Change Buffer ✓
                         (no disk read needed!)
  
  Later, when the secondary index page IS read into 
  the buffer pool (for a query), the buffered changes 
  are merged into the page.
```

```
  Without Change Buffer:
  INSERT → read 5 secondary index pages from disk → update each → write back
  = 5 random disk reads + 5 random disk writes
  
  With Change Buffer:
  INSERT → buffer 5 secondary index changes in memory
  = 0 disk reads, changes merged later
```

The Change Buffer is particularly effective for:
- Write-heavy workloads with many secondary indexes
- Secondary indexes on columns with non-sequential values
- Tables where secondary index pages are not frequently read

**Configuration:**

```sql
-- What operations to buffer
innodb_change_buffering = all  -- inserts, deletes, purges (default)
-- Options: none, inserts, deletes, changes, purges, all

-- Maximum size (% of buffer pool)
innodb_change_buffer_max_size = 25  -- default 25%
```

**When Change Buffer hurts:** If your workload reads secondary index pages frequently (e.g., SELECT queries that use secondary indexes), the merge cost occurs at read time, potentially making reads slower. For read-heavy workloads, you might want `innodb_change_buffering = none`.

---

## Production Example

**Video Streaming Platform: Buffer Pool Sizing**

A DRM streaming platform has:
- Database size: 500GB
- Hot data (active licenses, recent sessions): ~50GB
- Server RAM: 256GB
- `innodb_buffer_pool_size`: 180GB

The buffer pool is larger than the hot data set. Buffer pool hit ratio is 99.97%. Queries average 0.5ms.

**The problem:** An analytics team runs nightly reports that scan 200GB of historical data. During the scan:

1. Historical pages enter at the midpoint (old sublist)
2. Because the scan is slow (takes 2 hours), some pages are accessed again after 1000ms → promoted to young sublist
3. Hot pages start getting evicted

**Fix 1:** Increase `innodb_old_blocks_time` to 5000ms

```sql
SET GLOBAL innodb_old_blocks_time = 5000;
```

Now scan pages must be accessed again after 5 seconds to be promoted. The scan moves on to new pages within 5 seconds, so no promotion occurs.

**Fix 2:** Route analytics queries to a read replica

The read replica has its own buffer pool. The scan pollutes the replica's buffer pool, not the primary's. The primary's hot data remains cached.

**Fix 3:** Use buffer pool dump/load before and after maintenance

```sql
-- Before maintenance
SET GLOBAL innodb_buffer_pool_dump_now = ON;

-- After maintenance (restore hot pages)
SET GLOBAL innodb_buffer_pool_load_now = ON;
```

---

## Failure Story

A social media company increased their `innodb_buffer_pool_size` from 64GB to 200GB on a 256GB server, expecting better performance. Instead, the server started swapping and MySQL crashed with OOM (Out of Memory).

**Root cause:** They forgot about other memory consumers:
- OS needs: ~2GB
- Per-connection buffers: 500 connections × (sort_buffer + join_buffer + read_buffer + ...) ≈ 20GB
- Temporary tables: up to 10GB
- InnoDB internal structures: ~5GB
- Log buffer: 256MB
- Connection thread stacks: ~2GB
- Other MySQL subsystems: ~5GB

Total non-buffer-pool memory: ~45GB. With 200GB buffer pool, total was 245GB on a 256GB server. Under peak load, temporary tables and connection buffers pushed total usage over 256GB → OOM.

**The rule:** Buffer pool = Total RAM - (OS + connections × per-connection buffers + temp tables + overhead). On a dedicated 256GB server, 180GB is safe. 200GB is risky. 240GB is suicidal.

---

## Common Mistakes

**Mistake 1: Not setting innodb_buffer_pool_size.**

The default is 128MB. This is for development. In production, this should be 70-80% of available RAM on a dedicated server.

**Mistake 2: Setting buffer pool too large.**

Leaves no room for per-connection buffers, temporary tables, and OS. The server OOMs under load.

**Mistake 3: Not using buffer pool dump/load.**

After every restart, the buffer pool is cold. Enable `innodb_buffer_pool_dump_at_shutdown` and `innodb_buffer_pool_load_at_startup` to reduce warm-up time.

**Mistake 4: Ignoring buffer pool hit ratio.**

If the hit ratio drops below 99%, investigate. Possible causes: working set larger than buffer pool, scan pollution, table growth.

**Mistake 5: Not partitioning the AHI on high-concurrency systems.**

If `SHOW ENGINE INNODB STATUS` shows high AHI latch contention (`btr0sea.cc` mutex waits), increase `innodb_adaptive_hash_index_parts` or disable AHI.

---

## Interview Translation

**Question: "How does InnoDB manage memory?"**

**Junior answer:** "InnoDB has a buffer pool that caches data in memory."

**Senior answer:** "The buffer pool caches data and index pages using a modified LRU with midpoint insertion. New pages enter the old sublist; only pages accessed again after innodb_old_blocks_time are promoted to the young sublist. This prevents sequential scans from evicting hot pages. The Adaptive Hash Index adds O(1) lookups for frequently accessed index prefixes. The Change Buffer defers secondary index updates for pages not in memory, reducing random I/O for writes."

**Principal answer:** "InnoDB's buffer pool uses a midpoint-insertion LRU split into 5/8 young and 3/8 old sublists for scan resistance. The innodb_old_blocks_time parameter (default 1s) gates promotion from old to young, ensuring single-access scan pages age out without displacing hot data. For high concurrency, the buffer pool is divided into instances (innodb_buffer_pool_instances), each with independent LRU and mutex, reducing lock contention. The AHI builds in-memory hash indexes automatically for frequently accessed equality patterns — useful for read-heavy OLTP but can cause latch contention under heavy writes; it's partitioned since 8.0. The Change Buffer defers secondary index maintenance for non-resident pages, converting random I/O into sequential merges — critical for write-heavy workloads with multiple secondary indexes. Key metrics to monitor: buffer pool hit ratio (should be >99.9%), free pages, dirty page percentage, and checkpoint age relative to redo log capacity."

**Keywords interviewers expect:** buffer pool, LRU, midpoint insertion, scan resistance, adaptive hash index, change buffer, buffer pool instances, warm-up, dump/load

---

## Summary Diagram

```
  Buffer Pool Internal Structure
  
  ┌──────────────────────────────────────────────────────────┐
  │                    BUFFER POOL (N instances)              │
  │                                                          │
  │  LRU List (per instance):                                │
  │  ┌── Young Sublist (5/8) ──┬── Old Sublist (3/8) ──┐   │
  │  │ [Hot Pages]             │ [New/Scan Pages]       │   │
  │  │ ← MRU                  │ ↑ Midpoint insertion   │   │
  │  │                        │                        │   │
  │  │ Promoted after         │ Evicted if not         │   │
  │  │ innodb_old_blocks_time │ accessed again         → Evict│
  │  └────────────────────────┴────────────────────────┘   │
  │                                                          │
  │  Free List:  [Empty pages available for reads]           │
  │  Flush List: [Dirty pages ordered by oldest_modification]│
  │                                                          │
  │  ┌────────────────────────────────────────────┐         │
  │  │ Adaptive Hash Index (AHI)                   │         │
  │  │ O(1) lookups for hot index prefixes         │         │
  │  │ Built automatically, partitioned             │         │
  │  └────────────────────────────────────────────┘         │
  │                                                          │
  │  ┌────────────────────────────────────────────┐         │
  │  │ Change Buffer                               │         │
  │  │ Deferred secondary index changes            │         │
  │  │ Merged on page read or background merge     │         │
  │  └────────────────────────────────────────────┘         │
  └──────────────────────────────────────────────────────────┘
```

---

## Revision Box

- Buffer pool is InnoDB's page cache — the **most important performance factor**
- Set `innodb_buffer_pool_size` to 70-80% of RAM on dedicated servers
- LRU uses **midpoint insertion**: new pages enter old sublist, promoted only on re-access after `innodb_old_blocks_time`
- This prevents **scan pollution** — sequential scans do not evict hot pages
- Use **buffer pool instances** to reduce mutex contention (8-16 instances for large pools)
- Enable **buffer pool dump/load** to reduce cold-start warm-up time
- **Adaptive Hash Index (AHI)**: automatic O(1) hash for hot index prefixes; disable if latch contention
- **Change Buffer**: defers secondary index page updates for non-resident pages, reducing write I/O
- Monitor: hit ratio (>99.9%), free pages, dirty page ratio, checkpoint age
- Leave enough RAM for OS, per-connection buffers, temp tables (total RAM - 20-30%)

---

## Connections

We now understand InnoDB's in-memory structures (buffer pool) and on-disk recovery mechanisms (redo log, undo log). There is one more critical component: the **binary log** (binlog).

The binary log is NOT an InnoDB component — it is a MySQL server-level feature. It records all data changes in a format suitable for replication and point-in-time recovery. But because both the redo log (InnoDB) and the binary log (MySQL) record changes, they must be coordinated. This coordination uses an internal **two-phase commit** protocol.

Understanding the binary log and two-phase commit is the bridge between single-server durability and multi-server replication.

**Next: [Binary Log and Two-Phase Commit →](ch13-binlog-2pc.md)**
