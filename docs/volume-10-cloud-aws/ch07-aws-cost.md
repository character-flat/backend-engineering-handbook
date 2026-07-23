# Chapter 7: AWS Cost Optimization

---

**Volume:** X — AWS & Cloud Infrastructure
**Reviewed On:** July 2026

---

## The 80/20 of AWS Cost

```
  Typical AWS bill breakdown:
  
  ~40%  Compute (EC2, ECS, Lambda)
  ~25%  Database (RDS, DynamoDB, ElastiCache)
  ~15%  Data Transfer (cross-AZ, cross-region, internet egress)
  ~10%  Storage (S3, EBS)
  ~10%  Other (support, DNS, secrets, etc.)
```

## Key Strategies

### 1. Right-Size Instances

```
  Problem: m5.2xlarge running at 15% CPU average.
  Fix: downsize to m5.large (4× cheaper, still 60% headroom).
  
  Tool: AWS Compute Optimizer — analyzes CloudWatch metrics, recommends sizes.
  Rule: right-size every 3 months based on actual usage.
```

### 2. Pricing Models

| Model | Discount | Commitment | Best For |
|-------|----------|-----------|----------|
| On-Demand | 0% | None | Unpredictable, spiky workloads |
| Reserved (1yr) | ~30-40% | 1 year | Steady-state databases, base load |
| Reserved (3yr) | ~50-60% | 3 years | Established, predictable workloads |
| Savings Plan | ~30-40% | $/hr commitment | Flexible across instance types |
| Spot | ~60-90% | None (can be reclaimed) | Batch, CI/CD, stateless workers |

### 3. Data Transfer Costs (Hidden Killer)

```
  Free:     S3 → CloudFront, same-AZ EC2 → EC2
  Cheap:    Cross-AZ ($0.01/GB each way) — adds up with microservices
  Expensive: Internet egress ($0.09/GB), cross-region ($0.02/GB)
  
  Fix: 
  - Use VPC endpoints for S3/DynamoDB (free, stays in AWS network)
  - Keep chatty services in same AZ
  - Use CloudFront for egress (cheaper than direct)
  - Compress data before transfer
```

### 4. Storage Optimization

```
  S3: Lifecycle rules → IA (30 days) → Glacier (90 days) → Deep (365 days)
  EBS: Delete unused volumes. Snapshot old volumes and delete.
  RDS: Use Aurora I/O-Optimized for high-IOPS workloads (predictable pricing).
```

### 5. Serverless Where Appropriate

```
  Low traffic API (100 req/s):
  EC2 (m5.large, always on): ~$62/month
  Lambda (100 req/s × 200ms): ~$5/month
  
  High traffic API (10K req/s):
  Lambda: ~$500/month + cold start latency
  Fargate: ~$200/month (better at sustained load)
  
  Rule: Lambda for spiky/low traffic. Containers for sustained.
```

---

## Revision Box

- **Right-size** instances using Compute Optimizer — most teams are 2-3× over-provisioned
- **Savings Plans / Reserved**: 30-60% savings for predictable workloads. Commit yearly.
- **Spot instances**: 60-90% off for stateless/batch. NEVER for databases.
- **Data transfer**: the hidden cost. Use VPC endpoints, same-AZ placement, CloudFront for egress.
- **S3 lifecycle**: auto-transition to cheaper tiers. Delete what you don't need.
- **Lambda vs containers**: Lambda for spiky/low traffic. Fargate/ECS for sustained.
- Use **AWS Cost Explorer** + **Budgets** + **anomaly detection** for ongoing monitoring.
- Tag everything (`team`, `environment`, `service`) for cost allocation.
