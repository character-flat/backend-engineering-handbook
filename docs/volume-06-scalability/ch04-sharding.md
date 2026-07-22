# Chapter 4: Database Sharding

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026

---

## Problem Statement

Your examination platform has 2 billion exam responses. A single MySQL instance (even with replicas) cannot handle the write throughput or store the data. You need to split the data across multiple independent database instances — **sharding**.

---

## Internal Mechanism

### What Is Sharding?

Split a single large table across multiple database instances by a **shard key**:

```
  Before (1 instance):
  exam_responses: 2 billion rows → single server overwhelmed
  
  After (4 shards):
  Shard 0: exam_responses WHERE exam_id % 4 = 0 (500M rows)
  Shard 1: exam_responses WHERE exam_id % 4 = 1 (500M rows)
  Shard 2: exam_responses WHERE exam_id % 4 = 2 (500M rows)
  Shard 3: exam_responses WHERE exam_id % 4 = 3 (500M rows)
  
  Each shard is an independent MySQL instance with its own replicas.
```

### Shard Key Selection

The shard key determines data distribution. **The most critical sharding decision.**

| Shard Key | Pros | Cons |
|-----------|------|------|
| `exam_id` | All data for one exam is co-located (no cross-shard joins) | Hot exams concentrate load on one shard |
| `student_id` | All data for one student is co-located | Cross-exam analytics requires scatter-gather |
| `hash(exam_id)` | Even distribution | Range queries on exam_id span all shards |
| `(exam_id, student_id)` | Composite — balance locality and distribution | Complex routing |

**Rule:** Shard by the entity you most frequently query by. If 90% of queries filter by `exam_id`, shard by `exam_id`.

### Cross-Shard Queries

The biggest cost of sharding: queries that span multiple shards.

```sql
-- Before sharding (single DB):
SELECT COUNT(*) FROM exam_responses WHERE score > 90;  -- simple

-- After sharding:
-- Must query ALL 4 shards, sum results (scatter-gather)
-- Latency = slowest shard. Complexity grows with shard count.
```

**Avoid cross-shard queries** by co-locating related data on the same shard (choose shard key wisely).

### Resharding

When you need to add shards (growth), you must redistribute data:

```
  4 shards → 8 shards
  
  With modulo routing: exam_id % 4 → exam_id % 8
  Almost ALL data moves. Catastrophic. (Same problem as Vol III, Ch 11)
  
  With consistent hashing: only ~1/8 of data moves. Much better.
```

### Application-Level vs. Proxy-Based Sharding

**Application-level:** App contains routing logic. `shard = hash(exam_id) % shard_count`

**Proxy-based:** Middleware (Vitess, ProxySQL, ShardingSphere) handles routing transparently.

**Vitess** (YouTube's sharding solution, now open-source): Sits between app and MySQL, handles shard routing, cross-shard queries, resharding online. Production recommendation for MySQL sharding.

---

## Revision Box

- **Sharding**: split data across independent DB instances by shard key
- Shard key = the column you query by most. Co-locate related data on same shard.
- **Cross-shard queries** are expensive (scatter-gather). Minimize them.
- Resharding: use consistent hashing to minimize data movement
- **Vitess**: production-grade MySQL sharding proxy (used by YouTube, Slack, GitHub)
- Sharding is a **last resort** — exhaust vertical scaling, read replicas, and caching first

**Next: [Consistent Hashing for Sharding →](ch05-consistent-hashing-sharding.md)**
