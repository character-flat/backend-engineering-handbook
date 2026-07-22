# Chapter 8: API Gateways

---

**Volume:** V — API & Service Design
**Reviewed On:** July 2026
**Key Technologies:** Kong, Envoy, AWS API Gateway, NGINX, Traefik

---

## Problem Statement

Your platform has 12 microservices. Each needs authentication, rate limiting, logging, and CORS. Implementing these in every service = duplicated code, inconsistent behavior, security gaps. An **API Gateway** centralizes cross-cutting concerns at the edge.

---

## Internal Mechanism

### Gateway Responsibilities

```
  Client → [API Gateway] → Microservice
  
  Gateway handles:
  ├── Authentication (verify JWT, API key)
  ├── Rate limiting (per client/endpoint)
  ├── Request routing (path-based → service)
  ├── Load balancing (round-robin, least-conn)
  ├── TLS termination
  ├── Request/response transformation
  ├── CORS headers
  ├── Logging and metrics
  ├── Circuit breaking (to downstream services)
  └── Caching (for cacheable responses)
```

### BFF Pattern (Backend for Frontend)

Different clients need different API shapes:

```
  Mobile App → [Mobile BFF Gateway] → aggregates 3 services → lean response
  Web App   → [Web BFF Gateway]    → aggregates 5 services → rich response  
  Third Party → [Public API Gateway] → single service → versioned, documented
```

Each BFF is optimized for its client's needs. The mobile BFF returns minimal data (battery/bandwidth). The web BFF returns rich data. The public API is stable and versioned.

### Gateway vs. Service Mesh

- **API Gateway**: North-South traffic (client → services). Edge-level concerns.
- **Service Mesh** (Istio, Linkerd): East-West traffic (service → service). mTLS, retries, observability between services.

Both can coexist: gateway at the edge, service mesh internally.

---

## Revision Box

- API Gateway centralizes **cross-cutting concerns** at the edge (auth, rate limit, routing)
- Eliminates duplicated infrastructure code across services
- **BFF pattern**: different gateway per client type (mobile, web, public API)
- Gateway = North-South (client→service). Service Mesh = East-West (service→service).
- Popular: Kong, Envoy, AWS API Gateway, NGINX
- Don't put business logic in the gateway — keep it thin

---

## Connections

This concludes Volume V. You can now design APIs that are resource-oriented, versioned, paginated, authenticated, rate-limited, real-time capable, and properly gatewayed.

Volume VI tackles what happens when your system must serve 10× or 100× more traffic: **scalability** — load balancers, CDNs, sharding, Kubernetes, and multi-region architectures.

**Next Volume: [Scalability →](../volume-06-scalability/README.md)**
