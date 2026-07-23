# Volume X: 30-Minute Revision

Speed-run every AWS service mapping in Volume X. Use before cloud-focused interviews or architecture reviews.

---

## AWS Compute (Ch 1)
- **Lambda**: serverless, event-driven, auto-scale 0→thousands, cold starts (~200ms), 15-min limit. Best for spiky/low traffic.
- **Fargate**: managed containers without EC2, ~30s startup. Best default for microservices.
- **EKS**: managed K8s. Use only if you need K8s ecosystem or multi-cloud portability.
- **EC2**: full VM control. **Graviton** (`*g`) = 20-40% better price-performance. **Spot** = 90% off for stateless/batch.
- Decision tree: Lambda (event-driven) → Fargate (simplest containers) → EKS (K8s needed) → EC2 (cost-optimizing).

## AWS Databases (Ch 2)
- **Aurora**: AWS-optimized MySQL/PostgreSQL. 5× throughput, auto-scaling storage, 15 replicas, ~30s failover. Choose over RDS.
- **DynamoDB**: serverless NoSQL, auto-scales, single-digit ms. Partition key is critical. **DAX** for microsecond cache. Global Tables for multi-region.
- **ElastiCache** (Redis): managed caching. **MemoryDB**: Redis-compatible but durable (multi-AZ) when Redis is primary store.
- Decision: RDS/Aurora for relational, DynamoDB for high-scale key-value, DocumentDB for MongoDB-compatible.

## AWS Messaging & Streaming (Ch 3)
- **SQS**: serverless queue. Standard (at-least-once, unlimited throughput) vs FIFO (exactly-once, 3K msg/s). Built-in DLQ.
- **SNS + SQS = fan-out pattern**. One SNS topic → multiple SQS queues consume independently.
- **Kinesis**: event stream with replay (up to 365 days). Shard-based. **MSK** = managed Kafka (for Kafka API compatibility).
- **EventBridge**: rules-based event routing between AWS services and SaaS.

## AWS Networking & CDN (Ch 4)
- **VPC**: isolated network. Public subnet (ALB, NAT) + private subnets (app, DB). Multi-AZ for HA.
- **ALB** (L7, HTTP routing) vs **NLB** (L4, TCP/UDP, lowest latency).
- **Route 53**: latency/failover/geo DNS routing. **CloudFront**: 400+ PoPs, S3 static + ALB dynamic caching.
- **Security Groups** (stateful, per-resource) vs **NACLs** (stateless, per-subnet).
- **API Gateway** for managed REST/HTTP/WebSocket APIs.

## AWS Storage & Data (Ch 5)
- **S3**: unlimited objects, 11 nines durability. Lifecycle: Standard → IA (30d) → Glacier (90d) → Deep Archive (365d).
- **EBS**: block storage for EC2. `gp3` for most, `io2` for high-IOPS databases. Snapshots for backups.
- **Data lake pattern**: S3 (Parquet) + Athena (serverless SQL) = cheap analytics at scale.
- Always enable **versioning + encryption** on production S3 buckets.

## AWS Observability & Security (Ch 6)
- **CloudWatch**: metrics + logs + alarms + dashboards. **X-Ray**: distributed tracing. **ADOT** for open-source OTel.
- **IAM**: roles > access keys. Least privilege. MFA on root. Audit with Access Analyzer.
- **KMS**: managed encryption. **Secrets Manager**: auto-rotate credentials, never hardcode.
- **WAF**: L7 firewall on ALB/CloudFront (block SQLi, XSS). **Shield**: DDoS protection.

## Cost Optimization (Ch 7)
- Bill breakdown: ~40% compute, ~25% DB, ~15% data transfer, ~10% storage, ~10% other.
- **Right-size** with Compute Optimizer (most teams 2-3× over-provisioned). Review every 3 months.
- **Savings Plans / Reserved** (30-60% off steady-state). **Spot** (60-90% off stateless/batch). Never Spot for DBs.
- **Data transfer = hidden killer**. VPC endpoints (free), same-AZ placement, CloudFront for egress.
- Tag everything for cost allocation.
