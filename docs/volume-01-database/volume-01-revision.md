# Volume I: 30-Minute Revision

Speed-run every concept in Volume I. Use before interviews or when returning to this material after a break.

---

## Query Execution Pipeline (Ch 1)
- SQL → Parser → Resolver → **Optimizer** → Executor → **Storage Engine**
- Optimizer is cost-based: estimates cheapest plan using statistics, not rules
- Executor uses pull-based iterator model (open/next/close)
- Performance decided at optimizer, experienced at storage engine

## Storage Engines (Ch 2)
- InnoDB operates on **16KB pages**, not individual rows
- **Buffer pool**: page cache in RAM. Aim for 99.9%+ hit ratio. Size: 70-80% of RAM.
- **Redo log (WAL)**: sequential writes for durability. Dirty pages flushed asynchronously.
- **Undo log**: old row versions for MVCC and rollback.
- `innodb_flush_log_at_trx_commit = 1` for durability, `= 2` for acceptable tradeoff.

## B+ Trees (Ch 3)
- High branching factor (~500-1000). Billions of rows = 3-4 levels.
- **Clustered index IS the table** — leaf nodes contain actual row data
- Auto-increment: sequential inserts. UUIDv4: random inserts → page splits → **bad**.
- **UUIDv7** (RFC 9562): time-ordered UUIDs with good insert performance.

## Secondary Indexes (Ch 4)
- Separate B+ Tree. Leaf stores (indexed_column, primary_key).
- **Bookmark lookup**: navigate clustered index to get non-indexed columns. **Random I/O**.
- If >15-30% of table matches, optimizer prefers full table scan over index + bookmarks.
- Wider primary key → bigger secondary indexes.

## Covering & Composite Indexes (Ch 5)
- **Composite index**: sorted by columns in order. Leftmost prefix rule.
- **Covering index**: all needed columns in index → no bookmark lookups → `Using index`.
- Column order: **equality first → range/ORDER BY → covering columns**.
- `SELECT *` defeats covering indexes.

## Optimizer (Ch 6)
- Cost = I/O cost + CPU cost. Estimates using cardinality and statistics.
- Statistics based on **sampling** (default 20 pages) — can be wrong for skewed data.
- **Histograms** (MySQL 8.0+) fix skewed distribution estimates.
- **ICP**: evaluates conditions using index columns at storage engine, reducing bookmark lookups.
- Sudden regressions without code changes → optimizer plan change → check statistics.

## EXPLAIN (Ch 7)
- **type**: `ALL` (worst) → `const` (best). Key column for diagnosis.
- **key_len**: how much of composite index is used. Verify leftmost prefix.
- **Extra**: `Using index` = covering. `Using filesort` = sort needed. `Using temporary` = temp table.
- `EXPLAIN ANALYZE` (MySQL 8.0.18+): shows estimated vs. actual rows. Use this.

## Sorting & Grouping (Ch 8)
- **Filesort**: not always slow. Check row count. 100 rows = microseconds.
- ORDER BY eliminated when column follows equality conditions in index prefix.
- GROUP BY: loose index scan (best) → tight index scan → temporary table (worst).
- **Keyset pagination** > OFFSET pagination for large datasets.

## Transactions & MVCC (Ch 9)
- **Undo log version chain**: current row → roll pointer → old version → older version.
- **Read View**: snapshot of active transactions. Determines row visibility.
- **REPEATABLE READ**: Read View at first read. **READ COMMITTED**: new Read View per statement.
- Long transactions → undo log growth → history list → performance degradation for everyone.

## Isolation & Locking (Ch 10)
- **Record lock**: single index record. **Gap lock**: gap between records. **Next-key lock**: both.
- Gap locks prevent phantom reads in REPEATABLE READ.
- **Write skew** requires `SELECT ... FOR UPDATE` — MVCC alone is insufficient.
- **Deadlocks**: detected via wait-for graph, cheaper transaction rolled back.
- **Prevention**: always lock in consistent order (sorted by ID).

## WAL & Recovery (Ch 11)
- **WAL guarantee**: redo log flushed before dirty pages.
- **Recovery**: Phase 1 (redo replay from checkpoint) → Phase 2 (undo uncommitted).
- **Checkpoint**: marks LSN up to which all dirty pages are flushed. Redo before this is recyclable.
- **Doublewrite buffer**: prevents torn pages.
- Recovery time ∝ redo since last checkpoint. Size redo log for 1-2 hours of writes.

## Buffer Pool (Ch 12)
- **Midpoint insertion LRU**: new pages enter old sublist. Promoted only on re-access after 1s.
- Prevents scan pollution — sequential scans do not evict hot pages.
- **Adaptive Hash Index**: automatic O(1) hash for hot index prefixes.
- **Change Buffer**: defers secondary index updates for non-resident pages.
- Always enable buffer pool dump/load for faster restart warm-up.

## Binary Log & 2PC (Ch 13)
- **Binlog**: logical changes for replication and PITR. **Redo log**: physical changes for crash recovery.
- **Internal 2PC**: prepare (redo) → commit (binlog → redo committed).
- Binlog is the commit decision point. `sync_binlog = 1` is mandatory.
- **Group commit** batches fsyncs. **GTIDs** enable safe failover.

## Replication (Ch 14)
- **Async**: no wait, risk data loss. **Semi-sync**: wait for receipt, not apply. **Group Replication**: consensus.
- **Replication lag**: network + apply time. Monitor `Seconds_Behind_Source`.
- **Read-after-write consistency**: primary reads, GTID-based routing, or causal tokens.
- Replicas help reads, NOT writes. Write scaling requires sharding.

## NoSQL & Data Modeling (Ch 15)
- **Normalization** (1NF→3NF): eliminate redundancy, each fact stored once.
- **Denormalization**: add redundancy for read performance. Only when measured, not premature.
- **SQL vs NoSQL**: SQL for structured data, JOINs, ACID. NoSQL for flexible schema, horizontal scale.
- Types: **Document** (MongoDB), **Key-Value** (Redis/DynamoDB), **Wide-Column** (Cassandra), **Graph** (Neo4j), **Time-Series** (InfluxDB).
- **Polyglot persistence**: use multiple databases, each for its optimal workload.

## Database Federation (Ch 16)
- **Federation** splits by domain (users DB, orders DB); **sharding** splits by rows.
- Cross-domain JOINs impossible → use API composition, denormalization, CQRS read model, or data warehouse.
- Cross-domain consistency via **Saga pattern** + **transactional outbox**.
- Migrate with **strangler fig**: dual-write → flip reads → flip writes → remove sync.

## MongoDB Internals (Ch 17)
- **WiredTiger**: B-Tree indexes (not B+), BSON documents, journal (WAL), Snappy compression.
- Cache: 50% of (RAM − 1 GB). Max document size: 16 MB.
- **Embed** 1:1/1:few read together; **reference** 1:many or independently updated.
- **ESR rule** for indexes: Equality → Sort → Range.
- **Replica sets**: oplog-based replication, automatic failover (~10-30s). Use `w: "majority"`.
- **Shard key**: high cardinality, query-aligned. Never monotonic `_id` (hot shard).

---

## Key Numbers to Remember

| Metric | Target |
|--------|--------|
| Buffer pool hit ratio | > 99.9% |
| Buffer pool size | 70-80% of RAM |
| B+ Tree height (1B rows) | 3-4 levels |
| Bookmark lookup cost | ~0.1ms per lookup (SSD) |
| Replication lag | Monitor, alert > 1s |
| innodb_flush_log_at_trx_commit | 1 (financial), 2 (acceptable) |
| sync_binlog | 1 (always) |
