# Chapter 9: Redis in Production — Internals, Cluster, and Operations

---

**Volume:** III — Caching
**Reviewed On:** July 2026
**Latest Stable Version:** Redis 8.8.0
**Official Documentation:** [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)

---

## Problem Statement

Your caching layer holds 500GB of data. A single Redis instance supports ~25-100GB of RAM. You need multiple nodes. But before scaling out, you must understand how Redis manages memory, persists data, handles failover, and when it is NOT the right tool.

This chapter covers the full production Redis picture: eviction, persistence, Sentinel, Cluster, data structures, and anti-patterns.

---

## Internal Mechanism

### Redis Data Structures (Beyond GET/SET)

Redis is not just a key-value store. Its data structures solve specific problems more efficiently than raw key-value:

| Structure | Commands | Use Case |
|-----------|----------|----------|
| **String** | GET, SET, INCR, SETEX | Simple cache, counters, rate limiters |
| **Hash** | HGET, HSET, HGETALL | Object fields (user profile: name, email, avatar) |
| **List** | LPUSH, RPOP, LRANGE | Queues, recent items, activity feeds |
| **Set** | SADD, SMEMBERS, SINTER | Tags, unique visitors, mutual friends |
| **Sorted Set** | ZADD, ZRANGE, ZREVRANK | Leaderboards, priority queues, rate limiting windows |
| **HyperLogLog** | PFADD, PFCOUNT | Approximate unique counts (12KB per counter, ~0.81% error) |
| **Stream** | XADD, XREAD, XREADGROUP | Event log, message queue (Kafka-like within Redis) |
| **Bitmap** | SETBIT, BITCOUNT | Feature flags, daily active users, bloom filter impl |
| **GEO** | GEOADD, GEORADIUS | Location-based queries (nearest driver, stores within radius) |

**Key insight:** Use the right structure. Don't store a leaderboard as JSON in a String — use a Sorted Set. Don't track unique visitors with a Set of 10M entries — use HyperLogLog (12KB vs 400MB).

### Eviction Policies

When Redis hits `maxmemory`, it must evict keys. The policy determines WHICH keys are evicted:

```
  maxmemory 8gb                    # Hard memory limit
  maxmemory-policy allkeys-lfu     # Eviction policy
```

| Policy | Behavior | Use Case |
|--------|----------|----------|
| `noeviction` | Return errors on writes when full | When data loss is unacceptable (use as primary store) |
| `allkeys-lru` | Evict least recently used key (any key) | General-purpose cache (most common) |
| `allkeys-lfu` | Evict least frequently used key (any key) | Cache with clear hot/cold distinction |
| `volatile-lru` | LRU only among keys WITH a TTL | Mix of cache (TTL) + permanent data (no TTL) |
| `volatile-lfu` | LFU only among keys WITH a TTL | Same but frequency-based |
| `volatile-ttl` | Evict keys with shortest remaining TTL | Prefer keeping keys that expire later |
| `allkeys-random` | Random eviction | When all keys are equally important |
| `volatile-random` | Random among TTL keys | Testing, uniform workloads |

**Production recommendation:**

```
  Pure cache (all keys expendable):     allkeys-lfu  (best hit rate)
  Mixed (some keys must not be evicted): volatile-lru (only evicts TTL keys)
  Session store (all keys have TTL):     volatile-ttl (evict soonest-expiring)
```

**Common mistake:** Using `noeviction` for a cache. When memory fills, ALL writes fail — including SET commands for new cache entries. Your cache becomes useless. Only use `noeviction` if Redis is your primary data store (e.g., session store with persistence).

### Persistence (RDB vs AOF)

Redis is in-memory, but can persist data to survive restarts:

**RDB (Redis Database Snapshot):**
```
  Point-in-time snapshot of entire dataset → dump.rdb file
  
  save 3600 1         # Snapshot if ≥1 key changed in 1 hour
  save 300 100        # Snapshot if ≥100 keys changed in 5 minutes
  save 60 10000       # Snapshot if ≥10000 keys changed in 1 minute
  
  Pros: Compact file, fast restart (load entire dataset)
  Cons: Data loss between snapshots (up to last save interval)
  
  fork() to create snapshot → brief latency spike on large datasets
```

**AOF (Append-Only File):**
```
  Every write command appended to a log file
  
  appendonly yes
  appendfsync everysec  # fsync every second (recommended)
  # appendfsync always  # fsync every write (safest but slowest)
  # appendfsync no      # OS decides when to fsync (fastest, risky)
  
  Pros: At most 1 second of data loss (with everysec)
  Cons: Larger file, slower restart (replay all commands)
  
  AOF rewrite: periodically compact the log (like InnoDB redo log compaction)
```

**Hybrid (RDB + AOF) — production recommendation:**
```
  aof-use-rdb-preamble yes   # Default since Redis 4.0
  
  AOF file starts with an RDB snapshot, then appends commands after it.
  Fast restart (load RDB portion) + minimal data loss (AOF tail).
  Best of both worlds.
```

**When you DON'T need persistence:** Pure cache with no warm-up requirement. If Redis restarts, the cache fills naturally from database misses. Disabling persistence improves write performance.

### Redis Sentinel (High Availability)

Sentinel provides automatic failover for standalone Redis (non-Cluster):

```
  ┌──────────┐     ┌──────────┐     ┌──────────┐
  │Sentinel 1│     │Sentinel 2│     │Sentinel 3│
  └────┬─────┘     └────┬─────┘     └────┬─────┘
       │                │                │
       │   monitor      │   monitor      │   monitor
       │                │                │
       ▼                ▼                ▼
  ┌──────────┐     ┌──────────┐     ┌──────────┐
  │  Master  │────→│ Replica 1│     │ Replica 2│
  │ (writes) │     │ (reads)  │     │ (reads)  │
  └──────────┘     └──────────┘     └──────────┘
  
  If Master fails:
  1. Sentinels detect failure (quorum: 2 of 3 must agree)
  2. Sentinels elect a new master (Raft-like vote, Vol II Ch 4)
  3. Remaining replica repoints to new master
  4. Clients notified of new master address
  
  Failover time: 5-30 seconds (configurable)
```

**Sentinel configuration:**
```
  sentinel monitor mymaster 10.0.1.5 6379 2     # Monitor, quorum=2
  sentinel down-after-milliseconds mymaster 5000 # 5s to detect failure
  sentinel failover-timeout mymaster 10000       # 10s failover timeout
```

**Sentinel vs Cluster:**

| | Sentinel | Cluster |
|---|----------|---------|
| Scaling | Single shard (vertical) | Multiple shards (horizontal) |
| Data capacity | Limited to one node's RAM | Sum of all nodes' RAM |
| Failover | Sentinel manages | Built-in (master vote) |
| Multi-key ops | Full support | Only within same hash slot |
| Complexity | Lower | Higher |
| Use when | Data fits in one node (<100GB) | Data exceeds one node, or need horizontal throughput |

### Redis Cluster Architecture

Redis Cluster uses **16,384 hash slots**. Each key is mapped to a slot:

```
  slot = CRC16(key) mod 16384
```

Slots are distributed across master nodes:

```
  Node A: slots 0-5460       (1/3 of data)
  Node B: slots 5461-10922   (1/3 of data)
  Node C: slots 10923-16383  (1/3 of data)
  
  Each master has 1+ replicas for failover.
```

**Multi-key operations** only work if all keys hash to the same slot. Use **hash tags** to force co-location:

```
  {user:42}:profile    → slot = CRC16("user:42")
  {user:42}:settings   → slot = CRC16("user:42")  (same slot!)
```

### Hot Key Problem

A hot key receives disproportionate traffic. Since one key maps to one slot and one slot maps to one node, the hot key's node becomes the bottleneck.

**Mitigation strategies:**

**1. Key replication (read replicas for hot keys):**

```python
# Distribute reads across N copies of the hot key
def get_hot_key(base_key, num_replicas=10):
    replica_idx = random.randint(0, num_replicas - 1)
    actual_key = f"{base_key}:replica:{replica_idx}"
    value = redis.get(actual_key)
    if value:
        return value
    # Fallback to base key
    return redis.get(base_key)

# On write, update ALL replicas
def set_hot_key(base_key, value, num_replicas=10):
    redis.set(base_key, value)
    for i in range(num_replicas):
        redis.set(f"{base_key}:replica:{i}", value)
```

10 replicas spread across different slots/nodes → load distributed 10×.

**2. Local (L1) caching for hot keys:**

Cache the hot key in application-process memory. Never hit Redis for it:

```python
# In-process cache (Caffeine/LRU) with 5-second TTL
local_cache = LRUCache(maxsize=1000, ttl=5)

def get_hot_value(key):
    local = local_cache.get(key)
    if local:
        return local  # Served from process memory — zero network
    
    value = redis.get(key)
    local_cache.set(key, value)
    return value
```

**3. Redis 8.x read replicas for specific slots:**

Redis Cluster allows `READONLY` mode on replicas. Route hot-key reads to replicas:

```
  Client → Hot key → READONLY replica of the shard → return value
  (not from master — distributes read load)
```

### Cluster Operations

**Adding a shard (resharding):**

```bash
# Redis moves slots from existing nodes to new node
redis-cli --cluster reshard <existing-node>:6379
# Specify how many slots to move and to which node
```

**Failover:** If a master fails, its replica is promoted automatically (Raft-like voting among masters). Failover time: ~1-2 seconds.

---

## Production Example

**Examination Platform: Scaling to 500K Concurrent Students**

Architecture:
- Redis Cluster: 6 masters + 6 replicas (12 nodes)
- Each master: 32GB RAM, handling ~5,400 slots
- Total capacity: ~192GB cached data
- Hot keys (active exam metadata): replicated to local L1 cache in each app server
- Hash tags: `{exam:1042}:questions`, `{exam:1042}:config` — co-located for MGET

---

## When NOT to Use Redis

**1. As a primary database for data you cannot lose.**

Redis is in-memory. Even with persistence, there is a window of data loss (up to 1 second with AOF `everysec`). If a power failure kills the server before the fsync, that second of data is gone. Use PostgreSQL/MySQL for durable data. Use Redis as a cache or acceleration layer IN FRONT of a durable database.

**2. For data larger than available RAM.**

Redis stores everything in memory. If your dataset is 500GB and your server has 64GB RAM, Redis won't work (even with eviction, it'll thrash). Use disk-based storage (database, object store) for large datasets. Cache only the **hot subset** in Redis.

**3. For complex queries (joins, aggregations, full-text search).**

Redis has no query language like SQL. If you need `JOIN`, `GROUP BY`, or complex filtering, use a database. Redis Search module adds secondary indexes and full-text search, but it's no substitute for a relational database for complex queries.

**4. For strong consistency requirements.**

Redis Cluster uses async replication. A master can acknowledge a write and then fail before the replica receives it — data is lost. Redis is eventually consistent across replicas. For linearizable reads/writes, use etcd or a database with synchronous replication.

**5. When Memcached is sufficient.**

If you only need simple key-value caching with no data structures, no persistence, and no pub/sub — Memcached uses less memory per key (no per-key overhead for data structure metadata) and is simpler to operate. Redis wins when you need data structures, persistence, or Lua scripting.

**6. For message queuing at scale.**

Redis Streams and Pub/Sub work for moderate throughput, but they lack Kafka's durability, partitioning, and consumer group sophistication. For >100K messages/sec with replay and ordering guarantees, use Kafka or Redpanda (Volume IV).

---

## Revision Box

- **Data structures**: use Sorted Sets for leaderboards, HyperLogLog for unique counts, Hashes for objects — not just String GET/SET
- **Eviction**: `allkeys-lfu` for pure cache, `volatile-lru` for mixed cache + permanent data, NEVER `noeviction` for cache
- **Persistence**: RDB (snapshots, fast restart, data loss gap), AOF (append log, ~1s loss), Hybrid (both — production standard)
- **Sentinel**: automatic failover for single-shard setups; 3 Sentinel nodes, quorum-based failure detection
- **Redis Cluster**: 16,384 hash slots across masters; horizontal scaling; hash tags for co-location
- **Hot key**: disproportionate traffic on one key → one node overloaded. Fix: key replication, L1 in-memory cache, read from replicas
- **When NOT to use Redis**: primary database for critical data, datasets larger than RAM, complex SQL queries, strong consistency needs
- Sentinel for single-shard HA (<100GB). Cluster for multi-shard horizontal scaling (>100GB).
- Failover: Sentinel ~5-30s, Cluster ~1-2s

---

## Connections

We've discussed how the cache interacts with the database — invalidation, races, stampedes. But we haven't formally addressed: when cache and database disagree, which is "correct"? And how do you ensure they converge reliably? This is the **distributed cache consistency** problem.

**Next: [Distributed Cache Consistency →](ch10-cache-consistency.md)**
