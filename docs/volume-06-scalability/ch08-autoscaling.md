# Chapter 8: Autoscaling

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Key Technologies:** HPA, VPA, KEDA, Karpenter

---

## Internal Mechanism

### Horizontal Pod Autoscaler (HPA)

Scale pod count based on metrics:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: grading-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: grading-service
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

CPU > 70% average → scale up. CPU < 70% → scale down (with stabilization window to prevent flapping).

### KEDA (Kubernetes Event-Driven Autoscaling)

Scale based on **external metrics** — queue depth, Kafka lag, custom Prometheus metrics:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: grading-scaler
spec:
  scaleTargetRef:
    name: grading-service
  minReplicaCount: 1
  maxReplicaCount: 50
  triggers:
  - type: rabbitmq
    metadata:
      queueName: grading_tasks
      queueLength: "100"  # Scale when > 100 messages per pod
```

Queue depth > 100 per pod → add pods. Queue empty → scale to minimum. **This is the production standard for queue-driven autoscaling.**

### Vertical Pod Autoscaler (VPA)

Adjusts resource requests/limits based on actual usage. Restarts pods with new resources.

Use case: services where you don't know optimal CPU/memory. VPA observes and recommends.

### Scaling Strategies

| Metric | Scaler | Best For |
|--------|--------|----------|
| CPU/Memory | HPA | Web servers, API services |
| Queue depth | KEDA | Background workers (Celery, Kafka consumers) |
| Request rate | HPA (custom metrics) | API services with known capacity |
| Schedule | CronHPA | Predictable peaks (exam start time) |

---

## Revision Box

- **HPA**: scale pods by CPU/memory/custom metrics. The Kubernetes default.
- **KEDA**: scale by external event sources (queue depth, Kafka lag, Prometheus). Production standard for workers.
- **VPA**: adjust resource requests based on actual usage. Useful for right-sizing.
- Scale workers by **queue depth** (KEDA + RabbitMQ/Kafka), not CPU.
- Set `minReplicas` > 0 for latency-sensitive services (cold start avoidance).
- **Stabilization window**: prevent flapping (scale-down delay ~5 min).

**Next: [Multi-Region Systems →](ch09-multi-region.md)**
