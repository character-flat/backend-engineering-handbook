# Chapter 3: Cache Invalidation Races

---

**Volume:** III — Caching
**Reviewed On:** July 2026
**Primary References:**
- Nishtala et al. (2013). "Scaling Memcache at Facebook." NSDI — Section 3.2 (Leases)

---

## Problem Statement

Two things happen nearly simultaneously:

1. A writer updates a question and deletes the cache
2. A reader queries the database and sets the cache

Depending on timing, the cache ends up with **stale data that persists until TTL**:

```
  Time ─────────────────────────────────────────────────────→
  
  Writer:         DB write(v2) ─────── cache DELETE ──────
  Reader:    cache MISS ── DB read(v1) ─────── cache SET(v1)
  
  Timeline:
  t=0: Reader checks cache → MISS
  t=1: Reader queries DB → gets v1 (old value)
  t=2: Writer updates DB to v2
  t=3: Writer deletes cache
  t=4: Reader sets cache to v1 (STALE!)
  
  Cache now contains v1 (stale) until TTL expires.
  The writer's DELETE at t=3 was before the reader's SET at t=4.
```

The invalidation was correct. The timing made it useless. This is the **stale set** race condition.

---

## Internal Mechanism

### The Classic Race: Read-Miss + Write

```
  Reader A                     Writer B
  ────────                     ────────
  GET cache → MISS
  SELECT FROM db → v1
                               UPDATE db → v2
                               DELETE cache
  SET cache → v1 (STALE!)
  
  Cache: v1 (stale until TTL)
  DB: v2 (correct)
```

The reader's SET happens AFTER the writer's DELETE. The cache contains data older than the database.

### Facebook's Solution: Leases

Facebook's Memcache deployment solved this with **leases** — a token returned on cache miss that must be presented when setting the cache:

```
  Reader A                     Cache                    Writer B
  ────────                     ─────                    ────────
  GET "key" → MISS + lease=42
  
                                                        UPDATE db → v2
                                                        DELETE "key"
                                                        (lease 42 is REVOKED)
  
  SELECT db → v1
  SET "key" v1 lease=42 → REJECTED (lease revoked)
  
  Next reader:
  GET "key" → MISS + lease=43
  SELECT db → v2
  SET "key" v2 lease=43 → ACCEPTED ✓
```

When a DELETE occurs, all outstanding leases for that key are revoked. A SET with a revoked lease is rejected. This prevents stale sets.

### Simpler Solution: Short TTL + Delete-Delay

If you cannot implement leases (Redis does not have native lease support), use a practical alternative:

**Delete with a brief delay:**

```python
def update_question(exam_id, question_id, new_text):
    db.update(question_id, new_text)
    # Delete immediately
    redis.delete(f"exam:{exam_id}:questions")
    # Delete AGAIN after 1 second (catches stale sets from in-flight reads)
    schedule_delayed(1.0, redis.delete, f"exam:{exam_id}:questions")
```

The second delete catches any stale SET that happened in the race window. Staleness is bounded to ~1 second.

### Another Race: Write-Write

Two writers update the same entity concurrently:

```
  Writer A (sets price to $10)      Writer B (sets price to $15)
  ─────────────────────────         ────────────────────────────
  UPDATE db → $10                   
                                    UPDATE db → $15
                                    DELETE cache
  DELETE cache
  
  DB: $15 (B won — last write wins)
  Cache: empty (both deleted)
  
  Next read: populates cache with $15 (correct!) ✓
```

With DELETE on write, write-write races are safe. Both writers delete the cache. The next reader gets the latest DB value. This is why DELETE is preferred over SET on writes.

**If we used SET on write instead:**

```
  Writer A: UPDATE db → $10; SET cache → $10
  Writer B: UPDATE db → $15; SET cache → $15
  
  If SET operations arrive in wrong order:
  DB: $15 (B's write was last)
  Cache: $10 (A's SET arrived last!) — STALE
```

SET on write is vulnerable to reordering. DELETE on write is not.

---

## Production Example

**E-Commerce: Price Update Race**

A pricing service updates product prices. Millions of reads per second check cached prices. The race window:

1. Cache miss on product X (popular product, cache just expired via TTL)
2. 1000 concurrent readers all query the database (before the new price is cached)
3. Admin changes the price from $99 to $79 (and invalidates cache)
4. 500 of the 1000 readers haven't SET the cache yet — they set $99

**Result:** Cache has $99 (stale) instead of $79 for up to TTL duration.

**Their fix:** Redis Lua script implementing optimistic locking:

```lua
-- SET only if the key's version matches (or key doesn't exist)
-- Keys: [1] = cache key, [2] = version key
-- Args: [1] = value, [2] = expected version, [3] = TTL
local current_version = redis.call('GET', KEYS[2])
if current_version == false or current_version == ARGV[2] then
    redis.call('SETEX', KEYS[1], ARGV[3], ARGV[1])
    return 1
end
return 0  -- Version changed, reject stale set
```

---

## Failure Story

A social media platform cached user follower counts. When a user gained a follower:

1. Increment count in DB (101 → 102)
2. Delete cache
3. Background job (slow) reads DB, sees 101 (before transaction committed!), sets cache to 101

The background job was reading from a **read replica** that was behind the primary. The replica showed the old value. The cache was set to the old value AFTER the invalidation.

**Root cause:** Cache population read from a stale replica instead of the primary.

**Fix:** After a write, cache-population reads must use the primary (or wait for replica to catch up via GTID — same read-after-write pattern from Volume I, Ch 14).

---

## Common Mistakes

**Mistake 1: Using SET on write instead of DELETE.**

SET on write is vulnerable to reordering and partial failures. DELETE on write + lazy repopulation is always safe.

**Mistake 2: Populating cache from read replicas after a write.**

If you invalidate cache, then a reader populates from a stale replica, the cache gets stale data. After invalidation, ensure the first repopulation reads from the primary.

**Mistake 3: Not considering the double-delete strategy.**

A single delete can be defeated by an in-flight reader. The delayed second delete catches these races with minimal complexity.

---

## Revision Box

- **Stale set race**: reader's SET arrives after writer's DELETE → cache has old data
- **Facebook leases**: token on miss, revoked on delete, SET rejected with revoked token
- **Double-delete**: delete immediately + delete again after 1s (catches in-flight stale sets)
- **DELETE on write > SET on write**: DELETE is immune to reordering; SET is not
- After invalidation, first cache population should read from **primary**, not replica
- Write-write races are safe with DELETE (both delete, next read gets latest)
- TTL is always the final safety net — even with perfect invalidation logic

---

## Connections

What about the case where a key expires (or is deleted) and MANY readers simultaneously experience a cache miss? They all hit the database at the same time. The database gets a sudden spike of identical queries. This is the **cache stampede** — one of the most dangerous failure modes in cached systems.

**Next: [Cache Stampede →](ch04-cache-stampede.md)**
