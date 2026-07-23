# Chapter 12: Bloom Filters and Probabilistic Data Structures

## The Problem: Membership Testing at Scale

A common backend problem: "Has this user seen this notification?" or "Is this URL already crawled?" or "Does this username exist?"

With millions or billions of items, keeping a full set in memory is expensive. A hash set of 1 billion items at 64 bytes each = **64 GB**. You need a space-efficient way to answer: **"Is this element in the set?"**

Bloom filters answer this question using dramatically less memory — at the cost of occasional false positives.

---

## How Bloom Filters Work

A Bloom filter is a probabilistic data structure that uses a **bit array** and **multiple hash functions** to test set membership.

### Structure

```
Bit array (m bits):  [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
Hash functions:      h1(x), h2(x), h3(x)   (k = 3 hash functions)
```

### Insert

To add element "alice":
1. Compute `h1("alice") = 2`, `h2("alice") = 5`, `h3("alice") = 9`
2. Set bits 2, 5, 9 to 1

```
Before: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
After:  [0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 0, 0]
                ↑           ↑              ↑
               h1          h2             h3
```

### Lookup

To check if "bob" is in the set:
1. Compute `h1("bob") = 2`, `h2("bob") = 7`, `h3("bob") = 9`
2. Check bits 2, 7, 9
3. Bit 7 is 0 → **"bob" is DEFINITELY NOT in the set**

To check if "alice" is in the set:
1. Compute `h1("alice") = 2`, `h2("alice") = 5`, `h3("alice") = 9`
2. Check bits 2, 5, 9
3. All bits are 1 → **"alice" is PROBABLY in the set**

### The Key Property

- **If any bit is 0 → element is DEFINITELY NOT in the set** (no false negatives)
- **If all bits are 1 → element is PROBABLY in the set** (possible false positive)

False positives occur because different elements can set the same bits. The more elements you add, the more bits get set to 1, and the higher the false positive rate.

---

## Sizing a Bloom Filter

The false positive probability depends on three parameters:

| Parameter | Symbol | Description |
|-----------|--------|-------------|
| Bit array size | m | Total bits in the filter |
| Number of hash functions | k | Hash functions per element |
| Number of elements | n | Items inserted into the filter |

### Formulas

**Optimal number of hash functions:**

$$k = \frac{m}{n} \ln 2 \approx 0.693 \times \frac{m}{n}$$

**False positive probability:**

$$p \approx \left(1 - e^{-kn/m}\right)^k$$

### Practical Sizing

| Elements (n) | Target FP Rate | Bits (m) | Memory | Hash Functions (k) |
|--------------|----------------|----------|--------|-------------------|
| 1 million | 1% | 9.6M bits | **1.2 MB** | 7 |
| 1 million | 0.1% | 14.4M bits | 1.8 MB | 10 |
| 100 million | 1% | 960M bits | **120 MB** | 7 |
| 1 billion | 1% | 9.6B bits | **1.2 GB** | 7 |

Compare: a hash set of 1 billion 64-byte elements = **64 GB**. A Bloom filter at 1% FP = **1.2 GB** — **50× smaller**.

### Rule of Thumb

For a 1% false positive rate: **~10 bits per element**. For 0.1%: **~15 bits per element**.

---

## Implementation

```python
import hashlib
import math

class BloomFilter:
    def __init__(self, expected_items: int, fp_rate: float = 0.01):
        # Calculate optimal size
        self.size = int(-expected_items * math.log(fp_rate) / (math.log(2) ** 2))
        self.hash_count = int((self.size / expected_items) * math.log(2))
        self.bit_array = bytearray(self.size // 8 + 1)
    
    def _hashes(self, item: str) -> list[int]:
        """Generate k hash positions using double hashing."""
        h1 = int(hashlib.md5(item.encode()).hexdigest(), 16)
        h2 = int(hashlib.sha1(item.encode()).hexdigest(), 16)
        return [(h1 + i * h2) % self.size for i in range(self.hash_count)]
    
    def add(self, item: str):
        for pos in self._hashes(item):
            self.bit_array[pos // 8] |= (1 << (pos % 8))
    
    def might_contain(self, item: str) -> bool:
        """Returns True if item MIGHT be in set, False if DEFINITELY NOT."""
        return all(
            self.bit_array[pos // 8] & (1 << (pos % 8))
            for pos in self._hashes(item)
        )

# Usage
bf = BloomFilter(expected_items=1_000_000, fp_rate=0.01)
bf.add("user_123_notification_456")

bf.might_contain("user_123_notification_456")  # True (correct)
bf.might_contain("user_789_notification_456")  # False (correct) or True (false positive, ~1%)
```

---

## Production Use Cases

### 1. Cache Penetration Prevention (Volume III)

Without a Bloom filter: attacker sends requests for non-existent keys → every request hits the database.

```
Request → Cache MISS → Database MISS → wasted DB query
                        (for non-existent key)
```

With a Bloom filter: check if the key could exist before querying the database.

```
Request → Bloom Filter → "DEFINITELY NOT" → return 404 (no DB hit)
                        → "MAYBE"          → check cache → check DB
```

**Redis has a built-in Bloom filter module** (`BF.ADD`, `BF.EXISTS`).

### 2. Deduplication

- **Web crawlers:** "Have we already crawled this URL?" — Google uses Bloom filters to avoid re-crawling billions of URLs
- **Stream processing:** Deduplicate events in Kafka Streams or Flink without storing every event ID
- **Email:** Check if a message ID has been seen before (spam filtering)

### 3. Database Optimizations

- **LSM-Tree storage engines** (LevelDB, RocksDB, Cassandra): Before reading from an SSTable on disk, check its Bloom filter to see if the key could be in that SSTable. Avoids unnecessary disk reads.
- **HBase:** Uses Bloom filters on row keys and column qualifiers to skip irrelevant HFiles during scans.

### 4. Network Security

- **Malware detection:** Check if a URL is in a known-malicious set
- **Content filtering:** Parental controls checking domains against blocklists
- **Safe Browsing:** Google Chrome checks URLs against a local Bloom filter before making a network request to the Safe Browsing API

### 5. Username/Email Availability

Before hitting the database to check if a username is taken:
```
bloom.might_contain("desired_username") → False → "available" (no DB query needed)
                                        → True  → query DB to confirm
```

---

## Limitations and Solutions

### Limitation 1: No Deletion

Standard Bloom filters don't support removal. Setting a bit to 0 would affect other elements sharing that bit.

**Solution: Counting Bloom Filter** — use a counter (4-bit) instead of a single bit per position. Increment on insert, decrement on delete. Costs 4× the memory.

### Limitation 2: Fixed Size

Once the filter is created, you can't resize it without rehashing everything.

**Solution: Scalable Bloom Filter** — chain multiple Bloom filters. When one fills up, create a new one with a tighter FP rate. Check all filters on lookup. Redis's Bloom filter module supports this.

### Limitation 3: No Enumeration

You can't list what's in a Bloom filter — it only answers "is X in the set?"

### Limitation 4: False Positives

For some use cases (e.g., financial dedup), even 0.1% false positives are unacceptable.

**Solution:** Use a Bloom filter as a first pass, then verify against the source of truth (database). The filter eliminates most checks; the database handles the ~1% that pass.

```
if not bloom.might_contain(key):
    return "NOT FOUND"       # 100% certain
else:
    return db.lookup(key)    # Verify the ~1% false positives
```

---

## Other Probabilistic Data Structures

### HyperLogLog (Cardinality Estimation)

Estimates the number of **distinct elements** in a set using ~12 KB of memory regardless of set size.

```redis
PFADD page_views "user_123" "user_456" "user_123"
PFCOUNT page_views  → 2 (with ~0.81% error)
```

**Use cases:** Unique visitor counting, distinct query counting, cardinality estimation for database query planning.

**Redis:** Built-in `PFADD` / `PFCOUNT` commands.

### Count-Min Sketch (Frequency Estimation)

Estimates how many times each element has been seen. Similar to a Bloom filter but tracks counts.

**Use cases:** Top-K heavy hitters (trending hashtags), frequency capping in ad systems, network traffic analysis.

### Cuckoo Filter

An improvement over Bloom filters that supports **deletion** and has better lookup performance at high fill rates.

**Trade-off:** Slightly more memory per element than Bloom filters, but supports delete operations without counting overhead.

---

## Quick Decision Guide

```
Need "is X in the set?"           → Bloom Filter
Need "how many distinct X?"       → HyperLogLog
Need "how many times X appeared?" → Count-Min Sketch
Need "is X in set?" + deletion    → Cuckoo Filter
Need exact answers, no errors     → Hash Set (pay the memory cost)
```

---

## Interview Insight

**Q: How would you prevent cache penetration from a malicious attack?**

A: Use a Bloom filter in front of the cache. Load all valid keys into the filter at startup and update it when new keys are added. When a request arrives, check the Bloom filter first — if it returns "definitely not," return 404 without touching the cache or database. This eliminates the attack vector of querying non-existent keys. False positives (~1%) fall through to the normal cache→DB path, which is acceptable.

**Q: How does a Bloom filter save memory compared to a hash set?**

A: A hash set storing 1 billion elements at 64 bytes each needs ~64 GB. A Bloom filter at 1% false positive rate needs ~10 bits per element = ~1.2 GB — **50× less memory**. The trade-off is a small false positive rate and inability to enumerate or delete elements.

---

## Key Takeaways

1. **Bloom filters answer "Is X in the set?" using ~10 bits per element** — 50× less memory than a hash set
2. **No false negatives, ~1% false positives** — if it says "no," it's certain; if it says "yes," verify
3. **Critical use cases:** cache penetration prevention, web crawler dedup, LSM-tree disk read avoidance, username checks
4. **Cannot delete from standard Bloom filters** — use counting Bloom filter or Cuckoo filter if needed
5. **HyperLogLog for counting, Count-Min Sketch for frequency** — each solves a different probabilistic problem
6. **Redis supports all three** — `BF.ADD`/`BF.EXISTS` (Bloom), `PFADD`/`PFCOUNT` (HyperLogLog)
