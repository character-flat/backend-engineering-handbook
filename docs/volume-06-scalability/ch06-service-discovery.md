# Chapter 6: Service Discovery

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Key Technologies:** Consul, etcd, Kubernetes DNS, AWS Cloud Map

---

## Problem Statement

Your API Gateway needs to route requests to the Grading Service. But the Grading Service has 10 instances that scale up/down dynamically. IP addresses change. How does the gateway know which instances exist and which are healthy?

---

## Internal Mechanism

### DNS-Based Discovery

```
  grading-service.internal → DNS → [10.0.1.5, 10.0.1.6, 10.0.1.7]
  
  Client resolves DNS, gets list of IPs, picks one.
  
  Pros: Universal, simple.
  Cons: DNS TTL causes stale entries. No health checking at DNS level.
```

### Registry-Based Discovery (Consul, etcd)

```
  Service starts → registers with Consul: {name: "grading", address: "10.0.1.5:8080", health: "/health"}
  Service stops → deregisters (or health check fails → removed)
  
  Client queries Consul: "give me healthy instances of grading service"
  Consul returns: [10.0.1.5:8080, 10.0.1.6:8080]
  
  Health checks: Consul periodically checks /health endpoint
  Unhealthy instances automatically removed from results.
```

### Kubernetes Service Discovery

In Kubernetes, service discovery is built-in:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: grading-service
spec:
  selector:
    app: grading
  ports:
    - port: 80
      targetPort: 8080
```

```
  Any pod in the cluster:
  http://grading-service:80 → Kubernetes routes to a healthy pod
  
  kube-proxy handles load balancing (iptables/IPVS rules).
  DNS: grading-service.namespace.svc.cluster.local → ClusterIP
  
  No Consul needed. Built into the platform.
```

### Service Mesh (Istio, Linkerd)

Sidecar proxy handles discovery, load balancing, retries, mTLS between services:

```
  Pod A → [Envoy sidecar] → network → [Envoy sidecar] → Pod B
  
  Sidecars handle:
  - Discovery (which pods serve this service?)
  - Load balancing (least connections)
  - Retries and circuit breaking
  - mTLS (encrypted service-to-service)
  - Observability (distributed tracing)
```

---

## Revision Box

- **DNS-based**: simplest. DNS TTL limits freshness. No health awareness.
- **Registry-based** (Consul/etcd): explicit registration + health checks. Client-side or proxy-side.
- **Kubernetes**: built-in. Service → selector → pods. kube-proxy handles routing.
- **Service mesh**: sidecar proxy. Discovery + LB + retries + mTLS + observability.
- For Kubernetes deployments: built-in discovery sufficient for most cases
- For multi-cloud/hybrid: Consul for cross-environment service discovery

**Next: [Kubernetes Fundamentals →](ch07-kubernetes.md)**
