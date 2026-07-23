# Volume I: Database Internals

**Goal:** Understand exactly what happens between the moment you execute a SQL query and the moment data is read from or written to disk.

---

## Why This Volume Comes First

Every backend system you will ever build sits on top of a database. When your service slows down, the root cause is almost always the database. When your system fails at scale, it is almost always because you misunderstood what the database was actually doing.

Most engineers treat databases as black boxes. You send SQL in, data comes out. This works until it does not. And when it stops working—when your queries go from 5ms to 5 seconds, when your writes start deadlocking, when your replicas fall behind—you need to understand the internals.

This volume opens the black box.

---

## Chapters

| # | Chapter | Key Concepts |
|---|---------|-------------|
| 1 | [The Query Execution Pipeline](ch01-query-execution-pipeline.md) | Parser, optimizer, executor, storage engine interface |
| 2 | [Storage Engines and InnoDB Architecture](ch02-storage-engines.md) | Pluggable engines, InnoDB architecture, tablespaces, pages |
| 3 | [B+ Trees and Clustered Indexes](ch03-btree-clustered-indexes.md) | B+ Tree structure, clustered index, primary key selection |
| 4 | [Secondary Indexes and Bookmark Lookups](ch04-secondary-indexes.md) | Secondary index structure, bookmark lookup cost, random I/O |
| 5 | [Covering Indexes and Composite Indexes](ch05-covering-composite-indexes.md) | Index-only scans, composite key ordering, leftmost prefix rule |
| 6 | [The Optimizer and Index Selection](ch06-optimizer.md) | Cardinality, statistics, cost-based optimization, index condition pushdown |
| 7 | [EXPLAIN and Query Analysis](ch07-explain.md) | Reading EXPLAIN output, key metrics, identifying problems |
| 8 | [ORDER BY, GROUP BY, and Filesort](ch08-sorting-grouping.md) | Sort optimization, filesort internals, sort buffer |
| 9 | [Transactions and MVCC](ch09-transactions-mvcc.md) | ACID, undo logs, read views, snapshot isolation |
| 10 | [Isolation Levels and Locking](ch10-isolation-locking.md) | Gap locks, next-key locks, deadlocks, phantom reads |
| 11 | [WAL, Redo Log, and Crash Recovery](ch11-wal-redo-recovery.md) | Write-ahead logging, redo log, checkpoints, crash recovery |
| 12 | [Buffer Pool and Memory Management](ch12-buffer-pool.md) | Buffer pool LRU, adaptive hash index, change buffer, doublewrite buffer |
| 13 | [Binary Log and Two-Phase Commit](ch13-binlog-2pc.md) | Binary log formats, internal 2PC, group commit |
| 14 | [Replication and Read-After-Write Consistency](ch14-replication.md) | Async replication, semi-sync, replication lag, consistency patterns |
| 15 | [NoSQL Databases and Data Modeling](ch15-nosql-data-modeling.md) | Document, key-value, graph, wide-column, SQL vs NoSQL, normalization |
| 16 | [Database Federation](ch16-database-federation.md) | Functional partitioning, cross-domain queries, polyglot persistence |
| 17 | [MongoDB Internals](ch17-mongodb-internals.md) | WiredTiger, BSON, replica sets, sharding, aggregation pipeline |

---

## The Thread

This volume follows one continuous thread:

**You write a query** → How does it execute? (Ch 1)
→ Where is the data stored? (Ch 2)
→ How does the engine find rows efficiently? (Ch 3)
→ What if you query by a non-primary column? (Ch 4)
→ How do you avoid going back to the table? (Ch 5)
→ How does MySQL choose which index to use? (Ch 6)
→ How do you see what it chose? (Ch 7)
→ What about sorting and aggregation? (Ch 8)
→ What happens when multiple queries run simultaneously? (Ch 9)
→ How do concurrent writes avoid corrupting each other? (Ch 10)
→ What if the server crashes mid-write? (Ch 11)
→ How does the engine manage memory? (Ch 12)
→ How does MySQL coordinate between its log systems? (Ch 13)
→ How do you scale reads across multiple servers? (Ch 14)
→ When should you reach for a non-relational database? (Ch 15)
→ How do you split a monolithic database by domain? (Ch 16)
→ How does MongoDB work under the hood? (Ch 17)

Chapter 17 completes the database fundamentals. Volume II tackles the next challenge: what happens when data lives on multiple machines and consistency becomes a spectrum?

---

## Prerequisites

- You can write SQL (SELECT, JOIN, WHERE, GROUP BY, ORDER BY)
- You have used MySQL or PostgreSQL in production
- You understand that indexes make queries faster (but not yet *why*)
- You have seen slow queries but are not sure how to systematically diagnose them

---

## Primary References

- [MySQL 8.4 Reference Manual — InnoDB Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/innodb-storage-engine.html)
- [MySQL 8.4 Reference Manual — Optimization](https://dev.mysql.com/doc/refman/8.4/en/optimization.html)
- [PostgreSQL 18 Documentation — Indexes](https://www.postgresql.org/docs/18/indexes.html)
- [PostgreSQL 18 Documentation — Concurrency Control](https://www.postgresql.org/docs/18/mvcc.html)
- *Database Internals* by Alex Petrov (O'Reilly, 2019)
- *High Performance MySQL*, 4th Edition (O'Reilly, 2022)
- *Designing Data-Intensive Applications* by Martin Kleppmann (O'Reilly, 2017)
