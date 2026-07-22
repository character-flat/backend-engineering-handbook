# Chapter 3: Consumer Groups and Partition Assignment

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026

---

## Problem Statement

Your grading service has 4 instances behind a load balancer. The `exam.submissions` topic has 8 partitions. Each partition must be consumed by exactly one instance — no duplicates, no gaps. If an instance crashes, its partitions must be reassigned to survivors.

This is the **consumer group** mechanism — how multiple consumers coordinate to process a topic in parallel.

---

## Internal Mechanism

### Consumer Group Model (Kafka/Redpanda)

A **consumer group** is a named set of consumers that collectively consume a topic. Each partition is assigned to exactly ONE consumer in the group.

```
  Topic: exam.submissions (8 partitions)
  Consumer Group: "grading-service"
  
  Consumer A: partitions [0, 1, 2, 3]     ← handles 4 partitions
  Consumer B: partitions [4, 5, 6, 7]     ← handles 4 partitions
  
  If Consumer C joins:
  Consumer A: partitions [0, 1, 2]
  Consumer B: partitions [3, 4, 5]
  Consumer C: partitions [6, 7]
  
  If Consumer A crashes:
  Consumer B: partitions [0, 1, 2, 3, 4, 5]  ← rebalanced
  Consumer C: partitions [6, 7]
```

**Rules:**
- Each partition → exactly one consumer in the group
- If consumers > partitions → some consumers are idle
- If partitions > consumers → some consumers handle multiple partitions
- Multiple consumer groups can read the same topic independently

### Offset Management

Each consumer tracks its position (offset) per partition:

```
  Partition 3: [ev0, ev1, ev2, ev3, ev4, ev5, ev6, ...]
                                    ↑
                          committed offset = 3
                          (consumer will read ev4 next)
```

**Commit strategies:**

1. **Auto-commit** (periodic): Every N seconds, commit current offset. Simple but can lose/duplicate messages if consumer crashes between processing and commit.

2. **Manual commit after processing**: Process message, then commit. At-least-once: if crash after processing but before commit, message is reprocessed.

3. **Manual commit before processing**: Commit, then process. At-most-once: if crash after commit but before processing, message is lost.

```python
# Kafka consumer — manual commit (at-least-once)
for message in consumer:
    process(message)                    # Step 1: process
    consumer.commit(message.offset + 1) # Step 2: commit
    # If crash between steps: message reprocessed (duplicate) — handle with idempotency
```

### Rebalancing

When a consumer joins or leaves, partitions are **rebalanced** — redistributed across remaining consumers.

**The rebalancing problem:** During rebalancing, consumption pauses. In Kafka's cooperative incremental rebalancing (default since Kafka 3.0), only affected partitions pause. In the older eager protocol, ALL partitions pause.

**Rebalancing causes:**
- Consumer crashes (heartbeat timeout)
- New consumer joins the group
- Consumer calls `unsubscribe()`
- Topic partition count changes

**Impact:** Brief processing gap. Messages are not lost (offsets are committed), but latency spikes during rebalance.

### RabbitMQ Equivalent: Competing Consumers

In RabbitMQ, multiple consumers on the same queue naturally compete:

```
  Queue: "grading_tasks"
  
  Consumer A ←── prefetch 10 messages
  Consumer B ←── prefetch 10 messages
  
  Messages are round-robin distributed.
  If Consumer A crashes, unacknowledged messages return to the queue.
```

RabbitMQ does not have "partitions" or "consumer groups" — it uses **prefetch** and **acknowledgments** for flow control. Messages unacked by a crashed consumer are re-delivered.

---

## Production Example

**Examination Platform: Scaling Grading Consumers**

```
  Topic: exam.submissions (12 partitions)
  
  Normal load (1000 submissions/min):
  2 grading consumers, 6 partitions each → sufficient
  
  Peak load (exam end, 50,000 submissions in 5 min):
  Scale to 12 grading consumers, 1 partition each → max parallelism
  
  After peak:
  Scale back to 2 consumers → partitions rebalanced
```

**Key insight:** You can never have more useful consumers than partitions. Choose partition count based on your maximum expected parallelism.

---

## Failure Story

A team set Kafka auto-commit interval to 5 seconds. Their consumer processed a batch of 500 messages in 4 seconds, then crashed. The offset had been auto-committed (5 seconds elapsed). When the consumer restarted, it continued from the committed offset, skipping 200 messages that were in-flight but not yet fully processed.

**Result:** 200 exam grades were never computed. Students complained hours later.

**Fix:** Switched to manual commit after processing. Accepted at-least-once semantics with idempotent processing (grade computation was made idempotent using submission_id as deduplication key).

---

## Revision Box

- **Consumer group**: named set of consumers; each partition assigned to exactly one member
- More consumers than partitions → idle consumers. Plan partition count for max parallelism.
- **Offset**: consumer's position in a partition. Committed offset = progress checkpoint.
- **Manual commit after processing** = at-least-once (safe default)
- **Auto-commit** can lose messages on crash; avoid for critical workloads
- **Rebalancing**: partition redistribution when group membership changes; causes brief pause
- RabbitMQ uses competing consumers + ACKs instead of partition assignment
- Kafka 3.0+ uses **cooperative rebalancing** (only affected partitions pause)

---

## Connections

We understand the concepts: partitions, ordering, consumer groups. Now let's dive into how the dominant event streaming platforms — Apache Kafka and Redpanda — actually work internally. What is the log? How does replication work? What changed when Kafka 4.0 removed ZooKeeper?

**Next: [Apache Kafka and Redpanda →](ch04-kafka-redpanda.md)**
