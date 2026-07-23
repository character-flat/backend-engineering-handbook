# Chapter 4: AWS Networking & CDN

---

**Volume:** X — AWS & Cloud Infrastructure
**Reviewed On:** July 2026

---

## VPC (Virtual Private Cloud)

Your isolated network on AWS:

```
  VPC: 10.0.0.0/16 (65,536 IPs)
  │
  ├── Public Subnet (10.0.1.0/24): Internet-facing
  │   ├── ALB (load balancer)
  │   └── NAT Gateway (for private subnet outbound)
  │
  ├── Private Subnet (10.0.2.0/24): No direct internet
  │   ├── Application servers (ECS/EKS/EC2)
  │   └── Internal services
  │
  └── Private Subnet (10.0.3.0/24): Database tier
      ├── RDS instances
      └── ElastiCache
  
  Security Groups: stateful firewall per resource (allow rules only)
  NACLs: stateless firewall per subnet (allow + deny rules)
```

**Multi-AZ**: spread subnets across 2-3 Availability Zones for HA.

## Load Balancers

| | ALB (Application) | NLB (Network) |
|---|---|---|
| Layer | L7 (HTTP/HTTPS) | L4 (TCP/UDP) |
| Routing | Path, host, header-based | IP, port |
| WebSocket | ✓ | ✓ |
| TLS termination | ✓ | ✓ (or pass-through) |
| Latency | ~ms | ~μs (lowest) |
| Use case | Web APIs, microservices | gRPC, gaming, extreme perf |
| Price | Per hour + LCU | Per hour + NLCU |

## Route 53 (DNS)

```
  Routing policies:
  Simple:        → one IP
  Weighted:      → 80% to server A, 20% to server B (canary, Vol VI Ch 12)
  Latency-based: → route to nearest region
  Failover:      → primary region; if unhealthy → DR region
  Geolocation:   → users in EU → EU servers; US → US servers
  
  Health checks: Route 53 checks endpoint health every 10-30s.
  If unhealthy → automatically reroute traffic.
```

## CloudFront (CDN)

```
  400+ edge locations globally. (Vol VI, Ch 2)
  
  Static: S3 origin → CloudFront → edge cache → user (~5ms)
  Dynamic: ALB origin → CloudFront → edge (TLS termination, HTTP/3) → origin (~50ms)
  
  Lambda@Edge / CloudFront Functions: run code at the edge
  (auth, redirects, header manipulation, A/B testing)
```

## API Gateway

```
  REST API:     Fully managed, throttling, caching, auth, usage plans
  HTTP API:     Cheaper, simpler, lower latency (~$1/million vs ~$3.50/million)
  WebSocket:    Managed WebSocket connections (chat, live updates)
  
  API Gateway → Lambda: serverless API pattern
  API Gateway → ALB → ECS: container-based API with managed gateway
```

---

## Revision Box

- **VPC**: isolated network. Public subnets (internet-facing) + Private subnets (internal). Multi-AZ for HA.
- **ALB** (L7): HTTP routing, path-based, WebSocket. **NLB** (L4): TCP/UDP, lowest latency.
- **Route 53**: managed DNS. Latency-based, failover, geo routing. Health checks built-in.
- **CloudFront**: 400+ PoPs. Cache static from S3, accelerate dynamic from ALB. Lambda@Edge for edge compute.
- **API Gateway**: managed REST/HTTP/WebSocket API. Throttling, auth, caching. HTTP API = cheaper for most cases.
- **Security Groups**: per-resource firewall (stateful, allow-only). **NACLs**: per-subnet (stateless, allow+deny).
