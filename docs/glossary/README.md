# Glossary

Key terms used throughout the Backend Engineering Handbook. Terms are grouped by volume and cross-referenced.

---

## Volume I: Database Internals

**Adaptive Hash Index (AHI):** An in-memory hash index that InnoDB builds automatically for frequently accessed B+ Tree index prefixes, providing O(1) lookups. [Ch 12](../volume-01-database/ch12-buffer-pool.md)

**B+ Tree:** A balanced tree data structure with high branching factor (~500-1000) used for database indexes. Internal nodes contain keys and pointers; leaf nodes contain data and are linked for range scans. [Ch 3](../volume-01-database/ch03-btree-clustered-indexes.md)

**Binary Log (Binlog):** A MySQL server-level log recording logical data changes for replication and point-in-time recovery. Not the same as the InnoDB redo log. [Ch 13](../volume-01-database/ch13-binlog-2pc.md)

**Bookmark Lookup:** The process of reading the clustered index to fetch row data after a secondary index scan. Causes random I/O. Also called table lookup or key lookup. [Ch 4](../volume-01-database/ch04-secondary-indexes.md)

**Buffer Pool:** InnoDB's in-memory page cache. Should be sized to 70-80% of available RAM on dedicated servers. Uses a modified LRU with midpoint insertion. [Ch 12](../volume-01-database/ch12-buffer-pool.md)

**Cardinality:** The estimated number of distinct values in a column or column combination. Used by the optimizer to estimate query selectivity. [Ch 6](../volume-01-database/ch06-optimizer.md)

**Change Buffer:** An InnoDB structure that defers secondary index page updates for pages not currently in the buffer pool, reducing random I/O for writes. [Ch 12](../volume-01-database/ch12-buffer-pool.md)

**Checkpoint:** A point in the redo log up to which all dirty pages have been flushed to tablespace files. Redo records before the checkpoint can be recycled. [Ch 11](../volume-01-database/ch11-wal-redo-recovery.md)

**Clustered Index:** An index where the leaf nodes contain the actual row data, physically ordering the table by the index key. In InnoDB, the primary key is always the clustered index. [Ch 3](../volume-01-database/ch03-btree-clustered-indexes.md)

**Composite Index:** An index on multiple columns, sorted by the columns in the specified order. Subject to the leftmost prefix rule. [Ch 5](../volume-01-database/ch05-covering-composite-indexes.md)

**Cost-Based Optimizer (CBO):** An optimizer that estimates the cost of candidate execution plans using statistics and a cost model, then chooses the cheapest. [Ch 6](../volume-01-database/ch06-optimizer.md)

**Covering Index:** An index that contains all columns needed by a query, allowing the query to be answered entirely from the index without bookmark lookups. [Ch 5](../volume-01-database/ch05-covering-composite-indexes.md)

**Deadlock:** A condition where two or more transactions each hold a lock the other needs, creating a cycle. InnoDB detects deadlocks and rolls back the cheaper transaction. [Ch 10](../volume-01-database/ch10-isolation-locking.md)

**Dirty Page:** A buffer pool page that has been modified in memory but not yet flushed to the tablespace file on disk. [Ch 2](../volume-01-database/ch02-storage-engines.md)

**Doublewrite Buffer:** A mechanism that writes pages to a safe area before their final tablespace location, protecting against torn pages during crashes. [Ch 11](../volume-01-database/ch11-wal-redo-recovery.md)

**EXPLAIN:** A SQL command that shows the optimizer's chosen execution plan for a query. EXPLAIN ANALYZE also executes the query and shows actual metrics. [Ch 7](../volume-01-database/ch07-explain.md)

**Filesort:** MySQL's internal sorting algorithm, triggered when a query requires sorting that cannot be satisfied by index order. Not necessarily file-based. [Ch 8](../volume-01-database/ch08-sorting-grouping.md)

**Gap Lock:** A lock on the gap between two index records, preventing insertions into that range. Used in REPEATABLE READ and SERIALIZABLE. [Ch 10](../volume-01-database/ch10-isolation-locking.md)

**Group Commit:** An optimization that batches multiple transaction commits into a single fsync operation, reducing I/O overhead. [Ch 13](../volume-01-database/ch13-binlog-2pc.md)

**GTID (Global Transaction Identifier):** A globally unique identifier for each transaction in MySQL replication, enabling safe failover and topology changes. [Ch 13](../volume-01-database/ch13-binlog-2pc.md)

**Handler API:** MySQL's internal interface between the server layer and storage engines. Defines operations like read, write, update, delete at the row level. [Ch 1](../volume-01-database/ch01-query-execution-pipeline.md)

**History List Length:** The number of undo log entries pending purge. Grows when long-running transactions prevent undo purging. [Ch 9](../volume-01-database/ch09-transactions-mvcc.md)

**Index Condition Pushdown (ICP):** An optimization where WHERE conditions using columns in the index are evaluated at the storage engine level, reducing bookmark lookups. [Ch 6](../volume-01-database/ch06-optimizer.md)

**Keyset Pagination:** A pagination technique using a WHERE clause on the last seen key value instead of OFFSET, providing constant-time performance regardless of page number. [Ch 8](../volume-01-database/ch08-sorting-grouping.md)

**Leftmost Prefix Rule:** A composite index (A, B, C) can serve queries that use a prefix starting from A. It cannot serve queries starting from B or C. [Ch 5](../volume-01-database/ch05-covering-composite-indexes.md)

**LSN (Log Sequence Number):** A monotonically increasing number identifying a position in the redo log. Each page tracks its latest applied LSN. [Ch 11](../volume-01-database/ch11-wal-redo-recovery.md)

**MVCC (Multi-Version Concurrency Control):** A mechanism that maintains old row versions so readers see consistent snapshots without blocking writers. [Ch 9](../volume-01-database/ch09-transactions-mvcc.md)

**Next-Key Lock:** A combination of a record lock and a gap lock on the gap before the record. InnoDB's default locking strategy in REPEATABLE READ. [Ch 10](../volume-01-database/ch10-isolation-locking.md)

**Page:** InnoDB's unit of storage, 16KB by default. All reads and writes operate on pages, not individual rows. [Ch 2](../volume-01-database/ch02-storage-engines.md)

**Page Split:** When a B+ Tree leaf page is full and a new record must be inserted, the page is split into two pages. Causes write amplification with random inserts. [Ch 3](../volume-01-database/ch03-btree-clustered-indexes.md)

**Read View:** An MVCC snapshot capturing active transaction IDs at a point in time. Used to determine which row versions are visible to a transaction. [Ch 9](../volume-01-database/ch09-transactions-mvcc.md)

**Redo Log:** InnoDB's write-ahead log recording physical page changes. Used for crash recovery. Circular buffer on disk. [Ch 11](../volume-01-database/ch11-wal-redo-recovery.md)

**Replication Lag:** The time delay between a change on the primary and its application on a replica. [Ch 14](../volume-01-database/ch14-replication.md)

**Secondary Index:** An index on non-primary-key columns. A separate B+ Tree whose leaf nodes store (indexed_columns, primary_key). [Ch 4](../volume-01-database/ch04-secondary-indexes.md)

**Selectivity:** The ratio of distinct values to total rows. Higher selectivity means the column is more useful for filtering. [Ch 6](../volume-01-database/ch06-optimizer.md)

**Undo Log:** A log storing old row versions, used for MVCC (consistent reads) and transaction rollback. [Ch 9](../volume-01-database/ch09-transactions-mvcc.md)

**UUIDv7:** A UUID format (RFC 9562, 2024) that embeds a timestamp in the most significant bits, providing time-ordered UUIDs with near-sequential insert performance. [Ch 3](../volume-01-database/ch03-btree-clustered-indexes.md)

**Write-Ahead Log (WAL):** A protocol guaranteeing that log records are flushed to disk before the corresponding dirty pages, ensuring crash recovery is possible. [Ch 11](../volume-01-database/ch11-wal-redo-recovery.md)

**Write Skew:** A concurrency anomaly where two transactions read overlapping data and make conflicting writes based on what they read. Requires explicit locking or SERIALIZABLE isolation to prevent. [Ch 10](../volume-01-database/ch10-isolation-locking.md)

---

*Terms for Volumes II-VIII will be added as those volumes are written.*
