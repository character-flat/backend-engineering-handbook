# Chapter 5: RabbitMQ — Exchanges, Queues, and Routing

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026
**Latest Stable Version:** RabbitMQ 4.1.x (2026)
**Common Production Versions:** RabbitMQ 3.12+, 4.x
**Official Documentation:** [RabbitMQ Docs](https://www.rabbitmq.com/docs)
**Primary References:**
- [AMQP 0-9-1 Model](https://www.rabbitmq.com/tutorials/amqp-concepts)
- [RabbitMQ Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues)

---

## Problem Statement

Your examination platform has different async needs:

1. **Grading tasks**: Send to exactly ONE grading worker (task distribution)
2. **Exam ended notification**: Send to ALL services that care (fan-out)
3. **Priority grading**: Grade VIP students' exams before regular students
4. **Routing by subject**: Math exams → math graders, English exams → English graders

Kafka's partition model can do some of this, but routing, priority queues, and complex delivery patterns are not its strength. RabbitMQ was built exactly for these patterns.

---

## Internal Mechanism

### The AMQP Model

RabbitMQ implements AMQP 0-9-1. The model has three core components:

```
  Producer → [Exchange] → Binding → [Queue] → Consumer
  
  The producer NEVER sends directly to a queue.
  It publishes to an EXCHANGE.
  The exchange ROUTES messages to queues based on BINDINGS.
```

### Exchange Types

**1. Direct Exchange** — Routes by exact routing key match.

```
  Exchange: "grading.direct" (type: direct)
  
  Binding: queue "math_grading"   ← routing_key = "math"
  Binding: queue "english_grading" ← routing_key = "english"
  
  Producer publishes with routing_key = "math"
  → Message goes to "math_grading" queue only.
```

**2. Fanout Exchange** — Routes to ALL bound queues (ignores routing key).

```
  Exchange: "exam.ended" (type: fanout)
  
  Binding: queue "notification_service"
  Binding: queue "analytics_service"
  Binding: queue "leaderboard_service"
  
  Producer publishes "exam 1042 ended"
  → ALL three queues receive the message.
```

**3. Topic Exchange** — Routes by pattern matching on routing key.

```
  Exchange: "exam.events" (type: topic)
  
  Binding: queue "math_team"     ← pattern = "exam.math.*"
  Binding: queue "all_grades"    ← pattern = "exam.*.graded"
  Binding: queue "everything"    ← pattern = "exam.#"
  
  Publish: routing_key = "exam.math.graded"
  → Matches "exam.math.*" (math_team) ✓
  → Matches "exam.*.graded" (all_grades) ✓
  → Matches "exam.#" (everything) ✓
```

`*` matches exactly one word. `#` matches zero or more words.

**4. Headers Exchange** — Routes based on message headers (not routing key).

### Queue Types

**Classic Queues:** Single-node, non-replicated. Fast but not durable across node failures. Deprecated for new deployments.

**Quorum Queues (since 3.8):** Replicated using Raft consensus. The production standard:

```
  Quorum Queue: "grading_tasks" (replication factor: 3)
  
  Node 1: Leader   ← writes go here
  Node 2: Follower ← replicates from leader
  Node 3: Follower ← replicates from leader
  
  If Node 1 crashes: Raft election → Node 2 or 3 becomes leader
  No messages lost (committed to majority before ACK)
```

**Streams (since 3.9):** Log-based, Kafka-like. Persistent, replayable. For when you need Kafka semantics within RabbitMQ.

### Message Lifecycle

```
  Producer                RabbitMQ                Consumer
  ────────                ────────                ────────
  publish(msg)  ───────→  Exchange routes
                          to queue
                          ┌──────────────┐
                          │ Queue        │
                          │ [msg1, msg2] │
                          └──────┬───────┘
                                 │ deliver
                                 ▼
                          Consumer receives msg1
                          
                          Consumer ACKs msg1 ────→ msg1 removed from queue
                          Consumer NACKs msg2 ───→ msg2 requeued (or DLQ)
```

**Acknowledgments:**
- `basic_ack`: Message processed successfully → remove from queue
- `basic_nack` (with requeue=true): Processing failed → put back in queue
- `basic_nack` (with requeue=false): Processing failed → send to Dead Letter Exchange
- No ACK + consumer dies → message redelivered to another consumer

### Prefetch (QoS)

**Prefetch** controls how many unacknowledged messages a consumer can hold:

```python
channel.basic_qos(prefetch_count=10)
# Consumer receives up to 10 messages before it must ACK some
# Prevents one fast consumer from hoarding all messages
# Also provides backpressure: if consumer is slow, it stops receiving
```

Low prefetch (1-5): Fair distribution, good for slow tasks (grading)
High prefetch (50-100): Better throughput, good for fast tasks (notifications)

### Priority Queues

RabbitMQ supports priority queues (up to 255 priority levels):

```python
# Declare queue with max priority
channel.queue_declare(queue='grading_tasks', arguments={'x-max-priority': 10})

# Publish with priority
channel.basic_publish(
    exchange='',
    routing_key='grading_tasks',
    body=submission_data,
    properties=pika.BasicProperties(priority=8)  # VIP student
)
```

Higher priority messages are delivered first. Kafka has no native priority mechanism.

### RabbitMQ vs. Kafka: When to Use Which

| Need | RabbitMQ | Kafka |
|------|----------|-------|
| Task distribution (work queue) | ✓ Native | Consumer groups (works but overkill) |
| Complex routing (topic, headers) | ✓ Exchanges | Must implement in consumer logic |
| Priority queues | ✓ Native | Not supported |
| Message TTL per message | ✓ Native | Only per-topic retention |
| Request/Reply | ✓ reply_to header | Awkward (need response topic) |
| Event replay | Limited (Streams) | ✓ Native (offset reset) |
| High throughput (>100K/sec) | Possible but expensive | ✓ Designed for this |
| Ordering across consumers | Single-active-consumer | ✓ Partition-level |
| Long-term event storage | Not designed for this | ✓ Retention-based |

---

## Production Example

**Examination Platform: RabbitMQ for Task Routing**

```
  Exchange: "exam.tasks" (type: topic)
  
  Queues:
  ├── "grading.math"       ← binding: "grade.math.#"
  ├── "grading.english"    ← binding: "grade.english.#"  
  ├── "grading.priority"   ← binding: "grade.*.priority"
  └── "notifications"      ← binding: "notify.#"
  
  Flow:
  Exam submitted → publish routing_key="grade.math.priority"
  → Matches "grade.math.#" (math grading queue) ✓
  → Matches "grade.*.priority" (priority queue) ✓
  
  Priority queue consumers process first (higher priority).
  Math grading has specialized workers with math-scoring models.
```

---

## Failure Story

A company used RabbitMQ classic (non-quorum) queues in production. A node with 2 million unprocessed messages crashed. The messages were lost — classic queues are single-node. No replication.

They had `durable=true` on the queue (survives broker restart) but not mirroring (no replication to other nodes). Durable ≠ replicated.

**Fix:** Migrated to quorum queues. All queues now replicate via Raft across 3 nodes. Node failure = automatic leader election, zero message loss.

---

## Common Mistakes

**Mistake 1: Confusing durable queues with replicated queues.**

`durable=true` means the queue survives a broker restart (written to disk). It does NOT mean the queue is replicated across nodes. For HA, use quorum queues.

**Mistake 2: Not setting prefetch.**

Default prefetch is unlimited. One fast consumer gets ALL messages while others sit idle. Always set `prefetch_count` based on your processing time.

**Mistake 3: Using RabbitMQ for event replay/sourcing.**

RabbitMQ removes messages after acknowledgment. If you need to replay events from 3 days ago, use Kafka. RabbitMQ Streams support replay but are not as mature as Kafka for this pattern.

**Mistake 4: Too many priority levels.**

Each priority level uses a separate internal queue. 255 levels = 255 internal queues per declared queue. Use 3-5 levels (low, normal, high, critical) not 255.

---

## Interview Translation

**Question: "When would you use RabbitMQ instead of Kafka?"**

**Principal answer:** "RabbitMQ excels at task distribution with complex routing, priority, and request/reply patterns — the traditional messaging use cases. Its AMQP model with exchanges, bindings, and multiple queue types (direct, fanout, topic) provides sophisticated message routing that Kafka doesn't natively support. I'd choose RabbitMQ when I need: (1) priority queues (process VIP tasks first), (2) complex routing logic (route by headers, topic patterns), (3) per-message TTL, (4) request/reply RPC patterns, (5) task distribution where replay is not needed. I'd choose Kafka when I need: event replay, long-term retention, very high throughput (>500K msg/sec), or multiple independent consumer groups reading the same data. In many architectures, both coexist: Kafka for the event backbone, RabbitMQ for specific task routing needs. Since RabbitMQ 3.8, quorum queues provide Raft-based replication for durability comparable to Kafka's ISR mechanism."

---

## Revision Box

- RabbitMQ uses the **AMQP model**: Producer → Exchange → Binding → Queue → Consumer
- **Exchange types**: direct (exact key), fanout (broadcast), topic (pattern), headers
- **Quorum queues** (3.8+): Raft-replicated, production standard. Classic queues = deprecated.
- **Streams** (3.9+): Log-based, Kafka-like semantics within RabbitMQ
- **Prefetch** controls consumer concurrency and provides backpressure
- **Priority queues**: native support; Kafka has no equivalent
- **ACK/NACK**: explicit acknowledgment model. No ACK + consumer crash = redelivery.
- `durable=true` ≠ replicated. Use quorum queues for high availability.
- RabbitMQ for routing/priority/RPC. Kafka for replay/throughput/event sourcing.

---

## Connections

RabbitMQ provides the queuing infrastructure. But in Python ecosystems, you rarely interact with RabbitMQ directly. Instead, you use **Celery** — a distributed task queue framework that uses RabbitMQ (or Redis) as its message transport. Celery adds task definition, retries, scheduling, and result handling on top of the broker.

**Next: [Celery and Distributed Task Queues →](ch06-celery.md)**
