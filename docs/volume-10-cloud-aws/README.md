# Volume X: AWS & Cloud Infrastructure

**Goal:** Map backend concepts from Volumes I-IX to production AWS services. Know which service to reach for and why.

---

## Why This Volume Exists

Every concept in this handbook has an AWS service equivalent. Knowing "I need a message queue" is Volume IV knowledge. Knowing "I need SQS for simple tasks, Kinesis for event streams, and MSK for Kafka-compatible" is production knowledge. Interviewers at Amazon, startups on AWS, and cloud-native companies expect this mapping.

---

## Chapters

| # | Chapter | Key Concepts |
|---|---------|-------------|
| 1 | [AWS Compute](ch01-aws-compute.md) | EC2, ECS, EKS, Lambda, Fargate — when to use which |
| 2 | [AWS Database Services](ch02-aws-databases.md) | RDS, Aurora, DynamoDB, ElastiCache, DocumentDB, Keyspaces |
| 3 | [AWS Messaging & Streaming](ch03-aws-messaging.md) | SQS, SNS, Kinesis, MSK, EventBridge |
| 4 | [AWS Networking & CDN](ch04-aws-networking.md) | VPC, ALB/NLB, Route 53, CloudFront, API Gateway |
| 5 | [AWS Storage & Data](ch05-aws-storage.md) | S3, EBS, EFS, Glacier, data lake patterns |
| 6 | [AWS Observability & Security](ch06-aws-observability.md) | CloudWatch, X-Ray, IAM, KMS, Secrets Manager, WAF |
| 7 | [Cost Optimization](ch07-aws-cost.md) | Reserved instances, Spot, right-sizing, cost allocation |

---

## How to Read This Volume

Each chapter maps handbook concepts → AWS services. If you've read the previous volumes, this volume is a lookup table.
