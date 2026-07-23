# Chapter 3: AWS Messaging & Streaming

---

**Volume:** X — AWS & Cloud Infrastructure
**Reviewed On:** July 2026

---

## Handbook Mapping

| Handbook Concept | AWS Service |
|-----------------|-------------|
| Message Queue (Vol IV Ch 1) | **Amazon SQS** |
| Pub/Sub (Vol IV Ch 1) | **Amazon SNS** |
| Kafka (Vol IV Ch 4) | **Amazon MSK** (managed Kafka) |
| Event Streams (Vol IV Ch 1) | **Amazon Kinesis Data Streams** |
| Event-driven routing | **Amazon EventBridge** |
| Celery broker (Vol IV Ch 6) | **SQS** (or ElastiCache Redis) |

## Quick Decision

```
  Simple task queue / decoupling?      → SQS
  Fan-out (one event → many consumers)? → SNS + SQS (fan-out pattern)
  Event streaming with replay?          → Kinesis Data Streams
  Need Kafka compatibility?             → MSK (managed Kafka)
  Event routing between AWS services?   → EventBridge
```

## SQS (Simple Queue Service)

```
  Producer → [SQS Queue] → Consumer (polls)
  
  Standard Queue: at-least-once, best-effort ordering, ~unlimited throughput
  FIFO Queue: exactly-once, strict ordering, 3,000 msg/s (with batching)
  
  Visibility timeout: message invisible to other consumers while being processed.
  Dead-letter queue: messages that fail N times → moved to DLQ (Vol IV, Ch 8).
  Long polling: reduce empty responses (wait up to 20s for messages).
  
  Retention: 1 min to 14 days (default 4 days).
  Max message size: 256KB (use S3 for larger payloads).
```

## SNS (Simple Notification Service)

```
  Publisher → [SNS Topic] → Fan-out to:
                             ├── SQS Queue A
                             ├── SQS Queue B
                             ├── Lambda Function
                             ├── HTTP/HTTPS endpoint
                             ├── Email
                             └── SMS
  
  SNS + SQS = Fan-out pattern (one event triggers multiple consumers).
  Use for: notifications, event fan-out, cross-service communication.
```

## Kinesis vs SQS vs MSK

| | SQS | Kinesis Data Streams | MSK (Kafka) |
|---|-----|---------------------|-------------|
| Model | Queue (consume & delete) | Stream (retain & replay) | Stream (retain & replay) |
| Ordering | FIFO only (limited) | Per-shard | Per-partition |
| Replay | No | Yes (up to 365 days) | Yes (configurable retention) |
| Throughput | ~unlimited (standard) | Per-shard (1MB/s in, 2MB/s out) | Per-partition |
| Scaling | Automatic | Add/remove shards | Add brokers/partitions |
| Management | Serverless | Serverless (On-demand mode) | You manage brokers |
| Cost | Per request | Per shard-hour + data | Per broker-hour + storage |
| **Use when** | Task queue, decoupling | Event streaming (AWS native) | Kafka ecosystem, migration |

---

## Revision Box

- **SQS**: serverless queue. Standard (fast, at-least-once) or FIFO (ordered, exactly-once). DLQ support built-in.
- **SNS**: pub/sub fan-out. One message → many subscribers (SQS, Lambda, HTTP, email, SMS).
- **SNS + SQS**: the AWS fan-out pattern. SNS publishes, multiple SQS queues consume independently.
- **Kinesis**: event stream with replay. Shard-based. On-demand mode for serverless scaling.
- **MSK**: managed Kafka. Use when you need Kafka APIs, connectors, or migrating from self-hosted Kafka.
- **EventBridge**: event bus for routing between AWS services and SaaS. Rules-based filtering.
- **Celery on AWS**: use SQS as broker (simple) or ElastiCache Redis (if you need result backend).
