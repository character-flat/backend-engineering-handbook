# Chapter 5: Raft Log Replication

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Latest Stable Versions:** etcd v3.7
**Primary References:**
- [Raft Paper](https://raft.github.io/raft.pdf), Sections 5.3-5.4
- Ongaro, D. (2014). PhD Dissertation, Chapter 3.

---

## Problem Statement

The leader has been elected. Clients send requests to it. Now the leader must:

1. Assign an order to those requests (log index)
2. Replicate them to followers
3. Determine when a request is safely committed (majority has it)
4. Apply committed entries to the state machine
5. Handle followers that are behind (crashed and came back)
6. Never lose a committed entry — even across leader changes

This is the core of Raft: **replicated log → replicated state machine**.

---

## Mental Model

Think of the Raft log as a numbered, append-only journal. The leader writes new entries and ships them to followers. Once a majority has an entry, it is committed and cannot be lost.

```
  The Replicated Log
  
  Leader:    [1:set x=1] [2:set y=2] [3:set x=3] [4:del y]
  Follower1: [1:set x=1] [2:set y=2] [3:set x=3]           ← 1 behind
  Follower2: [1:set x=1] [2:set y=2] [3:set x=3] [4:del y] ← caught up
  
  Entry 3 is committed: majority (3/3) has it.
  Entry 4 is committed: majority (Leader + Follower2 = 2/3) has it.
  
  State Machine applies entries in order:
  After entry 4: x=3, y=deleted
```

All nodes that apply the same log in order arrive at the same state. This is the **replicated state machine** approach.

---

## Internal Mechanism

### Log Structure

Each log entry contains:

```
  Log Entry:
  {
    index: 4,           // position in the log (1-indexed)
    term: 6,            // term when leader created this entry
    command: "set x=3"  // state machine command
  }
```

The `(index, term)` pair uniquely identifies a log entry. Two entries with the same index and term are guaranteed to be identical (same command). This is the **Log Matching Property**.

### AppendEntries RPC

The leader replicates entries using `AppendEntries`:

```
  AppendEntries RPC:
  {
    term: 6,              // leader's current term
    leaderId: Node1,
    prevLogIndex: 3,      // index of entry immediately before new ones
    prevLogTerm: 5,       // term of prevLogIndex entry
    entries: [            // new entries to append (empty = heartbeat)
      {index: 4, term: 6, cmd: "set x=3"}
    ],
    leaderCommit: 3       // leader's commit index
  }
```

**The consistency check:** The follower verifies that it has an entry at `prevLogIndex` with `prevLogTerm`. If it does, the new entries are appended. If not, the follower rejects the request — its log is inconsistent with the leader's.

```
  Leader log:    [1:T1] [2:T1] [3:T5] [4:T6]
                                 ↑
                          prevLogIndex=3, prevLogTerm=5
  
  Follower A:   [1:T1] [2:T1] [3:T5]
  Check: entry at index 3 has term 5? YES → append entry 4 ✓
  
  Follower B:   [1:T1] [2:T1] [3:T4]  ← different term at index 3!
  Check: entry at index 3 has term 5? NO (has term 4) → REJECT ✗
```

### Handling Inconsistent Followers

When a follower rejects AppendEntries, the leader decrements `prevLogIndex` and retries. It walks backward until it finds the point where the logs agree, then overwrites the follower's divergent entries.

```
  Leader:    [1:T1] [2:T1] [3:T5] [4:T6] [5:T6]
  Follower:  [1:T1] [2:T1] [3:T4] [4:T4]        ← divergent at index 3
  
  Attempt 1: prevLogIndex=4, prevLogTerm=T6 → Follower: REJECT (no entry 4 with T6)
  Attempt 2: prevLogIndex=3, prevLogTerm=T5 → Follower: REJECT (entry 3 has T4)
  Attempt 3: prevLogIndex=2, prevLogTerm=T1 → Follower: ACCEPT (entry 2 matches)
  
  Leader sends entries 3, 4, 5. Follower overwrites:
  Follower:  [1:T1] [2:T1] [3:T5] [4:T6] [5:T6] ← now matches leader
```

**The leader never modifies its own log.** It only appends. Followers overwrite their entries to match the leader. This is safe because the leader's log contains all committed entries (guaranteed by the election mechanism in Chapter 4).

### Commitment

An entry is **committed** when the leader has replicated it to a majority of nodes.

```
  5-node cluster. Leader replicates entry 7:
  
  Leader:    has entry 7 ✓
  Follower1: has entry 7 ✓
  Follower2: has entry 7 ✓
  Follower3: hasn't received yet
  Follower4: hasn't received yet
  
  Majority = 3. Three nodes have entry 7.
  Entry 7 is COMMITTED.
  
  Even if Follower3 and Follower4 crash permanently,
  entry 7 survives on the majority (Leader, F1, F2).
  Any future leader must come from this majority.
```

**The commit index** is the highest entry known to be committed. The leader advances its commit index when a majority confirms, then communicates it to followers via the `leaderCommit` field in AppendEntries.

### The Commitment Rule for Previous Terms

A subtle safety issue: **a leader cannot commit entries from previous terms by counting replicas alone.**

```
  Scenario (the danger):
  
  Term 2: Leader A appends entry at index 3, replicates to 2 of 5 nodes, crashes.
  Term 3: Leader B wins election, appends entry at index 3 (different command).
  Term 4: Leader C wins election. Entry from term 2 is on 2 nodes, entry from term 3 is on 2 nodes.
  
  If Leader C tried to commit the term-2 entry (it's on a majority after C replicates it),
  but then crashes and Leader B's entry is committed instead → committed entry was lost!
```

**Raft's rule:** A leader only commits entries from the **current term**. Entries from previous terms are committed indirectly when a current-term entry that follows them is committed.

This is the **Leader Completeness Property**: if a log entry is committed, it appears in the log of all leaders of higher terms.

### Applying to the State Machine

Once an entry is committed, it is applied to the state machine:

```
  Committed log:  [1:set x=1] [2:set y=2] [3:set x=3]
                        ↓           ↓           ↓
  State Machine:  x=1         x=1, y=2    x=3, y=2
  
  All nodes apply the same log in order → same state.
```

The state machine is the actual application: a key-value store (etcd), a configuration store (Consul), a metadata store (CockroachDB range metadata).

### Linearizable Reads

For reads to be linearizable, they must return the latest committed value. Two approaches:

**1. Log Read (simple, higher latency):**
Treat the read as a log entry. Replicate it through consensus. When committed, execute the read and return the result. Guarantees linearizability but every read has consensus latency.

**2. ReadIndex (used by etcd):**
1. Leader records its current commit index
2. Leader confirms it is still leader (exchanges heartbeats with a majority)
3. Leader waits for its state machine to advance to the recorded commit index
4. Leader executes the read and returns

This avoids putting reads in the log but still confirms leadership.

**3. Lease Read (fastest, slightly weaker):**
Leader maintains a lease (time-bound assertion of leadership). During the lease, it serves reads without confirming with followers. If clocks are well-synchronized, this is safe. Used by etcd with `--experimental-enable-lease-checkpoint`.

---

## Production Example

**etcd: A Complete Raft Implementation**

When you run `etcdctl put exam/1042/status "active"`:

1. Client connects to etcd cluster, request is forwarded to the leader
2. Leader appends `{index: 1000, term: 15, cmd: "PUT exam/1042/status active"}` to its log
3. Leader sends AppendEntries to all followers
4. Followers append the entry and respond with success
5. Once 2 of 4 followers respond (majority of 5 = 3 including leader), entry is committed
6. Leader applies the entry to its key-value state machine
7. Leader responds to client: success
8. Followers learn the new commit index and apply the entry to their state machines

**Total latency:** ~network RTT to the slowest quorum member + disk fsync on leader

In a same-region cluster: **~2-5ms** for a write.
In a cross-region cluster (e.g., US + EU + Asia): **~100-200ms** (bounded by cross-region RTT).

---

## Failure Story

A company ran etcd with a 3-node cluster. One node had a slow disk (cloud volume throttling). The slow node consistently took 500ms to fsync log entries, while the other two nodes took 5ms.

Because the leader must wait for a majority (2 of 3) to commit, and the leader is always one of the three, the performance depended on which node was the leader:

- **Fast node as leader:** Waits for itself (5ms) + one other fast node (5ms) = ~5ms commits
- **Slow node as leader:** Waits for itself (500ms) + one fast follower (5ms) = ~500ms commits (bounded by leader's own fsync)

The slow node kept winning elections because it had the longest election timeout (randomized, but its range was unlucky). Every write took 500ms.

**Fix:** 
1. Moved etcd to nodes with consistent SSD performance
2. Used `--heartbeat-interval` and `--election-timeout-ms` tuning
3. In etcd 3.4+, used `--experimental-initial-corrupt-check` and performance monitoring
4. Considered `learner` nodes for the slow node (learner receives log but doesn't vote)

**Lesson:** Raft performance is bounded by the slowest node in the quorum. One slow node in a 3-node cluster can halve your throughput if it wins the election.

---

## Common Mistakes

**Mistake 1: Not understanding that committed ≠ applied.**

An entry is committed when a majority has it in their logs. It is applied when the state machine processes it. There is a window where an entry is committed but not yet applied on some nodes. Reads from followers in this window return stale data.

**Mistake 2: Reading from followers without linearizability mechanism.**

Reading from a follower returns whatever state that follower has applied — which may be behind the leader. For linearizable reads, use ReadIndex or route reads through the leader.

**Mistake 3: Not monitoring Raft log growth.**

The Raft log grows indefinitely unless compacted (Chapter 6). Unbounded log growth consumes disk and slows down recovery of failed nodes (they must replay the entire log).

**Mistake 4: Storing large values in Raft.**

Raft replicates every entry to every node. Storing a 100MB value means replicating 100MB × N. etcd has a default max value size of 1.5MB. Use Raft for metadata, not bulk data.

---

## Interview Translation

**Question: "How does Raft ensure no committed entries are lost?"**

**Senior answer:** "Committed entries are replicated to a majority. Future leaders must also come from a majority (they need majority votes). By the pigeonhole principle, any future leader must overlap with the commit quorum and thus have the committed entry. The election voting restriction ensures a candidate with a stale log cannot win."

**Principal answer:** "Raft's safety relies on three interlocking properties: (1) Election Safety — at most one leader per term (majority vote, one vote per term). (2) Log Matching — if two logs have an entry with the same index and term, all preceding entries are identical (enforced by the prevLogIndex/prevLogTerm check in AppendEntries). (3) Leader Completeness — if an entry is committed in term T, all leaders of terms > T have that entry (follows from the voting restriction: candidates must have logs at least as up-to-date, and committed entries are on a majority that any winning candidate must intersect). Together, these guarantee that once committed, an entry is permanent. The nuance is the commitment rule for previous-term entries: a new leader cannot commit old-term entries by count alone; it must commit a current-term entry first, which indirectly commits all preceding entries."

---

## Summary Diagram

```
  Raft Log Replication
  
  Client Request: "set x=3"
         │
         ▼
  ┌──────────────┐
  │    Leader    │  1. Append to local log
  │  [1][2][3]  │  2. Send AppendEntries to followers
  └──────┬───────┘
         │ AppendEntries(prevIdx=2, prevTerm=T, entries=[3])
         ├─────────────────────┐
         ▼                     ▼
  ┌──────────────┐     ┌──────────────┐
  │  Follower A  │     │  Follower B  │
  │  [1][2][3]  │     │  [1][2]      │ ← behind, but entry 2 matches
  │  ACK ✓      │     │  append [3]   │
  └──────────────┘     │  ACK ✓       │
                       └──────────────┘
         │
         ▼ Majority (3/3) has entry 3
  ┌──────────────┐
  │  COMMITTED   │  3. Advance commit index
  │  Apply to SM │  4. Respond to client: success
  └──────────────┘  5. Notify followers of new commit index
  
  
  Log Matching Property:
  
  If log[i].term == log'[i].term → log[1..i] == log'[1..i]
  
  Guaranteed by: AppendEntries checks prevLogIndex/prevLogTerm
  before appending. Inconsistent followers are overwritten.
```

---

## Revision Box

- The **Raft log** is ordered, append-only; each entry has (index, term, command)
- **AppendEntries** RPC replicates entries; includes consistency check (prevLogIndex/prevLogTerm)
- **Commitment**: entry is committed when replicated to a majority
- **Log Matching Property**: same index + same term → identical entry and all preceding entries
- Inconsistent followers are overwritten by the leader (leader never modifies its own log)
- **Leader Completeness**: committed entries exist in all future leaders' logs
- Leaders only commit entries from their **current term** (previous-term entries committed indirectly)
- **Linearizable reads** require ReadIndex, LeaseRead, or log-based reads — not plain follower reads
- Raft performance bounded by **slowest quorum member** and leader's fsync latency
- Entry committed ≠ entry applied (slight delay between commitment and state machine application)

---

## Connections

The Raft log grows forever. A node that was offline for a week must replay millions of entries to catch up. This is impractical. Raft needs a mechanism to **compact** the log — take a snapshot of the state machine and discard old entries.

Additionally, production clusters need to change membership — add a node, remove a node — without stopping the cluster. This is **membership change**, another practical challenge that Raft addresses.

**Next: [Snapshots, Compaction, and Membership →](ch06-raft-snapshots.md)**
