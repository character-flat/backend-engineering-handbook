# Volume III: Caching

**Goal:** Scale reads while preserving acceptable correctness.

---

## Why This Volume Comes Third

Volume II ended with resilience patterns. Your distributed system can survive failures. But it is slow. Every read goes to the database. The database handles 10,000 read queries per second. You need 100,000. Adding read replicas helps (Volume I, Ch 14), but replication lag creates consistency problems (Volume II, Ch 1).

Caching is the most impactful optimization for read-heavy systems. A well-designed cache reduces database load by 90-99% and cuts read latency from milliseconds to microseconds.

But caching introduces **controlled inconsistency**. You deliberately serve stale data in exchange for speed. The art is knowing when staleness is acceptable, when it is not, and how to minimize the window of inconsistency.

---

## Chapters

| # | Chapter | Key Concepts |
|---|---------|-------------|
| 1 | [Cache Aside Pattern](ch01-cache-aside.md) | Read path, cache miss, write-through relationship |
| 2 | [Cache Invalidation](ch02-cache-invalidation.md) | The two hard things, event-driven invalidation, TTL |
| 3 | [Cache Invalidation Races](ch03-invalidation-races.md) | Concurrent writes, stale sets, delete-vs-set |
| 4 | [Cache Stampede](ch04-cache-stampede.md) | Thundering herd, request coalescing, locking |
| 5 | [TTL, Jitter, and Soft Expiration](ch05-ttl-jitter.md) | Distributed expiry, probabilistic early recomputation |
| 6 | [Cache Warming and Penetration](ch06-warming-penetration.md) | Cold start, null object pattern, bloom filters |
| 7 | [Cache Breakdown and Avalanche](ch07-breakdown-avalanche.md) | Hot key expiry, cascading failure |
| 8 | [Read/Write Through and Write Behind](ch08-read-write-through.md) | Cache as system of record, async writeback |
| 9 | [Redis in Production](ch09-redis-cluster.md) | Data structures, eviction, persistence, Sentinel, Cluster, hot keys, when NOT to use Redis |
| 10 | [Distributed Cache Consistency](ch10-cache-consistency.md) | Cache + DB consistency patterns, lease-based |
| 11 | [Consistent Hashing](ch11-consistent-hashing.md) | Ring-based distribution, virtual nodes, rebalancing |
| 12 | [Bloom Filters & Probabilistic Data Structures](ch12-bloom-filters.md) | Bloom filters, HyperLogLog, Count-Min Sketch, cache penetration |

---

## The Thread

**Why cache?** (Ch 1) → **How to keep it fresh?** (Ch 2-3) → **What breaks under load?** (Ch 4-7) → **Alternative strategies?** (Ch 8) → **How to scale the cache itself?** (Ch 9, 11) → **How to maintain correctness?** (Ch 10) → **How to filter at scale without storing everything?** (Ch 12)

---

## Prerequisites

- Volume I (database reads, indexes, buffer pool)
- Volume II, Ch 1-2 (consistency models, CAP tradeoffs)
- Volume II, Ch 11-12 (circuit breakers, load shedding — cache failures cause these)

---

## Primary References

- [Redis 8.8 Documentation](https://redis.io/docs/latest/)
- Nishtala et al. (2013). "Scaling Memcache at Facebook." NSDI.
- [Amazon ElastiCache Best Practices](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/BestPractices.html)
- *Designing Data-Intensive Applications*, Chapter 5 (Replication) concepts applied to caching

---

## Version Information

| Technology | Latest Stable | Common in Production |
|------------|--------------|---------------------|
| Redis | 8.8.0 (May 2026) | 7.x, 8.x |
| Redis Cluster | Built-in since 3.0 | 7.x cluster, 8.x cluster |
| Memcached | 1.6.x | 1.6.x |
| Valkey | 8.x (Redis fork) | Growing adoption |
