# Volume III: 30-Minute Revision

---

## Cache Aside (Ch 1)
- Read: check cache → miss → query DB → populate cache with TTL
- Write: update DB → DELETE cache (not SET — avoids race conditions)
- Always set TTL (safety net for failed invalidation)
- Cache only data with high read-to-write ratio

## Cache Invalidation (Ch 2)
- **TTL**: passive, bounds staleness. **Active**: immediate, requires write-path awareness.
- **Event-driven (CDC)**: Debezium captures binlog → Kafka → invalidation consumer
- **Best practice**: active invalidation + TTL (belt and suspenders)
- Invalidate AFTER DB commit. One write may require multiple cache deletes.

## Invalidation Races (Ch 3)
- **Stale set race**: reader SET(old) arrives after writer DELETE → stale data persists
- **Facebook leases**: token on miss, revoked on delete, stale SET rejected
- **Double-delete**: delete immediately + delete again after 1s (catches in-flight reads)
- DELETE on write > SET on write (DELETE immune to reordering)
- After invalidation, first cache fill should read from PRIMARY (not replica)

## Cache Stampede (Ch 4)
- N readers miss simultaneously on same key → N DB queries
- **Locking/Mutex**: one rebuilder, others wait
- **Single-flight (request coalescing)**: merge concurrent requests into one DB call
- **XFetch (probabilistic early recompute)**: refresh before expiry with increasing probability
- **Stale-while-revalidate**: serve old value, refresh in background

## TTL, Jitter, Soft Expiration (Ch 5)
- **Jitter**: add random variance (10-20% of base TTL) to prevent synchronized expiration
- **Soft expiration**: logical TTL in value; serve stale while refreshing in background
- **Sliding TTL**: reset TTL on access (hot keys never expire; needs active invalidation)

## Cache Warming and Penetration (Ch 6)
- **Warming**: pre-populate before traffic (startup script, shadow traffic, RDB load)
- **Penetration**: requests for non-existent keys always miss cache
- **Null object caching**: cache "not found" with short TTL (5 min)
- **Bloom filter**: O(1) rejection of definitely-invalid keys

## Cache Breakdown and Avalanche (Ch 7)
- **Breakdown**: hot key expires → massive stampede. Fix: never let hot keys expire naturally (background refresh)
- **Avalanche**: entire cache fails → 100% DB traffic → cascade
- Fix: Redis HA (Sentinel/Cluster), multi-layer (L1 in-memory + L2 Redis), circuit breaker on DB

## Read/Write Through & Write Behind (Ch 8)
- **Read Through**: cache auto-loads from DB on miss
- **Write Through**: cache writes to DB synchronously (always consistent, slower)
- **Write Behind**: cache writes to DB asynchronously (fast, risk of data loss)
- Cache Aside is most common; Write Behind for high-write non-critical data

## Redis in Production (Ch 9)
- **Data structures**: String, Hash, List, Set, Sorted Set, HyperLogLog, Stream, GEO, Bitmap
- **Eviction policies**: `allkeys-lfu` (pure cache), `volatile-lru` (mixed), NEVER `noeviction` for cache
- **Persistence**: RDB (snapshots, fast load, data gap), AOF (append log, ~1s loss), Hybrid (both — default)
- **Sentinel**: automatic failover for single-shard; 3 sentinels, quorum detection, 5-30s failover
- **Cluster**: 16,384 hash slots across masters. `CRC16(key) mod 16384`
- **Hash tags** `{tag}` force keys to same slot
- **Hot key** mitigation: key replication (N copies), L1 in-memory cache, read from replicas
- Sentinel for <100GB (single shard). Cluster for >100GB (horizontal).
- Failover: Sentinel ~5-30s, Cluster ~1-2s
- **When NOT to use**: primary DB for critical data, data > RAM, complex queries, strong consistency

## Distributed Cache Consistency (Ch 10)
- Cache + replica = replica lag makes stale data persist in cache
- **Fill from primary after write**: "recent_write" marker routes misses to primary
- **Leases**: prevent stale SETs by revoking tokens on invalidation
- Critical data: populate cache **in the write path** (bypass replica lag entirely)

## Consistent Hashing (Ch 11)
- `hash mod N` remaps ~80% of keys when N changes → catastrophic
- **Consistent hashing**: ring-based, adding server remaps ~1/N keys only
- **Virtual nodes**: 100-200 per server for even distribution and weighted assignment
- Used by: Memcached clients, DynamoDB, CDNs

## Bloom Filters & Probabilistic Data Structures (Ch 12)
- **Bloom filter**: bit array + k hash functions. "Definitely NOT in set" or "probably in set."
- **No false negatives**, ~1% false positives. ~10 bits/element for 1% FP rate.
- 1B items: hash set = 64 GB, Bloom filter = 1.2 GB — **50× smaller**.
- Use cases: cache penetration prevention, web crawler dedup, LSM-tree disk read avoidance.
- **Cannot delete** from standard Bloom filter → use counting Bloom filter or Cuckoo filter.
- **HyperLogLog**: count distinct elements (~0.81% error, 12 KB fixed). Redis `PFADD`/`PFCOUNT`.
- **Count-Min Sketch**: estimate frequency of elements. Top-K heavy hitters.

---

## Key Numbers

| Metric | Value |
|--------|-------|
| Cache hit ratio target | > 95% (ideally > 99%) |
| DB load reduction with 99% hit rate | 100× |
| Typical Redis GET latency | 0.1-0.5ms |
| Typical DB query latency | 5-50ms |
| Jitter | 10-20% of base TTL |
| Null cache TTL | 5 minutes (short) |
| Hot key threshold | > 10,000 req/s on single key |
| Virtual nodes per server | 100-200 |
