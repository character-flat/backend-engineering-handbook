# Chapter 5: Consistent Hashing for Sharding

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Primary References:**
- Karger et al. (1997). "Consistent Hashing and Random Trees." STOC.
- See also: [Volume III, Chapter 11](../volume-03-caching/ch11-consistent-hashing.md) for the algorithm fundamentals.

---

## Problem Statement

You have 4 database shards. Data is distributed with `shard = hash(user_id) % 4`. Business grows. You add a 5th shard. Now `hash(user_id) % 5` produces different assignments for ~80% of users. You must migrate 80% of your data across shards — a multi-day, error-prone operation that risks downtime.

This is the same problem we solved for cache nodes in Volume III, Ch 11. The solution is identical: **consistent hashing**.

---

## Internal Mechanism

### Why Modulo Fails for Sharding

```
  Before (4 shards):
  user_7891: hash(7891) % 4 = 3 → Shard 3
  user_4521: hash(4521) % 4 = 1 → Shard 1
  
  After adding shard (5 shards):
  user_7891: hash(7891) % 5 = 1 → Shard 1 (MOVED from shard 3!)
  user_4521: hash(4521) % 5 = 1 → Shard 1 (stayed, lucky)
  
  ~80% of data must migrate. For a 1TB database, that's 800GB of data movement.
```

### Consistent Hashing for Shards

Place shards and keys on a ring. Each key maps to the first shard clockwise:

```
  Ring: 0 ────────────────────────── 2^32
        │                              │
   Shard A    Shard B    Shard C    Shard D
   (pos 1000) (pos 4000) (pos 7000) (pos 9500)
  
  user_7891 → hash = 5500 → clockwise → Shard C
  
  Add Shard E (pos 6000):
  Only keys between 4000 and 6000 move from Shard C to Shard E.
  That's ~1/5 of the data. Not 4/5.
```

### Virtual Nodes for Even Distribution

Each physical shard gets 100-200 positions on the ring (virtual nodes):

```
  Shard A: positions [1000, 2500, 5100, 6800, 8900, ...]  (150 positions)
  Shard B: positions [1200, 3300, 4700, 7200, 9100, ...]  (150 positions)
  
  Keys are evenly distributed because 300 positions are roughly uniform.
  Without virtual nodes, 2 shards might cover 80% and 20% of the ring.
```

### Weighted Shards

A new shard with 2× the hardware gets 2× the virtual nodes:

```
  Shard A (64GB): 100 virtual nodes → handles ~25% of data
  Shard B (64GB): 100 virtual nodes → handles ~25% of data
  Shard C (128GB): 200 virtual nodes → handles ~50% of data
```

### Production: Slot-Based Approaches

Redis Cluster uses 16,384 fixed **hash slots** (not a continuous ring). Each slot is assigned to a shard. This provides explicit control:

```
  Slots 0-4095     → Shard A
  Slots 4096-8191  → Shard B
  Slots 8192-12287 → Shard C
  Slots 12288-16383 → Shard D
  
  Resharding: move specific slot ranges between shards.
  Explicit, auditable, controllable (vs. implicit ring positions).
```

**Vitess** (MySQL sharding) uses a similar approach: a configurable mapping from key ranges to shards, stored in a topology service (etcd). Resharding moves specific key ranges with online data copy.

### Online Resharding Procedure

```
  1. Add new shard (empty)
  2. Start copying data for reassigned keys (background, non-blocking)
  3. Dual-write: new writes go to both old and new shard
  4. Catch up: replay writes that happened during copy
  5. Cutover: update routing to point reassigned keys to new shard
  6. Cleanup: remove copied data from old shard
  
  Zero downtime if done correctly. Tools: Vitess (MySQL), Citus (PostgreSQL).
```

---

## Failure Story

A social media company used modulo sharding (`user_id % 8`). At 8 shards, they hit capacity. Adding shard 9 required migrating ~89% of users (7/8 of data). The migration took 3 days. During migration, some users experienced stale data (reads from old shard while data was on new shard). 12 users reported "lost" posts.

After migration, they switched to consistent hashing with virtual nodes. The next expansion (9 → 12 shards) moved only ~25% of data and completed in 4 hours with zero user-visible issues.

---

## Revision Box

- `hash(key) % N` reshuffles ~(N-1)/N of data when N changes — catastrophic for sharding
- **Consistent hashing**: ring-based, adding a shard moves only ~1/N of data
- **Virtual nodes** (100-200 per shard): ensure even distribution and support weighted shards
- **Slot-based** (Redis Cluster, Vitess): explicit slot-to-shard mapping for fine control
- **Online resharding**: copy → dual-write → cutover → cleanup (zero downtime)
- Production tools: Vitess (MySQL), Citus (PostgreSQL), Redis Cluster
- Always plan for resharding from day one — choose a sharding scheme that supports growth

---

## Connections

You have shards distributed across servers. But how do services find those shards? How does a new service instance discover which databases, caches, and other services exist? This is **service discovery**.

**Next: [Service Discovery →](ch06-service-discovery.md)**
