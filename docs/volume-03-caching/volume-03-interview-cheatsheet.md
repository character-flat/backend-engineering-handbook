# Volume III: Interview Cheat Sheet

Use this 5 minutes before walking into a caching interview.

---

## The One-Liner Answers

| Question | Answer |
|----------|--------|
| Cache-aside pattern? | App checks cache → miss → read DB → write to cache → return. App owns the logic. |
| Cache invalidation approaches? | TTL (simplest), event-driven (pub/sub), write-through (sync), manual purge (last resort). |
| What is a cache stampede? | Cache expires → thousands of concurrent requests all hit DB simultaneously. |
| How to prevent stampede? | Locking (single-flight), probabilistic early expiration, pre-warming before TTL. |
| Cache vs buffer? | Cache: speed up repeated access. Buffer: bridge speed mismatch between producer/consumer. |
| Write-through vs write-behind? | Through: sync write to cache + DB (consistent). Behind: async DB write (faster, risk of loss). |
| What is cache penetration? | Requests for non-existent keys always miss cache and hit DB. Fix: bloom filter or cache nulls. |
| What is cache avalanche? | Many keys expire simultaneously → sudden DB surge. Fix: jittered TTL. |
| Consistent hashing? | Hash ring with virtual nodes. Adding/removing node moves only ~1/N keys. |
| Redis persistence? | RDB (periodic snapshots, fast restart) + AOF (append every write, durable). Use both. |
| Redis Sentinel vs Cluster? | Sentinel: HA for single dataset (failover). Cluster: HA + horizontal sharding (16384 hash slots). |
| Eviction policy? | `allkeys-lfu` for pure cache. `volatile-lru` for mixed. Never `noeviction` for cache workloads. |
| Bloom filter? | Probabilistic set membership: "definitely not" or "probably yes." ~10 bits/element, 1% FP, 50× smaller than hash set. |

---

## Cache Pattern Decision Tree

```
Read-heavy, app-controlled?          → Cache-Aside
Need strong consistency?             → Write-Through (+ Read-Through)
Need maximum write throughput?       → Write-Behind (accept async risk)
Need to cache DB queries directly?   → Read-Through (cache owns fetch)
```

---

## Redis Data Structures Quick Reference

```
STRING   → counters, session tokens, simple cache
HASH     → user profiles, config objects (field-level access)
LIST     → recent items, queues (LPUSH/RPOP)
SET      → tags, unique visitors, set operations
ZSET     → leaderboards, priority queues, time-series (score = timestamp)
STREAM   → event log, message queue (consumer groups)
HyperLogLog → cardinality estimation (~0.81% error, 12KB fixed)
```

---

## Cache Consistency Formula

```
Invalidation Race:
  Thread A: write DB (v2) → delete cache
  Thread B: read cache MISS → read DB (v1, before A's write) → set cache (v1)
  Result: cache has stale v1

Fix: delayed double-delete
  1. Write DB
  2. Delete cache
  3. Sleep 500ms
  4. Delete cache again
  (Or: CDC/Debezium event-driven invalidation)
```

---

## Production Redis Settings

```
maxmemory           = 70-80% of available RAM (leave room for fork)
maxmemory-policy    = allkeys-lru (pure cache) or volatile-lru (mixed)
save                = "900 1 300 10 60 10000" (RDB snapshots)
appendonly          = yes (AOF for durability)
appendfsync         = everysec (balance durability vs performance)
cluster-enabled     = yes (for sharding)
```

---

## Principal-Level Keywords

- **Probabilistic early expiration** (not just "refresh before TTL")
- **Single-flight / request coalescing** (not just "locking")
- **Cache penetration + bloom filter** (not just "cache miss")
- **Delayed double-delete** (not just "invalidate cache")
- **Hash slot migration** (not just "Redis Cluster")
- **Redo log fork penalty** (not just "RDB snapshots")
- **Hot key sharding** (not just "Redis slow")

---

## Common Traps

**Trap:** "Cache-aside is always the best pattern."
**Answer:** Only for read-heavy, eventually-consistent workloads. Write-through is better when you need strong consistency. Write-behind for write-heavy with async tolerance.

**Trap:** "Just set a long TTL for performance."
**Answer:** Long TTL = long staleness window. Use soft expiration: serve stale while refreshing in background. Or event-driven invalidation for critical data.

**Trap:** "Redis is just a cache."
**Answer:** Redis is a data structure server. It handles pub/sub, rate limiting (sorted sets), leaderboards, session storage, distributed locks (Redlock), and stream processing.

**Trap:** "Redis Cluster handles everything automatically."
**Answer:** Multi-key operations must be on the same hash slot (use `{hash_tag}`). MGET across slots fails. Lua scripts are single-slot only. Plan your key design.
