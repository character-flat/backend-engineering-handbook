# Chapter 2: Cache Invalidation

---

**Volume:** III — Caching
**Reviewed On:** July 2026
**Primary References:**
- Nishtala et al. (2013). "Scaling Memcache at Facebook." NSDI.
- *Designing Data-Intensive Applications*, Chapter 5

---

## Problem Statement

"There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

You cache the exam question list for 1 hour. An admin fixes a typo in a question. Students continue seeing the old text for up to 60 minutes. For a typo, this is annoying. For a critical correction to the scoring rubric, it is a production incident.

**When** should you invalidate? **How** should you invalidate? And what happens when your invalidation mechanism fails?

---

## Internal Mechanism

### Invalidation Strategies

**1. TTL-based expiration (passive)**

The simplest approach: set a TTL and let the entry expire automatically.

```
  SET exam:1042:questions <data> EX 3600   -- expires in 1 hour
```

- **Pros:** Simple, no invalidation logic needed
- **Cons:** Data is stale for up to TTL duration. Cannot react to changes immediately.
- **Use when:** Staleness is bounded and acceptable (product catalog, configuration)

**2. Explicit invalidation (active)**

Delete or update the cache entry when the source data changes.

```python
# On question update:
db.update_question(question_id, new_text)
redis.delete(f"exam:{exam_id}:questions")
```

- **Pros:** Immediate freshness after writes
- **Cons:** Requires write-path awareness of cache keys. What if you miss an invalidation?
- **Use when:** Freshness matters (user profile shown immediately after edit)

**3. Event-driven invalidation**

Publish change events; a consumer invalidates corresponding cache entries.

```
  DB write → Binlog → CDC (Debezium) → Kafka → Cache Invalidation Consumer
  
  Consumer:
  - Receives: {"table": "questions", "id": 42, "op": "UPDATE"}
  - Invalidates: redis.delete("exam:*:questions")  -- pattern-based
```

This decouples the write path from cache management. The writer does not need to know about cache keys.

- **Pros:** Decoupled, handles all write paths (including direct DB changes)
- **Cons:** Latency (CDC → Kafka → consumer → invalidation can take 1-5 seconds), additional infrastructure
- **Use when:** Multiple writers exist (some bypass the application), or when write-path invalidation is unreliable

**4. Versioned keys**

Instead of invalidating individual entries, increment a version counter:

```python
# Read
version = redis.get("exam:1042:version")  # e.g., "3"
cache_key = f"exam:1042:questions:v{version}"
data = redis.get(cache_key)

# Invalidate (on write)
redis.incr("exam:1042:version")  # now "4"
# Old key "v3" is orphaned, will expire via TTL
```

- **Pros:** Never serves stale data after version increment. Atomic invalidation of all entries for an entity.
- **Cons:** Extra read for version. Orphaned old entries consume memory until TTL.

### Combining TTL + Active Invalidation

The production-grade approach combines both:

```python
def cache_question_list(exam_id, data):
    redis.setex(f"exam:{exam_id}:questions", 3600, data)  # TTL = 1 hour (safety)
    # Active invalidation on write reduces effective staleness to ~0

def update_question(exam_id, question_id, new_text):
    db.update(question_id, new_text)
    redis.delete(f"exam:{exam_id}:questions")  # immediate invalidation
```

If active invalidation works: staleness = 0 (data refreshed on next read).
If active invalidation fails: staleness ≤ TTL (safety net).

This is the **belt and suspenders** approach. TTL is your insurance policy.

---

## Production Example

**Social Network: Post Feed Invalidation**

A social network caches user feeds. When a user posts:

1. **Active invalidation**: Delete the poster's own feed cache (they see their post immediately)
2. **Fan-out invalidation**: For each follower, delete their feed cache (or enqueue a feed rebuild)
3. **TTL safety net**: All feed caches expire in 5 minutes regardless

For a user with 10 million followers, fan-out invalidation is expensive. So they use a hybrid:
- Active invalidation for the poster's own feed (read-your-writes consistency)
- TTL-based for followers (eventual consistency — 5 minute staleness acceptable)
- Push-based for the top 1000 most active followers (causal consistency)

Different consistency levels for different users, all using cache invalidation as the mechanism.

---

## Failure Story

A pricing service cached product prices with active invalidation (delete on price change). A deploy introduced a bug: the invalidation message was published to the wrong Kafka topic. No consumer received it.

Prices changed in the database but the cache served stale prices for the full TTL (24 hours). Thousands of customers purchased at old prices. Revenue loss: $340,000.

**Root cause:** TTL was too long (24 hours) and there was no monitoring for cache staleness. The team assumed active invalidation always worked.

**Fixes:**
1. Reduced TTL to 30 minutes (bounded staleness)
2. Added cache staleness monitoring: compare a sample of cache values with DB values periodically
3. Added dead-letter monitoring on the invalidation topic
4. Integration test: verify that a price change propagates to cache invalidation within 5 seconds

---

## Common Mistakes

**Mistake 1: TTL too long without monitoring.**

A 24-hour TTL means a failed invalidation serves stale data for up to 24 hours. Set TTLs to the maximum acceptable staleness, not the maximum performance gain.

**Mistake 2: Only using TTL (no active invalidation).**

For user-facing data that changes via the application, users expect immediate reflection. "I changed my display name 5 minutes ago and it still shows the old one" is a bad user experience.

**Mistake 3: Not invalidating related cache entries.**

Updating a question should invalidate the question list cache, the exam summary cache, and possibly the statistics cache. One database write can require multiple cache invalidations. Miss one and you have inconsistency.

**Mistake 4: Invalidating before the DB write commits.**

```python
redis.delete(cache_key)    # Invalidate
db.update(...)             # What if this fails? Cache is empty but DB is unchanged.
                           # Next read re-populates cache with OLD data. Fine.
                           # But if another reader queries between delete and failed write?
                           # They get old data from DB. Also fine.
                           # The REAL problem is: what if DB commits but invalidation didn't happen?
```

The correct order: **DB write first, then invalidate.** If invalidation fails, TTL catches it. If you invalidate first and the DB write fails, you needlessly evicted a valid entry (minor perf hit, but safe).

---

## Interview Translation

**Question: "How do you handle cache invalidation?"**

**Principal answer:** "I use a layered approach: active invalidation for immediate freshness combined with TTL as a safety net for bounded staleness. Active invalidation is triggered either inline (application deletes cache key after DB write) or via CDC/event-driven (Debezium captures binlog changes and publishes to a Kafka topic consumed by a cache invalidation service). The CDC approach is more robust because it captures ALL writes including direct DB changes, migrations, and batch jobs that bypass the application. The critical details are: (1) always invalidate AFTER the DB commit, never before; (2) TTL should equal your maximum tolerable staleness — it's your insurance against invalidation failures; (3) monitor cache staleness with periodic sampling (compare cache vs. DB); (4) for related entities, build an invalidation graph that maps a DB change to all affected cache keys. The Facebook Memcache paper describes their 'lease' mechanism that additionally prevents stale sets during concurrent read-modify-write patterns."

---

## Revision Box

- **TTL**: passive safety net — bounds maximum staleness
- **Active invalidation**: delete cache on write — immediate freshness
- **Event-driven**: CDC → Kafka → invalidation consumer — captures all write paths
- **Versioned keys**: increment version counter to atomically orphan old entries
- **Best practice**: combine active invalidation + TTL (belt and suspenders)
- Always invalidate **AFTER** the DB commit, not before
- One DB write can require **multiple** cache invalidations (related entities)
- Monitor cache staleness — don't assume invalidation is working
- TTL = maximum tolerable staleness, not maximum performance gain

---

## Connections

We said "delete the cache on write" is safe. But is it? What if a read arrives between the DB write and the cache delete? What if two writes happen concurrently? These timing windows create race conditions where the cache ends up with stale data AFTER the invalidation.

This is the **cache invalidation race** — the most subtle and common bug in cached systems.

**Next: [Cache Invalidation Races →](ch03-invalidation-races.md)**
