# Chapter 1: Message Queues vs. Event Streams

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026
**Latest Stable Versions:**
- Apache Kafka 4.3.1 (June 2026) — KRaft-only since 4.0
- NATS 2.14 (April 2026) — JetStream for persistence
- Redpanda 26.1 (March 2026) — Kafka-compatible, C++, no JVM
- RabbitMQ 4.x — Quorum queues (Raft-based) for reliability
**Official Documentation:**
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [NATS Documentation](https://docs.nats.io/)
- [Redpanda Documentation](https://docs.redpanda.com/)
**Primary References:**
- *Designing Data-Intensive Applications*, Chapter 11
- Kreps, J. (2013). "The Log: What every software engineer should know about real-time data's unifying abstraction."

---

## Problem Statement

Your examination platform needs to process exam submissions asynchronously. When a student submits their exam:

1. Save the submission (synchronous — student sees confirmation)
2. Grade the exam (takes 30 seconds — cannot be synchronous)
3. Update the leaderboard
4. Send email notification to student
5. Send webhook to the university's LMS
6. Update analytics

Steps 2-6 should not block the student. They should happen asynchronously. But HOW?

**Option A:** Write directly to each downstream service. If the grading service is down, the student's submission is lost.

**Option B:** Put the submission into a message broker. Downstream services consume from it independently. If any service is down, it catches up later.

This is the fundamental value of messaging: **decoupling producers from consumers** in time, space, and failure.

But there are two fundamentally different approaches to messaging, and choosing wrong has architecture-level consequences.

---

## Internal Mechanism

### Message Queues (Traditional)

A queue holds messages until a consumer processes them. Once consumed, the message is **removed** from the queue.

```
  Producer → [Queue: msg1, msg2, msg3] → Consumer
  
  Consumer takes msg1 → Queue: [msg2, msg3]
  Consumer takes msg2 → Queue: [msg3]
  
  Messages are consumed exactly once by one consumer.
  After consumption, they're gone.
```

**Characteristics:**
- Messages are consumed and removed (destructive read)
- Multiple consumers compete (only one gets each message)
- Order is best-effort (competing consumers break strict ordering)
- Designed for **task distribution** (work queue pattern)

**Examples:** RabbitMQ (classic queues), Amazon SQS, ActiveMQ, Azure Service Bus

**Use cases:** Job processing, task distribution, request-reply patterns

### Event Streams (Log-Based)

A log is an ordered, append-only sequence of events. Consumers read from positions (offsets) in the log. Messages are **not removed** after reading.

```
  Producer → [Log: ev1, ev2, ev3, ev4, ev5, ...]
                     ↑              ↑
              Consumer A         Consumer B
              (at offset 2)      (at offset 4)
  
  Multiple consumers read independently.
  Events persist for a configurable retention period.
  Each consumer tracks its own position.
```

**Characteristics:**
- Events are immutable and persistent (retention-based, not consumption-based)
- Multiple consumers read independently (non-destructive)
- Strict ordering within a partition
- Designed for **event sourcing**, replay, and fan-out

**Examples:** Apache Kafka, Redpanda, Amazon Kinesis, Azure Event Hubs

**Use cases:** Event-driven architecture, CDC, analytics pipelines, replay/reprocessing

### The Fundamental Difference

| | Message Queue | Event Stream |
|---|---|---|
| After reading | Message deleted | Message persisted |
| Multiple consumers | Compete (round-robin) | Independent (each at own offset) |
| Replay | Not possible | Replay from any offset |
| Ordering | Per-queue (weakened by competing consumers) | Per-partition (strict) |
| Mental model | Task to be done | Fact that happened |
| Semantics | "Do this work" | "This thing happened" |

**The key question:** Is your message a **command** ("grade this exam") or an **event** ("exam was submitted")?

- Commands → message queue (one handler should process it)
- Events → event stream (multiple systems react to it)

### Convergence

Modern systems blur this distinction:
- **Kafka** added consumer groups that behave like competing consumers (queue semantics)
- **RabbitMQ** added Streams (log-based, Kafka-like semantics since 3.9)
- **NATS JetStream** supports both queue groups (competing) and durable consumers (independent)
- **Redpanda** is Kafka-compatible with queue-like features

In practice, most production systems use **event streams** (Kafka/Redpanda) as the backbone and use **queue semantics** (consumer groups) for specific consumption patterns.

---

## Production Example

**Examination Platform: Event-Driven Submission Processing**

```
  Student submits exam
       │
       ▼
  Exam Service → Kafka topic: "exam.submissions"
  
  Consumers (independent consumer groups):
  
  ├── Grading Service (consumer group: "grading")
  │     Reads submission, computes grade, writes to "exam.grades" topic
  │
  ├── Notification Service (consumer group: "notifications")  
  │     Reads submission, sends confirmation email
  │
  ├── Analytics Service (consumer group: "analytics")
  │     Reads submission, updates dashboards
  │
  └── LMS Webhook Service (consumer group: "lms-webhook")
        Reads submission, POSTs to university API
  
  Each service reads ALL submissions independently.
  If Notification Service is down for 5 minutes, it catches up when restarted.
  If you need to reprocess analytics, replay from a past offset.
```

---

## Common Mistakes

**Mistake 1: Using a queue when you need fan-out.**

If 5 services need to process the same event, a queue delivers it to only one. You'd need 5 queues with duplicate messages. An event stream naturally fans out to all consumers.

**Mistake 2: Using an event stream for task distribution.**

If you have 1000 images to resize and 10 workers, you want each image processed by exactly one worker. A queue naturally distributes work. An event stream's consumer group does this too, but the semantics (persistent events, replay) add unnecessary complexity and storage cost.

**Mistake 3: Not understanding that Kafka is NOT a queue.**

Messages in Kafka persist for a retention period regardless of consumption. This is a feature (enables replay) and a cost (storage). If you just need fire-and-forget task dispatch, a queue (SQS, RabbitMQ) is simpler and cheaper.

---

## Revision Box

- **Message queues**: destructive reads, competing consumers, task distribution
- **Event streams**: persistent logs, independent consumers, event sourcing/replay
- Commands → queues; Events → streams
- Modern systems (Kafka, NATS JetStream, RabbitMQ Streams) support both patterns
- Event streams are the backbone of event-driven architectures
- Use queues for simple job dispatch; use streams for fan-out and replayability
- Kafka 4.x is KRaft-only (ZooKeeper removed since 4.0)
- NATS 2.14 with JetStream provides both messaging and streaming in one binary

---

## Connections

We know the conceptual difference between queues and streams. But how do event streams maintain order? What guarantees do they provide about delivery? And what does "exactly-once" really mean?

**Next: [Ordering, Partitions, and Delivery Guarantees →](ch02-ordering-delivery.md)**
