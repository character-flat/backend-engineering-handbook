# Chapter 11: Consistent Hashing

---

**Volume:** III — Caching
**Reviewed On:** July 2026
**Primary References:**
- Karger et al. (1997). "Consistent Hashing and Random Trees." STOC.
- DeCandia et al. (2007). "Dynamo: Amazon's Highly Available Key-Value Store." (virtual nodes)

---

## Problem Statement

You have 4 cache servers. You distribute keys using `server = hash(key) mod 4`. When you add a 5th server, the modulus changes to 5. Almost EVERY key now maps to a different server. All cached data is effectively lost — causing a cache avalanche (Chapter 7).

```
  Before: hash("user:42") mod 4 = 2  → Server 2
  After:  hash("user:42") mod 5 = 1  → Server 1 (DIFFERENT!)
  
  ~80% of keys remap when changing from 4 to 5 servers.
  Adding 1 server invalidates 80% of your cache. Catastrophic.
```

---

## Internal Mechanism

### The Hash Ring

Consistent hashing maps both **keys** and **servers** onto a circular hash space (ring):

```
  Hash Ring (0 to 2^32):
  
              0
              │
     Server C ●────── Server A ●
              │                 │
              │                 │
              │    (ring)       │
              │                 │
     Server D ●────── Server B ●
              │
           2^32 (wraps to 0)
  
  Key mapping: hash the key, walk clockwise to the first server.
  
  hash("user:42") → position 15000 → clockwise → hits Server A
  hash("user:99") → position 60000 → clockwise → hits Server B
```

### Adding/Removing a Server

When you add Server E between A and B:

```
  Before:  Keys in range (A, B) → all go to Server B
  After:   Keys in range (A, E) → go to Server E
           Keys in range (E, B) → still go to Server B
  
  Only keys in range (A, E) are remapped — roughly 1/N of all keys.
  The other (N-1)/N keys stay on their original servers.
```

**With N=4 servers, adding 1 server remaps ~20% of keys (1/5), not 80%.**

### Virtual Nodes (VNodes)

Physical servers are unlikely to be evenly distributed on the ring. One server might own a huge range while another owns a tiny one.

**Virtual nodes** map each physical server to multiple positions on the ring:

```
  Physical Server A → Virtual nodes: A_1, A_2, A_3, ..., A_150
  Physical Server B → Virtual nodes: B_1, B_2, B_3, ..., B_150
  
  150 virtual nodes per server, evenly distributed on the ring.
  Each virtual node is a position on the ring that maps to the physical server.
```

**Benefits:**
- **Even distribution**: 150 points per server gives near-uniform key distribution
- **Proportional scaling**: a more powerful server gets more virtual nodes (weighted)
- **Smooth rebalancing**: removing one server moves keys to many other servers (not just one)

### Consistent Hashing in Production

**Memcached clients** (e.g., libmemcached) use consistent hashing to route keys to servers. The client maintains the ring; no central coordinator needed.

**DynamoDB** uses consistent hashing (with virtual nodes) for partition assignment.

**Redis Cluster** uses **hash slots** (not traditional consistent hashing) — 16,384 fixed slots assigned to nodes. Adding a node means reassigning some slots. The principle is similar but the implementation differs.

**CDNs** use consistent hashing to route requests to edge servers. When a server fails, only its keys are redistributed.

---

## Production Example

**Distributed Cache Layer: Adding a Server**

```
  Before (4 servers, 100K keys each):
  Server A: 100K keys
  Server B: 100K keys  
  Server C: 100K keys
  Server D: 100K keys
  
  Add Server E (with consistent hashing):
  Server A: 80K keys (lost 20K to E)
  Server B: 80K keys (lost 20K to E)
  Server C: 80K keys (lost 20K to E)
  Server D: 80K keys (lost 20K to E)
  Server E: 80K keys (received 20K from each)
  
  Only ~20% of keys are invalidated (cache misses until repopulated).
  With modulo hashing: ~80% invalidated. Potentially catastrophic.
```

---

## Common Mistakes

**Mistake 1: Using modulo hashing for a dynamic cluster.**

`hash(key) mod N` remaps nearly all keys when N changes. Only acceptable if the number of servers NEVER changes.

**Mistake 2: Too few virtual nodes.**

With 1 virtual node per server, distribution is highly uneven. Use 100-200 virtual nodes per server for acceptable uniformity.

**Mistake 3: Not accounting for heterogeneous hardware.**

If Server A has 2× the memory of Server B, give it 2× the virtual nodes. Otherwise it will be underutilized while Server B overflows.

---

## Interview Translation

**Question: "Explain consistent hashing."**

**Principal answer:** "Consistent hashing maps both keys and servers onto a ring (circular hash space). A key is assigned to the first server clockwise from its position on the ring. When a server is added or removed, only keys in the adjacent range are remapped — approximately 1/N of all keys, not nearly all keys as with modulo hashing. Virtual nodes (multiple ring positions per physical server, typically 100-200) solve the uneven distribution problem and allow weighted assignment for heterogeneous hardware. The algorithm enables incremental scaling of distributed caches and storage systems without wholesale cache invalidation. In production, it's used by Memcached clients, DynamoDB partition assignment, CDN request routing, and conceptually similar to Redis Cluster's hash slot mechanism."

---

## Revision Box

- **Problem**: `hash mod N` remaps ~(N-1)/N keys when adding/removing a server
- **Consistent hashing**: ring-based; adding a server remaps only ~1/N keys
- Keys map to the **first server clockwise** from their position on the ring
- **Virtual nodes**: each server has 100-200 positions on ring → even distribution
- Weighted nodes: more powerful servers get more virtual nodes
- Used by: Memcached, DynamoDB, CDNs, load balancers
- Redis Cluster uses hash slots (16,384 fixed slots) — similar principle, different implementation

---

## Connections

This concludes Volume III. You now understand caching from first principles:

- How to cache (aside, through, behind)
- How to keep it fresh (invalidation, TTL, events)
- What breaks under load (stampede, avalanche, hot keys)
- How to scale the cache itself (clustering, consistent hashing)
- How to maintain correctness (leases, primary fills, consistency patterns)

Volume IV addresses the next challenge: when services need to communicate asynchronously. You have a write that should trigger downstream processing (send email, update search index, compute analytics). Caching helped with reads. **Messaging** helps with writes — decoupling the writer from the downstream consumers.

**Next Volume: [Messaging & Stream Processing →](../volume-04-messaging/README.md)**
