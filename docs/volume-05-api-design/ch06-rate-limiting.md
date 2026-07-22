# Chapter 6: Rate Limiting

---

**Volume:** V — API & Service Design
**Reviewed On:** July 2026

---

## Problem Statement

Your exam API is public. A student's script accidentally polls `/grades` 1000 times/second. A scraper hammers `/exams` to harvest question banks. Without rate limiting, these abuse patterns consume all capacity, degrading service for legitimate users.

---

## Internal Mechanism

### Algorithms

**1. Token Bucket** (most common):
```
  Bucket capacity: 100 tokens
  Refill rate: 10 tokens/second
  
  Request arrives → take 1 token
  Tokens available → allow (remaining: 99)
  Tokens empty → reject (429 Too Many Requests)
  
  Allows bursts (up to bucket capacity) while enforcing average rate.
```

**2. Sliding Window Log:**
```
  Window: 60 seconds, limit: 100 requests
  Store timestamp of each request in a sorted set
  On request: count entries in [now-60s, now]
  If count >= 100 → reject
  
  Precise but memory-intensive (stores every timestamp).
```

**3. Sliding Window Counter** (practical compromise):
```
  Previous window count: 80 (40% into current window)
  Current window count: 30
  Weighted: 80 * 0.6 + 30 = 78 < 100 → allow
  
  Approximate but memory-efficient (just two counters).
```

### Distributed Rate Limiting

With multiple API servers, rate limits must be shared. Two approaches:

**1. Centralized (Redis):**
```python
# Redis + Lua script for atomic token bucket
key = f"ratelimit:{client_id}"
allowed = redis.eval(TOKEN_BUCKET_LUA_SCRIPT, key, capacity=100, rate=10)
if not allowed:
    return Response(status=429, headers={"Retry-After": "10"})
```

**2. Local + approximate:** Each server gets 1/N of the total limit. Simpler but imprecise.

### Response Headers

```
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1690000060
Retry-After: 10
```

### Rate Limit Dimensions

- **Per user/API key**: Prevents one user from consuming all capacity
- **Per IP**: Catches unauthenticated abuse
- **Per endpoint**: Expensive endpoints (PDF generation) get tighter limits
- **Global**: Total system capacity protection (load shedding, Volume II Ch 12)

---

## Revision Box

- **Token bucket**: most common. Allows bursts up to capacity, enforces average rate.
- **Sliding window counter**: practical for distributed systems (two counters per window)
- Distributed limiting: Redis + Lua script for atomicity
- Always return `429` with `Retry-After` and `X-RateLimit-*` headers
- Rate limit by: user, API key, IP, endpoint, or combination
- Rate limiting protects the system; it's load shedding for the API layer

**Next: [Real-Time: WebSockets, SSE, Long Polling →](ch07-realtime.md)**
