# Volume VI: Interview Cheat Sheet

Use this 5 minutes before walking into a scalability / infrastructure interview.

---

## The One-Liner Answers

| Question | Answer |
|----------|--------|
| L4 vs L7 load balancer? | L4: TCP/UDP, fast, no content inspection. L7: HTTP, path/header routing, SSL termination. |
| What is consistent hashing? | Hash ring with virtual nodes. Add/remove node → only ~1/N keys remigrate. |
| Sharding vs partitioning? | Same concept. Sharding = horizontal partitioning across database instances. |
| How to choose a shard key? | High cardinality, even distribution, aligned with query patterns. Bad key = hot shards. |
| Service discovery approaches? | Client-side (Eureka), server-side (ALB), DNS-based (Consul), service mesh (Istio). |
| K8s Pod vs Container? | Pod = smallest deployable unit (1+ containers sharing network/storage). Container runs inside pod. |
| HPA vs VPA? | HPA: scale pod count by metric. VPA: resize pod resources. Don't use both on same metric. |
| KEDA? | Event-driven autoscaler. Scale pods 0→N based on external metrics (queue depth, Kafka lag). |
| Active-active vs active-passive? | Active-active: both regions serve traffic (complex data sync). Passive: standby for failover only. |
| Monolith or microservices? | Start monolith. Extract microservices only for organizational pain (>20 engineers, team conflicts). |
| RTO vs RPO? | RTO = max acceptable downtime. RPO = max acceptable data loss. Together define DR requirements. |
| What is a modular monolith? | One deployable with clear module boundaries + separate DB schemas. Best middle ground. |
| Blue-green vs canary? | Blue-green: instant full switch (2× cost). Canary: gradual % rollout (1%→10%→100%). |
| What is GitOps? | Git = source of truth for infrastructure. ArgoCD/Flux sync cluster state to match Git. |

---

## Scaling Decision Tree

```
Reads slow?                → Read replicas + cache
Writes slow?               → Sharding (horizontal partitioning)
Single service bottleneck? → Vertical scale → then horizontal (HPA/KEDA)
Global latency?            → Multi-region (active-active or active-passive)
Deployment risk?           → Canary + feature flags
Everything?                → CDN (static) + LB (compute) + cache (reads) + shard (writes)
```

---

## Deployment Strategy Comparison

| Strategy | Downtime | Rollback | Cost | Best For |
|----------|----------|----------|------|----------|
| Rolling | None | Slow (roll forward) | 1× | K8s default, most apps |
| Blue-Green | None | Instant (switch back) | 2× | Databases, critical |
| Canary | None | Fast (route away) | 1×+ | High-traffic, risk-averse |
| Recreate | Yes | Redeploy old | 1× | Dev/staging only |

---

## DR Strategy Quick Reference

```
Strategy         Cost    RTO          RPO          Use When
Backup/Restore   $       Hours        Hours        Non-critical
Pilot Light      $$      10-30 min    Minutes      Important, cost-sensitive
Warm Standby     $$$     Minutes      Seconds      Business-critical
Active-Active    $$$$    Near-zero    Near-zero    Mission-critical (payments)
```

---

## K8s Resource Model

```yaml
resources:
  requests:       # Scheduling guarantee (node must have this free)
    cpu: "250m"   # 0.25 vCPU
    memory: "256Mi"
  limits:         # Hard cap (OOMKilled if exceeded for memory)
    cpu: "500m"
    memory: "512Mi"
# Rule: requests = what you normally use, limits = max burst
# No limits on CPU → throttled. No limits on memory → OOMKilled.
```

---

## Geohashing Quick Reference

```
Precision   Cell Size        Use Case
4           ~20 km           Country/state level
5           ~5 km            City level
6           ~1.2 km          Neighborhood
7           ~150 m           Street level
8           ~40 m            Building level

Query: target cell + 8 neighbors (avoid edge effects)
Redis: GEOADD locations <lng> <lat> "driver_123"
       GEORADIUS locations <lng> <lat> 5 km COUNT 10 ASC
```

---

## Principal-Level Keywords

- **Virtual nodes** (not just "consistent hashing")
- **Scatter-gather** (not just "cross-shard query")
- **Cooperative sticky rebalancing** (not just "K8s scaling")
- **KEDA scale-to-zero** (not just "autoscaling")
- **Modular monolith** (not just "don't use microservices")
- **Pilot light DR** (not just "backup and restore")
- **Origin shield** (not just "CDN caching")

---

## Common Traps

**Trap:** "Microservices are always better than monoliths."
**Answer:** Microservices add network calls, distributed transactions, operational complexity. Start with a modular monolith. Extract only when team/org pain demands it.

**Trap:** "Sharding solves all scaling problems."
**Answer:** Sharding scales writes but makes joins, transactions, and migrations much harder. Try read replicas + caching first. Shard only when necessary.

**Trap:** "Kubernetes handles scaling automatically."
**Answer:** HPA scales pods, but you need correct resource requests, readiness probes, PDB (Pod Disruption Budget), and cluster autoscaler for node scaling. Misconfigured = OOM or scheduling failures.

**Trap:** "Active-active means zero downtime."
**Answer:** Active-active means both regions serve traffic, but cross-region data consistency is extremely hard. Most systems use eventual consistency with conflict resolution (CRDTs, last-write-wins).
