# Chapter 1: AWS Compute

---

**Volume:** X — AWS & Cloud Infrastructure
**Reviewed On:** July 2026

---

## Decision Tree

```
  Need to run code?
  │
  ├── Short-lived (<15 min), event-driven, sporadic?
  │   └── AWS Lambda (serverless, pay per invocation)
  │
  ├── Containers with Kubernetes?
  │   └── Amazon EKS (managed K8s, Vol VI Ch 7)
  │
  ├── Containers without Kubernetes?
  │   └── Amazon ECS + Fargate (managed containers, no servers to manage)
  │
  ├── Full VM control needed?
  │   └── Amazon EC2 (virtual machines)
  │
  └── Batch processing (large-scale, fault-tolerant)?
      └── AWS Batch (managed batch compute)
```

## Service Comparison

| Service | Abstraction | Scaling | Startup Time | Cost Model | Best For |
|---------|-----------|---------|-------------|-----------|----------|
| **Lambda** | Function | Auto (0→thousands) | ~100ms-1s cold start | Per invocation + duration | Event handlers, webhooks, light APIs |
| **Fargate** | Container | Auto (task-level) | ~30s | Per vCPU + memory/hour | Microservices without managing servers |
| **ECS on EC2** | Container | Auto (instance + task) | ~minutes | EC2 instance pricing | Cost-optimized containers |
| **EKS** | K8s pod | HPA/KEDA (Vol VI Ch 8) | ~seconds (pod) | EC2/Fargate + K8s control plane ($0.10/hr) | K8s ecosystem, multi-cloud portability |
| **EC2** | VM | ASG | ~minutes | On-demand/Reserved/Spot | Full control, GPU, custom AMI |

## Key Patterns

**Lambda + API Gateway** = Serverless REST API:
```
  Client → API Gateway → Lambda → DynamoDB
  Zero servers. Auto-scales to millions of requests. Pay per request.
  But: cold starts, 15-min timeout, 10GB memory limit, no WebSocket state.
```

**ECS Fargate** = Containerized microservices without managing EC2:
```
  ALB → ECS Service (Fargate) → Task (container) → RDS/ElastiCache
  Auto-scales tasks. No EC2 patching. ~30s task startup.
```

**EKS** = Full Kubernetes on AWS:
```
  ALB (Ingress) → EKS → Pods → Services
  Use when: already on K8s, need multi-cloud, complex scheduling.
  Avoid when: small team, simple workloads (use Fargate instead).
```

## EC2 Instance Types (Key Families)

| Family | Optimized For | Example Use |
|--------|--------------|-------------|
| **t3/t4g** | Burstable, general | Dev/test, light APIs |
| **m6i/m7g** | Balanced CPU/memory | Web servers, app servers |
| **c6i/c7g** | CPU-intensive | Grading, encoding, ML inference |
| **r6i/r7g** | Memory-intensive | Redis, in-memory DB, large buffer pools |
| **i3/i4i** | Storage-optimized | Database, Elasticsearch |
| **g5/p4d** | GPU | ML training, video processing |

**Graviton (ARM)**: `*g` variants (m7g, c7g, r7g). 20-40% better price-performance than Intel. Use unless you need x86-specific software.

## Spot Instances

Up to **90% cheaper** than on-demand. AWS can reclaim with 2-min warning.

**Use for:** batch processing, Celery workers, CI/CD runners, stateless tasks.
**Never for:** databases, stateful services, user-facing APIs.

```
  On-demand: m6i.xlarge = $0.192/hr
  Spot:      m6i.xlarge = ~$0.058/hr (70% savings)
  Reserved:  m6i.xlarge = ~$0.120/hr (1-year, 37% savings)
  Savings Plan: commit to $/hr → auto-applies to cheapest option
```

---

## Revision Box

- **Lambda**: serverless, event-driven, 0-to-scale, cold starts, 15-min limit
- **Fargate**: managed containers without EC2. Best for small-medium microservices.
- **ECS on EC2**: containers on your EC2 instances. Better cost control.
- **EKS**: managed Kubernetes. Use only if you need K8s ecosystem.
- **EC2**: full VM control. Graviton (`*g`) for 20-40% better price-performance.
- **Spot**: 90% cheaper, can be reclaimed. Use for stateless/batch work only.
- Start with **Fargate** (simplest), move to **EKS** (if K8s needed) or **EC2** (if cost-optimizing).
