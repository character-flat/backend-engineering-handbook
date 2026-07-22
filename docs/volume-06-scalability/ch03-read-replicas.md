# Chapter 3: Read Replicas at Scale

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026

---

## Internal Mechanism

This chapter extends Volume I, Ch 14 (Replication) to production scale.

### Connection Routing

```
  Application → [Database Proxy (ProxySQL / PgBouncer + routing)] 
                    │
                    ├── Writes → Primary
                    └── Reads → Replica pool (round-robin)
  
  OR application-level:
  
  def get_connection(read_only=False):
      if read_only:
          return replica_pool.get_connection()
      return primary_pool.get_connection()
```

### Lag-Aware Routing

Route reads to replicas only if their lag is acceptable:

```python
def get_read_connection(max_lag_seconds=1):
    for replica in replicas:
        if replica.replication_lag < max_lag_seconds:
            return replica
    return primary  # All replicas too far behind — fall back to primary
```

### Scaling Pattern

```
  1 Primary + 2 Replicas: handles 10K reads/sec + 2K writes/sec
  1 Primary + 5 Replicas: handles 25K reads/sec + 2K writes/sec
  1 Primary + 15 Replicas: handles 75K reads/sec + 2K writes/sec
  
  Reads scale linearly. Writes DO NOT scale (all replicas apply all writes).
  For write scaling → sharding (Ch 4).
```

---

## Revision Box

- Replicas scale **reads linearly**; writes do NOT scale with replicas
- Use database proxy (ProxySQL, PgBouncer) or application-level routing
- **Lag-aware routing**: only route to replicas with acceptable lag; fall back to primary
- Read-after-write consistency: route to primary for N seconds after write (Vol I, Ch 14)
- For write scaling: **sharding** is the only answer

**Next: [Database Sharding →](ch04-sharding.md)**
