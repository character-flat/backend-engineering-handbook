# Chapter 10: Distributed Cache Consistency

---

**Volume:** III — Caching
**Reviewed On:** July 2026
**Primary References:**
- Nishtala et al. (2013). "Scaling Memcache at Facebook." NSDI — Leases, remote markers
- Lu et al. (2015). "Existential Consistency: Measuring and Understanding Consistency at Facebook."

---

## Problem Statement

Your system has a MySQL primary, two read replicas, and a Redis cache. A write happens:

```
  t=0: Application writes to MySQL primary
  t=1: Application deletes Redis cache key
  t=2: Reader queries Redis → MISS
  t=3: Reader queries MySQL REPLICA → gets OLD value (replica lag!)
  t=4: Reader sets Redis cache with OLD value
  
  Cache now has stale data. DB primary has new data.
  TTL is the only fix. For up to TTL seconds, reads see stale data.
```

This combines the replica lag problem (Volume I, Ch 14) with the cache invalidation race (Ch 3). The cache makes replica lag visible to users.

---

## Internal Mechanism

### The Cache + Replica Consistency Problem

When cache misses are filled from a replica (common for performance), replica lag causes stale cache population:

```
  Primary: X=2 (just committed)
  Replica: X=1 (0.5s behind)
  Cache:   empty (just invalidated)
  
  Reader fills cache from replica → cache gets X=1 (stale!)
```

**Solutions:**

**1. Fill cache from primary after invalidation:**

For a short window after a write (e.g., 5 seconds), route cache-miss DB reads to the primary:

```python
def fill_cache(key, query_fn, entity_id):
    recent_write_key = f"recent_write:{entity_id}"
    
    if redis.exists(recent_write_key):
        # Recent write detected — read from PRIMARY
        value = db_primary.query(query_fn)
    else:
        # No recent write — safe to read from replica
        value = db_replica.query(query_fn)
    
    redis.setex(key, 3600, serialize(value))
    return value

def on_write(entity_id, cache_key):
    db_primary.execute(...)
    redis.delete(cache_key)
    redis.setex(f"recent_write:{entity_id}", 5, "1")  # 5s marker
```

**2. Facebook's approach: Remote Markers**

In multi-region deployments, Facebook uses "remote markers" in the regional cache to signal that a key was recently invalidated. If a marker exists, the local region's read must go to the primary region's database (not the local replica):

```
  US Region (primary DB)        EU Region (replica DB)
  ────────────────────          ─────────────────────
  Write happens here             Cache invalidated via cross-region delete
                                 Remote marker set: "key X recently changed"
                                 
                                 Reader sees marker → reads from US primary
                                 (not local EU replica)
                                 
                                 After marker expires (few seconds):
                                 Reader reads from local replica (safe, caught up)
```

### Lease-Based Consistency (Facebook TAO)

Facebook's cache (TAO/Memcache) uses **leases** to prevent stale sets:

1. On cache miss, the cache server returns a **lease token**
2. The reader queries the database
3. The reader attempts to SET the cache with the lease token
4. If the key was invalidated (DELETE) between steps 1 and 3, the lease is revoked
5. The SET is rejected — preventing the stale value from being cached

This is the same mechanism from Chapter 3, applied at scale.

### XA-like Cache Consistency (for critical data)

For data where cache-DB inconsistency is unacceptable (e.g., account balances displayed to users):

```python
def update_with_guaranteed_consistency(entity_id, new_value):
    cache_key = f"entity:{entity_id}"
    
    # 1. Delete cache FIRST (or set a "updating" flag)
    redis.delete(cache_key)
    
    # 2. Update database
    db.update(entity_id, new_value)
    
    # 3. Set cache with the new value from the SAME write transaction
    redis.setex(cache_key, 3600, serialize(new_value))
    
    # If step 3 fails: cache is empty, next read fills from DB (correct)
    # If step 2 fails: cache is empty, next read fills from DB (correct, old value)
```

The key insight: after a write, immediately populate the cache from the **write path** (not from a subsequent read that might hit a replica). This bypasses replica lag entirely.

---

## Production Example

**Payment Service: Balance Display Consistency**

Users check their balance after a payment. The system must show the correct balance immediately.

```python
def process_payment(user_id, amount):
    # Debit in DB (primary)
    new_balance = db_primary.execute(
        "UPDATE accounts SET balance = balance - ? WHERE id = ? RETURNING balance",
        amount, user_id
    )
    
    # Immediately update cache with value from the WRITE operation
    redis.setex(f"user:{user_id}:balance", 300, str(new_balance))
    
    return new_balance

def get_balance(user_id):
    cached = redis.get(f"user:{user_id}:balance")
    if cached:
        return float(cached)
    
    # Cache miss — read from PRIMARY (not replica) for balance
    balance = db_primary.query("SELECT balance FROM accounts WHERE id = ?", user_id)
    redis.setex(f"user:{user_id}:balance", 300, str(balance))
    return balance
```

Balance reads ALWAYS go to the primary (or the value is populated from the write path). This ensures read-your-writes consistency for financial data.

---

## Revision Box

- Cache + read replicas = replica lag makes stale data persistent in cache
- **Fill from primary after write**: use a "recent_write" marker to route cache misses to primary
- **Remote markers** (Facebook): flag cross-region invalidations to prevent stale replica reads
- **Leases**: prevent stale SETs by revoking tokens on invalidation
- For critical data: **populate cache in the write path** (from the same transaction), not from a read
- Not all data needs strong cache-DB consistency — choose per use case
- Financial/user-facing data: populate from write path or read from primary
- Catalog/analytics data: eventual consistency via TTL is acceptable

---

## Connections

Redis Cluster distributes keys across nodes using hash slots. But what determines which node owns which slot? And when you add or remove nodes, how do you redistribute keys with minimal disruption? This is the problem of **consistent hashing** — a fundamental algorithm for distributing load across a variable number of nodes.

**Next: [Consistent Hashing →](ch11-consistent-hashing.md)**
