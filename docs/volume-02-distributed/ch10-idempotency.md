# Chapter 10: Idempotency and Exactly-Once Business Effects

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Primary References:**
- [Stripe Idempotency Keys](https://stripe.com/docs/api/idempotent_requests)
- *Designing Data-Intensive Applications*, Chapter 11
- Helland, P. (2012). "Idempotence Is Not a Medical Condition." ACM Queue.

---

## Problem Statement

A customer clicks "Pay" on your checkout page. The request times out — the client does not know if payment succeeded. The client retries. If the payment API is not idempotent, the customer is charged twice.

This is not a theoretical problem. Every payment processor, every order system, and every inventory service must handle retries. Networks are unreliable. Clients retry. Message brokers deliver at-least-once. Without idempotency, duplicates corrupt your data.

---

## Internal Mechanism

### What Is Idempotency?

An operation is **idempotent** if executing it multiple times produces the same effect as executing it once.

```
  Idempotent:     SET x = 5       (repeatable — always results in x=5)
  NOT idempotent: x = x + 1      (repeating changes the result)
  
  Idempotent:     DELETE FROM orders WHERE id = 42
  NOT idempotent: INSERT INTO orders (...) VALUES (...)  (creates duplicates)
```

### Idempotency Keys

For operations that are not naturally idempotent (POST /payments, INSERT), you make them idempotent using an **idempotency key** — a client-generated unique identifier for the request.

```
  POST /payments
  Idempotency-Key: req_abc123xyz
  Body: {amount: 99.99, customer: "cust_42"}
  
  Server behavior:
  1. Check if req_abc123xyz has been processed before
  2. If YES → return the cached response (no re-execution)
  3. If NO → process the payment, store result keyed by req_abc123xyz, return response
```

**Implementation:**

```sql
-- Idempotency key table
CREATE TABLE idempotency_keys (
    key VARCHAR(64) PRIMARY KEY,
    request_hash VARCHAR(64) NOT NULL,
    response_code INT,
    response_body TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP
);

-- Processing a request (within a transaction):
BEGIN;
INSERT INTO idempotency_keys (key, request_hash) 
VALUES ('req_abc123', 'hash_of_request_body')
ON CONFLICT (key) DO NOTHING;

-- If insert succeeded (new request):
--   Process the business logic
--   UPDATE idempotency_keys SET response_code=200, response_body='...' WHERE key='req_abc123'
-- If insert failed (duplicate):
--   Return cached response from idempotency_keys

COMMIT;
```

### Exactly-Once Business Effects

"Exactly-once delivery" is impossible in a distributed system (you cannot guarantee that a message is delivered exactly once without coordination). But **exactly-once business effects** are achievable:

```
  At-least-once delivery + Idempotent processing = Exactly-once business effects
```

The message might be delivered 3 times. But the business operation (charge the card) happens exactly once. The second and third deliveries are recognized as duplicates and produce the same response without re-executing.

### Stripe's Approach

Stripe's idempotency implementation (public since 2017) is the industry standard:

1. Client generates a unique `Idempotency-Key` (UUID) for each **intent**
2. Server stores the key with its state: `started`, `completed`, `error`
3. On first request: execute, store result, return result
4. On duplicate request: return stored result without re-executing
5. Keys expire after 24 hours (configurable)

**Key insight:** The idempotency key represents a **single user intent**, not a single API call. If the user clicks "Pay" once but the request is retried 3 times, all 3 retries use the same key. If the user clicks "Pay" again (new intent), they generate a new key.

### Database-Level Idempotency

For database operations, you can use unique constraints:

```sql
-- Natural idempotency via unique constraint
INSERT INTO exam_submissions (student_id, exam_id, submitted_at)
VALUES (7891, 1042, NOW())
ON CONFLICT (student_id, exam_id) DO NOTHING;

-- The unique constraint on (student_id, exam_id) prevents double-submission
```

This is simpler than maintaining a separate idempotency key table, but only works when there is a natural unique key for the operation.

---

## Production Example

**Payment System: The Idempotency Flow**

```
  Client                    API Gateway              Payment Service
  ──────                    ───────────              ───────────────
  POST /charge
  Key: req_abc123     →     Forward with key    →   Check idempotency_keys table
                                                     Key not found → process
                                                     Charge card: $99.99
                                                     Store: {key: req_abc123, 
                                                             result: {charge_id: ch_42}}
                     ←      ← 200 {charge_id: ch_42}
  
  (timeout, client retries)
  
  POST /charge
  Key: req_abc123     →     Forward with key    →   Check idempotency_keys table
                                                     Key FOUND → return cached result
                     ←      ← 200 {charge_id: ch_42}    (no re-charge!)
```

---

## Common Mistakes

**Mistake 1: Generating idempotency keys on the server side.**

The key must be generated by the **client** because the client knows whether this is a retry of the same intent or a new intent. Server-generated keys cannot distinguish retries from new requests.

**Mistake 2: Using request body hash as the idempotency key.**

Two identical requests might be two legitimate operations (transfer $100 twice to the same person). The idempotency key must represent the **intent**, not the content.

**Mistake 3: Not handling the "in-progress" race condition.**

Two identical requests arrive simultaneously. Both check the idempotency table, neither finds the key, both start processing. Use INSERT...ON CONFLICT or a SELECT FOR UPDATE to serialize.

**Mistake 4: Storing idempotency keys forever.**

Keys should expire (24-72 hours is typical). Otherwise the table grows unbounded.

---

## Revision Box

- **Idempotency**: executing an operation multiple times produces the same effect as once
- **Idempotency keys**: client-generated unique IDs that identify a single user intent
- **At-least-once delivery + idempotent processing = exactly-once business effects**
- Store the key + result in the database; return cached result on duplicates
- Keys are generated by the **client** (only the client knows if it's a retry)
- Keys should **expire** (24-72 hours typical)
- For database ops, natural unique constraints can provide idempotency without keys
- Handle the "in-progress" race condition with database-level serialization

---

## Connections

We now have reliable coordination patterns: Sagas for multi-service transactions, Outbox for reliable publishing, Idempotency for duplicate protection. But all of these assume that dependent services are available.

What happens when a service is down? Slow? Overloaded? If your Order Service keeps calling a failing Payment Service, it fills its connection pool, exhausts its threads, and cascades the failure. This is where **resilience patterns** come in: Circuit Breakers and Retry Budgets.

**Next: [Circuit Breakers and Retry Budgets →](ch11-circuit-breakers.md)**
