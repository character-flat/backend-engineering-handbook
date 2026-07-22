# Chapter 8: The Saga Pattern

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Primary References:**
- Garcia-Molina, H. & Salem, K. (1987). "Sagas." ACM SIGMOD.
- *Designing Data-Intensive Applications*, Chapter 9
- Richardson, C. *Microservices Patterns* (2019), Chapter 4.

---

## Problem Statement

Your payment system processes an order:

1. **Order Service**: Create order (status=PENDING)
2. **Payment Service**: Charge customer's card
3. **Inventory Service**: Reserve items
4. **Shipping Service**: Create shipment

If the payment succeeds but inventory reservation fails (out of stock), you must:
- Refund the payment (undo step 2)
- Cancel the order (undo step 1)

With 2PC, all four services would be in one atomic transaction. But you learned in Chapter 7 that 2PC blocks and creates coupling. In a microservice architecture, these services are independent — different databases, different teams, different deployment schedules.

The Saga pattern coordinates these services without distributed locking.

---

## Internal Mechanism

### What Is a Saga?

A saga is a sequence of **local transactions** (each within one service), with **compensating transactions** for rollback:

```
  Forward steps:         T1 → T2 → T3 → T4
  Compensating steps:    C1 ← C2 ← C3     (T4 has no compensating action if it's last)
  
  Success: T1, T2, T3, T4 all succeed → done
  Failure at T3: Execute C2, C1 (compensate in reverse order)
```

Each Ti commits immediately and independently. There is no global lock. If a later step fails, earlier steps are undone by their compensating transactions.

### Compensating Transactions

A compensating transaction **semantically undoes** the effect of a forward transaction. It does NOT roll back — it creates a new transaction that reverses the business effect.

| Forward Transaction | Compensating Transaction |
|--------------------|------------------------|
| Charge card $50 | Refund card $50 |
| Reserve 3 items | Release 3 items |
| Create shipment | Cancel shipment |
| Create order (PENDING) | Update order (CANCELLED) |

**Important:** Compensation is not always a perfect undo:
- A notification that was sent cannot be un-sent
- A charge + refund still appears on the customer's statement
- An email saying "order confirmed" followed by "order cancelled" is visible to the user

### Orchestration vs. Choreography

**Orchestration:** A central **saga orchestrator** (coordinator) directs each step:

```
  ┌──────────────────┐
  │ Saga Orchestrator │
  │ (Order Saga)      │
  └────────┬─────────┘
           │
           ├──→ Order Service: create order     → success
           ├──→ Payment Service: charge card    → success
           ├──→ Inventory Service: reserve      → FAILURE
           │
           │    Compensation:
           ├──→ Payment Service: refund card    → success
           └──→ Order Service: cancel order     → success
```

**Pros:** Clear flow, easy to understand, centralized error handling.
**Cons:** Orchestrator is a single point of failure, tight coupling to orchestrator.

**Choreography:** Each service listens for events and acts independently:

```
  Order Service: creates order → publishes "OrderCreated"
  
  Payment Service: hears "OrderCreated" → charges card → publishes "PaymentCompleted"
  
  Inventory Service: hears "PaymentCompleted" → reserves items → publishes "ReservationFailed"
  
  Payment Service: hears "ReservationFailed" → refunds card → publishes "PaymentRefunded"
  
  Order Service: hears "PaymentRefunded" → cancels order → publishes "OrderCancelled"
```

**Pros:** Loose coupling, no single point of failure, services are independent.
**Cons:** Hard to understand the full flow, complex debugging, potential for cyclic dependencies.

### Saga Execution Coordinator (SEC)

In practice, the orchestration approach is more common for complex sagas. The orchestrator is implemented as a state machine:

```
  Saga State Machine (Order Saga):
  
  States: STARTED → ORDER_CREATED → PAYMENT_CHARGED → INVENTORY_RESERVED → COMPLETED
          ↓              ↓                ↓
          FAILED     COMPENSATING_PAYMENT  COMPENSATING_ORDER
                         ↓                      ↓
                     ORDER_CANCELLING        FAILED
                         ↓
                       FAILED
```

The orchestrator persists its state in a database. If it crashes and restarts, it reads its state and resumes from where it left off. This is why the orchestrator itself must use a local database transaction to update its state atomically with each step.

---

## Production Example

**Ride-Sharing: Trip Completion Saga**

When a ride ends:

```
  T1: Trip Service → mark trip completed, calculate fare
  T2: Payment Service → charge rider's card
  T3: Wallet Service → credit driver's wallet
  T4: Rating Service → create rating prompt
  T5: Analytics Service → emit trip completion event
```

If T2 fails (card declined):
- C1: Trip Service → mark trip as "payment_pending" (not cancelled — trip happened)
- Retry payment later (different compensation strategy)

If T3 fails (wallet service down):
- Do NOT refund the rider (payment is valid)
- Retry crediting the driver (compensation = retry, not undo)

**Key insight:** Not all failures require full rollback. The compensation strategy depends on business logic. Some steps are retried, some are undone, some trigger alternative flows.

---

## Failure Story

An e-commerce company implemented a choreography-based saga for order processing. The flow was:

OrderCreated → PaymentCharged → InventoryReserved → ShippingCreated

A bug in the Inventory Service caused it to emit "InventoryReserved" events even when reservation actually failed (a race condition in the event publishing code). The Shipping Service received the event, created a shipment, and sent items that were not actually reserved.

Result: 200 orders were shipped with items that were simultaneously sold to other customers. Inventory went negative.

**Root cause:** In choreography, there is no central point that validates the entire flow. Each service trusts the events it receives. A bug in one service's event publishing corrupted the entire saga.

**Fix:** They switched to orchestration for the critical order flow. The orchestrator validates each step's response before proceeding. They kept choreography for non-critical flows (analytics, notifications).

**Lesson:** Choreography is harder to make correct. Use orchestration for business-critical sagas where correctness matters more than decoupling.

---

## Common Mistakes

**Mistake 1: Assuming sagas provide isolation.**

Sagas do NOT provide isolation. Between T1 and T3, the data is in an intermediate state visible to other transactions. A concurrent read might see a charged payment but no inventory reservation. Design for this: use status fields ("PENDING", "CONFIRMED") that prevent concurrent sagas from conflicting.

**Mistake 2: Designing non-idempotent compensating transactions.**

If the compensating transaction (refund) can be accidentally executed twice, you refund twice. Compensating transactions MUST be idempotent. Use idempotency keys (Chapter 10).

**Mistake 3: Not handling compensation failures.**

What if the compensating transaction itself fails? (Refund service is down.) You must retry compensation with backoff. The saga orchestrator needs a dead-letter mechanism for permanently failed compensations.

**Mistake 4: Using sagas where 2PC would work fine.**

If all operations are in the same database, use a single ACID transaction. Sagas are for cross-service coordination where 2PC is impractical.

---

## Interview Translation

**Question: "How do you handle distributed transactions in microservices?"**

**Principal answer:** "In microservices, we avoid 2PC due to its blocking nature and tight coupling. Instead, we use the Saga pattern — a sequence of local transactions with compensating transactions for rollback. I prefer orchestration over choreography for complex business flows because it provides clear visibility into the saga state, centralized error handling, and explicit compensation ordering. The key design challenges are: (1) Sagas lack isolation — intermediate states are visible, requiring careful status-field design; (2) Compensation is semantic, not physical — a refund is a new transaction, not an undo; (3) Compensating transactions must be idempotent because they may be retried; (4) Not all failures are symmetric — some steps are retriable rather than compensatable. The saga orchestrator is implemented as a persistent state machine, storing its progress in a local database. Combined with the Transactional Outbox pattern for reliable event publishing, this gives us at-least-once execution with exactly-once business effects."

---

## Revision Box

- **Saga**: sequence of local transactions + compensating transactions for rollback
- **Compensation** semantically undoes the business effect (not a database rollback)
- **Orchestration**: central coordinator directs each step (recommended for critical flows)
- **Choreography**: services react to events independently (simpler but harder to debug)
- Sagas do NOT provide **isolation** — intermediate states are visible to concurrent operations
- Compensating transactions must be **idempotent** (may be retried)
- Not all failures require rollback — some steps are retried, some trigger alternative paths
- The orchestrator must persist its state (survive crashes) using local database transactions
- Compensation failures must be handled with retries and dead-letter mechanisms

---

## Connections

The Saga orchestrator needs to do two things atomically: (1) update its local state and (2) publish an event/command to the next service. If it updates state but crashes before publishing, the saga gets stuck. If it publishes but crashes before updating state, it might re-publish (duplicate).

This "write to database AND publish event" atomicity problem is solved by the **Transactional Outbox** pattern.

**Next: [Transactional Outbox and Inbox →](ch09-outbox-inbox.md)**
