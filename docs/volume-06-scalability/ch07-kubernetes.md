# Chapter 7: Kubernetes Fundamentals

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Latest Stable:** Kubernetes 1.32 (2026)
**Official Documentation:** [kubernetes.io/docs](https://kubernetes.io/docs/)

---

## Problem Statement

You have 12 microservices. Each needs: multiple instances, health checks, rolling deployments, auto-restart on failure, resource limits, secrets management, and networking. Managing this with bare VMs or Docker Compose doesn't scale operationally.

Kubernetes orchestrates containers: deployment, scaling, networking, and self-healing.

---

## Internal Mechanism

### Core Objects

```
  Pod:         Smallest deployable unit. 1+ containers sharing network/storage.
  Deployment:  Manages Pod replicas. Handles rolling updates.
  Service:     Stable network endpoint → routes to healthy Pods.
  Ingress:     HTTP routing from external traffic to Services.
  ConfigMap:   Configuration data (non-sensitive).
  Secret:      Sensitive data (passwords, keys). Base64 (encrypted at rest with KMS).
```

### Architecture

```
  Control Plane:
  ├── etcd (Raft cluster — Volume II, Ch 4-6) ← all cluster state
  ├── kube-apiserver ← RESTful API for all operations
  ├── kube-scheduler ← assigns Pods to Nodes
  └── kube-controller-manager ← reconciles desired vs actual state
  
  Worker Nodes:
  ├── kubelet ← runs Pods, reports health
  ├── kube-proxy ← network routing rules (iptables/IPVS)
  └── Container runtime (containerd) ← runs containers
```

### Deployment Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grading-service
spec:
  replicas: 4
  selector:
    matchLabels:
      app: grading
  template:
    metadata:
      labels:
        app: grading
    spec:
      containers:
      - name: grading
        image: exam-platform/grading:v2.3.1
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "1000m"
            memory: "1Gi"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          periodSeconds: 5
```

### Key Concepts

- **Liveness probe**: "Is the container alive?" Failure → restart container.
- **Readiness probe**: "Is the container ready for traffic?" Failure → remove from Service endpoints.
- **Rolling update**: Replace pods one-at-a-time. Zero downtime if readiness probe is correct.
- **Resource requests**: Scheduler uses these to place pods. **Limits**: OOM kill if exceeded.

---

## Revision Box

- **Pod**: 1+ containers sharing network. **Deployment**: manages replicas + rolling updates.
- **Service**: stable endpoint routing to healthy pods. **Ingress**: external HTTP routing.
- **etcd**: stores all cluster state (Raft consensus — Vol II, Ch 4)
- **Liveness**: restart if unhealthy. **Readiness**: remove from traffic if not ready.
- Resource **requests** = scheduling guarantee. **Limits** = hard cap (OOM kill).
- Rolling updates: gradual pod replacement. Rollback with `kubectl rollout undo`.
- Always set resource requests AND limits. Always define health probes.

**Next: [Autoscaling →](ch08-autoscaling.md)**
