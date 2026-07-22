# Volume IV: Messaging & Stream Processing

**Goal:** Move data between systems reliably, with ordering and delivery guarantees.

---

## Why This Volume Comes Fourth

Volume III ended with caching — optimizing reads. But backend systems also need to coordinate writes across services asynchronously. When a student submits an exam, you must grade it, notify them, update analytics, and sync with external systems. None of these should block the submission.

Messaging systems decouple producers from consumers in time, space, and failure. They are the backbone of event-driven architectures. This volume teaches the concepts first, then the tools.

---

## Chapters

| # | Chapter | Key Concepts |
|---|---------|-------------|
| 1 | [Message Queues vs. Event Streams](ch01-queues-vs-streams.md) | Conceptual distinction, commands vs events |
| 2 | [Ordering, Partitions, and Delivery Guarantees](ch02-ordering-delivery.md) | Partition-level order, at-least-once, exactly-once |
| 3 | [Consumer Groups and Partition Assignment](ch03-consumer-groups.md) | Scaling consumers, rebalancing, offset management |
| 4 | [Apache Kafka and Redpanda](ch04-kafka-redpanda.md) | Log architecture, KRaft, Kafka vs Redpanda tradeoffs |
| 5 | [RabbitMQ: Exchanges, Queues, and Routing](ch05-rabbitmq.md) | AMQP model, exchanges, bindings, quorum queues |
| 6 | [Celery and Distributed Task Queues](ch06-celery.md) | Task dispatch, workers, retry, result backends |
| 7 | [NATS and JetStream](ch07-nats-jetstream.md) | Lightweight messaging, JetStream persistence, use cases |
| 8 | [Dead Letter Queues and Poison Messages](ch08-dead-letter-queues.md) | Failure handling, retry strategies, DLQ patterns |
| 9 | [Backpressure and Flow Control](ch09-backpressure.md) | Consumer lag, flow control, rate limiting producers |
| 10 | [Stream Processing Fundamentals](ch10-stream-processing.md) | Windowing, stateful processing, Kafka Streams, Flink |
| 11 | [Event Sourcing and CQRS](ch11-event-sourcing-cqrs.md) | Event store, projections, command/query separation |
| 12 | [Technology Comparison and Selection](ch12-comparison.md) | When to use what, migration paths, decision framework |

---

## The Thread

**Why async?** (Ch 1) → **What guarantees?** (Ch 2-3) → **How does Kafka/Redpanda work?** (Ch 4) → **How does RabbitMQ work?** (Ch 5) → **How does Celery leverage queues?** (Ch 6) → **What about NATS?** (Ch 7) → **What about failures?** (Ch 8-9) → **How to process streams?** (Ch 10-11) → **Which to choose?** (Ch 12)

---

## Prerequisites

- Volume II, Ch 9 (Transactional Outbox — reliable event publishing)
- Volume II, Ch 10 (Idempotency — handling duplicates from at-least-once delivery)
- Volume III (Caching — understanding read/write separation that motivates CQRS)

---

## Version Information

| Technology | Latest Stable | Common in Production | Notes |
|------------|--------------|---------------------|-------|
| Apache Kafka | 4.3.1 (June 2026) | 3.x, 4.x | KRaft-only since 4.0; ZooKeeper removed |
| Redpanda | 26.1 (March 2026) | 24.x, 25.x, 26.x | Kafka-compatible, C++, no JVM |
| RabbitMQ | 4.1.x (2026) | 3.12+, 4.x | Quorum queues (Raft) since 3.8 |
| NATS | 2.14 (April 2026) | 2.10+ | CNCF incubating; JetStream for persistence |
| Celery | 5.4.x (2026) | 5.x | Python task queue; supports RabbitMQ/Redis backends |
| Amazon SQS | Managed | N/A | Serverless queue, no ordering (standard) or FIFO |
| Amazon Kinesis | Managed | N/A | Log-based, shard model |

---

## Primary References

- *Designing Data-Intensive Applications*, Chapter 11
- Kreps, J. (2013). "The Log: What every software engineer should know about real-time data's unifying abstraction."
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [RabbitMQ Documentation](https://www.rabbitmq.com/docs)
- [Celery Documentation](https://docs.celeryq.dev/)
- [NATS Documentation](https://docs.nats.io/)
- [Redpanda Documentation](https://docs.redpanda.com/)
