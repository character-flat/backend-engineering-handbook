# Chapter 14: Replication and Read-After-Write Consistency

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Latest Stable Versions:** MySQL 8.4.10 (LTS), PostgreSQL 18.4
**Common Production Versions:** MySQL 8.0.x / 8.4.x, PostgreSQL 16 / 17 / 18
**Official Documentation:**
- [MySQL Replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html)
- [MySQL Group Replication](https://dev.mysql.com/doc/refman/8.4/en/group-replication.html)
- [PostgreSQL Streaming Replication](https://www.postgresql.org/docs/18/warm-standby.html)
**Primary References:**
- *Designing Data-Intensive Applications*, Chapter 5
- *High Performance MySQL*, 4th Edition, Chapter 16

---

## Problem Statement

Your examination platform has scaled. One MySQL server handles all reads and writes. During a live exam with 50,000 students:

- Writes: 50,000 answer saves every 3 seconds ≈ 16,000 writes/sec
- Reads: Admin dashboard polls every second, student browsers load questions → 100,000 reads/sec

The single server handles 116,000 queries/sec. CPU is at 85%. Latency is climbing.

You add two read replicas. Reads go to replicas. Writes go to the primary. The primary ships its binary log to replicas, which replay the changes.

It works. Until a student saves an answer and immediately refreshes the page. The page loads from a replica. The replica is 200ms behind the primary. The student does not see their answer. They click "Save" again. Now they have two submissions.

This is the **read-after-write consistency** problem. It is the most common production issue with database replication, and it is the bridge between database internals and distributed systems.

---

## Internal Mechanism

### Asynchronous Replication

MySQL's default replication is **asynchronous**:

```
  Primary                          Replica
  ─────────                        ───────
  Client writes ──→ Execute
                     Write binlog
                     Return success to client
                     
                     ↓ (ship binlog events)
                     
                                   IO Thread: receive events
                                   Write to relay log
                                   
                                   SQL Thread: read relay log
                                   Execute events
                                   Apply to local data
```

The primary does NOT wait for the replica to acknowledge. It writes the binlog and returns success immediately. The replica catches up asynchronously.

**The lag:** The time between the primary writing a binlog event and the replica applying it. This is **replication lag**.

```sql
-- Check replication lag on replica
SHOW REPLICA STATUS\G
-- Look for: Seconds_Behind_Source
-- 0 = caught up, N = N seconds behind, NULL = broken
```

**What causes replication lag:**

1. **Network latency:** Binlog events must travel to the replica
2. **Single-threaded application (legacy):** Historically, the SQL thread was single-threaded — the replica could not parallelize writes as well as the primary
3. **Long-running transactions:** A single large transaction on the primary takes equally long on the replica
4. **Schema changes (DDL):** `ALTER TABLE` can take hours and blocks the SQL thread
5. **Write-heavy primary:** If the primary writes faster than the replica can replay, lag grows continuously

**MySQL 8.0+ parallel replication:**

```sql
-- Enable parallel replica workers
replica_parallel_workers = 8
replica_parallel_type = LOGICAL_CLOCK  -- parallelize non-conflicting transactions
```

This allows the replica to apply multiple transactions in parallel, significantly reducing lag for write-heavy workloads.

### Semi-Synchronous Replication

Semi-sync replication adds an acknowledgment step:

```
  Primary                          Replica
  ─────────                        ───────
  Client writes ──→ Execute
                     Write binlog
                     ── send binlog event ──→
                     WAIT for ACK            Receive event
                                             Write to relay log
                     ←── ACK ────────────── 
                     Return success to client
```

The primary waits for **at least one replica** to acknowledge receipt of the binlog event before returning success to the client.

**Important:** Semi-sync guarantees the event is on the replica's disk (relay log). It does NOT guarantee the event is applied. There is still a window where the replica has received the event but not yet applied it.

```sql
-- Enable semi-sync on primary
INSTALL PLUGIN rpl_semi_sync_source SONAME 'semisync_source.so';
SET GLOBAL rpl_semi_sync_source_enabled = 1;
SET GLOBAL rpl_semi_sync_source_wait_for_replica_count = 1;
SET GLOBAL rpl_semi_sync_source_timeout = 1000;  -- 1 second timeout

-- If no replica acknowledges within timeout, fall back to async
```

**Semi-sync tradeoffs:**
- Adds network round-trip latency to every commit (~0.5-2ms in same datacenter)
- Protects against data loss if the primary crashes (data is on at least one replica)
- Does NOT eliminate replication lag (the replica still must apply events asynchronously)
- Falls back to async if the replica is slow (to prevent primary from stalling)

### MySQL Group Replication

MySQL Group Replication (GR) provides **virtually synchronous** replication using a Paxos-based consensus protocol:

```
  Group Replication (3 nodes)
  
  Node 1 (Primary)    Node 2           Node 3
  ─────────────────    ──────           ──────
  Client write ──→ 
  Propose to group ──→ ──→ ──→
                     ←── Majority ACK ──←
  Commit             Commit            Commit
  Return success
```

All nodes agree on transaction ordering through consensus. The transaction is committed only after a majority of nodes acknowledge.

**GR modes:**
- **Single-primary:** One node handles writes, others are read replicas
- **Multi-primary:** All nodes handle writes (with conflict detection)

GR provides stronger consistency guarantees than async or semi-sync replication but with higher latency (consensus round-trip).

### PostgreSQL Replication

PostgreSQL's streaming replication is conceptually similar:

- **Asynchronous:** WAL records shipped to standbys, applied asynchronously
- **Synchronous:** Primary waits for standby to write or flush WAL before returning
- **Logical replication (PostgreSQL 10+):** Decodes WAL into logical changes, enables selective table replication

PostgreSQL's `synchronous_commit` has finer control:

| Setting | Guarantee | Performance |
|---------|-----------|-------------|
| `off` | No durability guarantee | Fastest |
| `local` | Durable on primary | Fast |
| `remote_write` | Written on standby (not fsynced) | Moderate |
| `on` | Fsynced on standby | Slow |
| `remote_apply` | Applied on standby | Slowest, strongest |

`remote_apply` is the only setting that eliminates read-after-write inconsistency — but at significant latency cost.

### Read-After-Write Consistency

The problem: after a write to the primary, an immediate read from a replica may not see the write.

```
  Time ─────────────────────────────────────────────→
  
  Primary:     WRITE ──────────────── ...
  Replica:     ─────────── lag ────── APPLY WRITE
  Client:      WRITE → READ (from replica) → "Where is my data?!"
```

**Solutions (from simple to complex):**

**1. Read your own writes from the primary**

After a write, route subsequent reads for the same user/entity to the primary for a short window.

```python
def save_answer(student_id, answer):
    primary.execute("UPDATE exam_responses SET ...")
    cache.set(f"recent_write:{student_id}", True, ttl=5)

def get_answers(student_id):
    if cache.get(f"recent_write:{student_id}"):
        return primary.execute("SELECT ...")  # Read from primary
    return replica.execute("SELECT ...")      # Read from replica
```

**2. GTID-based consistency**

After a write, capture the GTID. On read, wait for the replica to reach that GTID.

```sql
-- After write, get the GTID
SELECT @@gtid_executed;  -- Returns e.g., 'uuid:42'

-- On replica, wait until it reaches that GTID
SELECT WAIT_FOR_EXECUTED_GTID_SET('uuid:42', 1);
-- Returns 0 if reached within 1 second, 1 if timeout
```

This is precise but adds latency (waiting for replica to catch up).

**3. Monotonic reads**

Ensure that reads from a specific user always go to the same replica. If a replica has served a read at GTID 42, subsequent reads should go to a replica at or beyond GTID 42.

**4. Causal consistency (application-level)**

Pass a logical timestamp (e.g., GTID) in the response to the client. The client includes it in subsequent requests. The server routes the request to a replica that is at or beyond that timestamp.

```
  Client                    Application Server          Database
  ──────                    ──────────────────          ────────
  POST /answer              Write to primary
                            Get GTID: uuid:42
  ← {data, version: "uuid:42"}
  
  GET /answers
  {version: "uuid:42"}     Route to replica >= uuid:42
                            Replica at uuid:45 ✓
  ← {data}                                              Read from replica
```

---

## Production Example

**E-Commerce: The Cart Problem**

An e-commerce platform uses primary + 3 replicas. A customer adds an item to their cart:

```
  POST /cart/add (item_id=42)  → writes to primary
  GET /cart                    → reads from replica
  
  Replica is 100ms behind.
  Cart appears empty.
  Customer clicks "Add" again.
  
  GET /cart                    → reads from replica (now caught up)
  Cart shows 2 items.
  Customer is confused.
```

**Their solution:** A middleware layer that tracks recent writes per session:

```python
class ReadAfterWriteMiddleware:
    def route_read(self, user_session, query):
        last_write_time = session_store.get(f"last_write:{user_session}")
        if last_write_time and (now() - last_write_time) < timedelta(seconds=5):
            return primary  # Read from primary for 5 seconds after write
        return random.choice(replicas)
```

Simple, effective, and handles 95% of read-after-write scenarios. The 5-second window is usually more than enough for replicas to catch up.

---

## Failure Story

A SaaS company had their primary fail and needed to promote a replica. Their replication was asynchronous. The replica was 3 seconds behind the primary when it crashed.

Those 3 seconds contained:
- 15,000 committed transactions
- 42 financial transactions totaling $180,000
- 3 account deletions

After promotion, those 15,000 transactions were lost. The financial transactions were acknowledged to users (the primary had committed them) but never existed on the new primary.

**The reconciliation took 2 weeks.** Payment processors had recorded the transactions. Users had received confirmation emails. But the database said the transactions never happened.

**Lessons:**
1. **Semi-synchronous replication** would have ensured at least one replica had the transactions
2. **Application-level acknowledgment** should not be sent until the transaction is confirmed durable on at least two nodes
3. **Failover runbooks** must include data reconciliation procedures
4. **RPO (Recovery Point Objective)** must be explicitly defined and measured, not assumed to be zero

---

## Common Mistakes

**Mistake 1: Assuming replication lag is always small.**

Replication lag can spike to minutes or hours during DDL operations, bulk imports, or when the replica's I/O subsystem is saturated. Never assume lag is bounded.

**Mistake 2: Not monitoring replication lag.**

`Seconds_Behind_Source` should be monitored and alerted on. A sudden spike often indicates a problem before users notice.

**Mistake 3: Reading from replicas without a consistency strategy.**

If your application reads from replicas after writes without any read-after-write consistency mechanism, users WILL see stale data. Choose a strategy (primary reads, GTID-based, or session routing) and implement it consistently.

**Mistake 4: Using too many replicas for write-heavy workloads.**

Each replica must apply every write the primary does. Adding replicas does not help with write throughput. For write scaling, you need sharding (Volume VI).

**Mistake 5: Not testing failover.**

If you have never promoted a replica to primary, you will fumble it during an actual outage. Practice failover regularly. Automate it if possible (MySQL InnoDB Cluster, orchestrator, ProxySQL).

---

## Interview Translation

**Question: "How do you handle read-after-write consistency with replicas?"**

**Junior answer:** "Read from the primary after writing."

**Senior answer:** "The simplest approach is routing reads to the primary for a short window after writes—typically 2-5 seconds based on expected replication lag. For more precision, you can use GTID-based routing: capture the GTID after the write and on subsequent reads, wait for the replica to reach that GTID using WAIT_FOR_EXECUTED_GTID_SET. This eliminates unnecessary primary reads while guaranteeing consistency."

**Principal answer:** "There are multiple strategies with different tradeoffs. Session-sticky primary reads (route to primary for N seconds after write) are simple but increase primary load and don't compose across microservices. GTID-based consistency propagates a causal token (the GTID) with the write response, and reads are routed to any replica at or beyond that GTID — this is precise and works across services but adds latency if the replica hasn't caught up. ProxySQL and MySQL Router can automate GTID-aware routing at the proxy layer. For financial systems, I'd use semi-synchronous replication to ensure at least one replica has the data before acknowledging the commit, combined with GTID-based read routing. The architectural question is whether you need read-your-writes (weakest), monotonic reads, or causal consistency — each has different implementation complexity and performance costs. This connects directly to the consistency models in distributed systems."

---

## Summary Diagram

```
  MySQL Replication Architecture
  
  ┌──────────────────────┐          ┌──────────────────────┐
  │      PRIMARY         │          │      REPLICA         │
  │                      │          │                      │
  │  [InnoDB Engine]     │          │  [InnoDB Engine]     │
  │       │              │          │       ↑              │
  │  [Redo Log]          │          │  [SQL Thread]        │
  │       │              │          │       │              │
  │  [Binary Log] ───────── binlog ──→ [Relay Log]       │
  │                      │  events  │       │              │
  │  ← Client writes     │          │  [IO Thread]        │
  └──────────────────────┘          │       │              │
                                    │  ← Client reads      │
                                    └──────────────────────┘
  
  
  Replication Lag Timeline:
  
  Primary:  ──WRITE──────────────────────────────────────→
  Replica:  ──────────── lag ────APPLY────────────────────→
  Client:   ──WRITE→READ────────────"Stale!"─────────────→
  
  
  Read-After-Write Strategies:
  
  Strategy 1: Read from primary after write (simple)
  Strategy 2: GTID-based: wait for replica to catch up (precise)
  Strategy 3: Session-sticky routing (middleware)
  Strategy 4: Causal tokens in API responses (distributed)
```

---

## Revision Box

- **Asynchronous replication**: primary does not wait for replica — fastest but risks data loss on failover
- **Semi-synchronous**: primary waits for at least one replica to receive (not apply) — protects against primary crash
- **Group Replication**: consensus-based, virtually synchronous — strongest consistency
- **Replication lag** is caused by: network, single-threaded apply, long transactions, DDL, I/O saturation
- **Parallel replication** (MySQL 8.0+): `replica_parallel_workers` + `LOGICAL_CLOCK` reduces lag
- **Read-after-write consistency** strategies: primary reads, GTID-based routing, session-sticky, causal tokens
- **GTIDs** enable safe failover and precise consistency tracking
- Monitor `Seconds_Behind_Source` — alert on lag spikes
- Adding replicas helps read throughput, NOT write throughput
- Test failover regularly — an untested failover plan is not a plan

---

## Connections

This chapter ends Volume I. We have traveled from a SQL string all the way through parsing, optimization, B+ Tree traversal, MVCC, crash recovery, and replication.

But replication introduced a fundamental problem: **consistency across machines**. A primary and replica can disagree. A client sees different data depending on which server it talks to. And replication lag means "the latest data" is not a well-defined concept.

This is no longer a database problem. This is a **distributed systems** problem.

Volume II begins with the question replication could not answer: **what does "consistency" actually mean when data lives on multiple machines?**

**Next Volume: [Distributed Systems →](../volume-02-distributed/README.md)**

---

## End of Volume I

For Volume I revision materials, see:
- [30-Minute Revision](volume-01-revision.md)
- [Interview Cheat Sheet](volume-01-interview-cheatsheet.md)

*"You have opened the black box. You know what happens between SQL and disk. Every optimization you make from now on will be based on understanding, not guessing."*
