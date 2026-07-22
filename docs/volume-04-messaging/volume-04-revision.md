# Volume IV: 30-Minute Revision

---

## Message Queues vs Event Streams (Ch 1)
- **Queue**: destructive read, competing consumers, "do this work"
- **Stream**: persistent log, independent consumers, "this happened"
- Commands → queues; Events → streams. Modern systems blur the line.
- Kafka 4.x is KRaft-only (ZooKeeper removed). Redpanda 26.x. NATS 2.14. RabbitMQ 4.x. Celery 5.x.

## Ordering and Delivery (Ch 2)
- Order guaranteed **within a partition** (Kafka/Redpanda), not globally
- **Partition key** = routing decision. Same key → same partition → ordered.
- At-most-once (lossy), at-least-once (default, may duplicate), exactly-once (expensive)
- Production: at-least-once + idempotent consumers = exactly-once business effects

## Consumer Groups (Ch 3)
- Consumer group: each partition assigned to exactly one consumer
- More consumers than partitions = idle consumers
- Manual commit after processing = at-least-once (safe default)
- Rebalancing: brief pause when group membership changes
- RabbitMQ equivalent: competing consumers + ACKs + prefetch

## Kafka and Redpanda (Ch 4)
- Kafka: partitioned, replicated commit log. `acks=all` + `min.insync.replicas=2` for durability
- KRaft (4.0+): metadata via internal Raft. No ZooKeeper. Faster failover.
- Redpanda: Kafka API, C++, lower latency, simpler ops. Drop-in replacement.
- Key config: `enable.idempotence=true`, `replication.factor=3`

## RabbitMQ (Ch 5)
- **AMQP model**: Producer → Exchange → Binding → Queue → Consumer
- **Exchange types**: direct (exact match), fanout (broadcast), topic (wildcards), headers
- **Quorum queues** (3.8+): Raft-replicated. Classic queues deprecated.
- **Priority queues**: native (Kafka has none)
- **Prefetch**: controls consumer concurrency, provides backpressure
- `durable=true` ≠ replicated. Quorum queues = HA.
- RabbitMQ for routing/priority/RPC. Kafka for replay/throughput/event sourcing.

## Celery (Ch 6)
- Python distributed task queue: Client → Broker (RabbitMQ/Redis) → Workers → Result Backend
- `task.delay(args)` = enqueue. Workers pull and execute.
- **Task routing**: different queues for different task types (bulkhead)
- **Pools**: prefork (CPU-bound: concurrency=cores), gevent (I/O-bound: concurrency=100+)
- **Pass IDs, not objects**. All tasks must be **idempotent**.
- **Retry**: `max_retries`, exponential backoff, `autoretry_for`
- **Canvas**: chain (sequential), group (parallel), chord (parallel + callback)
- Use `ignore_result=True` for fire-and-forget tasks
- RabbitMQ recommended as broker for production

## NATS and JetStream (Ch 7)
- Core NATS: fire-and-forget pub/sub, sub-ms latency, no persistence
- JetStream: adds persistence, replay, consumer groups, at-least-once
- Single binary, 20MB RAM. CNCF incubating.
- Built-in KV store and object store.

## Dead Letter Queues (Ch 8)
- DLQ: holding area for messages that exhaust retries
- Prevents poison messages from blocking the queue
- RabbitMQ: Dead Letter Exchange (DLX). Kafka: retry topics + DLQ topic. Celery: custom handler.
- Alert on DLQ depth > 0 for critical queues

## Backpressure (Ch 9)
- Backpressure slows producers when consumers can't keep up
- RabbitMQ: memory alarms block publishers; prefetch limits consumer
- Kafka: monitor consumer lag; scale consumers or accept latency
- Strategies: reject/shed, bounded queues, auto-scale, batch processing

## Stream Processing (Ch 10)
- Continuous computation over unbounded streams
- **Windowing**: tumbling (fixed), sliding (overlapping), session (gap-based)
- **Stateful processing**: maintain aggregates incrementally
- Flink for complex processing; Kafka Streams for embedded; Celery is NOT stream processing

## Event Sourcing and CQRS (Ch 11)
- **Event Sourcing**: event log is source of truth; state derived by replay
- **CQRS**: separate write model (events) from read model (projections)
- Benefits: audit trail, temporal queries, replay. Costs: complexity, eventual consistency.
- Don't use for simple CRUD. Use for financial systems, audit-heavy domains.

## Technology Selection (Ch 12)
- Kafka: largest ecosystem, highest throughput, replay, event backbone
- Redpanda: Kafka-compatible, lower latency, no JVM, simpler ops
- RabbitMQ: routing, priorities, RPC, task-oriented workloads
- NATS: lightweight, sub-ms, edge/IoT, all-in-one messaging
- Celery: Python task queue over RabbitMQ/Redis; retries, scheduling, workflows
- Most architectures use MULTIPLE technologies for different patterns

---

## Quick Decision Guide

| Need | Technology |
|------|-----------|
| Event replay/sourcing | Kafka or Redpanda |
| Python async tasks | Celery + RabbitMQ |
| Complex routing/priority | RabbitMQ |
| Lightweight service mesh | NATS |
| Lowest tail latency (stream) | Redpanda |
| Largest ecosystem | Kafka |
| Edge/IoT (tiny footprint) | NATS |
| Task scheduling + retries | Celery |
