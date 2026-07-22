# Chapter 2: Ordering, Partitions, and Delivery Guarantees

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026

---

## Problem Statement

Your examination platform publishes grade events: `{student: 7891, score: 85}`. Two things depend on order:

1. A student submits, then modifies their answer, then submits final. If the grading service processes these out of order, the grade is wrong.
2. Two DIFFERENT students submit simultaneously. The grading system does not care about the order between them — only within each student.

How does a messaging system guarantee order? And what delivery promise does it make when things fail?

---

## Internal Mechanism

### Partitions and Ordering

Kafka/Redpanda guarantee ordering **within a partition**, not globally across a topic.

```
  Topic: "exam.submissions" (4 partitions)
  
  Partition 0: [sub_A1, sub_A2, sub_A3]    ← Student A's events, in order
  Partition 1: [sub_B1, sub_B2]             ← Student B's events, in order
  Partition 2: [sub_C1, sub_C2, sub_C3]    ← Student C's events, in order
  Partition 3: [sub_D1]                     ← Student D's events, in order
  
  Partition key = student_id
  All events for the same student go to the same partition → ordered.
  Events for different students are in different partitions → no ordering guarantee between them.
```

**Partition key selection** is the most critical design decision in event streaming:

- Same partition key → same partition → ordered
- Different partition keys → potentially different partitions → no ordering between them

```python
# Kafka producer
producer.send(
    topic="exam.submissions",
    key=str(student_id).encode(),  # partition key = student_id
    value=serialize(submission_event)
)
# All events for student 7891 go to the same partition → processed in order
```

### Why Not Global Ordering?

Global ordering (across all partitions) requires a single partition — which means a single consumer. Throughput is limited to what one consumer can process. For high-throughput systems (millions of events/sec), this is unacceptable.

**Tradeoff:** More partitions = more parallelism = higher throughput, but ordering is only per-partition.

### Delivery Guarantees

| Guarantee | Meaning | Failure behavior |
|-----------|---------|-----------------|
| **At-most-once** | Message delivered 0 or 1 times | On failure, message may be lost |
| **At-least-once** | Message delivered 1 or more times | On failure, message may be duplicated |
| **Exactly-once** | Message delivered exactly 1 time | No loss, no duplicates (expensive) |

**At-most-once (fire-and-forget):**
```
  Producer sends → Broker receives → no ACK to producer
  If broker crashes before writing: message lost. Producer doesn't retry.
  Fast, but lossy.
```

**At-least-once (ACK + retry):**
```
  Producer sends → Broker writes → ACK to producer
  If ACK is lost: producer retries → broker gets the message twice.
  No loss, but possible duplicates.
  
  THIS IS THE DEFAULT IN KAFKA AND RABBITMQ.
```

**Exactly-once in Kafka (idempotent producer + transactions):**
```
  Producer sends with sequence number → Broker deduplicates by (producer_id, sequence)
  Combined with transactional consume-transform-produce for end-to-end exactly-once.
  Expensive (requires transactions), but correct.
```

### Practical Reality

Most production systems use **at-least-once delivery + idempotent consumers** (Volume II, Ch 10). This is simpler and more performant than Kafka's exactly-once transactions, and works across different messaging systems.

```
  At-least-once delivery + Idempotency key on consumer = Exactly-once business effect
```

### RabbitMQ Ordering

RabbitMQ provides ordering **per-queue** when there is a single consumer. With multiple competing consumers, messages may be processed out of order (because consumer A takes msg1 and consumer B takes msg2, but B finishes first).

**RabbitMQ single-active-consumer** (since 3.8): Only one consumer is active at a time per queue, preserving order. If that consumer fails, the next takes over.

---

## Production Example

**Payment Processing: Ordering by Account**

```
  Events: debit $50, credit $30, debit $20
  
  If processed out of order (credit before first debit):
  Balance might go negative → overdraft fee triggered incorrectly
  
  Solution: Partition by account_id
  All events for the same account → same partition → strict order
```

---

## Revision Box

- Kafka/Redpanda guarantee order **within a partition**, not globally
- **Partition key** determines which partition an event goes to — choose carefully
- More partitions = more throughput, but only per-partition ordering
- **At-most-once**: fast, lossy. **At-least-once**: safe, may duplicate. **Exactly-once**: expensive.
- Production standard: at-least-once + idempotent consumers
- RabbitMQ: order per-queue with single consumer; competing consumers break ordering
- Global ordering requires a single partition (single consumer) — limits throughput

---

## Connections

We know events go to partitions. But how do multiple consumers coordinate? How does Kafka ensure each partition is consumed by exactly one consumer in a group? What happens during rebalancing?

**Next: [Consumer Groups and Partition Assignment →](ch03-consumer-groups.md)**
