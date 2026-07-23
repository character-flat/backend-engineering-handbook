# Volume IV: Interview Cheat Sheet

Use this 5 minutes before walking into a messaging/event-driven interview.

---

## The One-Liner Answers

| Question | Answer |
|----------|--------|
| Queue vs stream? | Queue: message consumed once, deleted. Stream: events retained, replayable, multiple consumers. |
| At-least-once vs exactly-once? | At-least-once: may deliver duplicates (common). Exactly-once: broker dedup + idempotent consumer (Kafka EOS). |
| How does Kafka guarantee ordering? | Per-partition ordering. Use partition key (e.g., user_id) to route related messages to same partition. |
| What is a consumer group? | Multiple consumers sharing partitions of a topic. Each partition consumed by exactly one group member. |
| What is a DLQ? | Dead Letter Queue. Messages that fail processing after max retries go here for investigation. |
| What is backpressure? | Mechanism to slow producers when consumers can't keep up. Prevents OOM and cascading failure. |
| Event sourcing? | Store every state change as an immutable event. Derive current state by replaying. Full audit trail. |
| CQRS? | Command Query Responsibility Segregation. Separate write model (events) from read model (projections). |
| RabbitMQ vs Kafka? | RabbitMQ: smart broker, task distribution, routing. Kafka: dumb broker, event log, replay, high throughput. |
| What is Celery? | Python distributed task queue. Broker (RabbitMQ/Redis) + workers + result backend. |
| Kafka consumer lag? | Gap between latest produced offset and consumer's committed offset. High lag = consumer falling behind. |
| What is CDC? | Change Data Capture. Stream database changes as events (Debezium reads WAL → Kafka). |

---

## Messaging Pattern Decision Tree

```
Task distribution (one consumer)?    → RabbitMQ / SQS
Event log with replay?               → Kafka / Kinesis
Simple pub/sub?                      → Redis Pub/Sub / SNS
Python async tasks?                  → Celery (+ RabbitMQ or Redis broker)
Lightweight, cloud-native?           → NATS
```

---

## Kafka Architecture

```
Producer → Topic (partitioned)
             ├── Partition 0: [msg0, msg3, msg6, ...]  ← Consumer A
             ├── Partition 1: [msg1, msg4, msg7, ...]  ← Consumer B
             └── Partition 2: [msg2, msg5, msg8, ...]  ← Consumer C
                                                          (Consumer Group)

Replication: each partition has 1 leader + N-1 followers
acks=all: write confirmed only when ALL in-sync replicas acknowledge
```

---

## Delivery Guarantee Implementation

```
At-most-once:   process → commit offset (may lose on crash)
At-least-once:  commit offset → process (may duplicate → need idempotent consumer)
Exactly-once:   Kafka transactions (read-process-write atomic) + idempotent producer

Idempotent consumer: INSERT ... ON CONFLICT DO NOTHING (using message_id)
```

---

## RabbitMQ Exchange Types

```
Direct:   route by exact routing key match
Fanout:   broadcast to ALL bound queues (pub/sub)
Topic:    route by pattern (audit.* matches audit.login)
Headers:  route by message header attributes
```

---

## Celery Quick Reference

```python
# Task definition
@app.task(bind=True, max_retries=3, acks_late=True)
def process_order(self, order_id):
    try:
        ...
    except TransientError as e:
        raise self.retry(exc=e, countdown=2 ** self.request.retries)

# acks_late=True: acknowledge AFTER processing (at-least-once)
# Always set max_retries + countdown (exponential backoff)
# Use task_id for idempotency: app.send_task(..., task_id=f"order-{order_id}")
```

---

## Principal-Level Keywords

- **Consumer lag** (not just "Kafka slow")
- **Partition rebalancing** (not just "add consumer")
- **Cooperative sticky assignor** (not just "rebalance")
- **Transactional outbox** (not just "publish event after write")
- **Compacted topic** (not just "Kafka stores data")
- **Prefetch count** (not just "RabbitMQ consumer config")
- **Saga orchestration** (not just "event-driven workflow")

---

## Common Traps

**Trap:** "Kafka guarantees exactly-once delivery."
**Answer:** Kafka provides exactly-once *semantics* with idempotent producers + transactions. But the consumer must also be idempotent — Kafka can't prevent your app from processing duplicates.

**Trap:** "More partitions = more throughput."
**Answer:** True up to a point. More partitions = more memory, longer rebalances, more open files. Start with `max(throughput/partition_throughput, consumer_count)`.

**Trap:** "RabbitMQ is slower than Kafka."
**Answer:** RabbitMQ handles ~50K msg/s per queue vs Kafka's millions. But for task distribution with complex routing, RabbitMQ is purpose-built and simpler.

**Trap:** "Event sourcing replaces a database."
**Answer:** Event store IS the source of truth, but you still need read-optimized projections (materialized views) for queries. That's CQRS.
