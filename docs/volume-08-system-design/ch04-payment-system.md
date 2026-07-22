# Chapter 4: Payment System

---

**Volume:** VIII — System Design
**References:** Vol I (Ch 9: ACID), Vol II (Ch 8: saga, Ch 9: outbox, Ch 10: idempotency), Vol IV (Ch 1: events), Vol VII (Ch 6: SLO)

---

## Requirements

- Process 10,000 payments/second
- Zero double-charges (idempotency is non-negotiable)
- Support refunds, partial refunds, disputes
- 99.99% availability SLO (4.3 min downtime/month)
- Audit trail for every state change
- PCI DSS compliance

---

## High-Level Architecture

```
  Client
    │
    ▼
  ┌──────────────────────────────────────────────────────┐
  │ Payment API (idempotency key in every request)        │
  └────────────┬─────────────────────────────────────────┘
               │
               ▼
  ┌──────────────────────────────────────────────────────┐
  │ Payment Orchestrator (Saga)                           │
  │                                                      │
  │ 1. Validate → 2. Authorize → 3. Capture → 4. Notify │
  │                                                      │
  │ Outbox table (Vol II, Ch 9) for reliable events      │
  └────────────┬─────────────────────────────────────────┘
               │
    ┌──────────┼──────────────┐
    ▼          ▼              ▼
  ┌──────┐  ┌──────────┐  ┌──────────────┐
  │ Ledger│  │ PSP      │  │ Notification │
  │ (event│  │ Gateway  │  │ Service      │
  │ sourced)│ │ (Stripe/ │  │              │
  │         │ │  Adyen)  │  │              │
  └────────┘  └──────────┘  └──────────────┘
```

---

## Key Design Decisions

### Idempotency (No Double-Charges)

References: Vol II, Ch 10

```python
# Every payment request carries client-generated idempotency key
POST /payments
Idempotency-Key: pay_intent_abc123
Body: {amount: 99.99, currency: "USD", customer_id: "cust_42"}

# Server: check idempotency table → already processed → return cached result
# Never charge the same intent twice, regardless of retries.
```

### Event-Sourced Ledger

References: Vol IV, Ch 11 (event sourcing)

```
  Events for payment pay_001:
  1. PaymentInitiated(amount=99.99, customer=42)
  2. PaymentAuthorized(auth_code="AUTH_789", psp="stripe")
  3. PaymentCaptured(captured_amount=99.99)
  4. RefundInitiated(amount=20.00, reason="partial")
  5. RefundCompleted(refund_id="ref_456")
  
  Current balance: 99.99 - 20.00 = 79.99 (derived from events)
  Full audit trail: every state change is an immutable event
```

### Transactional Outbox

References: Vol II, Ch 9

```
  Payment orchestrator:
  BEGIN;
    UPDATE payments SET status = 'captured' WHERE id = 'pay_001';
    INSERT INTO outbox (event_type, payload) VALUES ('PaymentCaptured', {...});
  COMMIT;
  
  Debezium reads outbox → Kafka → downstream services (notification, analytics, reconciliation)
  Guarantees: event published IFF payment state changed.
```

### SLO: 99.99% Availability

References: Vol VII, Ch 6-7

```
  Error budget: 4.3 minutes/month
  
  Monitoring: success rate of payment API, P99 latency
  Alerting: burn rate alerting (6x → ticket, 14.4x → page)
  Redundancy: multi-AZ, Redis Sentinel, database failover
  
  Critical path: validate → authorize → capture (synchronous, <2s)
  Non-critical: notification, analytics (async via Kafka, can lag)
```

---

## Interview Presentation (5 minutes)

"Payment systems require three guarantees: no double-charges (idempotency keys), no data loss (event-sourced ledger), and reliable event propagation (transactional outbox). The orchestrator runs a saga: validate → authorize with PSP → capture → notify. The ledger is event-sourced for full audit trail. Outbox pattern ensures events reach Kafka exactly-if payment succeeds. I'd target 99.99% availability with multi-AZ deployment, and use burn-rate alerting on the error budget. PCI compliance means the PSP handles raw card data — we only store tokens."
