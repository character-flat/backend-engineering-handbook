# Chapter 6: Cache Warming and Penetration

---

**Volume:** III — Caching
**Reviewed On:** July 2026

---

## Problem Statement

**Cold start:** Your Redis instance restarts. The cache is empty. 100% of requests are cache misses. The database receives full production traffic. If it cannot handle the load, you have an outage.

**Cache penetration:** An attacker sends requests for user IDs that do not exist (user_id=-1, user_id=99999999). These always miss the cache (nothing to cache) and always hit the database. The attacker effectively bypasses your cache.

---

## Internal Mechanism

### Cache Warming

Pre-populate the cache before it receives traffic:

```python
def warm_cache():
    """Run before routing traffic to this instance."""
    # Load hot keys from a manifest (or from the previous dump)
    hot_exams = db.query("SELECT id FROM exams WHERE status = 'ACTIVE'")
    for exam in hot_exams:
        questions = db.query_questions(exam.id)
        redis.setex(f"exam:{exam.id}:questions", 3600 + random.randint(0, 300), 
                    serialize(questions))
    
    print(f"Warmed {len(hot_exams)} exam caches")
```

**Strategies:**
1. **Pre-deploy warming:** Script runs before traffic shifts to new cache instance
2. **Shadow traffic:** New instance receives mirrored traffic (read-only) to warm up
3. **Redis RDB persistence:** Redis dumps data to disk; on restart, loads from dump (fast)
4. **Buffer pool dump (from Vol I):** InnoDB's concept applied to caching — save the key list, reload on start

### Cache Penetration Prevention

**1. Null Object Caching:** Cache the "not found" result.

```python
def get_user(user_id):
    key = f"user:{user_id}"
    cached = redis.get(key)
    
    if cached == "__NULL__":
        return None  # Known non-existent
    if cached:
        return deserialize(cached)
    
    user = db.query_user(user_id)
    if user is None:
        redis.setex(key, 300, "__NULL__")  # Cache the absence (short TTL)
        return None
    
    redis.setex(key, 3600, serialize(user))
    return user
```

**Short TTL for null entries** (5 minutes, not 1 hour) — in case the user is created later.

**2. Bloom Filter:** A probabilistic data structure that can tell you "definitely not in set" or "maybe in set."

```python
# On startup: populate bloom filter with all valid user IDs
bloom = BloomFilter(capacity=10_000_000, error_rate=0.01)
for user_id in db.query_all_user_ids():
    bloom.add(user_id)

def get_user(user_id):
    if not bloom.check(user_id):
        return None  # Definitely not in DB — don't even check cache/DB
    
    # Might exist — check cache, then DB
    return cache_aside_get(f"user:{user_id}", lambda: db.query_user(user_id))
```

Bloom filter rejects invalid keys in O(1) with zero database load. False positive rate ~1% means 1% of invalid keys slip through to the database — acceptable.

**3. Rate limiting by pattern:** If requests for non-existent keys come from the same source, rate-limit that source.

---

## Production Example

**Examination Platform: Warming on Exam Start**

5 minutes before exam start, a warm-up job pre-populates:
- All question data for the exam
- Student authentication tokens
- Exam configuration (time limits, allowed browsers)

Students connect at exam start time and hit a warm cache. Zero cold-start penalty.

---

## Revision Box

- **Cache warming**: pre-populate before traffic arrives (script, shadow traffic, RDB load)
- **Cache penetration**: requests for non-existent data bypass cache → hits DB every time
- **Null object caching**: cache the "not found" result with a short TTL (5 min)
- **Bloom filter**: O(1) rejection of definitely-invalid keys before cache/DB lookup
- Combine: bloom filter (fast reject) + null caching (catch false positives)
- Warming is critical after Redis restart, deploy, or scaling events

---

## Connections

We've handled single-key expiration (stampede), batch expiration (jitter), and non-existent keys (penetration). But what about a single extremely popular key that expires — a **hot key** — while the cache itself is healthy? And what about the catastrophic scenario where the ENTIRE cache fails?

These are **cache breakdown** (hot key expires) and **cache avalanche** (cache service fails), respectively.

**Next: [Cache Breakdown and Avalanche →](ch07-breakdown-avalanche.md)**
