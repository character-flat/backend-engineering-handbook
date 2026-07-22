# Chapter 3: Quorums

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Official Documentation:**
- [DynamoDB Consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
- [Cassandra Consistency Levels](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
**Primary References:**
- *Designing Data-Intensive Applications*, Chapter 5
- DeCandia et al. (2007). "Dynamo: Amazon's Highly Available Key-Value Store." SOSP.
- Gifford, D. (1979). "Weighted Voting for Replicated Data." SOSP.

---

## Problem Statement

Your examination platform stores student session state across 5 nodes. When a student resumes after a browser crash, you must read their session reliably — even if some nodes are down.

If you write to all 5 nodes and one fails, the write fails. That is too fragile.

If you write to only 1 node and then read from a different node, you might get stale data. That is too weak.

**Quorums** are the middle ground: write to enough nodes, read from enough nodes, such that reads and writes always overlap — guaranteeing you see the latest write.

---

## Motivation

Quorums are the mathematical foundation of fault-tolerant agreement. Before understanding Raft (Chapters 4-6), you need to understand why **majority agreement** is the minimum threshold for safety.

Quorums explain:
- Why distributed systems use 3, 5, or 7 nodes (not 2, 4, or 6)
- Why a 5-node cluster can tolerate 2 failures (not 3)
- How DynamoDB and Cassandra achieve tunable consistency
- Why Raft needs a majority for commits
- What "sloppy quorums" sacrifice and why they exist

---

## Internal Mechanism

### The Quorum Condition

For a system with **N** replicas:
- **W** = number of nodes that must acknowledge a write
- **R** = number of nodes that must respond to a read

**If W + R > N, reads and writes always overlap.** At least one node that acknowledged the write will be included in the read. This node has the latest data.

```
  N = 5 nodes
  W = 3 (write to majority)
  R = 3 (read from majority)
  
  W + R = 6 > 5 ✓ (overlap guaranteed)
  
  Write acknowledged by: {1, 2, 3}
  Read responses from:   {3, 4, 5}
  
  Overlap: Node 3 has the latest write ✓
  The read can determine the latest value.
```

### Common Quorum Configurations

| Configuration | W | R | Tolerance | Use Case |
|---------------|---|---|-----------|----------|
| Majority R+W | ⌈(N+1)/2⌉ | ⌈(N+1)/2⌉ | ⌊(N-1)/2⌋ failures | Standard (Raft, etcd) |
| Write-heavy | N | 1 | 0 for writes | Fast reads, slow writes |
| Read-heavy | 1 | N | 0 for reads | Fast writes, slow reads |
| DynamoDB default | 2 | 2 | 1 failure (N=3) | Balanced |
| Cassandra QUORUM | ⌈(N+1)/2⌉ | ⌈(N+1)/2⌉ | ⌊(N-1)/2⌋ failures | Strong-ish consistency |
| Cassandra ONE | 1 | 1 | N-1 failures | AP, eventual consistency |

### Why Odd Numbers

With N=5 and majority = 3:
- You can lose 2 nodes and still have 3 for a majority
- If the cluster splits 3-2, the partition with 3 nodes can still operate

With N=4 and majority = 3:
- You can lose only 1 node and still have 3 for a majority
- If the cluster splits 2-2, NEITHER partition has a majority → system is unavailable

**Odd N (3, 5, 7) gives the same fault tolerance as N+1 with less overhead.** A 3-node cluster and a 4-node cluster both tolerate exactly 1 failure. But the 4-node cluster has more replication and coordination cost.

```
  Cluster size → Failure tolerance
  
  N=3: tolerates 1 failure  (majority=2)
  N=4: tolerates 1 failure  (majority=3, same tolerance!)
  N=5: tolerates 2 failures (majority=3)
  N=6: tolerates 2 failures (majority=4, same tolerance!)
  N=7: tolerates 3 failures (majority=4)
```

### Read Repair

When a quorum read finds that some nodes have stale data, the system can perform **read repair**: send the latest value to the stale nodes.

```
  Read from nodes {1, 2, 3}:
  Node 1: X=2, version=5 ← latest
  Node 2: X=1, version=3 ← stale
  Node 3: X=2, version=5 ← latest
  
  Client receives X=2 (latest version wins)
  
  Read repair: send X=2, version=5 to Node 2
  Node 2 updates: X=2, version=5 ✓
```

This is used by DynamoDB and Cassandra to lazily repair inconsistencies.

### Version Vectors and Conflict Detection

How does the reader determine which value is "latest"? Two approaches:

**1. Timestamps (Last-Writer-Wins):**
Each write includes a timestamp. The highest timestamp wins. Simple but can lose writes if clocks drift.

**2. Version Vectors:**
Each node maintains a vector of counters, one per node. Allows detecting whether one version is a descendant of another or whether there is a true conflict (concurrent writes to different nodes).

```
  Version vector: [Node1: 3, Node2: 2, Node3: 1]
  
  Write at Node1: [Node1: 4, Node2: 2, Node3: 1]
  Write at Node2: [Node1: 3, Node2: 3, Node3: 1]
  
  These are CONCURRENT (neither dominates).
  Application must resolve the conflict.
```

### Sloppy Quorums and Hinted Handoff

A **strict quorum** requires writes to W of the N designated nodes for a key. If W nodes are unreachable, the write fails.

A **sloppy quorum** allows writes to ANY W nodes, even if they are not the designated nodes for that key. When the designated nodes come back, the data is transferred to them (**hinted handoff**).

```
  Key K is stored on nodes {1, 2, 3}
  Nodes 2 and 3 are unreachable.
  
  Strict quorum (W=2): Write FAILS (can't reach 2 of {1,2,3})
  
  Sloppy quorum (W=2): Write to Node 1 and Node 4 (a non-designated node)
  Node 4 stores a "hint": "this data belongs to nodes 2 or 3"
  When node 2 comes back, Node 4 sends the data (hinted handoff)
```

**Tradeoff:** Sloppy quorums increase availability (writes can succeed even during failures) but weaken consistency (the quorum overlap property W+R>N no longer holds, because the W nodes are not the same N nodes that R will read from).

**Where used:** DynamoDB uses sloppy quorums for its default eventually-consistent mode. This is why DynamoDB can accept writes even during node failures.

### Quorums in Raft

Raft (Chapters 4-6) uses a specific quorum configuration:

- **W = majority** (leader must replicate to a majority before committing)
- **R = 1** (reads go through the leader, which always has the latest committed data)

```
  Raft (N=5):
  W = 3 (majority must replicate the log entry)
  R = 1 (read from leader — which is in the majority by definition)
  
  Why this works:
  The leader is always in the majority that committed the write.
  Reading from the leader guarantees seeing the latest committed value.
  → Linearizable reads without reading from a quorum.
```

This is more efficient than a generic quorum read because only ONE node needs to respond to a read — but it requires leader-based architecture.

---

## Production Example

**Multi-Region Session Store**

A gaming platform stores player sessions across 3 regions (US, EU, Asia). Each region has one node in the session cluster (N=3).

Requirements:
- Player must see their session after a save (read-your-writes)
- System must survive one region going offline
- Latency matters (player in US should not wait for Asia to confirm)

**Design:**

Write path: W=2 (write to local region + one remote region). The player waits only for the nearest remote region (~50ms to EU from US, vs. ~150ms to Asia).

Read path: R=2 (read from local + one remote). Guarantees overlap with writes (W+R=4>3).

If Asia goes offline:
- US writes to {US, EU}: W=2 ✓
- EU reads from {EU, US}: R=2 ✓
- System continues without Asia

If US AND Asia go offline:
- Only EU remains: cannot form W=2 → writes fail
- R=2 also impossible → reads fail
- System is unavailable (expected: can only tolerate 1 failure with N=3)

---

## Failure Story

A company configured their Cassandra cluster with `REPLICATION_FACTOR=3` and `CONSISTENCY_LEVEL=ONE` for both reads and writes. This meant W=1, R=1, so W+R=2 which is NOT greater than N=3. No quorum overlap.

For months, it worked fine — nodes were usually consistent due to background anti-entropy repair. Then a network partition isolated one node for 30 minutes. During those 30 minutes:

- Writes went to the 2 reachable nodes (W=1, any node works)
- Some reads hit the isolated node (R=1, any node works)
- The isolated node served stale data for thousands of requests

After the partition healed, read repair fixed the data. But during those 30 minutes, customers saw prices from 2 hours ago (a batch job had updated them), leading to incorrect purchases.

**Fix:** Changed critical price-read paths to `CONSISTENCY_LEVEL=QUORUM` (R=2). This ensures reads always overlap with the latest write. Non-critical reads (product reviews, recommendations) remained at `CL=ONE` for performance.

---

## Common Mistakes

**Mistake 1: Assuming quorums guarantee consistency.**

Quorum overlap (W+R>N) guarantees that a read intersects with the latest write — but it does NOT guarantee linearizability by itself. Without proper conflict resolution (version vectors, timestamps, or a leader-based protocol), concurrent writes can still create conflicts.

**Mistake 2: Using even-numbered cluster sizes.**

N=4 tolerates the same number of failures as N=3 (one failure each) but requires more resources. Use 3, 5, or 7.

**Mistake 3: Confusing sloppy quorums with strict quorums.**

Sloppy quorums (DynamoDB default) do NOT provide the W+R>N overlap guarantee because the "N" can shift. They trade consistency for availability. Use strict quorums when you need consistency guarantees.

**Mistake 4: Ignoring latency in quorum configuration.**

W=3 in a 5-node cluster means waiting for the 3rd-fastest node to respond. If one node is in a distant region, every write waits for that cross-region round trip. Place quorum members strategically.

---

## Interview Translation

**Question: "Explain how quorums work in distributed systems."**

**Junior answer:** "You write to multiple nodes and read from multiple nodes so that at least one node has the latest data."

**Senior answer:** "In a system with N replicas, if you write to W nodes and read from R nodes where W+R>N, at least one node in the read set participated in the write, guaranteeing you see the latest value. A typical configuration is W=R=majority for a balanced approach. This allows the system to tolerate ⌊(N-1)/2⌋ failures. Odd cluster sizes are preferred because even sizes give the same tolerance with more overhead."

**Principal answer:** "Quorums are the foundation of distributed agreement. The W+R>N condition creates a pigeonhole intersection — at least one node must be in both the write set and read set, carrying the latest version. But quorum intersection alone doesn't give linearizability; you also need a mechanism to determine the 'latest' write (version vectors, Lamport timestamps, or leader-based ordering). Raft optimizes this by using W=majority with R=1-from-leader — the leader is always in the majority, so reading from it is sufficient for linearizability. Sloppy quorums sacrifice the intersection property for availability, allowing writes to non-designated nodes with hinted handoff for eventual convergence. The practical considerations are latency sensitivity to quorum size (P99 is bounded by the slowest quorum member) and the geographic placement of nodes."

**Keywords interviewers expect:** W+R>N, majority, overlap, fault tolerance, sloppy quorum, hinted handoff, read repair, version vector

---

## Summary Diagram

```
  Quorum Overlap (N=5, W=3, R=3)
  
  Nodes:    [1]  [2]  [3]  [4]  [5]
  
  Write W=3: ✓    ✓    ✓
  Read  R=3:           ✓    ✓    ✓
                       ↑
                    OVERLAP
              Node 3 has the latest write
              and is included in the read.
  
  
  Failure Tolerance:
  
  N=3, majority=2: tolerate 1 failure
  N=5, majority=3: tolerate 2 failures
  N=7, majority=4: tolerate 3 failures
  
  Formula: tolerate ⌊(N-1)/2⌋ failures
  
  
  Sloppy vs Strict:
  
  Strict (W=3 of designated {1,2,3}):
  Node 2 down → try {1,3} only → if 3 also down → FAIL
  
  Sloppy (W=3 of any node):
  Node 2 down → write to {1,3,4} → success
  When 2 returns → hinted handoff from 4 to 2
  → Available but NOT guaranteed consistent
```

---

## Revision Box

- **Quorum condition**: W + R > N guarantees read-write overlap
- At least one node in a read quorum participated in the latest write
- **Odd cluster sizes** (3, 5, 7) are preferred — same tolerance as N+1 with less overhead
- N=5, majority=3: tolerates 2 failures
- **Read repair**: lazily fix stale nodes detected during quorum reads
- **Sloppy quorums**: write to any W nodes (not just designated) → higher availability, weaker consistency
- **Hinted handoff**: transfer data to designated nodes when they recover
- Raft uses W=majority, R=1(leader) — leader is always in the write majority
- Quorum intersection ≠ linearizability alone; need version ordering or leader protocol
- Latency is bounded by the **slowest quorum member** — geography matters

---

## Connections

Quorums give us a mechanism for agreement among nodes: if a majority writes a value, any majority read will find it. But quorums alone are not enough for a practical system. We need:

1. **A way to order operations** (which write happened first?)
2. **A way to recover from leader failure** (who takes over?)
3. **A way to ensure all replicas have the same log** (state machine replication)

These are the problems that **Raft** solves. Raft builds on the quorum mechanism, adds leader-based ordering, and provides a complete protocol for maintaining a consistent replicated log.

**Next: [Leader Election and Raft →](ch04-raft-leader-election.md)**
