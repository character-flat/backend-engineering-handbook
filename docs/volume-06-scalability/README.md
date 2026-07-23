# Volume VI: Scalability

**Goal:** Handle 10× to 1000× growth without rewriting everything.

---

## Chapters

| # | Chapter | Key Concepts |
|---|---------|-------------|
| 1 | [Load Balancers](ch01-load-balancers.md) | L4 vs L7, algorithms, health checks, session affinity |
| 2 | [Reverse Proxies and CDNs](ch02-cdn-proxy.md) | Edge caching, TLS termination, origin shielding |
| 3 | [Read Replicas at Scale](ch03-read-replicas.md) | Connection routing, lag-aware reads, proxy layers |
| 4 | [Database Sharding](ch04-sharding.md) | Horizontal partitioning, shard key, cross-shard queries |
| 5 | [Consistent Hashing for Sharding](ch05-consistent-hashing-sharding.md) | Shard assignment, rebalancing, hot shards |
| 6 | [Service Discovery](ch06-service-discovery.md) | DNS, service registry, health checks, mesh |
| 7 | [Kubernetes Fundamentals](ch07-kubernetes.md) | Pods, services, deployments, networking model |
| 8 | [Autoscaling](ch08-autoscaling.md) | HPA, VPA, KEDA, predictive scaling |
| 9 | [Multi-Region Systems](ch09-multi-region.md) | Active-active, active-passive, data locality, latency |
| 10 | [Monoliths, Microservices & DR](ch10-monoliths-microservices-dr.md) | Modular monolith, extraction, RTO/RPO, DR strategies |
| 11 | [Internet Infrastructure](ch11-internet-infrastructure.md) | TCP/UDP/QUIC, DNS, HTTP versions, proxies |
| 12 | [CI/CD & Deployment Strategies](ch12-cicd-deployment.md) | Rolling, blue-green, canary, feature flags, GitOps |
| 13 | [Geohashing & Spatial Indexing](ch13-geohashing-spatial.md) | Geohash, quadtrees, Redis GEO, PostGIS |

---

## Primary References

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [AWS Well-Architected Framework — Reliability](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/)
- *Designing Data-Intensive Applications*, Chapters 6 (Partitioning)
