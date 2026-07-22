# Chapter 11: Event Sourcing and CQRS

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026
**Primary References:**
- Fowler, M. "Event Sourcing." martinfowler.com
- Young, G. "CQRS Documents."
- *Designing Data-Intensive Applications*, Chapter 11

---

## Problem Statement

Your examination platform has an audit requirement: for any student's grade, you must show the complete history of how that grade was derived. Who submitted what, when it was graded, when it was regraded, who approved the override.

With a traditional mutable database, you only have the current state: `grade = 85`. The history is lost. You could add an `audit_log` table, but now you maintain two sources of truth that can diverge.

**Event Sourcing** makes the event log the source of truth. The current state is derived by replaying events.

---

## Internal Mechanism

### Event Sourcing

Instead of storing current state and mutating it:
```
  Traditional: UPDATE students SET grade = 85 WHERE id = 7891 AND exam = 1042
  (previous grade is lost)
```

Store the sequence of events:
```
  Event Store (append-only):
  1. {type: "ExamSubmitted", student: 7891, exam: 1042, answers: [...], at: t1}
  2. {type: "ExamGraded", student: 7891, exam: 1042, score: 78, grader: "auto", at: t2}
  3. {type: "GradeAppealed", student: 7891, exam: 1042, reason: "Q5 ambiguous", at: t3}
  4. {type: "ExamRegraded", student: 7891, exam: 1042, score: 85, grader: "prof_X", at: t4}
  
  Current state: replay events → grade = 85
  Full history: preserved in the event sequence
```

**Benefits:**
- Complete audit trail (every state change is an event)
- Temporal queries ("what was the grade at time t2?")
- Replay/reprocess (fix a bug, replay events with corrected logic)
- Debugging (reproduce exact state by replaying events up to a point)

**Costs:**
- More storage (all events, not just current state)
- Complex queries (must replay or maintain projections)
- Schema evolution (events are immutable; evolving event schemas is hard)
- Eventually consistent read models

### CQRS (Command Query Responsibility Segregation)

Event Sourcing pairs naturally with CQRS: separate the write model (commands → events) from the read model (projections → queries).

```
  WRITE SIDE (Command)              READ SIDE (Query)
  ──────────────────────           ─────────────────────
  Command: "Grade Exam"             Query: "Get student grades"
       │                                    │
       ▼                                    ▼
  Validate + produce event          Read from projection
       │                                    ↑
       ▼                                    │
  Event Store (Kafka topic)  ──→  Projection (materialized view)
  [GradeComputed: 85]              [student_grades table: score=85]
  
  The projection is rebuilt from the event stream.
  If it's wrong, delete it and rebuild from events.
```

**Why separate read and write?**
- Write model optimized for validation and event production (simple, consistent)
- Read model optimized for queries (denormalized, indexed, fast)
- Multiple read models for different query patterns (leaderboard, per-student, per-exam)

### When NOT to Use Event Sourcing

- Simple CRUD applications (overkill; just use a database)
- When you don't need audit trails or replay
- When eventual consistency between write and read models is unacceptable
- Small teams without event-driven infrastructure experience

### Event Store Implementation

The event store can be:
- **Kafka topic** (with infinite retention or compaction)
- **EventStoreDB** (purpose-built event sourcing database)
- **PostgreSQL** (append-only events table + optimistic concurrency)

---

## Production Example

**Payment System with Event Sourcing:**

```
  Events for Account 42:
  1. AccountOpened(balance=0)
  2. FundsDeposited(amount=1000)
  3. FundsWithdrawn(amount=200)
  4. FundsWithdrawn(amount=50)
  5. WithdrawalReversed(event_ref=4, reason="fraud")
  
  Current state (replay): balance = 1000 - 200 - 50 + 50 = 800
  
  Projections:
  - Balance view: {account_id: 42, balance: 800}
  - Transaction history: [deposit, withdrawal, withdrawal, reversal]
  - Fraud dashboard: [1 reversal flagged]
```

---

## Revision Box

- **Event Sourcing**: append-only event log is the source of truth; state derived by replay
- **CQRS**: separate write model (commands → events) from read model (projections → queries)
- Events are immutable; projections are rebuildable
- Benefits: audit trail, temporal queries, replay, debugging
- Costs: more storage, eventual consistency, schema evolution complexity
- Use for: financial systems, audit-heavy domains, systems needing replay
- Don't use for: simple CRUD, small teams, when consistency requirements are strict
- Event store: Kafka (infinite retention), EventStoreDB, or PostgreSQL (append-only table)

---

## Connections

We have now covered all the major messaging and streaming patterns: queues, streams, task distribution, complex routing, stream processing, and event sourcing. The final question: **which technology should you choose for your specific use case?**

**Next: [Technology Comparison and Selection →](ch12-comparison.md)**
