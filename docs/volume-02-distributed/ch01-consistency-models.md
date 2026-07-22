# Chapter 1: Consistency Models

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Official Documentation:**
- [etcd v3.7 — Linearizable Reads](https://etcd.io/docs/v3.7/learning/api_guarantees/)
- [CockroachDB — Consistency](https://www.cockroachlabs.com/docs/stable/architecture/reads-and-writes-overview)
**Primary References:**
- *Designing Data-Intensive Applications*, Chapter 5
- Viotti & Vukolić (2016). "Consistency in Non-Transactional Distributed Storage Systems." ACM Computing Surveys.

---

## Problem Statement

Your examination platform uses a primary database with two read replicas. A student submits an answer. A millisecond later, the student's browser fetches the answer list from a replica. The answer is missing.

This is not a bug. This is a **consistency model** at work. You chose a system with eventual consistency (async replication) and expected linearizable behavior (read-your-writes).

The student sees stale data not because the system is broken, but because you did not specify — or understand — the consistency guarantee your system provides.

Before you can fix this, you need precise language for what "consistency" means. Not "ACID consistency" (that is a constraint on data, not on visibility). Not "CAP consistency" (that is linearizability specifically). We need a vocabulary that distinguishes the many levels between "anything goes" and "behaves like a single machine."

---

## Motivation

"Consistency" is the most overloaded word in distributed systems. It means different things in different contexts:

- **ACID Consistency**: Data satisfies application invariants (foreign keys, constraints)
- **CAP Consistency**: Linearizability — reads always see the latest write
- **Replica consistency**: All replicas agree on the same value

This chapter defines the precise consistency models you will encounter in production systems. Each model makes different promises about what a reader can see. Understanding these models lets you:

1. Choose the right database or replication strategy for a use case
2. Design application-level workarounds when the system's guarantee is insufficient
3. Have precise conversations in system design interviews
4. Understand WHY certain distributed algorithms exist (they enforce specific models)

---

## Mental Model

Think of consistency models as a spectrum from "no guarantees" to "perfect illusion of a single machine":

```
  Weaker ─────────────────────────────────────────────── Stronger
  
  [Eventual]  [Monotonic]  [Read-your-  [Causal]  [Sequential]  [Linearizable]
  Consistency  Reads       writes]      Consistency  Consistency
  
  Cheaper                                                        Expensive
  Faster                                                         Slower
  More available                                               Less available
```

Each step to the right restricts what behaviors are allowed — and adds coordination cost.

---

## Internal Mechanism

### Eventual Consistency

**Promise:** If no new writes occur, all replicas will *eventually* converge to the same value.

**No promise about:**
- How long "eventually" takes
- What you see during convergence
- Whether two reads return the same value

```
  Timeline:
  
  Client writes X=1 to Primary at t=0
  
  Replica A: X=1 at t=50ms   (received update)
  Replica B: X=0 at t=50ms   (hasn't received yet)
  Replica B: X=1 at t=200ms  (received update)
  
  Between t=0 and t=200ms, reads from different replicas
  return different values. Both are "correct" under eventual consistency.
```

**Where you see this:** DNS propagation, CDN cache invalidation, DynamoDB (default), Cassandra (with CL=ONE), MySQL async replication.

**The problem:** "Eventually" is not a useful guarantee for real-time user interactions. A user who writes a comment and immediately refreshes expects to see it. Eventual consistency says "maybe later."

### Read-Your-Writes (Read-After-Write) Consistency

**Promise:** A process that writes a value will always see that value (or a later value) on subsequent reads. Other processes may still see stale data.

```
  Client A: WRITE X=1 → READ X → sees 1 ✓ (always)
  Client B:            → READ X → sees 0 or 1 (no guarantee)
```

**This is a per-client guarantee.** The system ensures that YOUR writes are visible to YOU. It says nothing about what other clients see.

**Implementation (from Volume I, Chapter 14):**
- Route reads to the primary after a write (for a time window)
- Track the write's GTID and wait for the replica to reach it
- Use a session-sticky connection that routes to the same replica

**Where you see this:** Most user-facing applications need at minimum this guarantee. Social media (you post, you see your post), e-commerce (you add to cart, cart shows the item).

### Monotonic Reads

**Promise:** If a process reads a value X at time t, subsequent reads will never return a value older than X.

```
  Without monotonic reads:
  Client A: READ X → sees 1
  Client A: READ X → sees 0  ← TIME TRAVEL! (read from a more stale replica)
  
  With monotonic reads:
  Client A: READ X → sees 1
  Client A: READ X → sees 1 or later (never 0)
```

**The problem without it:** A user refreshes a page and the comment they saw a moment ago disappears. Then they refresh again and it reappears. The user thinks the system is broken.

**Implementation:** Route all reads from a given session to the same replica (session affinity). Or track the latest read position and only read from replicas at or beyond that position.

### Causal Consistency

**Promise:** If operation A causally precedes operation B (A "happened before" B), all processes see A before B.

```
  Alice posts: "I got the job!"         (operation A)
  Bob replies: "Congratulations!"       (operation B, causally depends on A)
  
  With causal consistency:
  Every reader sees Alice's post before (or at the same time as) Bob's reply.
  No one sees "Congratulations!" without the original post.
  
  Without causal consistency:
  Carol might see Bob's reply before Alice's post. Confusing.
```

**Causality** means: B saw the result of A, therefore B depends on A. The system must preserve this ordering for all observers.

**Implementation:** Vector clocks, version vectors, or explicit causal dependency tracking. More expensive than read-your-writes but cheaper than linearizability.

**Where you see this:** Social media comment threads, collaborative editing, chat applications.

### Sequential Consistency

**Promise:** All processes see all operations in the SAME order. That order is consistent with the program order of each individual process, but it may NOT correspond to real-time ordering.

```
  Real time: Client A writes X=1 at t=0, Client B writes X=2 at t=1
  
  Sequential consistency allows:
  All processes see: X=2, then X=1 (B before A)
  As long as ALL processes agree on this order.
  
  The ordering can differ from wall-clock time.
  But all observers see the same ordering.
```

**Difference from linearizability:** Sequential consistency does not respect real-time ordering. It only guarantees a total order that is consistent with each process's local order.

### Linearizability (Strong Consistency)

**Promise:** Every operation appears to take effect atomically at some point between its invocation and its response. The system behaves as if there is a single copy of the data, accessed in real-time order.

```
  Real time: ──────────────────────────────────────→
  
  Client A: |--write X=1--|
  Client B:                  |--read X--|  → MUST return 1
  
  If B's read starts after A's write completes,
  B MUST see A's write. No exceptions.
```

**This is the strongest useful consistency model.** The system behaves exactly like a single machine — even though data is replicated across multiple nodes.

**Cost:** Linearizability requires coordination on every read and write. Typically implemented via:
- Consensus protocols (Raft, Paxos) — reads go through the leader
- Quorum reads with version checking
- Synchronous replication with read-from-leader

**Where you see this:** etcd (linearizable reads via ReadIndex/LeaseRead), CockroachDB, Google Spanner, ZooKeeper (for writes; reads can be stale unless using `sync`).

**Where you do NOT see this:** DynamoDB (eventual by default), Cassandra (tunable but not linearizable), Redis (single-node linearizable, cluster is not).

### Comparing Models

| Model | What's guaranteed | Example violation |
|-------|------------------|-------------------|
| Eventual | Replicas converge eventually | Read returns any old value |
| Read-your-writes | You see your own writes | Others see stale data |
| Monotonic reads | Time doesn't go backward for you | N/A (no backward reads) |
| Causal | Cause appears before effect | See a reply without the post |
| Sequential | One global order (not real-time) | Two observers disagree on order |
| Linearizable | Real-time ordering respected | Read misses a completed write |

---

## Production Example

**Payment System: Why Linearizability Matters**

A payment system checks an account balance before debiting:

```
  Account balance: $100
  
  Client A: READ balance → $100; WRITE balance = $100 - $80 = $20
  Client B: READ balance → $100; WRITE balance = $100 - $60 = $40
  
  Under eventual consistency:
  Both reads see $100. Both writes succeed.
  Final balance: either $20 or $40 (last write wins).
  The account was overdrawn by $40 (paid out $140 from $100).
```

Under linearizability, Client B's read would see the updated balance ($20) because Client A's write completed before Client B's read. Client B would then decline the transaction.

This is why financial systems need strong consistency for balance checks — or explicit locking (SELECT FOR UPDATE from Volume I, Chapter 10).

---

## Failure Story

A ride-sharing platform used DynamoDB with eventual consistency for their driver location service. Two dispatchers simultaneously read a driver's status:

- Dispatcher A reads: driver is available → assigns ride 1
- Dispatcher B reads: driver is available → assigns ride 2

Both reads returned stale data. The driver received two assignments. One rider waited 10 minutes for a driver that never came.

**Fix:** They switched the driver-status reads to DynamoDB strongly consistent reads (`ConsistentRead: true`). This routes the read to the leader node of the partition, providing linearizable reads. Throughput dropped 50% for that table, but double-assignments stopped.

**Alternative fix they considered:** Use a conditional write (optimistic locking) instead of relying on consistent reads. The assignment write includes a condition: `ConditionExpression: "status = :available"`. If two dispatchers race, only one succeeds.

---

## Common Mistakes

**Mistake 1: Saying "consistent" without specifying which model.**

"Our system is consistent" is meaningless. Is it linearizable? Causally consistent? Eventually consistent with read-your-writes? The answer determines whether your application is correct.

**Mistake 2: Assuming your database provides linearizability.**

MySQL with async replicas is NOT linearizable. DynamoDB default reads are NOT linearizable. Redis Cluster is NOT linearizable across keys. Know your system's actual guarantees.

**Mistake 3: Confusing linearizability with serializability.**

- **Linearizability**: Single-object, real-time ordering of reads/writes
- **Serializability**: Multi-object, transactions appear to execute sequentially

A system can be linearizable but not serializable (no multi-object transactions). A system can be serializable but not linearizable (transactions are ordered but not in real-time). Google Spanner provides both ("strict serializability" or "external consistency").

**Mistake 4: Always choosing the strongest model.**

Linearizability is expensive. It requires coordination on every operation. For a product catalog that is updated once per hour, eventual consistency with a 5-second TTL is perfectly fine. Match the consistency model to the business requirement.

---

## Interview Translation

**Question: "Explain the difference between eventual consistency and strong consistency."**

**Junior answer:** "Eventually consistent means data takes time to propagate. Strong consistency means all nodes see the same data."

**Senior answer:** "Eventual consistency guarantees that, absent new writes, all replicas converge to the same value — but provides no bound on convergence time or what you see during convergence. Strong consistency (linearizability) guarantees that every read returns the result of the most recent write in real-time order, as if there were a single copy. The tradeoff is availability and latency: linearizability requires coordination (consensus or leader reads), while eventual consistency allows any replica to serve reads independently."

**Principal answer:** "Consistency models form a spectrum. Eventual consistency is the weakest useful model — it's an existence guarantee about convergence, not a timing guarantee. Between eventual and linearizable, there are practical intermediate models: read-your-writes (per-session guarantee that you see your own writes), monotonic reads (time doesn't go backward within a session), and causal consistency (preserves happens-before relationships). Linearizability is the gold standard — operations appear atomic and respect real-time ordering — but it requires consensus or synchronous coordination, limiting availability under network partitions (CAP). In practice, I design for the weakest model that satisfies the business invariant: linearizable for balance checks and leader elections, causal for social feeds, read-your-writes for user-facing CRUD. The implementation cost of each model is dramatically different: eventual is O(0) coordination, linearizable is O(consensus-round-trip) per operation."

**Keywords interviewers expect:** linearizability, eventual consistency, causal consistency, read-your-writes, happens-before, convergence, coordination cost

---

## Summary Diagram

```
  Consistency Model Spectrum
  
  Eventual ──→ Monotonic ──→ Read-your- ──→ Causal ──→ Linearizable
  Consistency   Reads         writes                     (Strong)
  
  ◄── Weaker ─────────────────────────────────── Stronger ──►
  ◄── Cheaper ────────────────────────────────── Expensive ──►
  ◄── More Available ──────────────────────── Less Available ──►
  
  
  What each guarantees:
  
  Eventual:         "It'll get there... eventually"
  Monotonic:        "You won't go back in time"
  Read-your-writes: "You see your own writes"
  Causal:           "Effects follow causes for everyone"
  Linearizable:     "Behaves like one machine"
```

---

## Revision Box

- **Eventual consistency**: replicas converge if writes stop — no timing guarantee
- **Read-your-writes**: a client always sees its own writes (per-session)
- **Monotonic reads**: a client never sees older data than it already observed
- **Causal consistency**: causally related operations are seen in order by all
- **Linearizability**: every operation appears atomic and respects real-time ordering
- Stronger models require more **coordination** (consensus, leader, quorums)
- Stronger models reduce **availability** under network partitions
- Match the model to the **business requirement** — not everything needs linearizability
- Linearizability ≠ serializability (single-object vs. multi-object, real-time vs. not)

---

## Connections

We now have precise vocabulary for what "consistency" means. But we claimed that stronger consistency models reduce availability. Is this always true? Is there a fundamental tradeoff?

Yes. The **CAP Theorem** proves that in the presence of network partitions, you cannot have both strong consistency and availability. Understanding CAP — and more importantly, its practical implications — is essential for every distributed system design decision.

**Next: [The CAP Theorem →](ch02-cap-theorem.md)**
