# Chapter 9: Redis Cluster and Hot Keys

---

**Volume:** III — Caching
**Reviewed On:** July 2026
**Latest Stable Version:** Redis 8.8.0
**Official Documentation:** [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)

---

## Problem Statement

Your caching layer holds 500GB of data. A single Redis instance supports ~25-100GB of RAM. You need multiple nodes. Redis Cluster distributes data across shards, but introduces a new problem:

A viral video on your streaming platform has 2 million requests per second to its metadata cache key. That key lives on ONE shard. That shard handles 2M req/s while others handle 50K req/s. The hot shard saturates its CPU, and requests start timing out.

---

## Internal Mechanism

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

## Revision Box

- **Redis Cluster**: 16,384 hash slots distributed across master nodes
- Keys map to slots via `CRC16(key) mod 16384`
- **Hash tags** (`{tag}`) force keys to same slot for multi-key operations
- **Hot key**: disproportionate traffic on one key → one node overloaded
- Mitigate hot keys: key replication (N copies), L1 in-memory cache, read from replicas
- Failover: master down → replica promoted automatically (~1-2s)
- Resharding: add/remove nodes and rebalance slots online

---

## Connections

We've discussed how the cache interacts with the database — invalidation, races, stampedes. But we haven't formally addressed: when cache and database disagree, which is "correct"? And how do you ensure they converge reliably? This is the **distributed cache consistency** problem.

**Next: [Distributed Cache Consistency →](ch10-cache-consistency.md)**
