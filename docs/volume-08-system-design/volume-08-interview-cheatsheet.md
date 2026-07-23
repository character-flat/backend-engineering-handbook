# Volume VIII: Interview Cheat Sheet

Use this 5 minutes before a system design interview. Know the template, then pick the relevant system.

---

## The 45-Minute System Design Template

```
Minutes 0-5:   Requirements (functional + non-functional + scale estimates)
Minutes 5-15:  High-level architecture (ASCII diagram, major components)
Minutes 15-30: Deep dives (storage, data model, key algorithms, tradeoffs)
Minutes 30-40: Scaling plan (bottlenecks, sharding, caching, multi-region)
Minutes 40-45: Failure scenarios + monitoring (what breaks, how to detect/recover)
```

---

## System-at-a-Glance

| System | Core Challenge | Key Pattern | Key Data Store |
|--------|---------------|-------------|----------------|
| Video Streaming | Bandwidth at scale | CDN + adaptive bitrate | S3 + Redis (DRM cache) |
| Exam Platform | Burst writes at start | Write-behind + pre-warm | Sharded DB + Redis |
| Ride-Sharing | Real-time geo-matching | Redis GEO + SKIP LOCKED | Redis + PostgreSQL |
| Payment System | Zero double-charges | Idempotency + outbox | Event-sourced ledger |
| Messaging | Ordering + delivery | Kafka partitioning | Kafka + Redis (presence) |
| Notifications | Multi-channel fan-out | Queue per channel + KEDA | RabbitMQ + Celery |
| Social Feed | Fan-out at scale | Hybrid push/pull | Redis sorted sets + Kafka |
| Collab Editor | Concurrent edits | CRDTs | WebSocket + event store |
| Recommendations | <50ms serving | Two-phase (offline+online) | Feature store + ANN index |
| URL Shortener | Read-heavy KV lookup | Pre-generated keys | NoSQL + Redis cache |

---

## Scale Estimation Quick Reference

```
1M DAU ≈ 12 requests/second average (86,400 seconds/day)
         ≈ 100 requests/second peak (10× average)

Storage: users × data_per_user × retention_years
QPS:     DAU × actions_per_user / 86,400 × peak_factor

Common numbers:
  1 char = 1 byte, 1 int = 4 bytes, 1 UUID = 16 bytes
  1 KB ≈ short text, 10 KB ≈ page, 1 MB ≈ photo, 10 MB ≈ video minute
  SSD random read: ~100μs, HDD: ~10ms, Network same DC: ~0.5ms
```

---

## Pattern Quick Reference

| Pattern | When to Use | Volume Reference |
|---------|------------|-----------------|
| Cache-aside | Read-heavy, eventual consistency OK | Vol III |
| Write-behind | High write throughput, async acceptable | Vol III |
| Transactional outbox | Reliable event publishing after DB write | Vol II |
| Saga (orchestration) | Multi-service transactions | Vol II |
| Event sourcing | Full audit trail, temporal queries | Vol IV |
| Hybrid fan-out | Social feeds (push small, pull celebrities) | Vol VIII |
| CRDTs | Concurrent edits, multi-region merge | Vol II, VIII |
| Consistent hashing | Distribute data across nodes evenly | Vol III, VI |
| Circuit breaker | Protect from cascading dependency failure | Vol II |

---

## The "What Breaks?" Framework

For every system design, identify:

```
1. What if the database goes down?     → Replica failover, cache serves reads
2. What if cache goes down?            → Cache avalanche protection, circuit breaker
3. What if a service is slow?          → Timeout, circuit breaker, bulkhead
4. What if traffic spikes 10×?         → Autoscaling (HPA/KEDA), rate limiting, load shedding
5. What if a deployment has a bug?     → Canary, feature flags, instant rollback
6. What about data consistency?        → Eventual vs strong, conflict resolution strategy
```

---

## Principal-Level Keywords

- **Write-behind with bounded loss** (not just "async writes")
- **Hybrid fan-out** (not just "push to followers")
- **Pre-generated key service** (not just "hash the URL")
- **Event-sourced ledger** (not just "transaction log")
- **CRDT convergence** (not just "merge conflicts")
- **Geosharded by city** (not just "location indexing")
- **Idempotency envelope** (not just "retry safe")

---

## Common Traps

**Trap:** "Start with microservices for a new system."
**Answer:** Start monolith, decompose later. In a design interview, start with a high-level block diagram and decompose only the components that need independent scaling.

**Trap:** "Use SQL for everything" or "Use NoSQL for everything."
**Answer:** Choose by access pattern. SQL for complex queries and transactions. NoSQL for key-value lookups, high write throughput, flexible schema. Many systems use both.

**Trap:** "Just add more servers to scale."
**Answer:** Scaling isn't free. More servers = more network hops, more failure modes, more operational complexity. Scale the bottleneck, not everything.

**Trap:** "Design the perfect system."
**Answer:** Interviewers want to see tradeoff reasoning, not perfection. "I chose X over Y because of Z constraint" is more valuable than the most complex architecture.
