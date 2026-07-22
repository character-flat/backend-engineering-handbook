# Chapter 1: Load Balancers

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Key Technologies:** NGINX, HAProxy, Envoy, AWS ALB/NLB, GCP Cloud Load Balancing

---

## Internal Mechanism

### L4 (Transport) vs. L7 (Application) Load Balancing

**L4 (TCP/UDP):** Routes based on IP:port. Cannot inspect HTTP headers, URL path, or cookies. Fast — just forwards packets.

```
  Client → [L4 LB] → Server A (based on IP hash or round-robin)
  
  The LB sees: source IP, destination port. Nothing else.
  Cannot route /api to service A and /static to service B.
```

**L7 (HTTP/HTTPS):** Inspects HTTP request. Routes by URL path, headers, cookies. Can modify requests. TLS termination.

```
  Client → [L7 LB] → /api/* → API servers
                    → /static/* → CDN/static servers
                    → /ws/* → WebSocket servers
  
  Can add headers, strip paths, retry on 502, cache responses.
```

### Algorithms

| Algorithm | Behavior | Best For |
|-----------|----------|----------|
| Round-Robin | Rotate through servers sequentially | Homogeneous servers, stateless apps |
| Least Connections | Route to server with fewest active connections | Variable request duration |
| IP Hash | Same client IP → same server | Session affinity without cookies |
| Weighted | Proportional to server capacity | Heterogeneous hardware |
| Random (two choices) | Pick 2 random servers, choose least loaded | Large clusters (Netflix) |

### Health Checks

```
  LB → HTTP GET /health → 200 OK (healthy) or 503/timeout (unhealthy)
  
  If unhealthy:
  - Remove from rotation (stop sending traffic)
  - Continue checking periodically
  - When healthy again: re-add (optionally with warm-up period)
  
  Critical: /health endpoint must be lightweight and NOT share the main thread pool
  (Volume II, Ch 12 — health check isolation)
```

### Session Affinity (Sticky Sessions)

When a client must always reach the same backend (WebSocket, in-memory session):

```
  Client → LB → Set-Cookie: SERVERID=server_a
  Next request: Cookie: SERVERID=server_a → route to server_a
  
  Problem: if server_a dies, client loses session.
  Better: externalize state (Redis for sessions, Volume III) → no affinity needed.
```

---

## Revision Box

- **L4**: fast, TCP-level routing, no content inspection
- **L7**: HTTP-aware, path-based routing, TLS termination, request modification
- **Algorithms**: round-robin (simple), least-connections (variable load), weighted (heterogeneous)
- **Health checks**: isolate from main app; unhealthy = remove from rotation
- Prefer **stateless services** (no session affinity) — externalize state to Redis/DB
- L7 enables: path-based routing, retries on 502, header-based routing, canary deployments

**Next: [Reverse Proxies and CDNs →](ch02-cdn-proxy.md)**
