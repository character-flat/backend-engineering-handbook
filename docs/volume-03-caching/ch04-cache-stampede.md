# Chapter 4: Cache Stampede

---

**Volume:** III — Caching
**Reviewed On:** July 2026
**Primary References:**
- Vattani et al. (2015). "Optimal Probabilistic Cache Stampede Prevention." VLDB.
- Nishtala et al. (2013). "Scaling Memcache at Facebook." NSDI.

---

## Problem Statement

Your exam platform caches the question list for exam 1042. The cache entry expires. At that exact moment, 1000 students' browsers are requesting the question list. All 1000 requests hit a cache miss simultaneously. All 1000 query the database with the same query. The database handles 1000 concurrent identical queries — each taking 15ms and consuming resources.

This is the **cache stampede** (also called thundering herd or dog pile). One expired key causes a sudden N× amplification of database load.

For a single key, this might be survivable. For 100 hot keys expiring near each other, it brings the database down.

---

## Internal Mechanism

### Why It Happens

```
  Time: ─────[TTL expires]──────────────────────────────→
  
  Before expiry: All requests served from cache (0ms DB load)
  At expiry:     1000 requests arrive, all miss cache
                 1000 identical DB queries execute simultaneously
                 DB CPU spikes from 10% to 100%
  After first response: 1 request populates cache, 999 queries were unnecessary
```

The fundamental issue: between cache expiry and cache repopulation, there is a window where N readers independently decide to rebuild the cache. Only one of those rebuilds is useful; the other N-1 are wasted work.

### Solution 1: Locking (Mutex)

Only ONE request rebuilds the cache. Others wait.

```python
def get_with_lock(cache_key, build_fn, ttl=3600, lock_ttl=10):
    # Try cache first
    value = redis.get(cache_key)
    if value:
        return deserialize(value)
    
    # Cache miss — try to acquire lock
    lock_key = f"lock:{cache_key}"
    acquired = redis.set(lock_key, "1", nx=True, ex=lock_ttl)
    
    if acquired:
        # I won the lock — rebuild cache
        try:
            value = build_fn()
            redis.setex(cache_key, ttl, serialize(value))
            return value
        finally:
            redis.delete(lock_key)
    else:
        # Someone else is rebuilding — wait and retry
        time.sleep(0.1)
        return get_with_lock(cache_key, build_fn, ttl, lock_ttl)
```

**Pros:** Only 1 DB query per miss event. Minimal wasted work.
**Cons:** Adds latency for waiting requests. Lock can get stuck if holder crashes (mitigated by lock TTL). Retry logic adds complexity.

### Solution 2: Request Coalescing (Single-Flight)

Multiple concurrent requests for the same key are merged into a single database call. All callers receive the same result.

```python
# Go: singleflight pattern (also implementable in other languages)
import threading
from concurrent.futures import Future

class SingleFlight:
    def __init__(self):
        self._in_flight = {}
        self._lock = threading.Lock()
    
    def do(self, key, fn):
        with self._lock:
            if key in self._in_flight:
                return self._in_flight[key].result()  # wait for existing
            
            future = Future()
            self._in_flight[key] = future
        
        try:
            result = fn()
            future.set_result(result)
            return result
        finally:
            with self._lock:
                del self._in_flight[key]
```

**Pros:** Zero wasted DB queries. Transparent to callers.
**Cons:** All concurrent requests share the latency of the one DB call. Implementation complexity.

### Solution 3: Probabilistic Early Recomputation (XFetch)

Recompute the cache BEFORE it expires. Each request has a probability of triggering early recomputation that increases as the TTL approaches expiry:

```python
import random, math

def xfetch(cache_key, build_fn, ttl=3600, beta=1.0):
    value, expiry_time = redis.get_with_ttl(cache_key)
    
    if value is None:
        # Hard miss — must recompute
        value = build_fn()
        redis.setex(cache_key, ttl, value)
        return value
    
    # Probabilistic early recompute
    remaining_ttl = expiry_time - time.now()
    # As remaining_ttl approaches 0, probability of recompute approaches 1
    # delta = time to recompute (estimated)
    delta = 0.5  # estimated recompute time in seconds
    
    if remaining_ttl - delta * beta * math.log(random.random()) <= 0:
        # Trigger early recompute (in background)
        value = build_fn()
        redis.setex(cache_key, ttl, value)
    
    return value
```

**Pros:** No lock contention. No waiting. Stampede eliminated probabilistically.
**Cons:** Slightly higher recompute rate (some unnecessary early refreshes). Math is harder to tune.

### Solution 4: Stale-While-Revalidate

Serve the stale value while asynchronously refreshing in the background:

```python
def get_stale_while_revalidate(cache_key, build_fn, ttl=3600, stale_ttl=60):
    value = redis.get(cache_key)
    real_ttl = redis.ttl(cache_key)
    
    if value is None:
        # Hard miss — synchronous rebuild (use locking)
        return rebuild_with_lock(cache_key, build_fn, ttl)
    
    if real_ttl < stale_ttl:
        # TTL is low — refresh in background, serve stale
        async_refresh(cache_key, build_fn, ttl)
    
    return value  # Always return immediately (possibly stale)
```

**Pros:** Zero-latency reads (always returns immediately). Background refresh prevents stampede.
**Cons:** Serves briefly stale data during refresh window. Requires background refresh infrastructure.

---

## Production Example

**Examination Platform: Redis Lock + Stale-While-Revalidate**

During a live exam, 50,000 students hit the question list cache. The production implementation:

```python
def get_exam_questions(exam_id):
    key = f"exam:{exam_id}:questions"
    stale_key = f"exam:{exam_id}:questions:stale"
    
    # Primary cache
    value = redis.get(key)
    if value:
        return deserialize(value)
    
    # Serve stale while rebuilding
    stale_value = redis.get(stale_key)
    
    # Try to be the one rebuilder
    lock_key = f"lock:{key}"
    if redis.set(lock_key, "1", nx=True, ex=5):
        try:
            fresh = db.query_questions(exam_id)
            redis.setex(key, 3600, serialize(fresh))
            redis.setex(stale_key, 7200, serialize(fresh))  # stale backup
            return fresh
        finally:
            redis.delete(lock_key)
    
    # Someone else is rebuilding — return stale if available
    if stale_value:
        return deserialize(stale_value)
    
    # No stale value — wait for rebuild (rare: first-ever load)
    time.sleep(0.2)
    return get_exam_questions(exam_id)  # retry
```

---

## Failure Story

A Redis node crashed and restarted with an empty cache. 10 million keys were cold simultaneously. Every request triggered a cache miss. The database received 50,000 queries/sec (from its normal 500/sec). The database collapsed. Application retried. Database stayed down.

This was not a stampede on one key — it was a **cache avalanche** (all keys cold simultaneously). We cover this in Chapter 7.

The team's post-mortem fix for stampede specifically:
1. Single-flight (request coalescing) in the application layer
2. Circuit breaker on the database (Volume II, Ch 11) — fail fast when DB is overloaded
3. Pre-warming the cache after Redis restart (Chapter 6)

---

## Revision Box

- **Stampede**: N readers simultaneously miss on the same key → N database queries
- **Locking/Mutex**: only one request rebuilds; others wait (simple, adds latency)
- **Request coalescing (single-flight)**: merge concurrent requests for same key into one DB call
- **Probabilistic early recomputation (XFetch)**: refresh before expiry with increasing probability
- **Stale-while-revalidate**: serve old value immediately, refresh in background
- In production, combine: single-flight + stale backup + short lock TTL
- Stampede prevention is critical for **hot keys** (keys accessed thousands of times/second)

---

## Connections

Stampede prevention handles the load spike when a single key expires. But we've been setting TTLs without thinking about what happens when thousands of keys have the same TTL and expire simultaneously. And what about "soft" expiration — treating TTL as a suggestion rather than a hard deadline?

**Next: [TTL, Jitter, and Soft Expiration →](ch05-ttl-jitter.md)**
