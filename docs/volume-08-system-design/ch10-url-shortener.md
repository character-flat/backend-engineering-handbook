# Chapter 10: URL Shortener

---

**Volume:** VIII — System Design
**References:** Vol I (Ch 3: B+ Trees, Ch 5: indexes), Vol III (Ch 1: cache-aside), Vol VI (Ch 4: sharding, Ch 5: consistent hashing)

---

## Requirements

- 100M new URLs/month, 10B redirections/month (100:1 read/write ratio)
- Short URL: 7 characters (base62 → ~3.5 trillion unique URLs)
- Redirect latency <10ms (P99)
- URLs expire after configurable TTL (default 10 years)
- Analytics: click count, country, platform

---

## Back-of-Envelope Estimation

```
  Writes:  100M / month = ~40 URLs/sec
  Reads:   10B / month  = ~4000 redirects/sec
  
  Storage (10 years): 100M × 12 × 10 = 12 billion URLs
  Per URL: ~500 bytes → 12B × 500B = 6 TB total
  
  Cache:   80/20 rule → 20% of daily reads cached
           4000 req/s × 86400 = 345M requests/day
           20% × 345M × 500B = ~35 GB cache
  
  Bandwidth: 
    Incoming: 40 × 500B = 20 KB/s
    Outgoing: 4000 × 500B = 2 MB/s
```

---

## High-Level Architecture

```
  Client
    │
    ▼
  ┌──────────────────────────────────────────────────────┐
  │ API Gateway (rate limiting, auth)                     │
  └────────┬──────────────────────────┬──────────────────┘
           │                          │
     POST /shorten                GET /{hash}
           │                          │
           ▼                          ▼
  ┌──────────────────┐      ┌──────────────────┐
  │ URL Service      │      │ Redirect Service │
  │                  │      │                  │
  │ Generate hash    │      │ Cache lookup     │
  │ Store mapping    │      │ → Redis HIT: 301 │
  └────────┬─────────┘      │ → MISS: DB → 301│
           │                └────────┬─────────┘
           ▼                         ▼
  ┌──────────────────────────────────────────────┐
  │ Storage: NoSQL (DynamoDB/Cassandra)           │
  │ Key: hash (7 chars)                           │
  │ Value: {original_url, created_at, expires_at, │
  │         user_id, click_count}                 │
  └──────────────────────────────────────────────┘
           │
  ┌────────┴─────────┐
  │ Redis Cache       │
  │ 35GB (~20% hot)   │
  └──────────────────┘
```

---

## Key Design Decisions

### Hash Generation (3 approaches)

**1. Base62 encoding of auto-increment ID:**
```
  Counter: 1 → base62 → "1"
  Counter: 1000000 → base62 → "4c92"
  Counter: 3500000000000 → base62 → "ZZZZZzz" (7 chars)
  
  Pros: guaranteed unique, no collisions
  Cons: predictable (sequential), single counter = bottleneck
  Solution: distributed counter with Zookeeper ranges (Vol II, Ch 4)
```

**2. MD5/SHA256 hash of URL → take first 7 chars of base62:**
```
  MD5("https://example.com/long-path") → base62 → "a3Bf92x"
  
  Pros: deterministic (same URL → same hash)
  Cons: collision possible (birthday problem at ~100M URLs: ~0.001%)
  Solution: check-and-retry on collision
```

**3. Pre-generated Key Service (KGS):**
```
  KGS pre-generates millions of unique 7-char keys → stores in DB
  URL Service requests a key → KGS returns unused key → marks as used
  
  Pros: no collision, no computation at request time
  Cons: additional service to manage
  Best for: high throughput systems
```

**Production recommendation:** KGS for high-throughput, base62 counter for simpler systems.

### Redirect: 301 vs 302

- **301 (Permanent):** Browser caches redirect. Fewer server hits. But analytics miss cached redirects.
- **302 (Temporary):** Every click hits the server. Better analytics. More server load.
- **Production:** Use 302 if you need click analytics. 301 if you want minimal server load.

### Database Choice

Key-value lookup by short hash → **NoSQL** is natural:
- **DynamoDB:** managed, auto-scaling, single-digit ms reads
- **Cassandra:** self-hosted, tunable consistency, write-heavy friendly
- Not relational — no JOINs needed (Vol I, Ch 15)

### Caching (Volume III patterns)

```python
def redirect(short_hash):
    # Cache-aside (Vol III, Ch 1)
    url = redis.get(f"url:{short_hash}")
    if url:
        return redirect_302(url)
    
    url = db.get(short_hash)
    if url:
        redis.setex(f"url:{short_hash}", 86400, url)  # 24h TTL
        return redirect_302(url)
    
    return 404
```

### Scaling

- **Read replicas** for the database (read-heavy 100:1)
- **Redis Cluster** for cache (Vol III, Ch 9)
- **Sharding** by hash prefix for billions of URLs (Vol VI, Ch 4)
- **CDN** for static redirect pages (Vol VI, Ch 2)

---

## Interview Presentation (5 minutes)

"URL shortening is a read-heavy key-value problem. I'd generate unique 7-character hashes using a pre-generated Key Service to avoid collisions. Store mappings in DynamoDB (key: hash, value: original URL + metadata). Cache the top 20% in Redis (~35GB) using cache-aside. Use 302 redirects for analytics tracking. At 4K reads/sec, a single Redis instance handles the cache; DynamoDB auto-scales for storage. For billions of URLs, shard by hash prefix. The back-of-envelope: 6TB storage over 10 years, 35GB cache, 2MB/s outbound bandwidth. Clean up expired URLs with a background job that scans `expires_at` < now."
