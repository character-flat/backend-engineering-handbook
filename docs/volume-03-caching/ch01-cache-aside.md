# Chapter 1: Cache Aside Pattern

---

**Volume:** III — Caching
**Reviewed On:** July 2026
**Latest Stable Versions:** Redis 8.8.0, Memcached 1.6.x
**Official Documentation:** [Redis Commands](https://redis.io/docs/latest/commands/)
**Primary References:**
- Nishtala et al. (2013). "Scaling Memcache at Facebook." NSDI.

---

## Problem Statement

Your examination platform serves 100,000 concurrent students. Each student's browser loads the question list every time they navigate between questions. The query:

```sql
SELECT q.id, q.text, q.options, q.marks 
FROM questions q 
JOIN exam_questions eq ON q.id = eq.question_id 
WHERE eq.exam_id = 1042 
ORDER BY eq.sequence;
```

This query takes 5ms with a warm buffer pool. At 100,000 students × 1 request every 3 seconds = 33,000 queries/sec. The database can handle 10,000 queries/sec. You are 3.3× over capacity.

The question list does not change during the exam. Every student sees the same data. You are making 33,000 identical queries per second for data that changes at most once per hour.

This is the textbook use case for caching: **read-heavy, rarely-changing data served to many clients**.

---

## Internal Mechanism

### Cache Aside (Lazy Loading)

The most common caching pattern. The application manages both the cache and the database:

```
  READ PATH:
  
  Client → Application
                │
                ├── 1. GET from cache
                │       │
                │       ├── HIT → return cached value
                │       │
                │       └── MISS → 2. Query database
                │                       │
                │                       └── 3. SET cache (with TTL)
                │                            │
                │                            └── return value to client
  
  WRITE PATH:
  
  Client → Application
                │
                ├── 1. Write to database
                │
                └── 2. DELETE from cache (invalidate)
```

```python
def get_questions(exam_id):
    # Step 1: Check cache
    cache_key = f"exam:{exam_id}:questions"
    cached = redis.get(cache_key)
    if cached:
        return deserialize(cached)
    
    # Step 2: Cache miss — query database
    questions = db.query("SELECT ... WHERE exam_id = ?", exam_id)
    
    # Step 3: Populate cache with TTL
    redis.setex(cache_key, 3600, serialize(questions))  # 1 hour TTL
    
    return questions

def update_question(exam_id, question_id, new_text):
    # Step 1: Update database
    db.execute("UPDATE questions SET text = ? WHERE id = ?", new_text, question_id)
    
    # Step 2: Invalidate cache
    redis.delete(f"exam:{exam_id}:questions")
```

### Why DELETE, Not SET on Write

On write, we **delete** the cache entry rather than updating it. Why?

1. **Simplicity:** The cache value might be a complex derivation (JOIN, aggregation). Recomputing it correctly in the write path is error-prone.
2. **Race conditions:** If two concurrent writes both try to SET the cache, the slower write might overwrite the faster one with stale data. DELETE is always safe — the next read will repopulate correctly.
3. **Lazy population:** Not every write is followed by a read. Why compute a cache value that might never be needed?

We will explore the race conditions in detail in Chapter 3.

### Performance Impact

Before cache:
- 33,000 queries/sec to database
- 5ms per query
- Database at 330% capacity → degraded

After cache (99% hit rate):
- 330 queries/sec to database (cache misses)
- 33,000 cache reads/sec at 0.1ms each
- Database at 3.3% capacity → idle

The database load drops by **100×**. This is why caching is the single most impactful performance optimization for read-heavy systems.

### Cache Key Design

Good cache keys are:
- **Deterministic**: same input → same key
- **Namespaced**: avoid collisions between different data types
- **Versioned**: allow bulk invalidation by changing version

```
  Pattern: {service}:{entity}:{id}:{version}
  
  exam:1042:questions:v1
  user:7891:profile
  product:catalog:electronics:page:1
```

**Anti-pattern:** Embedding query parameters that change order (`?a=1&b=2` vs `?b=2&a=1`). Normalize keys.

---

## Production Example

**DRM Streaming Platform: License Caching**

A streaming platform validates DRM licenses on every play request:

```python
def validate_license(user_id, content_id):
    key = f"license:{user_id}:{content_id}"
    cached = redis.get(key)
    if cached:
        return deserialize(cached)  # 0.1ms
    
    # Expensive: joins licenses, subscriptions, device limits
    license = db.query("""
        SELECT l.*, s.tier, d.count as device_count
        FROM licenses l
        JOIN subscriptions s ON l.user_id = s.user_id
        JOIN (SELECT user_id, COUNT(*) as count FROM devices GROUP BY user_id) d 
             ON l.user_id = d.user_id
        WHERE l.user_id = ? AND l.content_id = ?
    """, user_id, content_id)  # 15ms
    
    redis.setex(key, 300, serialize(license))  # 5 min TTL
    return license
```

Without cache: 15ms × 50,000 req/sec = 750 CPU-seconds/sec (impossible).
With cache (95% hit): 2,500 DB queries/sec = manageable. Latency: P50=0.1ms, P99=15ms (cache misses).

---

## Common Mistakes

**Mistake 1: Caching without TTL.**

A cached value without a TTL lives forever. If the invalidation logic has a bug (and it will), the stale value persists until you manually flush. Always set a TTL as a safety net — even if you actively invalidate.

**Mistake 2: Over-caching (caching everything).**

Caching data that is written more often than read wastes memory and adds invalidation complexity. Cache only data with a high read-to-write ratio.

**Mistake 3: Caching at the wrong granularity.**

Caching an entire user profile when you usually only need the name wastes memory and causes unnecessary invalidation when any profile field changes. Cache at the granularity you read.

**Mistake 4: Ignoring serialization cost.**

Serializing a complex object to store in Redis takes CPU. Deserializing on every cache hit takes CPU. For very high throughput, use efficient formats (MessagePack, Protocol Buffers) not JSON.

---

## Interview Translation

**Question: "Explain the cache-aside pattern."**

**Principal answer:** "Cache-aside places the application in control of both cache and database. On read: check cache first, on miss query database and populate cache with a TTL. On write: update database then delete the cache entry (not update it — to avoid race conditions where a concurrent read between the write and the set would populate the cache with a stale value from the old DB state). The key insight is that deletion is always safe but setting requires careful ordering. TTL provides a safety net: even if invalidation fails, staleness is bounded. The pattern's weakness is the thundering herd on cache miss — if a popular key expires, hundreds of concurrent requests all miss and hit the database simultaneously. That's solved by request coalescing or locking (Chapter 4). The other weakness is the race condition between a write's invalidation and a concurrent read's cache population — which is why Facebook uses leases in their Memcache deployment."

---

## Revision Box

- **Cache Aside**: application checks cache → on miss, queries DB → populates cache with TTL
- On write: update DB first, then **DELETE** cache (not SET) to avoid race conditions
- Always set a **TTL** as a safety net, even with active invalidation
- Cache key design: deterministic, namespaced, versioned
- Cache only data with **high read-to-write ratio**
- Cache hit reduces load by 90-99× for hot data
- Serialization format matters at scale (MessagePack > JSON)
- The pattern's weaknesses: stampede on miss, invalidation races, cold start

---

## Connections

Cache aside works well until you need to update the cache. The moment you write to the database and delete from the cache, a window exists where the cache is empty (or being repopulated with stale data by a concurrent reader). This is the **cache invalidation** problem — and it is one of the two hard things in computer science.

**Next: [Cache Invalidation →](ch02-cache-invalidation.md)**
