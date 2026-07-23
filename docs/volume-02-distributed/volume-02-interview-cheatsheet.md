# Volume II: Interview Cheat Sheet

Use this 5 minutes before walking into a distributed systems interview.

---

## The One-Liner Answers

| Question | Answer |
|----------|--------|
| What is linearizability? | Every operation appears atomic and respects real-time ordering. Strongest guarantee. |
| CAP theorem? | During a network partition, choose Consistency or Availability — can't have both. |
| What is PACELC? | Extends CAP: even without partitions, there's a Latency vs Consistency tradeoff. |
| Quorum formula? | W + R > N guarantees read-write overlap. Majority = (N/2) + 1. |
| How does Raft elect a leader? | Randomized timeout → candidate requests votes → majority wins. One leader per term. |
| What's the Log Matching Property? | Same index + same term = identical entries. Foundation of Raft consistency. |
| 2PC blocking problem? | Coordinator crash after PREPARE → participants hold locks indefinitely. |
| Saga vs 2PC? | Saga = local transactions + compensating actions. No distributed locks. For microservices. |
| What is the outbox pattern? | Write business data + event in one local transaction. Separate process publishes to broker. |
| What makes something idempotent? | Same request multiple times = same result. Key: unique idempotency key + dedup check. |
| Circuit breaker states? | Closed (normal) → Open (failing, fast-fail) → Half-Open (probe). Prevents cascade failures. |
| What is load shedding? | Intentionally dropping low-priority requests when overloaded to protect critical paths. |
| How to generate IDs in distributed systems? | UUIDv7 (time-sortable, no coordination) or Snowflake (64-bit, machine ID + sequence). Never auto-increment across shards. |

---

## Consistency Spectrum

```
Eventual → Read-your-writes → Monotonic Reads → Causal → Linearizable
  (weak)                                                      (strong)
  ←────────── more available ──────────→
  ←────────── less coordination ───────→
```

---

## Raft Quick Reference

```
States:     Follower → Candidate → Leader
Election:   timeout → requestVote → majority → leader
Terms:      monotonic clock, at most ONE leader per term
Commit:     replicated to majority = committed = safe
Safety:     candidate log must be ≥ voter log (up-to-date check)
Reads:      ReadIndex or LeaseRead (never plain follower reads)
Membership: add/remove ONE node at a time. Learner → Voter.
```

---

## Saga Patterns

```
Orchestration (recommended):
  Coordinator → T1 → T2 → T3
  On failure:  Coordinator → C3 → C2 → C1
  Easier to reason about, single source of truth

Choreography:
  T1 → event → T2 → event → T3
  On failure:  T3 → comp event → T2 → comp event → T1
  Decentralized, harder to debug
```

---

## Resilience Pattern Cheat Sheet

| Pattern | Protects Against | Key Setting |
|---------|-----------------|-------------|
| Circuit Breaker | Cascade failure | 5 failures in 60s → open 30s |
| Retry + Backoff | Transient errors | Exponential + jitter, max 3 retries |
| Timeout / Deadline | Hung dependencies | Propagate remaining budget downstream |
| Bulkhead | Resource exhaustion | Separate thread pools per dependency |
| Load Shedding | Overload | Priority queues, 503 for low-priority |
| Idempotency Key | Duplicate requests | Client-generated UUID, server-side dedup |

---

## Principal-Level Keywords

- **Version vector** (not just "conflict resolution")
- **Log divergence** (not just "Raft replication")
- **Compensating transaction** (not just "saga rollback")
- **Semantic idempotency** (not just "deduplicate")
- **Deadline propagation** (not just "set a timeout")
- **Sloppy quorum** (not just "quorum read")
- **History list length** (not just "long transactions bad")
- **Snowflake clock skew** (not just "generate unique ID")

---

## Common Traps

**Trap:** "Is eventual consistency the same as no consistency?"
**Answer:** No. It guarantees convergence — all replicas will eventually agree. It just doesn't say when. In practice, usually milliseconds.

**Trap:** "Can Raft handle network partitions?"
**Answer:** The majority partition continues operating. The minority partition's leader steps down. On heal, minority followers catch up from the leader's log.

**Trap:** "Why not just use 2PC for microservices?"
**Answer:** 2PC holds distributed locks, blocks on coordinator failure, and doesn't scale. Sagas use local transactions with compensating actions — no distributed locks.

**Trap:** "Retry with exponential backoff is always safe."
**Answer:** Only if the operation is idempotent. Non-idempotent operations need an idempotency key to prevent duplicates on retry.

**Trap:** "Just use auto-increment for distributed IDs."
**Answer:** Auto-increment requires a central sequence — single point of failure and bottleneck. Across shards, ranges waste IDs. Use UUIDv7 (no coordination) or Snowflake (64-bit, machine ID assigned at startup).
