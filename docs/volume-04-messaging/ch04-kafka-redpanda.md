# Chapter 4: Apache Kafka and Redpanda

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026
**Latest Stable Versions:** Kafka 4.3.1 (June 2026), Redpanda 26.1 (March 2026)
**Official Documentation:**
- [Kafka Architecture](https://kafka.apache.org/documentation/#design)
- [Redpanda Architecture](https://docs.redpanda.com/current/get-started/architecture/)

---

## Problem Statement

You need a durable, high-throughput event streaming platform. Your examination platform generates 100,000 events/sec at peak and must retain events for 7 days. Multiple services consume from the same event stream independently.

Kafka is the industry standard. Redpanda is the modern alternative. Both implement the same API but with different internals.

---

## Internal Mechanism

### Kafka's Log Architecture

A Kafka topic is a partitioned, replicated commit log:

```
  Topic: "exam.submissions" (3 partitions, replication factor 3)
  
  Partition 0:  [offset 0] [offset 1] [offset 2] [offset 3] ...
  Partition 1:  [offset 0] [offset 1] [offset 2] ...
  Partition 2:  [offset 0] [offset 1] ...
  
  Each partition is replicated across 3 brokers:
  Partition 0: Leader=Broker1, Followers=Broker2, Broker3
  Partition 1: Leader=Broker2, Followers=Broker1, Broker3
  Partition 2: Leader=Broker3, Followers=Broker1, Broker2
```

**Writes:** Always to the partition leader. The leader appends to its local log, then followers replicate.

**Reads:** From the leader (or followers with `rack.id` awareness for cross-AZ optimization in Kafka 2.4+/Redpanda).

**In-Sync Replicas (ISR):** Followers that are caught up with the leader. A write is committed only when all ISR replicas have it (configurable with `acks=all`).

### KRaft: Kafka Without ZooKeeper (4.0+)

Kafka 4.0 (2025) removed ZooKeeper entirely. Metadata is managed by an internal Raft consensus group called **KRaft**:

```
  Before (Kafka 3.x):
  ZooKeeper cluster (3 nodes) ← broker metadata, controller election
  Kafka brokers (N nodes)      ← data
  
  After (Kafka 4.x):
  Kafka brokers (N nodes)      ← data + metadata via KRaft
  Some brokers are "controllers" (run the Raft consensus for metadata)
  
  Benefits:
  - Fewer components to operate (no ZooKeeper)
  - Faster controller failover (~seconds vs ~minutes)
  - Scales to millions of partitions (ZooKeeper was the bottleneck)
```

### Redpanda: Kafka API, Different Engine

Redpanda is a Kafka-compatible streaming platform written in C++ (using the Seastar framework). It implements the Kafka protocol but with different internals:

| | Kafka | Redpanda |
|---|---|---|
| Language | Java (JVM) | C++ (Seastar) |
| Consensus | KRaft (for metadata) | Raft (per partition) |
| Thread model | Thread-per-core available | Thread-per-core native |
| ZooKeeper | Removed in 4.0 | Never needed |
| Tiered storage | Supported | Native (Cloud Topics) |
| Latency | P99 ~5-50ms | P99 ~1-10ms |
| Operational complexity | Medium (JVM tuning) | Lower (single binary) |
| Ecosystem | Largest (Kafka Connect, Streams, Schema Registry) | Growing (Kafka-compatible) |

**When to choose Kafka:** Largest ecosystem, most battle-tested at extreme scale, Kafka Streams/ksqlDB, existing Kafka expertise.

**When to choose Redpanda:** Lower latency, simpler operations (no JVM tuning, no ZooKeeper migration), drop-in Kafka replacement, smaller teams.

### Key Configuration

```properties
# Kafka producer — at-least-once with ordering
acks=all                          # Wait for all ISR replicas
enable.idempotence=true          # Deduplicate retries (sequence numbers)
max.in.flight.requests.per.connection=5  # Still ordered with idempotence

# Kafka consumer — at-least-once
enable.auto.commit=false         # Manual commit for safety
auto.offset.reset=earliest       # Start from beginning on first join

# Topic — durability
replication.factor=3             # 3 copies of each partition
min.insync.replicas=2            # At least 2 replicas must ACK
retention.ms=604800000           # 7 days retention
```

---

## Production Example

**Examination Platform on Kafka**

```
  Cluster: 6 Kafka 4.x brokers (3 controllers + 3 combined)
  Topics:
    exam.submissions:    12 partitions, RF=3, retention=30 days
    exam.grades:         12 partitions, RF=3, retention=90 days
    exam.notifications:   6 partitions, RF=3, retention=7 days
  
  Peak throughput: 100K events/sec (exam submission deadline)
  Storage: ~500GB (tiered to S3 after 3 days)
  
  Consumer groups:
    grading-service:      12 consumers (max parallelism)
    notification-service:  6 consumers
    analytics-pipeline:    4 consumers
    lms-webhook:           4 consumers
```

---

## Failure Story

A company ran Kafka 3.6 with ZooKeeper. The ZooKeeper ensemble experienced a leader election during a network blip. During the 30-second ZooKeeper election, no Kafka controller was active. Partition leadership could not be reassigned. Producers received `NotLeaderForPartition` errors. 30 seconds of writes were buffered or dropped.

After migration to Kafka 4.x (KRaft), controller failover dropped to <5 seconds, eliminating this class of outage.

---

## Revision Box

- Kafka is a **partitioned, replicated commit log** — append-only, retention-based
- Writes to partition leader; committed when ISR replicas acknowledge (`acks=all`)
- **KRaft** (Kafka 4.0+): ZooKeeper removed; metadata via internal Raft consensus
- Redpanda: Kafka-compatible API, C++, lower latency, simpler operations
- `acks=all` + `min.insync.replicas=2` + `replication.factor=3` = production durability
- Enable idempotent producer (`enable.idempotence=true`) to prevent duplicates on retry
- Tiered storage (Kafka + Redpanda): offload old segments to S3 for cost reduction
- Choose partition count based on max parallelism × growth headroom

---

## Connections

Kafka and Redpanda are event streams — persistent logs. But many applications need traditional message queue semantics: work distribution, routing, priority queues, and request/reply patterns. This is where **RabbitMQ** excels — and understanding its AMQP model reveals a fundamentally different architecture.

**Next: [RabbitMQ: Exchanges, Queues, and Routing →](ch05-rabbitmq.md)**
