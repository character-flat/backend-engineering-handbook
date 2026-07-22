# Chapter 6: Snapshots, Compaction, and Membership Changes

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Primary References:**
- [Raft Paper](https://raft.github.io/raft.pdf), Sections 5.4, 7
- Ongaro, D. (2014). PhD Dissertation, Chapters 4-5.
- [etcd Compaction](https://etcd.io/docs/v3.7/op-guide/maintenance/#history-compaction-revision-based)

---

## Problem Statement

Your etcd cluster has been running for a year. The Raft log has 50 million entries. A new node joins the cluster and must catch up. Replaying 50 million entries takes hours.

And you need to replace a failed node without stopping the cluster. But changing the cluster from 5 nodes to 4 nodes (removing the failed one) and then 5 nodes (adding the replacement) changes the majority threshold. If done incorrectly, you could have two disjoint majorities during the transition.

---

## Internal Mechanism

### Log Compaction via Snapshots

A **snapshot** captures the state machine at a specific log index. Once a snapshot is taken at index 1000, all log entries ≤ 1000 can be discarded — the snapshot encodes their cumulative effect.

```
  Before compaction:
  Log: [1] [2] [3] ... [998] [999] [1000] [1001] [1002] [1003]
  
  Take snapshot at index 1000:
  Snapshot: {state machine state at index 1000, last_included_index=1000, last_included_term=8}
  
  After compaction:
  Snapshot: [state at 1000]  Log: [1001] [1002] [1003]
  
  Entries 1-1000 are discarded. Only the snapshot and recent entries remain.
```

Each node takes snapshots independently when its log reaches a configurable size.

### InstallSnapshot RPC

When a follower is so far behind that the leader has already compacted the entries it needs, the leader sends its snapshot:

```
  Leader (compacted): Snapshot[1-1000] + Log[1001-1050]
  Follower (crashed for a week): Log[1-500]
  
  Leader cannot send entries 501-1000 (already compacted).
  Leader sends InstallSnapshot instead:
  
  InstallSnapshot RPC:
  {
    term: 15,
    leaderId: Node1,
    lastIncludedIndex: 1000,
    lastIncludedTerm: 8,
    data: <serialized state machine>
  }
  
  Follower:
  1. Discards its entire log
  2. Loads the snapshot as its state machine
  3. Sets lastApplied = 1000
  4. Resumes normal AppendEntries from index 1001
```

### Membership Changes

Adding or removing a node from a Raft cluster changes N and therefore the majority threshold. This must be done carefully.

**The danger of naive membership change:**

```
  Original cluster: {A, B, C} — majority = 2
  
  Target cluster: {A, B, C, D, E} — majority = 3
  
  If the change happens simultaneously:
  - {A, B} might still think majority = 2 (old config)
  - {C, D, E} might think majority = 3 (new config)
  - Both form their own majority → two leaders → split brain!
```

**Raft's solution: Joint Consensus (original) or Single-Server Changes (simplified)**

**Single-server changes (simpler, used by etcd):**

Add or remove ONE node at a time. The key insight: adding or removing one node cannot create two disjoint majorities.

```
  {A, B, C} (majority=2) → Add D → {A, B, C, D} (majority=3)
  
  Any majority of {A,B,C} overlaps with any majority of {A,B,C,D}.
  (A majority of 3 is 2; a majority of 4 is 3; they share at least 1 node.)
  → No split brain possible.
```

To go from 3 to 5 nodes: add one node, wait for it to catch up, add the second node.

**etcd learner nodes:**

etcd 3.4+ introduced **learner** nodes — nodes that receive log entries but do not vote. This allows a new node to catch up before being promoted to a voting member, preventing the cluster from being vulnerable while the new node is behind.

```
  1. Add node D as a learner (non-voting)
  2. D receives log entries and catches up
  3. Promote D to full voting member
  → Cluster is never in a degraded state during the transition
```

---

## Production Example

**Kubernetes: etcd Node Replacement**

When an etcd node in Kubernetes fails permanently:

```bash
# 1. Remove the failed member
etcdctl member remove <failed_member_id>

# 2. Add a new member (initially as learner in etcd 3.4+)
etcdctl member add new-node --learner \
  --peer-urls=https://new-node:2380

# 3. Start the new etcd node with the correct configuration
# 4. Wait for it to catch up (monitor with etcdctl endpoint status)

# 5. Promote from learner to full member
etcdctl member promote <new_member_id>
```

The cluster remains available throughout this process (2 of 3 remaining nodes form a majority).

---

## Failure Story

A team attempted to migrate their 3-node etcd cluster to new hardware by adding 3 new nodes simultaneously (going from 3 to 6 nodes), then removing the 3 old nodes.

During the transition, the 6-node cluster needed a majority of 4. The 3 new nodes were still catching up (behind by thousands of entries). When the leader tried to commit, it could only get acknowledgment from the 3 old nodes — which was no longer a majority of 6.

The cluster became **unavailable for writes** during the catch-up period. Kubernetes API server could not store any state. Pods could not be scheduled.

**Fix:** Use learner nodes. Add new nodes as learners first, wait for them to catch up, then promote them to voting members one at a time. Never change more than one voting member at a time.

---

## Common Mistakes

**Mistake 1: Adding multiple voting members simultaneously.**

Each addition changes the majority threshold. Add ONE at a time, wait for the new node to catch up, then add the next.

**Mistake 2: Not compacting the Raft log.**

etcd defaults: auto-compaction every 5 minutes (revision-based) or hourly. Without compaction, disk usage grows unbounded and new node recovery is slow.

**Mistake 3: Snapshots too frequent or too infrequent.**

Too frequent: Snapshots are expensive (serialize entire state machine). CPU spikes during snapshot.
Too infrequent: Log grows large, recovery is slow, disk fills up.
etcd default: snapshot after 10,000 applied entries.

---

## Interview Translation

**Question: "How does Raft handle adding a new node to the cluster?"**

**Principal answer:** "Raft supports single-server membership changes — add or remove one node at a time. This is safe because any majority of the old configuration overlaps with any majority of the new configuration when only one node differs (proved by Ongaro). In production (etcd), new nodes are added as non-voting learners first, allowing them to receive the log and catch up to the leader's state without affecting the voting quorum. Once caught up, they are promoted to full voting members. This avoids the vulnerability window where a behind-the-curve node reduces effective availability. For bulk migrations, you chain single-server changes sequentially. Log compaction via snapshots is essential for this process — without it, a new node joining a long-running cluster would need to replay the entire history."

---

## Revision Box

- **Snapshots** capture state machine state at a log index, allowing older entries to be discarded
- **InstallSnapshot** RPC transfers the full snapshot to far-behind followers
- Each node snapshots independently (typically every 10,000 entries in etcd)
- **Membership changes**: add/remove ONE voting member at a time (prevents split brain)
- **Learner nodes** (etcd 3.4+): non-voting members that catch up before being promoted
- Compaction is essential: without it, log grows unbounded and recovery is slow
- Never add multiple voting members simultaneously — breaks majority guarantees during transition

---

## Connections

Raft gives us a way to maintain consensus across a cluster. But Raft is for a single replicated state machine — one logical service. Real production systems have MULTIPLE services that need to coordinate. A payment service debits an account AND a shipping service creates an order. Both must succeed or both must fail.

This is the **distributed transaction** problem. And unlike single-node database transactions (Volume I), we cannot use a single undo log or a single lock manager. We need coordination across independent systems.

**Next: [Distributed Transactions and Two-Phase Commit →](ch07-distributed-transactions.md)**
