# Chapter 13: Distributed ID Generation

## Why You Can't Just Use AUTO_INCREMENT

In a single database, `AUTO_INCREMENT` gives you unique, sequential IDs. But once you shard your database, federate across services, or run multiple application instances, you need a strategy that generates globally unique IDs without coordination.

Requirements for distributed IDs:
- **Globally unique** — no duplicates across all nodes
- **Roughly sortable by time** — enables efficient indexing and partitioning
- **High throughput** — generate millions of IDs per second
- **Low latency** — sub-millisecond per ID
- **No single point of failure** — no central coordinator bottleneck

---

## Strategy 1: UUID (Universally Unique Identifier)

### UUIDv4 (Random)

128-bit random identifier. Probability of collision is astronomically low (~1 in 2^122).

```
550e8400-e29b-41d4-a716-446655440000
```

**Advantages:**
- No coordination needed — any node can generate independently
- Trivially simple to implement (`uuid.uuid4()` in Python, `crypto.randomUUID()` in JS)

**Disadvantages:**
- **Not sortable by time** — random inserts cause B+ Tree page splits (Chapter 3)
- **Large** — 128 bits (16 bytes) vs 64 bits (8 bytes) for an integer
- **Not human-readable** — hard to debug and communicate

**When to use:** Low-volume systems, idempotency keys, correlation IDs where sort order doesn't matter.

### UUIDv7 (Time-Ordered, RFC 9562)

UUIDv7 embeds a Unix timestamp in the most significant bits, producing time-ordered UUIDs:

```
018f3e5c-4a8b-7000-a123-456789abcdef
└──────────────┘
  48-bit millisecond timestamp
```

**Advantages:**
- **Time-sortable** — sequential inserts into B+ Trees, no page splits
- **No coordination** — still randomly generated (unique across nodes)
- **Database-friendly** — works as a clustered primary key

**Disadvantages:**
- Still 128 bits (larger than a 64-bit integer)
- Millisecond precision only

**When to use:** Primary keys in distributed databases. The **recommended default** for new systems (2024+).

### ULID (Universally Unique Lexicographically Sortable Identifier)

Similar concept to UUIDv7 but predates it. 128 bits: 48-bit timestamp + 80-bit random.

```
01ARZ3NDEKTSV4RRFFQ69G5FAV
```

Encoded as 26-character Crockford's Base32 (shorter than UUID string representation).

---

## Strategy 2: Snowflake IDs (Twitter)

Twitter introduced Snowflake in 2010. It generates 64-bit IDs with this structure:

```
 0 | 41 bits timestamp | 10 bits machine ID | 12 bits sequence
 ─   ─────────────────   ──────────────────   ────────────────
 1 bit    ~69 years         1024 machines      4096 IDs/ms/machine
(unused)   from epoch
```

**How it works:**
1. Each machine has a unique 10-bit machine ID (assigned by ZooKeeper or config)
2. Timestamp is milliseconds since a custom epoch (e.g., Twitter's epoch: 2010-11-04)
3. Sequence number increments within the same millisecond, resets on next ms
4. If sequence overflows (>4096 IDs in 1ms), wait until next millisecond

**Capacity:** 4096 IDs/ms × 1024 machines = ~4.2 million IDs per millisecond

```python
class SnowflakeGenerator:
    EPOCH = 1288834974657  # Twitter epoch (ms)
    MACHINE_BITS = 10
    SEQUENCE_BITS = 12
    MAX_SEQUENCE = (1 << SEQUENCE_BITS) - 1  # 4095
    
    def __init__(self, machine_id: int):
        assert 0 <= machine_id < (1 << self.MACHINE_BITS)
        self.machine_id = machine_id
        self.sequence = 0
        self.last_timestamp = -1
    
    def generate(self) -> int:
        timestamp = int(time.time() * 1000) - self.EPOCH
        
        if timestamp == self.last_timestamp:
            self.sequence = (self.sequence + 1) & self.MAX_SEQUENCE
            if self.sequence == 0:  # Overflow — wait for next ms
                while timestamp <= self.last_timestamp:
                    timestamp = int(time.time() * 1000) - self.EPOCH
        else:
            self.sequence = 0
        
        self.last_timestamp = timestamp
        
        return (
            (timestamp << (self.MACHINE_BITS + self.SEQUENCE_BITS)) |
            (self.machine_id << self.SEQUENCE_BITS) |
            self.sequence
        )
```

**Advantages:**
- **64-bit** — fits in a database BIGINT, half the size of UUID
- **Time-sortable** — efficient B+ Tree inserts
- **High throughput** — millions of IDs per second
- **No coordination at runtime** — machine IDs assigned at startup

**Disadvantages:**
- Requires **machine ID assignment** (ZooKeeper, config, or Kubernetes pod ordinal)
- **Clock skew** — if system clock goes backward, generates duplicates or must wait
- 69-year limit from custom epoch

**Who uses it:** Twitter (original), Discord, Instagram (modified), Slack.

---

## Strategy 3: Database Sequence / Auto-Increment with Ranges

### Single Sequence with Batch Allocation

A central service (or database) pre-allocates ranges of IDs to each application server:

```
                    ┌──── App Server A: 1–1000
ID Service ─────────┼──── App Server B: 1001–2000
(counter)           └──── App Server C: 2001–3000

When A exhausts its range → requests next batch: 3001–4000
```

**Advantages:**
- Simple — just a counter in a database row
- **No coordination per ID** — only coordinate when fetching a new batch
- IDs are strictly sequential within a server

**Disadvantages:**
- **Central service is a dependency** — if it's down, new ranges can't be allocated
- IDs from different servers are interleaved (A: 1, B: 1001, A: 2 — not globally sequential)
- Wasted IDs if a server crashes before using its full range

**Who uses it:** Flickr (MySQL REPLACE INTO + auto_increment on two servers with odd/even step).

### Flickr's Approach (Two Databases)

```sql
-- Server 1: generates ODD IDs
auto_increment_increment = 2
auto_increment_offset = 1
-- Generates: 1, 3, 5, 7, ...

-- Server 2: generates EVEN IDs
auto_increment_increment = 2
auto_increment_offset = 2
-- Generates: 2, 4, 6, 8, ...
```

Simple, no single point of failure, but doesn't scale beyond a handful of servers.

---

## Strategy 4: MongoDB ObjectID

MongoDB generates 96-bit (12-byte) IDs:

```
|  4 bytes   |  5 bytes  | 3 bytes  |
| timestamp  | random    | counter  |
| (seconds)  | (per-process) | (incrementing) |
```

- Timestamp provides rough time ordering
- Random value ensures uniqueness across machines/processes
- Counter handles multiple IDs within the same second

---

## Strategy Comparison

| Strategy | Size | Sortable | Coordination | Throughput | Best For |
|----------|------|----------|--------------|------------|----------|
| UUIDv4 | 128-bit | No | None | Unlimited | Idempotency keys, low-volume |
| UUIDv7 | 128-bit | Yes | None | Unlimited | **Default for new systems** |
| ULID | 128-bit | Yes | None | Unlimited | Alternative to UUIDv7 |
| Snowflake | 64-bit | Yes | Machine ID at startup | ~4M/ms | High-scale, size-sensitive |
| DB Sequence | 64-bit | Yes | Batch allocation | Moderate | Simple systems, legacy |
| MongoDB ObjectID | 96-bit | Yes | None | Unlimited | MongoDB-native |

---

## Clock Skew: The Hidden Danger

Snowflake and time-based IDs depend on system clocks. If the clock jumps backward:

**Problem:** IDs generated after the clock jump may be lower than previous IDs → sorting breaks, potential duplicates.

**Mitigations:**
1. **NTP discipline** — use `chrony` or `ntpd` with slew mode (gradual correction, never jumps backward)
2. **Detect and refuse** — if `current_time < last_time`, throw an error or sleep until caught up
3. **Logical clocks** — use Lamport or hybrid logical clocks that never go backward
4. **AWS Time Sync Service** — provides monotonic time references within AWS

**Production tip:** Monitor clock offset as a metric. Alert if offset exceeds 100ms.

---

## Choosing the Right Strategy

```
Need human-readable, small IDs?     → Snowflake (64-bit)
Need zero coordination?             → UUIDv7 (128-bit, time-sortable)
Need idempotency keys?              → UUIDv4 (random, no time component)
Using MongoDB?                      → ObjectID (built-in)
Simple system, single region?       → Database sequence with ranges
Need < 1ms generation?              → Snowflake or UUIDv7 (both sub-μs)
```

---

## Interview Insight

**Q: Design a globally unique ID generator for a distributed system.**

A: Start with requirements: throughput (how many IDs/sec?), size constraint (64-bit vs 128-bit?), sortability (time-ordered for indexing?), coordination tolerance (can we have a central service?).

For most systems, recommend **UUIDv7** — time-sortable, no coordination, works as a primary key, supported by PostgreSQL 17+ natively. If 64-bit size is required (saving storage at billions of rows), use **Snowflake** with machine IDs assigned by the orchestrator (K8s StatefulSet ordinal or ZooKeeper). Address clock skew by using NTP slew mode and detecting backward jumps.

**Q: Why not just use auto-increment in a distributed database?**

A: Auto-increment requires a single sequence source, which is a bottleneck and single point of failure. With sharding, you'd need separate ranges per shard (Flickr approach), which wastes IDs and doesn't scale. Both Snowflake and UUIDv7 eliminate this coordination entirely.

---

## Key Takeaways

1. **UUIDv7 is the modern default** — time-sortable, no coordination, B+ Tree friendly
2. **Snowflake for 64-bit constraint** — half the storage of UUID, requires machine ID management
3. **UUIDv4 only for idempotency keys** — random IDs destroy B+ Tree insert performance
4. **Clock skew is the real risk** — monitor NTP, use slew mode, detect backward jumps
5. **Never use auto-increment across shards** — it doesn't scale and creates dependencies
