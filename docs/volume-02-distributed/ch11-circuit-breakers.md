# Chapter 11: Circuit Breakers and Retry Budgets

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Primary References:**
- Nygard, M. *Release It!* 2nd Ed. (2018), Chapters 4-5.
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- Netflix Hystrix (historical), Resilience4j (current)

---

## Problem Statement

Your exam platform's Notification Service calls an SMS gateway to send exam confirmations. The SMS gateway goes down. Without protection:

1. Every notification request waits 30 seconds for the SMS timeout
2. Thread pool fills up (100 threads × 30s timeout = stuck)
3. Notification Service stops processing ALL requests (including emails that work fine)
4. Services that depend on notifications start timing out
5. The cascade reaches the student-facing API

One dependency failure cascaded into total system failure.

---

## Internal Mechanism

### Circuit Breaker

Inspired by electrical circuit breakers, this pattern prevents repeated calls to a failing service:

```
  States:
  
  ┌────────┐  failures exceed   ┌────────┐  timeout    ┌───────────┐
  │ CLOSED │  threshold         │  OPEN  │  expires   │ HALF-OPEN │
  │(normal)│──────────────────→│ (fail  │────────────→│  (probe)  │
  └────────┘                    │  fast) │            └─────┬─────┘
       ↑                        └────────┘                  │
       │                             ↑        probe fails   │
       │      probe succeeds         └──────────────────────┘
       └─────────────────────────────────────────────────────┘
```

**CLOSED:** Normal operation. Requests pass through. Failures are counted.
**OPEN:** Requests fail immediately without calling the downstream service. Fast failure.
**HALF-OPEN:** After a timeout, one probe request is allowed through. If it succeeds, transition to CLOSED. If it fails, return to OPEN.

```python
class CircuitBreaker:
    def __init__(self, failure_threshold=5, recovery_timeout=30):
        self.state = "CLOSED"
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.last_failure_time = None
    
    def call(self, func):
        if self.state == "OPEN":
            if time.now() - self.last_failure_time > self.recovery_timeout:
                self.state = "HALF_OPEN"
            else:
                raise CircuitOpenError("Circuit breaker is OPEN")
        
        try:
            result = func()
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failure_count = 0
            return result
        except Exception:
            self.failure_count += 1
            self.last_failure_time = time.now()
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
            raise
```

**Key benefit:** When the circuit is OPEN, requests fail in microseconds instead of waiting 30 seconds for a timeout. This preserves thread pool capacity for other work.

### Retry Budgets

Retries help with transient failures. But unlimited retries make overload worse — a struggling service receives 3× the load if every client retries twice.

A **retry budget** limits the percentage of requests that are retries:

```
  Retry budget: 10%
  
  If 100 requests/sec are flowing:
  At most 10 retries/sec are allowed.
  
  If the service is 50% failing:
  50 failures → want 50 retries → budget only allows 10
  Remaining 40 fail without retry
```

**Google's approach:** Allow retries up to 10% of total request volume. If more than 10% of requests need retrying, the service is likely overloaded and more retries would make it worse.

### Exponential Backoff with Jitter

When retrying, space out retries to avoid thundering herds:

```
  Attempt 1: immediate
  Attempt 2: wait 1s + random(0, 1s)
  Attempt 3: wait 2s + random(0, 2s)
  Attempt 4: wait 4s + random(0, 4s)
  Max: cap at 30s
```

**Jitter is critical.** Without jitter, all clients retry at the same time (e.g., exactly 1s after failure), creating traffic spikes. Random jitter spreads retries evenly. This connects to **TTL jitter** in caching (Volume III).

---

## Production Example

**Examination Platform: SMS Circuit Breaker**

```
  Notification Service
  ┌──────────────────────────────────────────────────┐
  │                                                  │
  │  Request arrives: "Send SMS to student 7891"     │
  │                                                  │
  │  ┌────────────────┐                              │
  │  │ Circuit Breaker │                              │
  │  │ (SMS gateway)   │                              │
  │  │ State: OPEN     │──→ Return fallback:          │
  │  │ Opened: 30s ago │    "SMS queued for retry"    │
  │  └────────────────┘    Enqueue for later delivery │
  │                                                  │
  │  ┌────────────────┐                              │
  │  │ Circuit Breaker │                              │
  │  │ (Email gateway) │                              │
  │  │ State: CLOSED   │──→ Send email normally ✓     │
  │  └────────────────┘                              │
  └──────────────────────────────────────────────────┘
```

SMS is broken, but email works fine. The circuit breaker isolates the failure — SMS requests fail fast, email continues normally.

---

## Failure Story

A social media platform had retries configured with no budget and no backoff. When their image processing service became slow (P99 went from 100ms to 5s), every client retried 3 times. The image service went from 10,000 req/s to 30,000 req/s. The additional load made it even slower. Clients retried more aggressively. The service collapsed.

**The retry storm took down not just the image service, but every service that shared its network and load balancer.** Total outage: 45 minutes.

**Fix:** 
1. Retry budget: max 10% of traffic can be retries
2. Exponential backoff with jitter
3. Circuit breaker: after 5 failures in 10 seconds, stop calling image service for 30 seconds
4. Bulkhead: image processing gets a dedicated connection pool (Chapter 12)

---

## Revision Box

- **Circuit Breaker**: CLOSED → OPEN (fail fast) → HALF-OPEN (probe) → CLOSED
- Prevents cascade failures by failing fast instead of waiting for timeouts
- **Retry budget**: limit retries to X% of total traffic (Google uses 10%)
- **Exponential backoff**: double wait time between retries; cap at maximum
- **Jitter**: random delay added to prevent thundering herd on retry
- Unlimited retries amplify overload — retries on a failing service make it worse
- Circuit breaker + retry budget + backoff + jitter = production-grade resilience
- Each downstream dependency should have its own circuit breaker

---

## Connections

Circuit breakers protect against failing dependencies. But what about slow dependencies? A service that responds in 29 seconds (just under timeout) ties up resources without triggering the circuit breaker. And what about protecting the service ITSELF from being overwhelmed?

**Deadlines** propagate timeout pressure through the call chain. **Bulkheads** isolate resources for different workloads. **Load shedding** protects a service from more traffic than it can handle.

**Next: [Deadlines, Bulkheads, and Load Shedding →](ch12-deadlines-bulkheads.md)**
