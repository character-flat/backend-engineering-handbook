# Volume I: Interview Cheat Sheet

Use this 5 minutes before walking into a database interview.

---

## The One-Liner Answers

| Question | Answer |
|----------|--------|
| How does InnoDB store data? | Rows in 16KB pages, organized as a B+ Tree indexed by primary key (clustered index) |
| Why B+ Tree, not hash table? | Range scans, ordered access, high branching factor (~500), 3-4 levels for billions |
| What is a bookmark lookup? | Reading the clustered index to fetch columns not in the secondary index. Random I/O. |
| What is a covering index? | Index containing all columns the query needs. Zero bookmark lookups. |
| Leftmost prefix rule? | Composite index (A,B,C) serves queries starting with A, not queries starting with B or C |
| How does the optimizer choose? | Cost-based: estimates I/O + CPU cost using cardinality statistics. Picks cheapest. |
| What is MVCC? | Old row versions in undo log. Read Views determine visibility. Readers don't block writers. |
| REPEATABLE READ vs READ COMMITTED? | RR: one Read View per transaction. RC: new Read View per statement. |
| What is a gap lock? | Lock on the gap between index records. Prevents inserts. REPEATABLE READ only. |
| How does crash recovery work? | WAL: redo (replay from checkpoint) then undo (rollback uncommitted). |
| What is the buffer pool? | Page cache. LRU with midpoint insertion for scan resistance. 70-80% of RAM. |
| Async vs semi-sync replication? | Async: no wait. Semi-sync: wait for one replica to receive (not apply). |
| Read-after-write with replicas? | Read from primary after write, or GTID-based routing, or causal tokens. |
| SQL vs NoSQL — how to decide? | Match data model to access pattern. Relational + JOINs → SQL. Document/nested → MongoDB. Key-value → Redis/DynamoDB. |
| Federation vs sharding? | Federation splits by domain (users DB, orders DB). Sharding splits one table's rows across servers. |
| MongoDB shard key choice? | High cardinality, query-aligned. Never monotonic `_id` (creates hot shard). Hashed for even distribution. |
| MongoDB WiredTiger cache? | Default: 50% of (RAM − 1 GB). Stores BSON documents. B-Tree indexes (not B+ Tree). |

---

## Column Order Formula

**Composite index design: Equality → Range/ORDER BY → Covering**

```
WHERE status = 'ACTIVE' AND created_at > '2026-01-01' ORDER BY score DESC
                                                       
Index: (status, created_at, score)
        ───────  ──────────  ─────
        equality   range     covering/order
```

---

## EXPLAIN Quick Reference

```
type:     ALL(worst) → index → range → ref → eq_ref → const(best)
key:      NULL = no index. <name> = index used.
key_len:  How much of composite index. Short = leftmost prefix issue.
Extra:    "Using index" = covering ✓
          "Using filesort" = sort needed (check rows!)
          "Using temporary" = temp table
```

---

## Lock Compatibility

```
           Requesting Lock
           S-Lock    X-Lock
Held:
S-Lock     ✓ OK      ✗ Wait
X-Lock     ✗ Wait    ✗ Wait

Gap locks don't conflict with each other.
Gap locks block INSERT intention locks.
```

---

## Production Settings

```sql
-- Non-negotiable for production
innodb_buffer_pool_size = 70-80% of RAM
innodb_flush_log_at_trx_commit = 1  -- (2 if acceptable)
sync_binlog = 1
innodb_buffer_pool_dump_at_shutdown = ON
innodb_buffer_pool_load_at_startup = ON
```

---

## Principal-Level Keywords

Drop these naturally in conversation:

- **Version chain traversal** (not just "MVCC")
- **Midpoint insertion LRU** (not just "buffer pool cache")
- **Index Condition Pushdown** (not just "index optimization")
- **Checkpoint age** (not just "redo log")
- **Write amplification** (not just "UUID bad")
- **History list length** (not just "long transactions bad")
- **Group commit** (not just "binlog")
- **Causal consistency** (not just "read from primary")
- **Branching factor** (not just "B+ Tree fast")
- **Handler API** (not just "storage engine")
- **Polyglot persistence** (not just "use NoSQL")
- **ESR rule** (not just "create an index")
- **Oplog window** (not just "MongoDB replication")
- **Strangler fig migration** (not just "move to microservices")

---

## Common Traps

**Trap:** "Does InnoDB use row-level or table-level locking?"
**Answer:** Row-level, on *index records*. But without an index, it locks every examined row → effectively table lock.

**Trap:** "Does REPEATABLE READ prevent phantom reads?"
**Answer:** For snapshot reads (SELECT), yes via MVCC. For locking reads (FOR UPDATE), yes via next-key locks. But mixing snapshot and locking reads can create subtle inconsistencies.

**Trap:** "Is the redo log the same as the binary log?"
**Answer:** No. Redo = InnoDB physical changes for crash recovery (circular). Binlog = server-level logical changes for replication and PITR (append-only). Coordinated via internal 2PC.

**Trap:** "Adding more replicas improves write performance?"
**Answer:** No. Every replica must apply every write. Replicas scale reads only. Writes need sharding.

**Trap:** "NoSQL means no schema."
**Answer:** NoSQL means no *enforced* schema. Your application still has an implicit schema. Use schema validation (MongoDB schema validation, Avro for Kafka).

**Trap:** "Federation and sharding are the same thing."
**Answer:** Federation splits by domain (users DB, orders DB). Sharding splits one table's rows across servers. They're complementary — federate first, then shard hot domains.

**Trap:** "MongoDB doesn't support transactions."
**Answer:** Multi-document ACID transactions work since MongoDB 4.0 (replica sets) and 4.2 (sharded clusters). But they have overhead — design schema to minimize cross-document transactions.
