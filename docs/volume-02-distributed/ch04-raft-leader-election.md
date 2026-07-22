# Chapter 4: Leader Election and Raft

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Latest Stable Versions:** etcd v3.7 (Raft), Consul 1.19+ (hashicorp/raft), TiKV 8.x (Rust Raft)
**Common Production Versions:** etcd v3.5 (Kubernetes), Consul 1.17+
**Official Documentation:**
- [Raft Paper](https://raft.github.io/raft.pdf) — Ongaro & Ousterhout, 2014
- [etcd Raft Implementation](https://github.com/etcd-io/raft)
- [The Raft Consensus Algorithm](https://raft.github.io/)
**Primary References:**
- *Designing Data-Intensive Applications*, Chapter 9
- Ongaro, D. (2014). "Consensus: Bridging Theory and Practice." PhD Dissertation, Stanford.

---

## Problem Statement

Your examination platform runs on 5 servers. You need a configuration store that tells all servers:
- Which exam is currently active
- What the submission deadline is
- Whether the exam has been ended by an admin

This configuration must be **consistent** — all servers must see the same values. If Server 1 thinks the exam is still active but Server 3 thinks it ended, students on Server 1 can still submit answers that will be rejected later.

You cannot use a single MySQL primary for this because a single node is a single point of failure. If it crashes, no server knows the exam state.

You need a system that:
1. Survives node failures (up to 2 of 5 nodes can crash)
2. Provides linearizable reads and writes (all nodes agree on the current state)
3. Automatically recovers without human intervention

This is exactly what **Raft** provides: a consensus protocol that makes a cluster of machines behave like a single reliable machine.

---

## Motivation

Chapter 3 established that quorums provide the mathematical foundation for majority agreement. But quorums alone do not solve the practical problem of building a reliable replicated system. You also need:

- **A total order on operations** — which client request came first?
- **A leader** — who decides the order?
- **Leader election** — who takes over when the leader fails?
- **Log replication** — how do all nodes apply the same operations in the same order?
- **Safety** — how do you ensure no two leaders exist at the same time?

Raft solves all of these problems in a single, understandable protocol. It is the consensus algorithm behind:
- **etcd** → Kubernetes (every K8s cluster runs Raft)
- **Consul** → Service discovery
- **CockroachDB** → Distributed SQL
- **TiKV** → Distributed key-value (used by TiDB)
- **RabbitMQ** (quorum queues since 3.8, using Ra)

Understanding Raft means understanding the core of modern distributed infrastructure.

---

## Mental Model

Think of Raft as a parliament with an elected speaker:

1. **Nodes vote for a leader** (leader election)
2. **The leader decides the order of all decisions** (log ordering)
3. **Decisions are final once a majority agrees** (commitment)
4. **If the speaker becomes unresponsive, a new election occurs** (failover)

The key safety property: **at most one leader per term**. This is enforced by the voting mechanism — a node votes for at most one candidate per term.

---

## Internal Mechanism

### Node States

Every Raft node is in one of three states:

```
  ┌──────────┐    timeout    ┌───────────┐  receives majority  ┌────────┐
  │ Follower │──────────────→│ Candidate │─────────────────────→│ Leader │
  └──────────┘               └───────────┘    of votes          └────────┘
       ↑                          │                                  │
       │     discovers higher     │                                  │
       │     term leader          │                                  │
       │←─────────────────────────┘                                  │
       │                                                             │
       │              discovers higher term                          │
       │←────────────────────────────────────────────────────────────┘
```

- **Follower**: Passive. Responds to RPCs from the leader and candidates. If it doesn't hear from the leader within an election timeout, it becomes a candidate.
- **Candidate**: Actively seeking votes to become leader. Increments its term, votes for itself, and requests votes from other nodes.
- **Leader**: Handles all client requests. Appends entries to its log and replicates them to followers.

### Terms

Raft divides time into **terms** — logical clocks that identify leadership periods:

```
  Term 1          Term 2          Term 3       Term 4
  ─────────────── ─────────────── ──────────── ────────────→
  [Leader: Node1] [Election fails] [Leader: Node3] [Leader: Node3]
  
  Each term has at most one leader.
  A term with no leader means the election failed
  (no candidate received a majority).
```

**Terms are monotonically increasing.** Every RPC includes the sender's current term. If a node receives a message with a higher term, it immediately updates its term and becomes a follower.

This mechanism ensures that **stale leaders are immediately deposed.** A leader from term 5 that was partitioned and comes back in term 8 will see the higher term and step down.

### Election Mechanism

**Step 1: Election timeout expires**

Each follower has a randomized election timeout (e.g., 150-300ms). If a follower receives no heartbeat from the leader within this timeout, it starts an election.

**Randomized timeouts prevent split votes.** If all nodes timed out simultaneously, they would all become candidates and vote for themselves, preventing anyone from winning. Randomization makes it likely that one node times out first and wins.

**Step 2: Candidate requests votes**

The candidate:
1. Increments its current term
2. Votes for itself
3. Sends `RequestVote` RPCs to all other nodes

```
  RequestVote RPC:
  {
    term: 6,              // candidate's new term
    candidateId: Node2,   // who is requesting
    lastLogIndex: 42,     // index of candidate's last log entry
    lastLogTerm: 5        // term of candidate's last log entry
  }
```

**Step 3: Voting rules**

A node grants its vote if ALL of the following are true:
1. The candidate's term is >= the voter's current term
2. The voter has not already voted for a different candidate in this term
3. The candidate's log is **at least as up-to-date** as the voter's log

The **log up-to-date check** (condition 3) is critical for safety. It ensures that only a candidate with all committed entries can win the election:

```
  Log comparison:
  Compare (lastLogTerm, lastLogIndex) lexicographically.
  
  Candidate: lastLogTerm=5, lastLogIndex=42
  Voter:     lastLogTerm=5, lastLogIndex=40
  → Candidate's log is more up-to-date (higher index, same term). Vote granted.
  
  Candidate: lastLogTerm=4, lastLogIndex=50
  Voter:     lastLogTerm=5, lastLogIndex=30
  → Voter's log is more up-to-date (higher term). Vote DENIED.
```

**Step 4: Outcome**

- **Win**: Candidate receives votes from a majority (including itself). Becomes leader. Sends heartbeats to all nodes to establish authority.
- **Lose**: Another node wins (candidate receives an AppendEntries from a new leader with term >= its own). Becomes follower.
- **Split vote**: No candidate wins a majority. Timeout expires. New election with a new term. (Randomized timeouts make this rare.)

### Heartbeats

The leader sends periodic **heartbeats** (empty AppendEntries RPCs) to all followers. This:
1. Asserts its authority (prevents followers from starting elections)
2. Resets followers' election timeouts
3. Can carry committed index updates

```
  Leader                Follower 1         Follower 2
  ──────                ──────────         ──────────
  AppendEntries ──────→ reset timeout
  AppendEntries ────────────────────────→  reset timeout
  
  ... 100ms later ...
  
  AppendEntries ──────→ reset timeout
  AppendEntries ────────────────────────→  reset timeout
  
  ... if no heartbeat for 150-300ms ...
  
                        START ELECTION!
```

**Heartbeat interval** is typically 50-150ms. **Election timeout** must be significantly larger (3-10x) to avoid spurious elections during network jitter.

### Why This Is Safe

**Safety property: At most one leader per term.**

Proof by contradiction: Suppose two leaders exist in term T. Each must have received votes from a majority. But a node votes for at most one candidate per term. In a 5-node cluster, a majority is 3. Two disjoint majorities would require 6 votes — impossible with 5 nodes.

**Therefore:** Two leaders cannot exist in the same term. If a network partition creates two groups, at most one group has a majority and can elect a leader. The minority group's candidates cannot win elections.

---

## Production Example

**Kubernetes Control Plane: etcd Leader Election**

Every Kubernetes cluster runs etcd — a Raft-based key-value store that holds all cluster state (pods, services, deployments, secrets).

etcd typically runs as a 3 or 5 node cluster:

```
  Kubernetes Control Plane
  
  ┌───────────┐  ┌───────────┐  ┌───────────┐
  │  etcd-1   │  │  etcd-2   │  │  etcd-3   │
  │ (Leader)  │  │ (Follower)│  │ (Follower)│
  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘
        │               │               │
  Raft consensus: all writes go through leader
  
  kube-apiserver → etcd-1 (leader) → replicate to majority → commit
```

When the etcd leader crashes:
1. Followers stop receiving heartbeats
2. Election timeout expires (first timeout fires, randomized)
3. One follower becomes candidate, requests votes
4. Wins election (majority of remaining 2 nodes + itself = 2 of 3)
5. New leader starts serving requests
6. **Failover time: ~1-2 seconds** (election timeout + election round)

During the election, Kubernetes API server requests to etcd fail. The API server retries. From the user's perspective, `kubectl` commands might timeout briefly during etcd leader election.

---

## Failure Story

A company ran a 3-node etcd cluster with all nodes in the same rack. A rack switch failure caused all 3 nodes to lose connectivity simultaneously. This was not a partition — it was a total failure.

With 0 of 3 nodes reachable, no majority existed. etcd was completely unavailable. Kubernetes could not schedule pods, could not process API requests, could not recover. The entire platform was down for 45 minutes until the rack switch was repaired.

**Fix:** Spread etcd nodes across 3 failure domains (different racks, or different availability zones). A 3-node cluster should tolerate any single failure domain going offline:

```
  Before: All in rack 1. Rack failure = total outage.
  
  After:
  etcd-1: Rack A (AZ-1)
  etcd-2: Rack B (AZ-2)
  etcd-3: Rack C (AZ-3)
  
  Any one AZ failure → 2 nodes survive → majority exists → cluster operates
```

**For 5-node clusters:** Spread across 3 AZs (2-2-1 distribution). Any single AZ failure leaves at least 3 nodes (majority of 5).

---

## Common Mistakes

**Mistake 1: Running Raft clusters with even numbers of nodes.**

A 4-node cluster tolerates 1 failure (same as 3 nodes) but has higher coordination cost. Use 3 or 5.

**Mistake 2: Setting election timeout too low.**

If the election timeout is too close to the heartbeat interval, normal network jitter causes spurious elections. The leader changes constantly, causing brief unavailability with each election. Rule of thumb: election timeout = 10× heartbeat interval.

**Mistake 3: Not spreading nodes across failure domains.**

All nodes in one rack, one AZ, or one region means a single failure can take out the entire cluster. Raft requires that a majority survives — spread nodes to make correlated failures unlikely.

**Mistake 4: Expecting Raft to be fast for high-throughput data.**

Raft provides strong consistency with a cost: every write requires a consensus round-trip (leader → followers → majority ACK → commit). For high-throughput data (millions of writes/sec), Raft is not appropriate. Use it for metadata, configuration, and coordination — not for your main data path.

**Mistake 5: Not understanding that reads also require the leader.**

A linearizable read in Raft must go through the leader (or use the ReadIndex optimization). Reading from a follower can return stale data because the follower might not have the latest committed entries.

---

## Interview Translation

**Question: "How does Raft leader election work?"**

**Junior answer:** "Nodes vote for a leader. The one with the most votes wins."

**Senior answer:** "Raft uses randomized election timeouts. When a follower doesn't hear from the leader within its timeout, it becomes a candidate, increments its term, and requests votes. A node wins if it receives votes from a majority. Safety is guaranteed by two rules: a node votes for at most one candidate per term, and a vote is only granted if the candidate's log is at least as up-to-date as the voter's log — this ensures the elected leader has all committed entries."

**Principal answer:** "Raft decomposes consensus into leader election, log replication, and safety. Election safety comes from the intersection of two mechanisms: the term system (monotonically increasing logical clock that immediately deposes stale leaders) and the log-completeness voting restriction (a candidate must have a log at least as up-to-date as any majority — compared lexicographically by lastLogTerm then lastLogIndex). This guarantees the Leader Completeness Property: any committed entry exists in the log of all future leaders. Randomized election timeouts (typically 150-300ms, significantly larger than heartbeat interval) prevent split votes with high probability. In production (etcd, Consul), the election timeout and heartbeat interval are tuned based on network RTT — too aggressive causes spurious elections under jitter, too conservative increases failover time. etcd defaults to heartbeat=100ms, election-timeout=1000ms."

**Keywords interviewers expect:** term, majority vote, randomized timeout, log up-to-date check, split vote, heartbeat, Leader Completeness Property

---

## Summary Diagram

```
  Raft Leader Election
  
  Normal Operation:
  ┌────────┐  heartbeat  ┌──────────┐  heartbeat  ┌──────────┐
  │ Leader │────────────→│ Follower │            │ Follower │
  │ Node 1 │────────────────────────────────────→│ Node 3   │
  │ Term 5 │             │ Node 2   │            │ Term 5   │
  └────────┘             │ Term 5   │            └──────────┘
                         └──────────┘
  
  
  Leader Crashes → Election:
  
  ┌────────┐             ┌───────────┐           ┌──────────┐
  │ CRASHED│             │ Candidate │  request  │ Follower │
  │ Node 1 │             │ Node 2    │←─votes───→│ Node 3   │
  └────────┘             │ Term 6    │           │ Term 6   │
                         └───────────┘           └──────────┘
                               │
                    received 2 votes (self + Node 3)
                    majority of 3 = 2 ✓
                               │
                               v
                         ┌──────────┐
                         │  Leader  │
                         │  Node 2  │
                         │  Term 6  │
                         └──────────┘
  
  
  Vote Decision:
  
  Grant vote if:
  1. Candidate's term >= my term               ✓
  2. I haven't voted for someone else this term ✓
  3. Candidate's log >= my log (up-to-date)     ✓
```

---

## Revision Box

- Raft has three states: **Follower** → **Candidate** → **Leader**
- **Terms** are monotonic logical clocks; at most one leader per term
- Election starts when a follower's **randomized timeout** expires without a heartbeat
- A candidate wins with **majority votes** (including its own)
- **Vote restriction**: candidate's log must be at least as up-to-date as voter's (ensures committed entries survive elections)
- **Randomized timeouts** prevent split votes; election timeout >> heartbeat interval
- **Safety**: two leaders cannot exist in the same term (pigeonhole principle on majority votes)
- etcd defaults: heartbeat=100ms, election-timeout=1000ms
- Spread nodes across failure domains; use **odd cluster sizes** (3, 5, 7)
- Raft is for **coordination and metadata**, not high-throughput data

---

## Connections

We now have a leader. The leader accepts client requests and decides their order. But how do those requests get replicated to all nodes? How does the leader ensure that all followers have the same log? And when is a log entry considered "committed" (safe from loss)?

This is **Raft log replication** — the mechanism that turns a single leader's decisions into a replicated state machine.

**Next: [Raft Log Replication →](ch05-raft-log-replication.md)**
