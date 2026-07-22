# Chapter 8: Read/Write Through and Write Behind

---

**Volume:** III — Caching
**Reviewed On:** July 2026

---

## Problem Statement

With Cache Aside, the application manages both cache and database. Every developer must remember to invalidate correctly. A single missed invalidation = stale data. A single wrong key format = cache miss forever.

What if the cache itself handled database synchronization? The application writes only to the cache, and the cache manages persistence.

---

## Internal Mechanism

### Read Through

The cache is the single access point. On miss, the **cache itself** loads from the database:

```
  Application → Cache
                 │
                 ├── HIT → return value
                 └── MISS → Cache queries DB → stores in cache → returns value
  
  The application never calls the database directly.
```

**Difference from Cache Aside:** In cache aside, the APPLICATION queries the DB and populates the cache. In read-through, the CACHE queries the DB (via a loader function configured when setting up the cache).

**Implementation (Caffeine/Guava style):**
```java
LoadingCache<String, Questions> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(1, TimeUnit.HOURS)
    .build(key -> database.loadQuestions(key));  // Cache loads from DB on miss

// Application only does:
Questions q = cache.get("exam:1042");  // Cache handles miss transparently
```

### Write Through

Writes go to the cache first. The cache **synchronously** writes to the database before acknowledging:

```
  Application → Cache (write value)
                 │
                 ├── 1. Store in cache
                 └── 2. Write to database (synchronous)
                 │
                 └── 3. Return success to application
  
  Both cache and DB are always consistent.
```

**Pros:** Cache and database always agree. No invalidation logic needed.
**Cons:** Write latency includes both cache and DB write. More complex cache implementation.

### Write Behind (Write Back)

Writes go to the cache. The cache **asynchronously** writes to the database later:

```
  Application → Cache (write value) → return success immediately
                 │
                 └── (later, asynchronously) → Batch write to database
```

**Pros:** Extremely fast writes (only cache latency). Batching reduces DB load.
**Cons:** **Data loss risk** — if cache crashes before writeback, writes are lost. Eventual consistency between cache and DB.

**Use case:** Rate counters, analytics, non-critical metrics where losing a few seconds of data on crash is acceptable.

### Comparison

| Pattern | Read Path | Write Path | Consistency | Write Speed | Complexity |
|---------|-----------|------------|-------------|-------------|-----------|
| Cache Aside | App → Cache/DB | App → DB → Del Cache | Eventual (race window) | DB speed | Application manages |
| Read Through | App → Cache (auto-loads) | App → DB → Del Cache | Same as aside | DB speed | Cache manages reads |
| Write Through | App → Cache (auto-loads) | App → Cache → DB (sync) | Strong | Slower (both) | Cache manages both |
| Write Behind | App → Cache (auto-loads) | App → Cache → DB (async) | Eventual | Very fast | Cache manages, risk of loss |

---

## Production Example

**Session Store: Write Behind**

A gaming platform stores player session state (position, inventory, health). 100 updates per second per player:

```
  Player action → Write to Redis (0.1ms) → return immediately
  
  Background: Every 5 seconds, flush dirty sessions to PostgreSQL (batch INSERT)
  
  If Redis crashes: lose last 5 seconds of session state (acceptable for a game)
  On reconnect: player is at position from 5 seconds ago
```

Write behind reduces DB writes from 100/sec/player to 1/5sec/player (500× reduction).

---

## Revision Box

- **Read Through**: cache auto-loads from DB on miss (app never calls DB directly)
- **Write Through**: cache writes to DB synchronously on every write (always consistent)
- **Write Behind**: cache writes to DB asynchronously (fast writes, risk of data loss on crash)
- Cache Aside is most common because it's simplest and most flexible
- Write Behind is for high-write workloads where brief data loss is acceptable
- Write Through is for systems requiring strong cache-DB consistency

---

## Connections

We've covered caching patterns for a single cache node. But a single Redis node has limited memory (typically 25-100GB). For larger datasets or higher throughput, you need multiple cache nodes: **Redis Cluster**. And when you have multiple nodes, you face a new problem: **hot keys** — a single key that receives disproportionate traffic overwhelms one shard.

**Next: [Redis Cluster and Hot Keys →](ch09-redis-cluster.md)**
