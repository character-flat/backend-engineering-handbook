# Chapter 7: Cache Breakdown and Avalanche

---

**Volume:** III — Caching
**Reviewed On:** July 2026

---

## Problem Statement

**Cache Breakdown:** Your homepage shows a trending video. 500,000 users are requesting that video's metadata every second. The cache key expires. 500,000 simultaneous misses. The database is obliterated. This is a stampede (Chapter 4) on a **hot key** — orders of magnitude worse because of the key's popularity.

**Cache Avalanche:** Your Redis cluster fails (network partition, OOM kill, misconfiguration). 100% of traffic becomes cache misses. The database was sized for 1% of traffic (the cache miss rate). It receives 100× its capacity and crashes. The entire system is down.

---

## Internal Mechanism

### Cache Breakdown: Hot Key Expiration

A hot key is accessed 10,000-1,000,000 times per second. When it expires:

- Stampede solutions from Ch 4 apply but are more critical
- Even 1 second of database exposure can trigger overload

**Solution: Never-expire hot keys with background refresh.**

```python
HOT_KEYS = {"trending_video:1", "homepage:featured", "global:config"}

def get_hot_key(key, refresh_fn, ttl=300):
    value = redis.get(key)
    if value:
        return deserialize(value)
    
    # If somehow missed (shouldn't happen for hot keys)
    return rebuild_with_lock(key, refresh_fn, ttl)

# Background refresher (runs every 60s)
async def refresh_hot_keys():
    for key in HOT_KEYS:
        fresh = build_fn_for(key)()
        redis.setex(key, 300, serialize(fresh))
```

Hot keys are refreshed **proactively in the background** before they expire. They should never experience a cache miss in normal operation. TTL exists only as a safety net.

### Cache Avalanche: Total Cache Failure

When the entire cache layer fails:

```
  Normal:     Client → Cache (99% hit) → DB (1% traffic)
  Avalanche:  Client → Cache (DEAD) → DB (100% traffic) → DB CRASHES
```

**Prevention strategies:**

**1. Cache high availability (Redis Cluster / Sentinel):**
- Redis Sentinel: automatic failover (primary → replica promotion)
- Redis Cluster: data distributed across multiple shards; one shard failure ≠ total failure
- Multi-AZ deployment: survive availability zone failures

**2. Local (L1) cache + Remote (L2) cache:**

```
  Client → L1 (in-process, Caffeine/Guava) → L2 (Redis) → Database
  
  If Redis dies:
  Client → L1 (serves from in-process cache) → Database (only for L1 misses)
  
  L1 has limited capacity but survives Redis failure
```

**3. Circuit breaker on database (from Vol II, Ch 11):**

When database load exceeds threshold, reject requests with degraded response:
- Serve stale data from backup store
- Return default/fallback values
- Show "temporarily unavailable" for non-critical features

**4. Rate limiting database access:**

```python
# Semaphore limiting concurrent DB calls
db_semaphore = Semaphore(100)  # max 100 concurrent DB queries

def get_from_db_protected(query_fn):
    if not db_semaphore.acquire(timeout=1.0):
        raise ServiceDegradedError("Database at capacity")
    try:
        return query_fn()
    finally:
        db_semaphore.release()
```

---

## Production Example

**Video Platform: Multi-Layer Cache for Trending Content**

```
  Request for trending video metadata (500K req/s)
  
  Layer 1: CDN edge cache (5s TTL) — absorbs 80%
  Layer 2: Application in-memory (Caffeine, 30s TTL) — absorbs 95% of remaining
  Layer 3: Redis Cluster (5min TTL) — absorbs 99% of remaining
  Layer 4: Database — <50 req/s actual load
  
  If Redis fails: L1 + L2 still absorb 99%+
  If CDN + Redis fail: L2 alone absorbs 95%
  If everything fails: DB receives ~25K req/s → circuit breaker → degraded mode
```

---

## Failure Story

A gaming company ran Redis on a single node (no Sentinel, no Cluster). An OOM killed the Redis process. Instantly:
- 50,000 req/s hit the database (from 500 req/s normally)
- Database CPU spiked to 100%
- Connection pool exhausted in 2 seconds
- Application servers returned 500 errors to all users
- Auto-scaling kicked in (wrong response — more app servers = more DB connections)
- Database crashed from connection exhaustion
- Total outage: 25 minutes

**Recovery sequence:** Redis restarted (empty). Cache warming script ran (3 minutes). During warming, database was behind a circuit breaker that served 503s. After warming completed, traffic gradually shifted back.

**Post-mortem fixes:**
1. Redis Sentinel with 3 nodes (automatic failover in <30s)
2. In-process L1 cache (survives Redis failure for 60s)
3. Circuit breaker with fallback to stale data
4. Database connection limits per application instance
5. Load shedding: under avalanche, shed non-critical traffic first

---

## Revision Box

- **Cache Breakdown**: hot key expires → massive stampede on one key
  - Fix: background refresh for hot keys, never let them expire naturally
- **Cache Avalanche**: entire cache fails → 100% DB traffic → cascade failure
  - Fix: HA cache (Sentinel/Cluster), multi-layer caching (L1 in-process + L2 remote), circuit breaker
- Hot keys should be **refreshed proactively**, never expire naturally
- **Multi-layer caching** (CDN → in-memory → Redis → DB) provides redundancy
- Circuit breaker on database prevents cascade when cache fails
- Always plan for "what if the cache disappears?" — your DB must survive briefly

---

## Connections

So far we've focused on Cache Aside — where the application manages cache reads and writes independently. But there are alternative patterns where the cache itself is the primary interface: **Read Through**, **Write Through**, and **Write Behind (Write Back)**. These shift responsibility from the application to the cache layer.

**Next: [Read/Write Through and Write Behind →](ch08-read-write-through.md)**
