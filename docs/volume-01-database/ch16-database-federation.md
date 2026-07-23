# Chapter 16: Database Federation

## What is Federation

Database federation splits your monolithic database by **function** — each domain gets its own database server. Unlike sharding (which splits one table's rows across servers), federation splits entire tables/schemas into separate databases based on business domain.

```
Before (monolithic):
┌─────────────────────────────────────┐
│          Single Database            │
│  users, orders, products, payments, │
│  inventory, reviews, notifications  │
└─────────────────────────────────────┘

After (federated):
┌──────────┐  ┌──────────┐  ┌───────────┐  ┌──────────┐
│  Users   │  │  Orders  │  │  Products  │  │ Payments │
│  DB      │  │  DB      │  │  DB        │  │  DB      │
└──────────┘  └──────────┘  └───────────┘  └──────────┘
```

Federation is the database equivalent of microservice decomposition — each service owns its data.

---

## Why Federate

### Problem: The Monolithic Database Bottleneck

As an application grows, a single database becomes a bottleneck:

1. **Write contention**: all domains compete for the same write capacity
2. **Lock interference**: a long analytics query on orders blocks payments
3. **Scaling mismatch**: orders need 10× the storage of user profiles, but they share one server
4. **Operational risk**: one bad migration takes down everything
5. **Team coupling**: the payments team can't upgrade PostgreSQL without coordinating with every other team

### Federation Solves These

| Problem | Federation Solution |
|---------|-------------------|
| Write contention | Each domain has dedicated write capacity |
| Lock interference | Queries isolated to their own database |
| Scaling mismatch | Scale each database independently (right-size) |
| Operational risk | Migration in orders DB doesn't affect payments |
| Team coupling | Each team owns their database lifecycle |

---

## Federation vs Sharding vs Partitioning

These terms are often confused:

| Approach | What It Splits | How | Example |
|----------|---------------|-----|---------|
| **Federation** | Different tables to different servers | By domain/function | Users DB, Orders DB, Products DB |
| **Horizontal Sharding** | One table's rows across servers | By shard key | Orders shard 0-99, shard 100-199 |
| **Vertical Partitioning** | Columns of one table | By access pattern | Separate BLOB/TEXT columns to another table |
| **Table Partitioning** | One table's rows within one server | By range/list/hash | orders_2025, orders_2026 (same DB, different files) |

Federation and sharding are complementary. You might federate by domain first, then shard high-volume domains:

```
Step 1 — Federate:
  users_db, orders_db, products_db

Step 2 — Shard the hot domain:
  orders_db_shard_0, orders_db_shard_1, orders_db_shard_2
```

---

## Federation Architecture

### Service-Owned Databases

In a microservice architecture, federation is natural — each service owns its database:

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ User Service │    │Order Service│    │Product Svc  │
│   (Python)   │    │   (Go)      │    │  (Java)     │
└──────┬───────┘    └──────┬──────┘    └──────┬──────┘
       │                   │                   │
  ┌────▼────┐         ┌────▼────┐         ┌────▼────┐
  │PostgreSQL│        │  Aurora  │         │DynamoDB │
  │ users    │        │ orders   │         │products │
  └──────────┘        └─────────┘         └─────────┘
```

Each service:
- Chooses its own database technology (polyglot persistence)
- Manages its own schema migrations
- Scales independently
- Fails independently

### Routing Layer

Applications must know which database to query. Three approaches:

**1. Application-Level Routing (Most Common)**
```python
# Each service has its own database connection
class UserService:
    db = connect("users-db.internal:5432/users")

class OrderService:
    db = connect("orders-db.internal:5432/orders")
```

**2. Database Proxy (Vitess, ProxySQL)**
```
Application → Proxy → routes by schema/table → correct database
```

**3. API-Based Access (Microservice Pattern)**
```python
# Services don't access each other's databases directly
# They call APIs instead
async def get_order_with_user(order_id):
    order = await order_service.get(order_id)              # orders DB
    user = await user_service.get(order.user_id)           # users DB (via API)
    return {**order, "user": user}
```

**The third approach is strongly preferred** — it maintains database encapsulation and allows each team to change their schema without coordinating.

---

## Cross-Domain Queries

The biggest challenge with federation: queries that span multiple databases.

### The Problem

```sql
-- This worked with one database:
SELECT u.name, o.total, p.name AS product
FROM users u
JOIN orders o ON o.user_id = u.id
JOIN products p ON p.id = o.product_id
WHERE u.country = 'US' AND o.created_at > '2026-01-01';

-- With federation: users, orders, products are in different databases.
-- This JOIN is impossible.
```

### Solutions

**1. API Composition (Preferred for Online Queries)**
```python
async def get_us_orders_with_products():
    # Query each domain's database through its service
    us_users = await user_service.list(country="US")
    user_ids = [u.id for u in us_users]
    
    orders = await order_service.list(
        user_ids=user_ids, 
        since="2026-01-01"
    )
    product_ids = [o.product_id for o in orders]
    
    products = await product_service.list(ids=product_ids)
    product_map = {p.id: p for p in products}
    
    return [
        {**o.dict(), "product": product_map[o.product_id]}
        for o in orders
    ]
```

**2. Data Denormalization (Embed Foreign Data)**
```sql
-- Orders table stores user_name and product_name directly
CREATE TABLE orders (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    user_name VARCHAR(100),       -- denormalized from users DB
    product_id UUID NOT NULL,
    product_name VARCHAR(200),    -- denormalized from products DB
    total_cents BIGINT
);
-- Update via events: user_service publishes UserRenamed → orders_service updates
```

**3. CQRS Read Model (For Analytics/Complex Queries)**
```
Write path:
  user_service → users_db (writes)
  order_service → orders_db (writes)
  
Event stream:
  users_db → CDC → Kafka → read_model_builder
  orders_db → CDC → Kafka → read_model_builder

Read model:
  Elasticsearch/ClickHouse with denormalized data from all domains
  Supports complex cross-domain queries for analytics
```

**4. Data Lake / Warehouse (For Reporting)**
```
users_db ──┐
orders_db ──┼──→ ETL/CDC ──→ Data Warehouse (Snowflake/BigQuery/Redshift)
products_db ┘
                              ↳ Analytics team runs cross-domain queries here
```

---

## Data Consistency Across Federated Databases

With separate databases, you lose cross-domain ACID transactions.

### The Problem
```python
# This transaction spans two databases — can't use a single ACID transaction
def transfer_and_create_order(user_id, product_id, amount):
    with payments_db.transaction():
        debit_account(user_id, amount)       # payments_db
    with orders_db.transaction():
        create_order(user_id, product_id)    # orders_db
    # What if orders_db write fails after payments_db committed?
```

### Solutions (from Volume II)

**Saga Pattern**: sequence of local transactions with compensating actions
```python
# Orchestrated saga
async def create_order_saga(user_id, product_id):
    try:
        payment = await payment_service.charge(user_id, amount)  # Step 1
        order = await order_service.create(user_id, product_id)  # Step 2
        await inventory_service.reserve(product_id)              # Step 3
    except Step3Failed:
        await order_service.cancel(order.id)                     # Compensate 2
        await payment_service.refund(payment.id)                 # Compensate 1
```

**Transactional Outbox**: reliable event publishing from each database
```
orders_db: INSERT order + INSERT outbox_event (one transaction)
           → Debezium reads outbox → Kafka → downstream services
```

**Eventual Consistency**: accept that cross-domain data converges asynchronously
```
User changes name → event published → order service eventually updates denormalized user_name
Consistency window: typically < 1 second
```

---

## When to Federate

### Federate When

- **Team boundaries** align with data domains (each team owns a service + database)
- **Scaling needs differ** dramatically between domains (orders: 100K writes/sec; user profiles: 100 writes/sec)
- **Technology needs differ** (orders need relational + ACID; product catalog needs flexible schema; search needs Elasticsearch)
- **Deployment independence** is required (payments team ships daily; user team ships weekly)
- **Regulatory requirements** mandate data isolation (PII in one database, financial data in another)

### Don't Federate When

- **You're a small team** (< 10 engineers). A monolithic database is simpler.
- **Cross-domain queries are frequent and critical**. Federation makes these harder.
- **Data is tightly coupled** (every query needs users + orders + products together).
- **You don't have observability** for multiple databases. More databases = more operational burden.

### Decision Framework

```
< 10 engineers, < 1M users?          → Single database
10-50 engineers, domain boundaries?   → Federate core domains (2-5 databases)
50+ engineers, microservices?         → Full federation (one DB per service)
Single domain at extreme scale?       → Shard that domain's federated database
```

---

## Migration: Monolith to Federated

### Step 1: Identify Domain Boundaries

Map tables to domains:
```
User domain:     users, user_profiles, user_preferences
Order domain:    orders, order_items, order_status_history
Product domain:  products, categories, product_images
Payment domain:  payments, refunds, payment_methods
```

### Step 2: Strangle Pattern

Migrate one domain at a time using the strangler fig pattern:

```
Phase 1: Dual-write
  App writes to monolith DB + new domain DB
  App reads from monolith DB (source of truth)

Phase 2: Flip reads
  App writes to monolith DB + new domain DB
  App reads from new domain DB (shadow compare for safety)

Phase 3: Flip writes
  App writes to new domain DB (source of truth)
  Sync back to monolith DB (for other domains still reading)

Phase 4: Remove sync
  Other domains migrated, no more reads from monolith
  Delete tables from monolith
```

### Step 3: Replace JOINs

For every cross-domain JOIN in existing code:
1. Identify the query
2. Choose a replacement (API composition, denormalization, or CQRS)
3. Implement and verify
4. Remove the direct database access

---

## Interview Insight

**Q: When would you split a monolithic database into federated databases?**

A: When team boundaries align with data domains and teams need deployment independence. Signs: write contention between unrelated domains, different scaling needs (orders growing 10× faster than profiles), teams blocking each other on migrations, or regulatory requirements for data isolation. Start by federating the most independent domain (e.g., notifications) to build confidence, then tackle core domains.

**Q: How do you handle cross-domain queries after federation?**

A: Four approaches by use case: (1) API composition for online queries — each service returns its data, the caller assembles. (2) Denormalization for frequently-needed foreign data — store user_name in the orders table, update via events. (3) CQRS read model for complex cross-domain queries — CDC from all databases into Elasticsearch or ClickHouse. (4) Data warehouse for analytics — ETL/CDC into Snowflake/BigQuery where analysts run cross-domain queries.

---

## Key Takeaways

1. **Federation splits by domain** (users DB, orders DB); sharding splits by rows (orders shard 0, shard 1)
2. **Federation enables**: independent scaling, independent deployment, polyglot persistence, team autonomy
3. **Federation costs**: no cross-domain JOINs, no cross-domain ACID, operational complexity
4. **Cross-domain queries**: API composition (online), denormalization (embedded), CQRS (complex), data warehouse (analytics)
5. **Cross-domain consistency**: Saga pattern + transactional outbox + eventual consistency
6. **Migrate gradually**: strangler fig pattern, one domain at a time, dual-write → flip reads → flip writes
