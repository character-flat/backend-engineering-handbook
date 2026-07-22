# Chapter 7: NATS and JetStream

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026
**Latest Stable Version:** NATS Server 2.14 (April 2026)
**Official Documentation:** [NATS Docs](https://docs.nats.io/)

---

## Problem Statement

You need lightweight service-to-service communication. Kafka is overkill (you don't need 7-day retention for RPC). RabbitMQ requires a cluster to operate. You want something that starts in milliseconds, uses 20MB of RAM, and handles pub/sub, request/reply, AND persistent streaming in one binary.

---

## Internal Mechanism

### Core NATS: Fire-and-Forget Pub/Sub

Core NATS is an in-memory pub/sub system. No persistence. If no subscriber is connected, the message is dropped.

```
  Publisher → NATS Server → Subscribers (if online)
  
  Subject-based routing: "exam.1042.submitted"
  Subscribers matching: "exam.1042.*" or "exam.>" receive it
  
  No ACKs. No persistence. Sub-millisecond latency.
  If subscriber is offline → message lost.
```

**Use case:** Real-time notifications, service discovery, health checks, metrics collection. When losing a message is acceptable.

### JetStream: Persistence + Streaming

JetStream (built into NATS since 2.2) adds persistence, replay, consumer groups, and exactly-once semantics:

```
  Publisher → NATS Server → JetStream Stream (persisted to disk)
                                    ↓
                             Consumer 1 (durable, pulls)
                             Consumer 2 (durable, pulls)
```

JetStream provides Kafka-like semantics:
- Messages persist for a retention period
- Multiple consumers read independently
- Consumer position (like Kafka offsets) tracked server-side
- At-least-once delivery with ACK

### NATS vs. Kafka vs. RabbitMQ

| | NATS (Core) | NATS JetStream | Kafka | RabbitMQ |
|---|---|---|---|---|
| Persistence | None | Yes (disk) | Yes (log) | Yes (queue) |
| Latency | <1ms | 1-5ms | 5-50ms | 1-10ms |
| Binary size | 20MB | 20MB (same) | JVM (GB) | ~100MB (Erlang) |
| Resource usage | Minimal | Low | High (JVM) | Medium |
| Protocol | Custom (text) | Custom | Binary | AMQP |
| Clustering | Leaf nodes, superclusters | Raft (R=3) | KRaft | Quorum queues (Raft) |
| At-most-once | ✓ Default | Optional | Optional | Optional |
| At-least-once | ✗ | ✓ | ✓ Default | ✓ Default |
| Key-value store | ✓ (built-in) | ✓ (built-in) | ✗ | ✗ |

### When to Use NATS

- **Microservice communication** (lightweight request/reply)
- **IoT/Edge** (small footprint, leaf nodes at edge)
- **Real-time messaging** where occasional loss is acceptable (core NATS)
- **Teams wanting one tool** for pub/sub + queuing + streaming + KV store
- **Latency-sensitive** applications (sub-millisecond core NATS)

---

## Revision Box

- **Core NATS**: in-memory pub/sub, sub-ms latency, no persistence, fire-and-forget
- **JetStream**: persistence layer on NATS, Kafka-like semantics, replay, consumer groups
- Single binary, 20MB RAM, no JVM/Erlang — ideal for edge and microservices
- CNCF incubating project; growing adoption
- Subject-based routing with wildcards (`*` = one token, `>` = any tokens)
- Built-in key-value store and object store (JetStream)
- Not a Kafka replacement for high-throughput event sourcing; complementary

---

## Connections

All messaging systems must handle messages that cannot be processed. Whether it's Kafka, RabbitMQ, NATS, or Celery — some messages are "poison pills" that crash consumers. The **Dead Letter Queue** pattern provides a safe place for these messages.

**Next: [Dead Letter Queues and Poison Messages →](ch08-dead-letter-queues.md)**
