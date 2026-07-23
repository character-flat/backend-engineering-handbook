# Appendix A: Back-of-Envelope Estimation

Every system design interview expects you to estimate scale. This appendix gives you the tools.

---

## Powers of Two

| Power | Exact Value | Approx | Unit |
|-------|-------------|--------|------|
| 10 | 1,024 | ~1 thousand | 1 KB |
| 20 | 1,048,576 | ~1 million | 1 MB |
| 30 | 1,073,741,824 | ~1 billion | 1 GB |
| 40 | 1,099,511,627,776 | ~1 trillion | 1 TB |
| 50 | ~1.13 × 10^15 | ~1 quadrillion | 1 PB |

---

## Latency Numbers Every Engineer Should Know

```
  L1 cache reference .................. 0.5 ns
  Branch mispredict ................... 5 ns
  L2 cache reference .................. 7 ns
  Mutex lock/unlock ................... 25 ns
  Main memory reference ............... 100 ns
  Compress 1K bytes (Zippy) ........... 10 μs
  Send 1 KB over 1 Gbps network ...... 10 μs
  Read 4 KB randomly from SSD ........ 150 μs
  Read 1 MB sequentially from memory .. 250 μs
  Round trip within same datacenter ... 500 μs
  Read 1 MB sequentially from SSD ..... 1 ms
  HDD seek ............................ 10 ms
  Read 1 MB sequentially from HDD .... 30 ms
  Send packet CA → Netherlands → CA ... 150 ms
```

**Key takeaways:**
- Memory is 100× faster than SSD, 1000× faster than HDD
- SSD random read (150μs) vs HDD seek (10ms) = 67× faster
- Same-datacenter round trip: 500μs. Cross-continent: 150ms (300× slower)
- Compress before sending over network if CPU is available

---

## Common Estimations

### Requests Per Second

```
  Daily active users (DAU) × actions per user per day
  ─────────────────────────────────────────────────── = requests/second
                    86,400 (seconds/day)

  Example: 10M DAU × 10 actions = 100M requests/day
  100,000,000 / 86,400 ≈ 1,157 req/s ≈ ~1.2K req/s
```

### Storage

```
  records per day × average record size × retention period

  Example: 1M new records/day × 500 bytes × 365 days × 5 years
  = 1M × 500 × 1825 = ~912 GB ≈ ~1 TB
```

### Bandwidth

```
  data volume per day / 86,400 seconds

  Example: 10 TB/day / 86,400 = ~116 MB/s
```

### Cache Size (80/20 rule)

```
  20% of daily read requests × average response size

  Example: 4K reads/sec × 86,400 × 20% × 500 bytes
  = ~35 GB of cache needed
```

---

## Quick Reference Conversions

| | Seconds | Minutes | Hours |
|---|---------|---------|-------|
| 1 day | 86,400 | 1,440 | 24 |
| 1 month | ~2.6M | ~43,200 | 720 |
| 1 year | ~31.5M | ~525,600 | 8,760 |

| Unit | Bytes |
|------|-------|
| 1 character | 1 byte (ASCII), 1-4 bytes (UTF-8) |
| UUID | 16 bytes (binary), 36 bytes (string) |
| Timestamp | 8 bytes |
| IPv4 address | 4 bytes |
| IPv6 address | 16 bytes |
| Average tweet | ~200 bytes |
| Average URL | ~100 bytes |
| Average email | ~50 KB |
| Average image | ~200 KB |
| Average short video | ~5 MB |

---

## Estimation Template for Interviews

```
  1. TRAFFIC
     DAU: ___
     Actions/user/day: ___
     Peak multiplier: ~3× average
     Read/write ratio: ___:1
     Writes/sec: ___
     Reads/sec: ___

  2. STORAGE
     New records/day: ___
     Avg record size: ___
     Retention: ___ years
     Total storage: ___

  3. BANDWIDTH
     Ingress: writes/sec × avg size = ___
     Egress: reads/sec × avg size = ___

  4. CACHE
     20% of daily reads × avg response size = ___

  5. SUMMARY TABLE
     | Metric | Value |
     |--------|-------|
     | DAU | ___ |
     | QPS (read) | ___ |
     | QPS (write) | ___ |
     | Storage (5 yr) | ___ |
     | Cache | ___ |
     | Bandwidth | ___ |
```

---

**Rule of thumb:** Don't aim for exact numbers. Aim for the right order of magnitude. "About 1,000 req/s" is useful. "Exactly 1,157.4 req/s" is wasted time.
