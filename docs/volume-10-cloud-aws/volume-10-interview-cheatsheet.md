# Volume X: Interview Cheat Sheet

Use this 5 minutes before walking into an AWS / cloud architecture interview.

---

## The One-Liner Answers

| Question | Answer |
|----------|--------|
| Lambda vs Fargate vs EC2? | Lambda: event-driven, auto-scale. Fargate: managed containers. EC2: full VM control. Start Fargate. |
| Aurora vs RDS? | Aurora = AWS-optimized MySQL/PostgreSQL. 5× throughput, 15 replicas, auto-scaling storage. Choose Aurora. |
| DynamoDB partition key? | Determines data distribution. High-cardinality, even-access key. Bad key = hot partition = throttling. |
| SQS Standard vs FIFO? | Standard: unlimited throughput, at-least-once. FIFO: 3K msg/s, exactly-once, ordered. |
| SNS + SQS pattern? | Fan-out. One SNS topic publishes → multiple SQS queues subscribe and consume independently. |
| Kinesis vs SQS? | Kinesis: event stream, replay, real-time analytics. SQS: task queue, simple, serverless. |
| ALB vs NLB? | ALB: L7, HTTP routing, path/host rules. NLB: L4, TCP/UDP, lowest latency, static IP. |
| Security Group vs NACL? | SG: stateful, per-resource, allow-only. NACL: stateless, per-subnet, allow+deny. |
| S3 storage classes? | Standard → IA (30d) → Glacier Instant (90d) → Glacier Flexible → Deep Archive. Lifecycle rules automate. |
| What is DAX? | DynamoDB Accelerator. In-memory cache, microsecond reads, API-compatible. |
| How to reduce AWS bill? | Right-size (Compute Optimizer), Savings Plans (steady), Spot (batch), VPC endpoints (data transfer). |
| IAM best practices? | Roles > access keys. Least privilege. MFA on root. Service-linked roles for AWS services. |

---

## AWS Service Decision Tree

```
COMPUTE
  Event-driven / spiky?           → Lambda
  Containers, simple?             → Fargate (ECS)
  Need K8s ecosystem?             → EKS
  Need full VM control?           → EC2
  Batch / stateless?              → EC2 Spot (90% off)

DATABASE
  Relational?                     → Aurora (or RDS if cost-sensitive)
  Key-value / high-scale NoSQL?   → DynamoDB
  MongoDB-compatible?             → DocumentDB
  Caching?                        → ElastiCache (Redis)
  Redis as primary store?         → MemoryDB

MESSAGING
  Simple task queue?              → SQS
  Pub/sub fan-out?                → SNS → SQS
  Event stream with replay?       → Kinesis Data Streams
  Kafka API needed?               → MSK
  Event routing between services? → EventBridge
```

---

## VPC Architecture

```
┌─── VPC (10.0.0.0/16) ──────────────────────────────┐
│                                                      │
│  ┌─── Public Subnet (AZ-a) ──┐  ┌─── Public (AZ-b) ┐│
│  │  ALB, NAT Gateway          │  │  ALB, NAT Gateway ││
│  └────────────────────────────┘  └───────────────────┘│
│                                                      │
│  ┌─── Private Subnet (AZ-a) ─┐  ┌─── Private (AZ-b) ┐│
│  │  App servers (ECS/EC2)     │  │  App servers       ││
│  └────────────────────────────┘  └───────────────────┘│
│                                                      │
│  ┌─── Data Subnet (AZ-a) ────┐  ┌─── Data (AZ-b) ───┐│
│  │  RDS, ElastiCache          │  │  RDS replica       ││
│  └────────────────────────────┘  └───────────────────┘│
└──────────────────────────────────────────────────────┘

Rule: Public = internet-facing. Private = app tier. Data = DB tier.
      Security Groups between tiers. NACLs at subnet boundary.
```

---

## Cost Optimization Cheat Sheet

```
COMPUTE (40% of bill)
  ✓ Compute Optimizer recommendations (most teams 2-3× over-provisioned)
  ✓ Graviton instances (*g) = 20-40% better price/perf
  ✓ Savings Plans for steady-state (30-60% off)
  ✓ Spot for stateless/batch (60-90% off)
  ✗ Never Spot for databases or stateful services

DATA TRANSFER (15% of bill — hidden killer)
  ✓ VPC Endpoints for S3/DynamoDB (free, avoids NAT)
  ✓ Same-AZ placement when possible ($0 intra-AZ)
  ✓ CloudFront for egress ($0.085/GB vs $0.09 direct)
  ✓ Compress responses (gzip/brotli)

STORAGE (10% of bill)
  ✓ S3 Lifecycle rules (Standard → IA → Glacier → Deep Archive)
  ✓ EBS gp3 instead of gp2 (20% cheaper, better baseline)
  ✓ Delete unused snapshots and unattached EBS volumes

DATABASE (25% of bill)
  ✓ Reserved Instances for RDS/Aurora (30-60% off)
  ✓ DynamoDB On-Demand for spiky, Provisioned for steady
  ✓ Aurora Serverless v2 for dev/staging
```

---

## Principal-Level Keywords

- **Graviton price-performance** (not just "use ARM")
- **VPC Endpoints** (not just "reduce data transfer")
- **DAX vs ElastiCache** (not just "cache DynamoDB")
- **Lambda@Edge** (not just "CloudFront caching")
- **ADOT** (not just "use X-Ray")
- **Savings Plans vs Reserved** (not just "commit for discount")
- **S3 Intelligent-Tiering** (not just "lifecycle rules")

---

## Common Traps

**Trap:** "Lambda for everything."
**Answer:** Lambda has cold starts (100-500ms), 15-minute limit, and gets expensive at consistent high traffic. Fargate or EC2 are cheaper for steady-state workloads. Lambda excels for spiky, event-driven patterns.

**Trap:** "DynamoDB is always the right NoSQL choice."
**Answer:** DynamoDB requires careful partition key design. If you need complex queries, aggregations, or transactions across items, consider Aurora or DocumentDB.

**Trap:** "Multi-AZ means multi-region."
**Answer:** Multi-AZ = same region, different data centers (~2ms latency). Multi-region = different geographic regions (~50-200ms). Multi-AZ is for HA. Multi-region is for DR or global latency.

**Trap:** "S3 is just file storage."
**Answer:** S3 is the foundation of AWS data architecture: static hosting, data lakes (Parquet + Athena), backups, log archival, ML training data. 11 nines durability.
