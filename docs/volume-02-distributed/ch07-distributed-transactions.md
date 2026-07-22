# Chapter 7: Distributed Transactions and Two-Phase Commit

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Primary References:**
- *Designing Data-Intensive Applications*, Chapter 9
- Gray, J. (1978). "Notes on Data Base Operating Systems."
- Bernstein, P. & Newcomer, E. *Principles of Transaction Processing*, 2nd Ed.

---

## Problem Statement

Your examination platform has evolved into microservices:
- **Exam Service**: manages exam state, questions, deadlines
- **Response Service**: stores student answers
- **Grading Service**: computes scores
- **Notification Service**: sends results to students

When a student submits their final exam, you need to:
1. Lock the exam response (Response Service)
2. Trigger grading (Grading Service)
3. Record submission time (Exam Service)

All three must succeed or all must fail. If grading fails but the response is locked, the student cannot modify their answers but has no grade. If the response is locked and submission recorded but grading never starts, the student is stuck.

This is a **distributed transaction** — an atomic operation spanning multiple independent services. Unlike single-database transactions (Volume I), no single ACID engine controls all participants.

---

## Internal Mechanism

### Two-Phase Commit (2PC)

2PC is the classic protocol for atomic distributed transactions:

**Phase 1: PREPARE (Voting)**

The **coordinator** asks all participants: "Can you commit?"

```
  Coordinator                Participant A       Participant B
  ───────────                ─────────────       ─────────────
  PREPARE ──────────────────→
                             Check constraints
                             Acquire locks
                             Write to undo/redo log
  ←────────────────────────── VOTE YES
  
  PREPARE ─────────────────────────────────────→
                                                Check constraints
                                                Acquire locks
                                                Write to undo/redo log
  ←─────────────────────────────────────────── VOTE YES
```

Each participant:
1. Executes the transaction locally (but does not commit)
2. Acquires all necessary locks
3. Writes enough information to either commit or abort later
4. Responds YES (can commit) or NO (cannot commit)

**Phase 2: COMMIT (Decision)**

If ALL participants voted YES: coordinator sends COMMIT.
If ANY participant voted NO: coordinator sends ABORT.

```
  All voted YES:
  Coordinator ──── COMMIT ──→ Participant A (releases locks, makes permanent)
  Coordinator ──── COMMIT ──→ Participant B (releases locks, makes permanent)
  
  Any voted NO:
  Coordinator ──── ABORT ───→ Participant A (rolls back, releases locks)
  Coordinator ──── ABORT ───→ Participant B (rolls back, releases locks)
```

### The Blocking Problem

2PC has a critical weakness: **if the coordinator crashes after sending PREPARE but before sending COMMIT/ABORT, participants are stuck.**

```
  Coordinator: sends PREPARE → CRASHES
  
  Participant A: voted YES, holding locks, waiting for decision...
  Participant B: voted YES, holding locks, waiting for decision...
  
  Neither can commit (don't know if the other voted YES).
  Neither can abort (coordinator might have committed elsewhere).
  
  Participants are BLOCKED. Locks held indefinitely.
```

This is the **coordinator failure problem**. Until the coordinator recovers (or a human intervenes), participants hold locks and cannot make progress.

**Why this is devastating:** Those locks block ALL other transactions that touch the same data. A single coordinator crash can freeze an entire database.

### The Coordinator's Commit Point

The coordinator must make the commit decision **durable** before sending COMMIT messages. If it decides to commit, crashes, recovers, and forgets — some participants may have committed while others did not.

```
  Coordinator decision process:
  1. Receive all YES votes
  2. Write "COMMIT transaction X" to durable log ← COMMIT POINT
  3. Send COMMIT to all participants
  4. If crash occurs after step 2: on recovery, re-send COMMIT
  5. If crash occurs before step 2: on recovery, send ABORT
```

### 2PC in Practice

**Where 2PC is used:**
- XA transactions (Java EE, distributed databases)
- Database internal 2PC (MySQL binlog + InnoDB redo — from Volume I, Chapter 13)
- Google Spanner (modified 2PC with Paxos groups as participants)

**Where 2PC is avoided:**
- Microservice architectures (no shared transaction manager)
- Cross-organization systems (no single coordinator trusted)
- High-availability systems (blocking is unacceptable)

### Three-Phase Commit (3PC) — Historical

3PC was designed to avoid the blocking problem by adding a PRE-COMMIT phase. However, it does not work correctly under network partitions (it can violate safety). It is not used in practice.

---

## Production Example

**Payment Processing: The XA Problem**

A payment processor used XA (distributed 2PC) between their Order database and Payment database:

```
  XA transaction:
  1. BEGIN on Order DB: INSERT order
  2. BEGIN on Payment DB: UPDATE account balance
  3. XA PREPARE both
  4. XA COMMIT both
```

This worked until the Payment DB coordinator process crashed between PREPARE and COMMIT. The Order DB held row locks for 45 minutes until the coordinator was manually recovered. All order processing stopped.

**They replaced 2PC with the Saga pattern (Chapter 8):** Each service commits independently, with compensating transactions for rollback. The system lost atomicity guarantees but gained availability and failure isolation.

---

## Failure Story

A financial institution used 2PC for inter-bank transfers. The coordinator was a single server (not replicated). When it crashed:

- 47 in-flight transactions were left in PREPARED state
- Participants held locks on 47 accounts
- No other transactions could modify those accounts
- Recovery required manual intervention by a DBA team
- Total downtime: 6 hours

**Root cause:** Single-point-of-failure coordinator without replication.

**The fix:** They adopted a Paxos-replicated coordinator (similar to Google Spanner's approach). The coordinator itself is a consensus group — if one coordinator node fails, another takes over and completes the pending transactions.

**Lesson:** If you must use 2PC, the coordinator must be highly available (replicated via Raft/Paxos). A single coordinator is a single point of failure for all in-flight transactions.

---

## Common Mistakes

**Mistake 1: Using 2PC across microservices.**

2PC requires all participants to use the same transaction protocol (XA) and a shared coordinator. Microservices are independently deployed, independently scaled, and use different databases. 2PC is inappropriate for microservice architectures. Use Sagas instead.

**Mistake 2: Not making the coordinator highly available.**

A single coordinator means all in-flight transactions are lost if it crashes. Use a replicated coordinator (Raft group) or avoid 2PC entirely.

**Mistake 3: Confusing MySQL's internal 2PC with distributed 2PC.**

MySQL's binlog/InnoDB coordination (Volume I, Chapter 13) is an **internal** 2PC within one server process. It is not vulnerable to the coordinator failure problem because the coordinator and participants are in the same process. Distributed 2PC spans network boundaries.

---

## Interview Translation

**Question: "What is the problem with Two-Phase Commit?"**

**Principal answer:** "2PC provides atomicity across distributed participants but is a blocking protocol. If the coordinator fails between PREPARE and COMMIT, participants hold locks indefinitely because they cannot unilaterally decide — they need the coordinator's decision. This creates a single point of failure that affects all in-flight transactions. The coordinator's commit point (durable write of the COMMIT decision) is the critical moment. In practice, this means: (1) the coordinator must be replicated for availability (Spanner uses Paxos groups), or (2) you avoid 2PC entirely by using Sagas with compensating transactions, accepting BASE semantics instead of ACID across services. The fundamental tension is that atomic commit across independent failure domains requires unanimous agreement, which is inherently vulnerable to the last participant failing."

---

## Revision Box

- **2PC**: coordinator asks participants to PREPARE, then sends COMMIT or ABORT
- **Blocking problem**: coordinator crash after PREPARE leaves participants holding locks indefinitely
- The **commit point** is when the coordinator durably records the COMMIT decision
- 2PC provides **atomicity** across services but sacrifices **availability** (blocking)
- In practice: replicate the coordinator (Spanner) or avoid 2PC (use Sagas)
- MySQL's internal 2PC is NOT the same as distributed 2PC — same process, no network failure
- 2PC is inappropriate for microservice architectures — use Saga pattern instead
- XA transactions are the Java/database implementation of 2PC

---

## Connections

2PC gives us atomicity but at the cost of availability and coupling. In microservice architectures, we accept that operations will NOT be atomic across services. Instead, we design for **eventual consistency** with **compensating transactions**.

This is the **Saga pattern** — a sequence of local transactions with compensation steps that undo the effects of earlier steps if a later step fails.

**Next: [The Saga Pattern →](ch08-saga-pattern.md)**
