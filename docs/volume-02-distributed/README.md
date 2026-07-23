# Volume II: Distributed Systems

**Goal:** Understand how multiple machines behave like one reliable system.

---

## Why This Volume Comes Second

Volume I ended with a problem: replication gives you read scalability but creates consistency challenges. A client writes to the primary, reads from a replica, and does not see its own write. Two replicas can disagree about the current state. A primary can fail and take uncommitted data with it.

These are not database problems. They are distributed systems problems. And they get worse as you add more machines, more datacenters, and more failure modes.

This volume teaches you to reason precisely about what can go wrong when data lives on multiple machines, and what mechanisms exist to provide various levels of correctness.

---

## Chapters

| # | Chapter | Key Concepts |
|---|---------|-------------|
| 1 | [Consistency Models](ch01-consistency-models.md) | Read-after-write, eventual, strong, linearizability |
| 2 | [The CAP Theorem](ch02-cap-theorem.md) | Impossibility, tradeoffs, practical interpretation |
| 3 | [Quorums](ch03-quorums.md) | Read/write quorums, sloppy quorums, hinted handoff |
| 4 | [Leader Election and Raft](ch04-raft-leader-election.md) | Consensus, terms, voting, leader election |
| 5 | [Raft Log Replication](ch05-raft-log-replication.md) | Replicated state machines, log consistency, commitment |
| 6 | [Snapshots, Compaction, and Membership](ch06-raft-snapshots.md) | Log compaction, snapshot transfer, cluster changes |
| 7 | [Distributed Transactions and 2PC](ch07-distributed-transactions.md) | Coordinator, blocking, recovery |
| 8 | [The Saga Pattern](ch08-saga-pattern.md) | Compensating transactions, orchestration vs choreography |
| 9 | [Transactional Outbox and Inbox](ch09-outbox-inbox.md) | Reliable event publishing, CDC, deduplication |
| 10 | [Idempotency and Exactly-Once](ch10-idempotency.md) | Idempotency keys, deduplication, business effects |
| 11 | [Circuit Breakers and Retry Budgets](ch11-circuit-breakers.md) | Failure isolation, cascading failure prevention |
| 12 | [Deadlines, Bulkheads, and Load Shedding](ch12-deadlines-bulkheads.md) | Timeout propagation, resource isolation, graceful degradation |
| 13 | [Distributed ID Generation](ch13-distributed-id-generation.md) | UUIDv7, Snowflake, ULID, clock skew, strategy selection |

---

## The Thread

**What does consistency mean?** (Ch 1) → **What is theoretically impossible?** (Ch 2) → **How do you get agreement with partial failures?** (Ch 3-6) → **How do you coordinate transactions across services?** (Ch 7-10) → **How do you prevent cascading failures?** (Ch 11-12) → **How do you generate unique IDs without coordination?** (Ch 13)

---

## Prerequisites

- Volume I complete (especially Chapters 9-14: MVCC, Locking, WAL, Replication)
- Understanding of replication lag and read-after-write consistency problems

---

## Primary References

- *Designing Data-Intensive Applications* by Martin Kleppmann, Chapters 5, 7-9
- Ongaro, D. & Ousterhout, J. (2014). "In Search of an Understandable Consensus Algorithm." USENIX ATC.
- [etcd documentation](https://etcd.io/docs/v3.7/) — Production Raft (v3.7 stable, v3.5 common in production via Kubernetes)
- Brewer, E. (2000). "Towards Robust Distributed Systems." (CAP Theorem)
- [hashicorp/raft](https://github.com/hashicorp/raft) — Go implementation used by Consul, Nomad
