# Chapter 9: Transactional Outbox and Inbox

---

**Volume:** II — Distributed Systems
**Reviewed On:** July 2026
**Primary References:**
- Richardson, C. *Microservices Patterns* (2019), Chapter 3.
- [Debezium CDC](https://debezium.io/) — Change Data Capture platform
- Kleppmann, M. "Using logs to build a solid data infrastructure." (Strange Loop 2015)

---

## Problem Statement

Your Order Service must do two things when an order is created:

1. Insert the order into its database
2. Publish an "OrderCreated" event to a message broker (Kafka, RabbitMQ)

These are two different systems. You cannot do both atomically:

```
  // DANGEROUS: dual write
  db.insert(order);           // Step 1: succeeds
  kafka.publish("OrderCreated", order);  // Step 2: CRASHES HERE
  
  // Result: order exists in DB, but no event published.
  // Downstream services never learn about the order.
```

Or the reverse:

```
  kafka.publish("OrderCreated", order);  // Step 1: succeeds
  db.insert(order);           // Step 2: CRASHES HERE
  
  // Result: event published, but order doesn't exist.
  // Downstream services act on an order that doesn't exist.
```

This is the **dual write problem**. Any time you write to two systems, there is a window where one succeeds and the other fails.

---

## Internal Mechanism

### The Transactional Outbox

**Insight:** Instead of writing to the database AND the broker, write ONLY to the database — but include the event as a row in an **outbox table** within the same transaction.

```sql
BEGIN;
-- Business operation
INSERT INTO orders (id, customer_id, amount, status) 
VALUES (uuid, 42, 99.99, 'CREATED');

-- Outbox entry (same transaction!)
INSERT INTO outbox (id, aggregate_type, aggregate_id, event_type, payload, created_at)
VALUES (uuid, 'Order', order_id, 'OrderCreated', '{"orderId":...}', NOW());

COMMIT;
```

Both writes are in the same database transaction. They succeed or fail atomically. ACID guarantees (Volume I) ensure no inconsistency.

Then, a separate process reads the outbox table and publishes events to the broker:

```
  ┌──────────────┐         ┌─────────────┐         ┌──────────────┐
  │ Order Service │         │   Outbox     │         │    Kafka     │
  │              │──INSERT──→│   Table      │         │              │
  │  (business   │  (same   │              │         │              │
  │   + outbox)  │  txn)    │  [event 1]   │──poll──→│  [event 1]  │
  │              │         │  [event 2]   │  relay  │  [event 2]  │
  └──────────────┘         │  [event 3]   │         │              │
                           └─────────────┘         └──────────────┘
                                  │
                           Relay process reads
                           outbox, publishes to
                           broker, marks as sent
```

### Outbox Relay: Polling vs. CDC

**Polling-based relay:**

A background process polls the outbox table periodically:

```sql
-- Find unpublished events
SELECT * FROM outbox WHERE published = FALSE ORDER BY created_at LIMIT 100;

-- After successful publish to Kafka:
UPDATE outbox SET published = TRUE WHERE id IN (...);
```

**Pros:** Simple, no additional infrastructure.
**Cons:** Polling interval introduces latency. Frequent polling = database load.

**CDC-based relay (Change Data Capture):**

Use a CDC tool (Debezium) that reads the database's transaction log (binlog for MySQL, WAL for PostgreSQL) and publishes changes to Kafka in real-time:

```
  MySQL binlog → Debezium → Kafka
  
  When a row is inserted into the outbox table,
  Debezium captures it from the binlog and publishes to Kafka.
  Near-real-time (milliseconds of latency).
```

**Pros:** Very low latency, no polling overhead, leverages existing replication infrastructure.
**Cons:** Requires Debezium (or similar) infrastructure, more operational complexity.

### The Inbox Pattern

The outbox solves the publishing side. The **inbox** solves the consuming side.

When a service receives an event, it must:
1. Process the event (update its state)
2. Not process the same event twice (idempotency)

The inbox pattern: store received events in an **inbox table** before processing:

```sql
BEGIN;
-- Attempt to insert into inbox (idempotency check)
INSERT INTO inbox (event_id, event_type, payload, received_at)
VALUES (event_uuid, 'OrderCreated', '...', NOW())
ON CONFLICT (event_id) DO NOTHING;  -- Deduplicate

-- If insert succeeded (not a duplicate), process the event
-- (check affected rows)
IF rows_affected > 0 THEN
    -- Business logic here
    INSERT INTO shipments (...) VALUES (...);
END IF;

COMMIT;
```

The inbox provides:
1. **Deduplication**: same event_id cannot be processed twice (unique constraint)
2. **Atomicity**: event processing and inbox insert are in the same transaction
3. **Auditability**: all received events are recorded

### Combined Outbox + Inbox

```
  Service A                        Service B
  ─────────                        ─────────
  [Business DB]                    [Business DB]
  [Outbox Table] ──→ Kafka ──→    [Inbox Table]
                                   │
  Atomic write:                    Atomic read:
  business + outbox                inbox + business
  in same txn                      in same txn
  
  Guarantee:                       Guarantee:
  Event published IFF              Event processed exactly once
  business state changed           (deduplicated by event_id)
```

---

## Production Example

**Payment Platform: Order → Payment → Inventory**

```
  Order Service:
  ┌─────────────────────────────────────────┐
  │ orders table:     outbox table:         │
  │ {id: 1,          {event_id: uuid1,     │
  │  status: PENDING, type: OrderCreated,   │
  │  amount: 99.99}   payload: {...}}       │
  │                                         │
  │ Single transaction: both or neither     │
  └─────────────────────────────────────────┘
         │
         │ Debezium reads binlog → publishes to Kafka topic "orders"
         ▼
  ┌─────────────────────────────────────────┐
  │ Payment Service:                         │
  │ inbox table:        payments table:     │
  │ {event_id: uuid1,  {order_id: 1,       │
  │  processed: true}   status: CHARGED}    │
  │                                         │
  │ outbox table:                           │
  │ {event_id: uuid2, type: PaymentCharged} │
  │                                         │
  │ Single transaction: inbox + business    │
  │ + outbox (all or nothing)               │
  └─────────────────────────────────────────┘
         │
         │ Debezium → Kafka topic "payments"
         ▼
  Inventory Service (same pattern)
```

Each service boundary is protected: writes are atomic within the service, cross-service communication is reliable (at-least-once with deduplication).

---

## Failure Story

A company used the "publish first, write second" approach:

```python
kafka.publish("PaymentCharged", payment_data)
db.update_payment(payment_id, status="CHARGED")
```

When the application crashed between publish and database write, the event was published but the payment was not recorded as charged. The downstream service (Shipping) received "PaymentCharged" and shipped the product. When the Payment Service recovered, it did not know it had already published — it retried and published AGAIN.

The customer was charged twice and received two shipments.

**Fix:** Transactional outbox. The event is only published if the database transaction committed. Debezium reads from the committed binlog — guaranteeing the database state and the event are consistent.

---

## Common Mistakes

**Mistake 1: Writing to the database and broker independently (dual write).**

Any time you write to two systems without a coordination mechanism, there is a failure window. The outbox eliminates this by reducing to a single system write.

**Mistake 2: Deleting outbox entries before confirming publish.**

If you delete the outbox row before Kafka confirms receipt, a crash loses the event. Mark as published (or use CDC which reads from the immutable binlog).

**Mistake 3: Not deduplicating on the consumer side (no inbox).**

The outbox guarantees at-least-once publishing (relay might republish after a crash). Consumers must handle duplicates. The inbox pattern provides this deduplication.

**Mistake 4: Making the outbox table too large.**

Purge published events periodically. A multi-billion-row outbox table slows down the relay and wastes storage.

---

## Interview Translation

**Question: "How do you reliably publish events when updating a database?"**

**Principal answer:** "The dual write problem arises whenever you need to update a database and publish an event atomically. The Transactional Outbox pattern solves this by writing the event as a row in an outbox table within the same database transaction as the business write — leveraging ACID guarantees for atomicity. A separate relay process (either polling-based or CDC-based via Debezium reading the binlog) publishes outbox entries to the message broker. This gives at-least-once delivery. On the consumer side, the Inbox pattern provides exactly-once processing: received events are inserted into an inbox table with a unique constraint on event_id, and business processing happens in the same transaction — duplicate deliveries are detected by the constraint violation. CDC-based relay is preferred in production because it has millisecond latency (reads from the replication stream), doesn't poll the database, and inherently guarantees ordering within a partition. Combined with the inbox, you get at-least-once delivery with exactly-once business effects."

---

## Revision Box

- **Dual write problem**: writing to DB + broker independently leaves a failure window
- **Transactional Outbox**: write event to outbox table in same transaction as business logic
- **Relay process**: polls outbox or uses CDC (Debezium) to publish to message broker
- **CDC (Change Data Capture)**: reads database transaction log (binlog/WAL) → low latency, no polling
- Outbox guarantees: event published **if and only if** business transaction committed
- **Inbox pattern**: deduplicate events on the consumer side using unique event_id
- Combined: outbox (at-least-once publish) + inbox (exactly-once processing) = reliable messaging
- Purge outbox after confirmation; inbox entries are the audit trail

---

## Connections

The outbox + inbox combination gives us at-least-once delivery with consumer-side deduplication. But "exactly-once processing" is more nuanced than a simple duplicate check. What if the business operation itself has side effects that cannot be undone? What if the operation is retried across different service instances?

This brings us to **idempotency** — designing operations that produce the same result regardless of how many times they are executed. And the **idempotency key** — the mechanism that makes this practical at scale.

**Next: [Idempotency and Exactly-Once →](ch10-idempotency.md)**
