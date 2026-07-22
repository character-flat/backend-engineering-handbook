# Chapter 2: The CAP Theorem

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Primary References:**
- Brewer, E. (2000). "Towards Robust Distributed Systems." ACM PODC Keynote.
- Gilbert, S. & Lynch, N. (2002). "Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services."
- Brewer, E. (2012). "CAP Twelve Years Later: How the 'Rules' Have Changed." IEEE Computer.
- Kleppmann, M. (2015). "A Critique of the CAP Theorem." arXiv.

---

## Problem Statement

You are designing a distributed lock service for your examination platform. The lock ensures that only one admin can end an exam at a time. The service runs on three nodes across two datacenters.

A network cable between the datacenters is cut. Node 1 (datacenter A) cannot communicate with Nodes 2 and 3 (datacenter B). You now have two choices:

**Choice A (Consistency):** Nodes in datacenter A refuse to serve the lock. They cannot confirm with the majority whether the lock is held. They return an error. The admin cannot end the exam. But you guarantee no two admins ever hold the lock simultaneously.

**Choice B (Availability):** Nodes in datacenter A serve the lock independently. The admin in datacenter A can end the exam. But if an admin in datacenter B also requests the lock, they get it too. Two admins hold the lock. Consistency is violated.

You cannot have both. This is CAP.

---

## Motivation

CAP is the most cited — and most misunderstood — theorem in distributed systems. It is often presented as "pick two of three: Consistency, Availability, Partition Tolerance." This framing is misleading and leads to poor design decisions.

The correct understanding: **during a network partition**, you must choose between consistency and availability. When the network is healthy, you can have both.

This chapter teaches:
- What CAP actually says (and doesn't say)
- Why "pick two" is a harmful oversimplification
- How real systems make the CP/AP tradeoff
- Why most production decisions are about latency, not CAP
- The PACELC extension that captures the real tradeoff

---

## Internal Mechanism

### The Three Properties

**Consistency (C):** Every read receives the most recent write or an error. This is **linearizability** — the same definition from Chapter 1.

**Availability (A):** Every request to a non-failing node receives a response (not an error). The response must be meaningful — not a timeout or "service unavailable."

**Partition Tolerance (P):** The system continues to operate despite arbitrary message loss or delay between nodes. A partition means some nodes cannot communicate with others.

### The Impossibility Result

Gilbert and Lynch (2002) proved: **no distributed system can simultaneously provide all three.** In the presence of a network partition, the system must choose between C and A.

```
  Normal Operation (no partition):
  ┌───────┐         ┌───────┐
  │Node 1 │◄───────►│Node 2 │   All nodes communicate.
  │ X=1   │         │ X=1   │   C and A both possible.
  └───────┘         └───────┘
  
  
  Network Partition:
  ┌───────┐    ╳    ┌───────┐
  │Node 1 │◄──╳───►│Node 2 │   Nodes cannot communicate.
  │ X=1   │    ╳    │ X=1   │
  └───────┘         └───────┘
  
  Client writes X=2 to Node 1.
  
  Choice: CP (Consistent)
  Node 1: Cannot confirm with Node 2. Returns ERROR.
  Node 2: Returns X=1 (stale but consistent — no divergence).
  → Client gets an error. System is UNAVAILABLE to writers.
  
  Choice: AP (Available)
  Node 1: Accepts write. X=2 locally.
  Node 2: Still serves X=1. 
  → Both nodes respond. But they DISAGREE. Consistency violated.
```

### Why "Pick Two" Is Wrong

The "pick two" framing implies you choose at design time and never change. In reality:

1. **Partitions are not binary.** Most systems experience partial partitions, transient network issues, or slow nodes — not clean datacenter splits. The choice between C and A is not a one-time decision; it is made differently for different operations.

2. **You always need P.** Network partitions are not optional. They happen in every distributed system (network switches fail, cables are cut, cloud AZs lose connectivity). Giving up P means running on a single node — which is not a distributed system.

3. **The choice is per-operation, not per-system.** A system can be CP for leader election (lock service) and AP for read-only caches (product catalog). Most real systems are hybrid.

4. **Latency matters more than partitions.** In practice, the hard choice is not "partition: error or stale?" but "normal operation: wait for consensus or serve from local copy?" This is the PACELC model.

### PACELC: The Real Tradeoff

Daniel Abadi proposed PACELC (2012):

**If there is a Partition (P), choose between Availability (A) and Consistency (C). Else (E), choose between Latency (L) and Consistency (C).**

```
  PACELC: 
  
  If Partition → A or C?
  Else (normal) → L or C?
  
  System        | Partition  | Normal
  ──────────────|───────────|────────────
  DynamoDB      | PA        | EL (eventual, fast)
  Cassandra     | PA        | EL (tunable, usually eventual)
  MongoDB       | PC        | EC (reads from primary by default)
  etcd/ZooKeeper| PC        | EC (consensus on every write)
  CockroachDB   | PC        | EC (Raft consensus)
  MySQL (async) | PA        | EL (read from replica, fast but stale)
  MySQL (semi)  | PC        | EC (wait for replica ACK)
```

This is more useful than CAP alone because it captures the normal-operation tradeoff: **even without partitions, strong consistency costs latency** (coordination round-trip).

### CP Systems in Practice

**etcd (Raft-based):**
- Writes require majority consensus (3/5 nodes must agree)
- Linearizable reads go through the leader (or use ReadIndex)
- During partition: minority partition becomes unavailable for writes
- Use case: Service discovery, leader election, configuration, Kubernetes state

**CockroachDB / Google Spanner:**
- Raft consensus per range (partition of data)
- Linearizable reads and serializable transactions
- During partition: ranges in the minority partition are unavailable
- Use case: Globally distributed OLTP that needs strong consistency

**ZooKeeper (ZAB protocol, similar to Raft):**
- Writes through leader with majority ACK
- Reads can be stale (for performance) unless you call `sync()` first
- Use case: Coordination, locks, leader election

### AP Systems in Practice

**Amazon DynamoDB (default):**
- Writes to any node (leaderless for global tables)
- Reads from any node (eventually consistent by default)
- During partition: both sides continue serving reads and writes
- Conflict resolution: last-writer-wins or application-level resolution
- Use case: Shopping cart, session storage, user preferences

**Apache Cassandra:**
- Tunable consistency levels (CL=ONE is AP, CL=QUORUM approaches CP)
- During partition: nodes on both sides continue serving (if CL≤available nodes)
- Use case: Time-series data, IoT, write-heavy workloads

**DNS:**
- Eventually consistent (TTL-based propagation)
- Always available (every DNS server responds)
- Stale data for up to TTL duration
- Use case: Name resolution (availability >> consistency)

---

## Production Example

**Examination Platform: Different CAP Choices for Different Operations**

Your examination platform needs different consistency levels for different features:

| Feature | Required Model | System Choice |
|---------|---------------|---------------|
| Exam start/end time | Linearizable | etcd or DB primary |
| Student answer saves | Read-your-writes | Primary with session affinity |
| Live statistics dashboard | Eventual (5s stale OK) | Read replica |
| Proctoring lock (one camera feed) | Linearizable | Distributed lock (Raft) |
| Question bank browsing | Eventual | CDN-cached, AP |

**The insight:** A single application uses multiple consistency levels simultaneously. The architecture routes each operation to the appropriate system based on its consistency requirement.

---

## Failure Story

A global e-commerce company ran their inventory system as AP (DynamoDB global tables). Two customers in different regions simultaneously purchased the last item:

1. Region US: Read stock=1, decrement to 0, confirm purchase
2. Region EU: Read stock=1, decrement to 0, confirm purchase

Both succeeded. The item was sold twice. Customer support had to cancel one order and issue an apology.

**Root cause:** Last-writer-wins conflict resolution on the stock counter. Two decrements from stock=1 both resulted in stock=0, and DynamoDB's conflict resolution picked one — but both writes had already been acknowledged to the application.

**Fix:** They moved inventory management to a CP system (single-region DynamoDB with strongly consistent reads, conditional writes with `ConditionExpression: "stock > 0"`). This added ~50ms latency for inventory operations in the non-primary region but eliminated double-selling.

**Lesson:** Inventory (a business-critical counter) requires linearizable operations. Product browsing can be AP. The same product data has different consistency requirements for different operations.

---

## Common Mistakes

**Mistake 1: "We chose AP so we can't have consistency."**

AP means you sacrifice consistency DURING PARTITIONS. During normal operation, AP systems can still be consistent (just with higher latency). And you can use AP for non-critical reads while routing critical operations through a CP path.

**Mistake 2: Treating CAP as a permanent architectural decision.**

CAP is per-operation, not per-system. Your system can and should use different consistency levels for different data and operations.

**Mistake 3: Ignoring the "E" in PACELC.**

Partitions are rare (minutes per year in good infrastructure). The daily tradeoff is latency vs. consistency during NORMAL operation. This matters more for user experience than the partition behavior.

**Mistake 4: Saying "we're AP" when you actually need some consistency.**

If your system has a balance check, a uniqueness constraint, or a capacity limit that must not be violated, that specific operation needs CP semantics. Declaring the whole system "AP" and ignoring these invariants leads to data corruption.

**Mistake 5: Conflating network partitions with node failures.**

A node crash is not the same as a partition. If node 2 crashes, nodes 1 and 3 know about it (heartbeat failure). They can form a majority and continue with CP semantics. A partition means nodes 1 and 3 *cannot tell* if node 2 is dead or just unreachable. This ambiguity is what makes partitions fundamentally different.

---

## Interview Translation

**Question: "Explain the CAP theorem."**

**Junior answer:** "You can only pick two out of Consistency, Availability, and Partition Tolerance."

**Senior answer:** "CAP states that during a network partition, you must choose between consistency (linearizability) and availability. You always need partition tolerance because network failures are inevitable. In practice, most systems are CP for critical operations (payments, locks) and AP for non-critical reads (catalogs, dashboards). The real day-to-day tradeoff is captured by PACELC: even without partitions, consistency costs latency."

**Principal answer:** "CAP is an impossibility result, not a design framework. Gilbert and Lynch proved that no algorithm can simultaneously guarantee linearizable reads, non-trivial responses from all non-failed nodes, and tolerance of arbitrary message loss. The practical implications are: (1) the choice is per-operation, not per-system — a single application routes different operations through CP and AP paths; (2) PACELC is the better model because the normal-operation latency/consistency tradeoff matters more than the partition behavior (partitions are rare, latency is constant); (3) most production systems use consensus (Raft/Paxos) for coordination and metadata (CP) while serving data reads from local replicas (AP with staleness bounds). The nuance interviewers often miss: partitions are not binary — asymmetric partitions, partial connectivity, and slow networks create situations where the clean CP/AP distinction breaks down."

**Keywords interviewers expect:** linearizability, availability, network partition, PACELC, CP/AP, consensus, coordination cost

---

## Summary Diagram

```
  CAP Theorem
  
           Consistency (Linearizability)
                    /\
                   /  \
                  /    \
                 / CP   \
                / etcd   \
               / CockroachDB
              / Spanner    \
             /──────────────\
            /    Partition    \
           /    Tolerance     \
          / (always required)  \
         /                      \
        /         AP             \
       /  DynamoDB, Cassandra     \
      /   DNS, async replicas      \
     /________________________________\
    Availability          
  
  
  PACELC (more useful):
  
  ┌────────────────────────────────────────────┐
  │ If Partition:                               │
  │   Choose Availability OR Consistency        │
  │                                            │
  │ Else (normal operation):                    │
  │   Choose Latency OR Consistency             │
  │   ← This is the daily tradeoff             │
  └────────────────────────────────────────────┘
```

---

## Revision Box

- **CAP**: during a network partition, choose between consistency (linearizability) and availability
- **Partition Tolerance** is not optional — networks fail; you are always choosing between C and A
- **"Pick two"** is an oversimplification — the choice is per-operation, not per-system
- **PACELC** captures the real tradeoff: even without partitions, consistency costs latency
- **CP systems** (etcd, CockroachDB, Spanner): sacrifice availability during partitions for correctness
- **AP systems** (DynamoDB, Cassandra, DNS): sacrifice consistency during partitions for availability
- Most production systems are **hybrid**: CP for critical state, AP for non-critical reads
- Partitions are rare (~minutes/year); the daily tradeoff is **latency vs. consistency**
- Node failures ≠ partitions (failures can be detected; partitions create ambiguity)

---

## Connections

CAP tells us that during partitions, we must choose. CP systems maintain consistency by requiring agreement among a majority of nodes. But how does this "majority agreement" work mechanically? How do you ensure that a majority of nodes agree on a value when messages can be lost or delayed?

This is the **quorum** mechanism — and it is the foundation of every consensus algorithm.

**Next: [Quorums →](ch03-quorums.md)**
