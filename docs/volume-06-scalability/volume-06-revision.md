# Volume VI: 30-Minute Revision

Speed-run every concept in Volume VI. Use before interviews or when returning to this material after a break.

---

## Load Balancers (Ch 1)
- **L4**: TCP/UDP, fast, no content inspection. **L7**: HTTP, path/header routing, SSL termination.
- Algorithms: Round-robin → Least-connections → IP hash (session affinity) → Weighted.
- **Health checks**: active (probe every N seconds) + passive (track failures). Unhealthy → remove from pool.
- Session affinity via cookie or consistent hashing. Prefer stateless services → no affinity needed.

## CDNs & Reverse Proxies (Ch 2)
- CDN = globally distributed cache for static content. Cache-Control headers drive behavior.
- **Origin shield**: single intermediate cache between CDN PoPs and origin → reduces origin load.
- **TLS termination** at edge/proxy. Backend talks plain HTTP → simpler, faster.
- Reverse proxy handles: load balancing, SSL, compression, rate limiting, caching.

## Read Replicas at Scale (Ch 3)
- Replicas scale **reads only**. Writes always go to primary.
- **Replication lag**: replica reads may be stale. Handle with lag-aware routing or read-your-writes guarantee.
- Connection routing: ProxySQL / PgBouncer. Route writes to primary, reads to replicas.
- Lag monitoring: `Seconds_Behind_Master` (MySQL), `replay_lag` (PostgreSQL).

## Database Sharding (Ch 4)
- **Horizontal partitioning**: split rows across multiple database instances by shard key.
- Shard key choice is critical: high cardinality, even distribution, query-aligned.
- **Cross-shard queries** are expensive (scatter-gather). Design schema to keep related data on same shard.
- Resharding is painful → start with enough shards or use consistent hashing.

## Consistent Hashing for Sharding (Ch 5)
- Hash ring: nodes placed on ring by hash. Key → clockwise to nearest node.
- **Virtual nodes**: each physical node has 100-200 vnodes for even distribution.
- Adding/removing node: only ~1/N keys need remigration (vs rehashing everything).
- Used by: DynamoDB, Cassandra, Memcached, Redis Cluster.

## Service Discovery (Ch 6)
- **Client-side** (Eureka): client queries registry, chooses instance. More control, more complexity.
- **Server-side** (ALB): LB queries registry, routes request. Simpler client, centralized.
- **DNS-based** (Consul, Route 53): SRV records. Simple but TTL caching causes staleness.
- Health checks + deregistration. Service mesh (Istio/Linkerd) handles discovery + mTLS + observability.

## Kubernetes (Ch 7)
- **Pod**: smallest unit (1+ containers). **Service**: stable IP/DNS for pod set. **Deployment**: declarative pod management.
- **ReplicaSet** maintains desired pod count. Rolling updates replace pods incrementally.
- Networking: every pod gets an IP. Services use kube-proxy for load balancing. Ingress for external HTTP.
- Resource requests (scheduling guarantee) vs limits (hard cap). Always set both.

## Autoscaling (Ch 8)
- **HPA**: scale pods by CPU/memory/custom metrics. Target utilization threshold.
- **VPA**: right-size pod resources automatically. Don't run with HPA on same metric.
- **KEDA**: scale to/from zero based on external metrics (queue depth, Kafka lag).
- **Cluster Autoscaler**: adds/removes nodes when pods can't be scheduled.

## Multi-Region Systems (Ch 9)
- **Active-passive**: one primary region, standby for failover. Simpler, higher RTO.
- **Active-active**: both regions serve traffic. Lower latency, complex data consistency.
- Data locality: keep user data in their nearest region. Cross-region replication for global reads.
- Latency budget: intra-region ~1ms, cross-region ~50-200ms. Design around this.

## Monoliths, Microservices & DR (Ch 10)
- **Start monolith**, extract microservices only at organizational pain (>20 engineers, team conflicts).
- **Modular monolith**: one deployable with clear module boundaries + separate DB schemas. Best middle ground.
- **RTO** = max downtime. **RPO** = max data loss.
- DR strategies: Backup & Restore (hours) → Pilot Light (10-30 min) → Warm Standby (minutes) → Active-Active (seconds).
- Test DR quarterly — an untested DR plan is not a plan.

## Internet Infrastructure (Ch 11)
- **TCP**: reliable, ordered, 3-way handshake (1 RTT). Use connection pooling.
- **UDP**: connectionless, no guarantees. Used for DNS, video, gaming.
- **QUIC/HTTP/3**: reliability on UDP, 0-1 RTT handshake, no head-of-line blocking.
- **HTTP/2**: multiplexing on one TCP connection (free perf win).
- **DNS**: recursive resolution with TTL caching. Lower TTL before migrations.

## CI/CD & Deployment Strategies (Ch 12)
- **CI**: build + test every push. **CD**: auto-deploy (or prepare to deploy).
- **Rolling**: replace pods one-by-one, no downtime, requires backward compatibility. K8s default.
- **Blue-Green**: two environments, instant switchover/rollback, 2× cost.
- **Canary**: small % to new version, expand if healthy. Best for high-traffic systems.
- **Feature flags**: decouple deploy from release. Toggle at runtime.
- **GitOps**: Git = source of truth. ArgoCD syncs to cluster.

## Geohashing & Spatial Indexing (Ch 13)
- **Geohash**: encodes lat/lng to string. Nearby locations share prefix. `WHERE geohash LIKE '9q8yy%'` uses index.
- **Quadtree**: recursively divides 2D space into 4 quadrants. Adaptive density. Good for in-memory spatial index.
- **Edge problem**: query target cell + 8 neighboring cells to avoid boundary misses.
- Production: geohash for DB storage, Redis GEO for real-time, PostGIS for advanced spatial.
