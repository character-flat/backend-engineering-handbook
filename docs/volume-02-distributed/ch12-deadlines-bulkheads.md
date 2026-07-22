# Chapter 12: Deadlines, Bulkheads, and Load Shedding

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Primary References:**
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [gRPC Deadlines](https://grpc.io/docs/guides/deadlines/)
- Nygard, M. *Release It!* 2nd Ed. (2018), Chapter 5.

---

## Problem Statement

A student submits their exam. The request path:

```
  Browser → API Gateway → Exam Service → Response Service → Grading Service → DB
```

The browser has a 10-second timeout. The API Gateway has a 30-second timeout. The Exam Service has a 60-second timeout for its downstream calls.

If the Grading Service is slow (taking 15 seconds):
- The browser times out after 10 seconds → shows error to student
- But the Exam Service is still waiting → wasting a thread
- The Grading Service is still processing → wasting compute
- The response eventually returns but nobody is listening

**Work is being done for a result that has already been abandoned.** This is a deadline violation.

---

## Internal Mechanism

### Deadlines (Timeout Propagation)

A **deadline** is an absolute time by which a response must arrive. Unlike timeouts (relative per-hop), deadlines propagate through the entire call chain:

```
  Browser: deadline = now + 10s
  
  API Gateway receives request at t=0:
    Remaining deadline: 10s
    Subtracts own processing: ~100ms
    Passes deadline (9.9s) to Exam Service
  
  Exam Service receives request at t=0.2s:
    Remaining deadline: 9.8s
    If own processing will take >9.8s → reject immediately
    Passes reduced deadline to downstream
  
  Grading Service receives request at t=0.5s:
    Remaining deadline: 9.5s
    If work will take >9.5s → reject immediately
    No wasted work on abandoned requests
```

**gRPC implements deadlines natively.** Every gRPC call carries a deadline in metadata. When the deadline expires, all downstream work is cancelled automatically.

**HTTP:** Use the `Request-Timeout` header or propagate deadlines via custom headers.

**Rule:** The downstream timeout must ALWAYS be less than the upstream timeout. If Service A gives Service B 30 seconds but only waits 10 seconds itself, Service B does 20 seconds of wasted work.

### Bulkheads

Named after ship compartments that prevent flooding from sinking the entire vessel. A **bulkhead** isolates resource pools so that one workload cannot exhaust resources needed by another.

```
  Without bulkhead:
  ┌────────────────────────────────────────┐
  │ Shared Thread Pool (100 threads)       │
  │                                        │
  │ SMS calls (slow, 30s timeout)          │ ← consumes all 100 threads
  │ Email calls (fast, 1s)                 │ ← starved, cannot execute
  │ Push notifications (fast, 0.5s)        │ ← starved, cannot execute
  └────────────────────────────────────────┘
  
  With bulkhead:
  ┌──────────────────┐ ┌───────────────┐ ┌──────────────────┐
  │ SMS Pool (20)    │ │ Email Pool(50)│ │ Push Pool (30)   │
  │ If full → reject │ │ Normal ✓      │ │ Normal ✓         │
  └──────────────────┘ └───────────────┘ └──────────────────┘
  
  SMS pool exhaustion does NOT affect email or push.
```

**Types of bulkheads:**
- **Thread pool isolation:** Separate thread pools per dependency
- **Connection pool isolation:** Separate DB/HTTP connection pools
- **Process isolation:** Separate containers/pods per workload
- **Rate limiting per tenant:** Each tenant gets a quota (multi-tenant systems)

### Load Shedding

When a service is overloaded, it must reject excess requests to protect the requests it CAN serve. Serving 100% of 1000 requests slowly is worse than serving 80% of 1000 requests quickly and rejecting 20%.

```
  Without load shedding:
  Capacity: 500 req/s
  Incoming: 1000 req/s
  Result: All 1000 requests take 10s (queued), timeouts cascade
  
  With load shedding:
  Capacity: 500 req/s
  Incoming: 1000 req/s
  Result: 500 requests served in 50ms (normal)
          500 requests rejected immediately with 503
          Clients retry the 503s later (or go to another instance)
```

**Strategies:**

1. **Queue-based:** If the request queue exceeds a threshold, reject new requests
2. **CPU/latency-based:** If current CPU > 80% or P99 > 2×normal, reject
3. **Priority-based:** Under load, serve high-priority requests (paid users, health checks) and reject low-priority (batch jobs, analytics)
4. **Client-cooperative:** Return `Retry-After` header with the 503

**Google's approach (from SRE book):** Each backend task computes a "request criticality" level. Under overload, it drops requests starting from the lowest criticality. Critical requests (revenue-generating) are served even during overload.

---

## Production Example

**Examination Platform: Protecting the Grading Service**

During exam submission peak (50,000 students submit within 5 minutes):

```
  Grading Service:
  Capacity: 200 concurrent grading tasks
  Incoming: 800 simultaneous grading requests
  
  ┌─────────────────────────────────────────────────┐
  │ Load Shedding (queue limit: 300)                │
  │                                                 │
  │ Accept: first 300 in queue + 200 processing     │
  │ Reject: remaining 300 with 429 Too Many Requests│
  │ Response: {"retry_after": 30}                   │
  │                                                 │
  │ Exam Service: receives 429 → queues for retry   │
  │ Student sees: "Grading in progress" (not error) │
  └─────────────────────────────────────────────────┘
```

The system degrades gracefully: students see their grades within 2-3 minutes instead of instantly, but no one sees an error.

---

## Failure Story

A fintech company's payment service received a traffic spike during a flash sale. The service had no load shedding. All requests queued. Processing time went from 50ms to 30 seconds (queuing delay). Clients timed out and retried, doubling the queue. The service entered a death spiral.

The load balancer's health check timeout was 5 seconds. The payment service took 30 seconds to respond to health checks. The load balancer marked all instances as unhealthy and removed them. Zero capacity. Total outage.

**Fixes:**
1. **Load shedding:** reject when queue > 1000 (return 503 with Retry-After)
2. **Dedicated health check thread:** health check bypasses the main thread pool
3. **Deadline propagation:** reject requests whose deadline has already passed (no wasted work)
4. **Bulkhead:** separate thread pool for the flash-sale endpoint

---

## Common Mistakes

**Mistake 1: Downstream timeout > upstream timeout.**

If your upstream waits 10s but you give your downstream 30s, you do 20s of wasted work. Always: downstream timeout < upstream timeout.

**Mistake 2: No health check isolation.**

If your health check uses the same thread pool as your main traffic, an overloaded service fails health checks, gets removed from the load balancer, reducing capacity, increasing load on remaining instances → cascade.

**Mistake 3: Load shedding too aggressively or not at all.**

Too aggressive: rejecting requests that could have been served (lost revenue). Not at all: death spiral under load. Monitor P99 latency and shed when it exceeds 2× normal.

**Mistake 4: Not distinguishing request priority.**

Shedding all requests equally means you might reject a payment while serving a non-critical analytics call. Assign priorities and shed low-priority first.

---

## Interview Translation

**Question: "How do you prevent cascading failures in a microservice architecture?"**

**Principal answer:** "Four complementary mechanisms: (1) **Deadline propagation** — every request carries an absolute deadline that decreases at each hop; when remaining time is insufficient, reject immediately (no wasted work). gRPC does this natively. (2) **Circuit breakers** — detect failing dependencies and fail fast instead of waiting for timeouts, preserving thread pool capacity. (3) **Bulkheads** — isolate resource pools per dependency or workload so one slow dependency cannot exhaust resources for others. (4) **Load shedding** — when the service itself is overloaded, reject excess requests (prioritized: shed low-criticality first) to protect the requests it can serve. Together: deadlines prevent wasted work, circuit breakers prevent cascade from failed dependencies, bulkheads prevent cascade within a service, and load shedding prevents self-destruction. The key insight is that a system handling 80% of traffic well is strictly better than handling 100% poorly."

---

## Revision Box

- **Deadlines**: absolute time by which response is needed; propagate through call chain
- Downstream timeout must ALWAYS be < upstream timeout
- **Bulkheads**: isolate resource pools (threads, connections) per dependency/workload
- **Load shedding**: reject excess requests to protect capacity for remaining requests
- Prefer rejecting requests (fast 503) over queuing them (slow timeout → cascade)
- Assign **request priorities**: under load, shed low-priority first
- Health checks must be isolated from main thread pool
- gRPC propagates deadlines natively; HTTP needs custom headers
- **Death spiral**: overload → slow → timeouts → retries → more overload → cascade

---

## Connections

This concludes Volume II. We have traveled from consistency models through consensus algorithms to practical distributed patterns and resilience mechanisms.

You now understand:
- What consistency guarantees are possible (Ch 1-2)
- How consensus achieves strong consistency (Ch 3-6)
- How to coordinate across services (Ch 7-10)
- How to survive failures gracefully (Ch 11-12)

But there is a tension: strong consistency requires coordination, and coordination is slow. The most common optimization for read-heavy workloads is **caching** — storing computed results closer to the client. Caching introduces controlled inconsistency (stale data) in exchange for performance.

Volume III tackles the caching problem: how do you cache effectively while maintaining acceptable correctness? How do you invalidate correctly? What happens when the cache fails?

**Next Volume: [Caching →](../volume-03-caching/README.md)**
