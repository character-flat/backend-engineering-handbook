# Chapter 5: TTL, Jitter, and Soft Expiration

---

**Volume:** III — Caching
**Reviewed On:** July 2026

---

## Problem Statement

You cache all 5,000 exam question sets at application startup with TTL = 3600 seconds. One hour later, all 5,000 expire simultaneously. 5,000 cache misses hit the database in the same second.

Or: a batch job runs every hour and populates cache entries for 100,000 products. All 100,000 entries have the same TTL. One hour later, they all expire together.

This is a **synchronized expiration** problem. The fix is simple: **jitter**.

---

## Internal Mechanism

### TTL Jitter

Add randomness to TTL values so entries expire at different times:

```python
import random

base_ttl = 3600  # 1 hour
jitter = random.randint(0, 600)  # 0 to 10 minutes random
redis.setex(key, base_ttl + jitter, value)

# Entries expire between 3600s and 4200s (spread over 10 minutes)
# Instead of 5000 simultaneous expirations, ~8 per second over 10 minutes
```

**Rule of thumb:** Jitter should be 10-20% of the base TTL. A 1-hour TTL gets 6-12 minutes of jitter.

### Soft Expiration (Logical TTL)

Instead of relying on Redis TTL (hard expiration), store the expiration timestamp in the value itself:

```python
def cache_set(key, value, soft_ttl=3600, hard_ttl=7200):
    payload = {
        "data": value,
        "expires_at": time.now() + soft_ttl  # logical expiration
    }
    redis.setex(key, hard_ttl, serialize(payload))  # hard TTL is longer

def cache_get(key, refresh_fn):
    raw = redis.get(key)
    if not raw:
        return None  # hard miss
    
    payload = deserialize(raw)
    
    if time.now() > payload["expires_at"]:
        # Soft-expired: still usable, but should refresh
        async_refresh(key, refresh_fn)  # background refresh
        return payload["data"]  # return stale (still valid for user)
    
    return payload["data"]  # fresh
```

**Soft expiration** lets you serve stale data for a brief window while refreshing in the background. The hard TTL (longer) ensures eventual cleanup even if background refresh fails. This is the "stale-while-revalidate" concept from Chapter 4, implemented via logical timestamps.

### Sliding Window TTL

For frequently accessed keys, reset the TTL on every read:

```python
def get_with_sliding_ttl(key, ttl=3600):
    value = redis.get(key)
    if value:
        redis.expire(key, ttl)  # reset TTL on access
    return value
```

Hot keys never expire (because they're accessed frequently enough to reset TTL). Cold keys naturally expire. This optimizes memory usage: cache contains only actively-used data.

**Warning:** Sliding TTL means stale data can persist indefinitely for hot keys. Only use this when you have active invalidation in place.

---

## Production Example

**E-Commerce: Product Catalog with Jittered TTL**

```python
def cache_product(product_id, data):
    base_ttl = 1800  # 30 minutes
    jitter = random.randint(0, 300)  # 0-5 minute jitter
    redis.setex(f"product:{product_id}", base_ttl + jitter, serialize(data))

# Batch warm-up of 100,000 products
for product in all_products:
    cache_product(product.id, product.data)
# Expirations spread over 5 minutes instead of all at once
```

---

## Revision Box

- **Jitter**: add random variance to TTL (10-20% of base) to prevent synchronized expiration
- **Soft expiration**: logical TTL in the value; serve stale while refreshing in background
- **Hard TTL** > soft TTL: hard TTL is the safety net; soft TTL triggers refresh
- **Sliding TTL**: reset TTL on access — hot keys never expire, cold keys clean themselves
- Jitter is critical for batch-populated caches (all entries created at same time)
- Connects to **exponential backoff jitter** (Volume II, Ch 11) — same principle, different domain

---

## Connections

We've solved expiration timing. But what about the first request after a system starts? The cache is completely empty — **cold**. Every request is a miss. And what about requests for data that doesn't exist? A query for user_id=99999999 that returns nothing — we cache nothing, so it always hits the database.

These are **cache warming** and **cache penetration**.

**Next: [Cache Warming and Penetration →](ch06-warming-penetration.md)**
