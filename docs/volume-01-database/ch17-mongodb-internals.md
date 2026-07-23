# Chapter 17: MongoDB Internals and Production Patterns

## Why MongoDB Matters

MongoDB is the most widely used document database, with over 46,000 companies in production. If you work in backend engineering, you will encounter MongoDB — either as a primary data store or alongside PostgreSQL in a polyglot architecture. Interviewers at companies using MongoDB (Uber, Coinbase, eBay, Forbes, Lyft) expect you to understand not just the API, but the internals that determine performance.

This chapter covers MongoDB from the storage engine up to production deployment patterns.

---

## Storage Engine: WiredTiger

Since MongoDB 3.2, **WiredTiger** is the default storage engine. Understanding it explains MongoDB's performance characteristics.

### Document Storage

MongoDB stores documents as **BSON** (Binary JSON) — a binary-encoded serialization of JSON-like documents. BSON adds types not available in JSON (dates, binary data, ObjectId, Decimal128) and is designed for fast traversal.

```
JSON (text, must parse):     {"name": "Alice", "age": 30}
BSON (binary, fast access):  \x27\x00\x00\x00\x02name\x00\x06\x00\x00\x00Alice\x00\x10age\x00\x1e\x00\x00\x00\x00
```

**Maximum document size: 16 MB.** For larger data, use GridFS (chunks documents into 255 KB pieces).

### B-Tree Indexes (Not B+ Tree)

Unlike InnoDB's B+ Trees, WiredTiger uses **B-Trees** where both internal nodes and leaf nodes can store data. MongoDB indexes are B-Tree structures on specified fields.

```
Default index: _id (every collection has one)
Compound index: db.orders.createIndex({user_id: 1, created_at: -1})
```

**Key difference from MySQL:** MongoDB has no concept of a "clustered index." Documents are stored in the order they're written, not sorted by `_id`. The `_id` index is a separate structure that points to document locations.

### Write-Ahead Log (Journal)

WiredTiger uses a **write-ahead journal** for durability, similar to InnoDB's redo log:

1. Write operation arrives
2. Data modified in WiredTiger's in-memory cache
3. Operation recorded in the journal (WAL)
4. Journal fsynced to disk every 100ms (configurable via `storage.journal.commitIntervalMs`)
5. Data files (checkpoints) written every 60 seconds

**Crash recovery:** Replay journal entries since last checkpoint. Same principle as InnoDB's redo log (Chapter 11).

### Compression

WiredTiger compresses data on disk:

| Target | Default Compression | Ratio |
|--------|-------------------|-------|
| Collection data | Snappy | ~2-4× |
| Indexes | Prefix compression | ~1.5-2× |
| Journal | Snappy | ~2-3× |

You can switch to **zstd** (better ratio, more CPU) or **zlib** for cold data.

### WiredTiger Cache

WiredTiger maintains an **internal cache** (separate from the OS filesystem cache):

```
Default size: max(256 MB, 50% of (RAM - 1 GB))

Example: 16 GB RAM → WiredTiger cache = 50% of (16 - 1) = 7.5 GB
```

**Eviction:** When cache usage reaches the eviction threshold (~80%), background threads evict clean pages. Dirty pages are written to disk first. If eviction can't keep up, application threads stall (similar to InnoDB's adaptive flushing).

**Production tip:** Monitor `wiredTiger.cache.bytes currently in the cache` vs `wiredTiger.cache.maximum bytes configured`. If the ratio is consistently >95%, your working set doesn't fit in memory.

---

## Data Modeling Patterns

### Embedding vs Referencing

The fundamental MongoDB modeling decision: embed related data or reference it.

**Embed (denormalize):**
```json
{
  "_id": "order_123",
  "customer": {
    "name": "Alice",
    "email": "alice@example.com"
  },
  "items": [
    {"product": "Widget", "qty": 2, "price_cents": 1999},
    {"product": "Gadget", "qty": 1, "price_cents": 4999}
  ]
}
```

**Reference (normalize):**
```json
// orders collection
{"_id": "order_123", "customer_id": "user_456", "item_ids": ["item_1", "item_2"]}

// users collection  
{"_id": "user_456", "name": "Alice", "email": "alice@example.com"}
```

**Decision framework:**

| Factor | Embed | Reference |
|--------|-------|-----------|
| Read together? | Always → embed | Sometimes → reference |
| Data size | Small/bounded → embed | Large/unbounded → reference |
| Update frequency | Rarely changes → embed | Changes often → reference |
| Relationship | 1:1 or 1:few → embed | 1:many or many:many → reference |
| Document size | Under 16 MB → embed | Could exceed 16 MB → reference |

### The Extended Reference Pattern

Store a copy of frequently-accessed fields from a referenced document:

```json
{
  "_id": "order_123",
  "customer_id": "user_456",
  "customer_name": "Alice",        // denormalized copy
  "customer_email": "alice@example.com",  // denormalized copy
  "items": [...]
}
```

This avoids a JOIN (lookup) for common queries while keeping the canonical data in the users collection. Update the denormalized copy via Change Streams or application logic when the source changes.

### The Bucket Pattern (Time-Series)

Instead of one document per event (millions of small documents), bucket events:

```json
{
  "_id": "sensor_42_2026-07-23T14",
  "sensor_id": "sensor_42",
  "start": "2026-07-23T14:00:00Z",
  "end": "2026-07-23T14:59:59Z",
  "count": 120,
  "readings": [
    {"ts": "2026-07-23T14:00:00Z", "temp": 22.5, "humidity": 45},
    {"ts": "2026-07-23T14:00:30Z", "temp": 22.6, "humidity": 44},
    // ... 118 more readings
  ]
}
```

**Benefits:** Reduces index size (1 entry per bucket vs 1 per event), reduces document count, improves query performance for time-range queries.

### The Outlier Pattern

Most documents are small, but a few are huge (e.g., a celebrity with 10M followers). Handle outliers separately:

```json
// Normal user (fits in one document)
{"_id": "user_123", "followers": ["user_1", "user_2", ..., "user_500"]}

// Celebrity (overflow document)
{"_id": "user_celebrity", "followers": ["user_1", ..., "user_1000"], "has_overflow": true}
{"_id": "user_celebrity_overflow_1", "ref": "user_celebrity", "followers": ["user_1001", ...]}
```

---

## Aggregation Pipeline

MongoDB's aggregation pipeline is its equivalent of SQL's GROUP BY, JOIN, and window functions. Operations flow through stages:

```javascript
db.orders.aggregate([
  // Stage 1: Filter
  { $match: { status: "completed", created_at: { $gte: ISODate("2026-01-01") } } },
  
  // Stage 2: Join with products collection
  { $lookup: {
      from: "products",
      localField: "product_id",
      foreignField: "_id",
      as: "product"
  }},
  { $unwind: "$product" },
  
  // Stage 3: Group by category
  { $group: {
      _id: "$product.category",
      total_revenue: { $sum: "$total_cents" },
      order_count: { $sum: 1 },
      avg_order_value: { $avg: "$total_cents" }
  }},
  
  // Stage 4: Sort by revenue
  { $sort: { total_revenue: -1 } },
  
  // Stage 5: Top 10
  { $limit: 10 }
])
```

**Performance rules:**
- **$match and $sort first** — uses indexes, reduces data flowing through pipeline
- **$project early** — drop fields you don't need to reduce memory usage
- Aggregation pipeline has a **100 MB memory limit per stage** (use `allowDiskUse: true` for large aggregations)
- `$lookup` (JOIN) is expensive — if you're doing many lookups, consider embedding

---

## Indexing Deep Dive

### Index Types

```javascript
// Single field
db.users.createIndex({ email: 1 })

// Compound (multi-field) — order matters (leftmost prefix rule, like MySQL)
db.orders.createIndex({ user_id: 1, created_at: -1 })

// Multikey (array fields) — automatically indexes each array element
db.posts.createIndex({ tags: 1 })
// Query: db.posts.find({ tags: "mongodb" }) → uses multikey index

// Text index (full-text search)
db.articles.createIndex({ title: "text", body: "text" })

// Geospatial (2dsphere)
db.locations.createIndex({ coordinates: "2dsphere" })

// TTL (auto-delete expired documents)
db.sessions.createIndex({ created_at: 1 }, { expireAfterSeconds: 3600 })

// Partial index (only index documents matching a filter)
db.orders.createIndex(
  { created_at: -1 },
  { partialFilterExpression: { status: "active" } }
)

// Unique index
db.users.createIndex({ email: 1 }, { unique: true })
```

### The ESR Rule (Equality, Sort, Range)

MongoDB's index optimization rule, equivalent to MySQL's "Equality → Range → Covering":

```
Query: db.orders.find({ status: "active", created_at: { $gte: "2026-01-01" } }).sort({ total: -1 })

Index: { status: 1, total: -1, created_at: 1 }
         ────────    ─────────   ──────────
         Equality     Sort        Range

E first: equality fields (exact match)
S second: sort fields (avoids in-memory sort)
R last: range fields (filters remaining documents)
```

### explain() — MongoDB's EXPLAIN

```javascript
db.orders.find({ user_id: "u_123" }).explain("executionStats")

// Key fields to check:
// - queryPlanner.winningPlan.stage: "IXSCAN" (good) vs "COLLSCAN" (bad — full scan)
// - executionStats.nReturned vs totalDocsExamined: ratio should be close to 1
// - executionStats.executionTimeMillis: total query time
```

**Red flags:**
- `COLLSCAN` → no index used, scanning every document
- `totalDocsExamined >> nReturned` → index exists but isn't selective enough
- `SORT` stage in plan → in-memory sort (index doesn't cover sort order)

---

## Replica Sets

MongoDB uses **replica sets** for high availability — a concept similar to MySQL replication but with automatic failover.

### Architecture

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   Primary    │─────→│  Secondary   │─────→│  Secondary   │
│ (reads+writes│      │ (reads only) │      │ (reads only) │
│  oplog)      │      │ (copies oplog│      │ (copies oplog│
└─────────────┘      └─────────────┘      └─────────────┘
        ↑                    │                    │
        └─── election ───────┴────────────────────┘
```

### Oplog (Operation Log)

The **oplog** is MongoDB's equivalent of MySQL's binary log — a capped collection that records every write operation:

```json
{
  "ts": Timestamp(1690123456, 1),
  "op": "i",                    // i=insert, u=update, d=delete
  "ns": "mydb.orders",          // namespace
  "o": { "_id": "order_123", "total": 4999 }  // document
}
```

Secondaries tail the primary's oplog and replay operations. **Oplog window** = time span the oplog covers. If a secondary falls behind beyond the oplog window, it needs a full resync.

**Production tip:** Size the oplog for 24-72 hours of writes. Monitor `rs.printReplicationInfo()` to check oplog window.

### Automatic Failover

1. Primary becomes unreachable (heartbeat timeout: 10 seconds)
2. Secondaries call an election (Raft-like protocol, since MongoDB 3.2)
3. Eligible secondary with most recent oplog entry wins
4. New primary starts accepting writes (~10-30 seconds total failover time)
5. Application drivers automatically discover the new primary

### Read Preferences

```javascript
// Read from primary only (default — strong consistency)
db.orders.find().readPref("primary")

// Read from secondary (eventual consistency, reduces primary load)
db.orders.find().readPref("secondary")

// Nearest (lowest latency — useful for multi-region)
db.orders.find().readPref("nearest")

// Primary preferred (fall back to secondary if primary unavailable)
db.orders.find().readPref("primaryPreferred")
```

### Write Concerns

```javascript
// Acknowledged by primary only (default)
db.orders.insertOne(doc, { writeConcern: { w: 1 } })

// Acknowledged by majority of replica set (durable)
db.orders.insertOne(doc, { writeConcern: { w: "majority" } })

// Acknowledged + journaled on majority (strongest durability)
db.orders.insertOne(doc, { writeConcern: { w: "majority", j: true } })
```

**Production rule:** Use `w: "majority"` for important data. `w: 1` risks data loss if primary crashes before replicating.

---

## Sharding

MongoDB's built-in horizontal scaling distributes data across multiple replica sets (shards).

### Architecture

```
                    ┌─────────────┐
                    │   mongos     │  ← Query router
                    │  (stateless) │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────▼─────┐ ┌───▼──────┐ ┌───▼──────┐
        │  Shard A   │ │ Shard B   │ │ Shard C   │
        │ (replica   │ │ (replica  │ │ (replica  │
        │   set)     │ │   set)    │ │   set)    │
        └───────────┘ └──────────┘ └──────────┘
              │            │            │
        ┌─────▼─────┐ ┌───▼──────┐ ┌───▼──────┐
        │  Config    │ │  Config  │ │  Config  │
        │  Server    │ │  Server  │ │  Server  │
        │ (metadata) │ │          │ │          │
        └───────────┘ └──────────┘ └──────────┘
```

**Components:**
- **mongos:** Stateless query routers. Deploy multiple for HA.
- **Shards:** Each shard is a replica set holding a subset of data.
- **Config servers:** Store metadata — which chunks live on which shard.

### Shard Key Selection

The shard key determines data distribution. It's the **most important decision** in a sharded MongoDB cluster.

```javascript
// Shard by user_id — good for user-scoped queries
sh.shardCollection("mydb.orders", { user_id: "hashed" })

// Shard by compound key — good for time-range + user queries
sh.shardCollection("mydb.events", { user_id: 1, timestamp: 1 })
```

| Shard Key Strategy | Pros | Cons |
|-------------------|------|------|
| **Hashed** (`{field: "hashed"}`) | Even distribution, no hotspots | No range queries on shard key |
| **Ranged** (`{field: 1}`) | Efficient range queries | Risk of hotspots (monotonic keys) |
| **Compound** (`{a: 1, b: 1}`) | Targeted queries on prefix | More complex planning |

**Anti-patterns:**
- **Monotonically increasing shard key** (e.g., `_id`, `timestamp`) → all writes go to one shard (hot shard)
- **Low cardinality shard key** (e.g., `status` with 3 values) → data can't be distributed evenly
- **Shard key not in queries** → every query becomes a scatter-gather across all shards

### Chunks and Balancing

Data is divided into **chunks** (default 128 MB each). The **balancer** migrates chunks between shards to maintain even distribution.

```
Shard A: [chunk1, chunk2, chunk3, chunk4, chunk5]  → 5 chunks
Shard B: [chunk6, chunk7]                          → 2 chunks

Balancer migrates chunk4 and chunk5 to Shard B:
Shard A: [chunk1, chunk2, chunk3]                  → 3 chunks
Shard B: [chunk6, chunk7, chunk4, chunk5]          → 4 chunks
```

---

## Transactions

Since MongoDB 4.0, **multi-document ACID transactions** are supported across replica sets (and since 4.2, across shards).

```javascript
const session = client.startSession();
session.startTransaction({
  readConcern: { level: "snapshot" },
  writeConcern: { w: "majority" }
});

try {
  await db.accounts.updateOne(
    { _id: "account_A" },
    { $inc: { balance: -100 } },
    { session }
  );
  await db.accounts.updateOne(
    { _id: "account_B" },
    { $inc: { balance: 100 } },
    { session }
  );
  await session.commitTransaction();
} catch (error) {
  await session.abortTransaction();
} finally {
  session.endSession();
}
```

**Caveats:**
- Transactions have a **60-second time limit** (default)
- Performance overhead: ~5-10% for transactional writes
- Cross-shard transactions are expensive — design schema to minimize them
- **If you need transactions on every write, PostgreSQL is probably a better choice**

---

## Change Streams

MongoDB's real-time event notification mechanism — equivalent to PostgreSQL's logical replication or Debezium CDC:

```javascript
const pipeline = [
  { $match: { operationType: { $in: ["insert", "update"] } } },
  { $match: { "fullDocument.status": "completed" } }
];

const changeStream = db.orders.watch(pipeline, { fullDocument: "updateLookup" });

changeStream.on("change", (event) => {
  console.log("Order completed:", event.fullDocument);
  // Publish to Kafka, update cache, trigger notification, etc.
});
```

**Use cases:**
- Sync data to Elasticsearch for search
- Invalidate cache when documents change
- Trigger downstream workflows (event-driven architecture)
- Real-time dashboards

---

## Production Configuration

### Essential Settings

```yaml
# mongod.conf
storage:
  dbPath: /data/db
  wiredTiger:
    engineConfig:
      cacheSizeGB: 8            # 50% of (RAM - 1GB) for dedicated servers
    collectionConfig:
      blockCompressor: snappy   # or zstd for better ratio
  journal:
    enabled: true               # NEVER disable in production

replication:
  replSetName: rs0
  oplogSizeMB: 10240           # 10 GB — size for 24-72 hours of writes

net:
  port: 27017
  tls:
    mode: requireTLS            # Always encrypt in transit
    certificateKeyFile: /etc/ssl/mongodb.pem

security:
  authorization: enabled        # ALWAYS enable auth in production
```

### Monitoring

Key metrics to watch:

| Metric | What It Means | Alert Threshold |
|--------|--------------|-----------------|
| `opcounters` | Operations per second (insert/query/update/delete) | Baseline deviation |
| `connections.current` | Active connections | >80% of `maxIncomingConnections` |
| `wiredTiger.cache.bytes currently in the cache` | Working set in memory | >95% of cache size |
| `repl.lag` | Secondary replication lag | >10 seconds |
| `globalLock.currentQueue.total` | Queued operations | >0 sustained |
| `mem.resident` | Resident memory | Approaching system RAM |

### Connection Pooling

MongoDB drivers maintain connection pools. Configure properly:

```python
# Python (PyMongo)
client = MongoClient(
    "mongodb://host1,host2,host3/?replicaSet=rs0",
    maxPoolSize=100,        # Max connections per server
    minPoolSize=10,         # Keep warm connections
    maxIdleTimeMS=30000,    # Close idle connections after 30s
    serverSelectionTimeoutMS=5000,  # Fail fast if no server available
    retryWrites=True,       # Auto-retry transient write failures
    retryReads=True,        # Auto-retry transient read failures
    w="majority"            # Default write concern
)
```

---

## MongoDB vs PostgreSQL Decision Guide

| Criteria | Choose MongoDB | Choose PostgreSQL |
|----------|---------------|-------------------|
| Data shape | Nested, hierarchical, variable schema | Tabular, relational, fixed schema |
| Query patterns | Document-level CRUD, simple lookups | Complex JOINs, aggregations, window functions |
| Transactions | Occasional, document-scoped | Frequent, multi-table |
| Schema evolution | Frequent changes, different doc shapes | Stable schema, migration-managed |
| Scaling | Write-heavy, horizontal sharding built-in | Read-heavy, vertical + read replicas |
| Full-text search | Basic (text indexes) | Basic (tsvector), or add Elasticsearch |
| Geospatial | Good (2dsphere indexes) | Good (PostGIS extension) |
| Ecosystem maturity | Excellent for Node.js/Python | Excellent everywhere |

**Rule of thumb:** Start with PostgreSQL unless your data is naturally document-shaped (nested JSON, variable schema, content management). Both are production-grade.

---

## Interview Insight

**Q: When would you choose MongoDB over PostgreSQL?**

A: When the data is naturally hierarchical (nested documents), the schema evolves frequently, and you don't need cross-document JOINs. Examples: content management systems, product catalogs with varying attributes, IoT device configurations. MongoDB also has built-in sharding, which is simpler than setting up PostgreSQL sharding with Citus. But if I need complex transactions, JOINs, or strict schema enforcement, PostgreSQL is the better choice.

**Q: How does MongoDB handle replication and failover?**

A: MongoDB uses replica sets — a primary and two or more secondaries. The primary handles all writes and replicates via the oplog (operation log). If the primary goes down, secondaries hold an automatic election (Raft-like protocol) and a new primary is elected within 10-30 seconds. Drivers automatically discover the new primary. For durability, use `w: "majority"` write concern to ensure writes are replicated before acknowledging.

**Q: What's the most common MongoDB sharding mistake?**

A: Using a monotonically increasing shard key like `_id` (ObjectId) or `timestamp`. Since ObjectIds are roughly time-ordered, all new writes go to the shard owning the highest range — creating a hot shard. Fix: use a hashed shard key (`{_id: "hashed"}`) for even distribution, or use a compound shard key that starts with a high-cardinality field that's frequently queried.

---

## Key Takeaways

1. **WiredTiger** is MongoDB's storage engine — B-Tree indexes, journal (WAL), Snappy compression, internal cache (50% of RAM)
2. **Embed for 1:1/1:few** relationships read together; **reference for 1:many/many:many** or independently updated data
3. **ESR rule** for indexes: Equality → Sort → Range (like MySQL's composite index strategy)
4. **Replica sets** provide HA with automatic failover (~10-30s). Use `w: "majority"` for durability
5. **Shard key selection is critical** — avoid monotonic keys, ensure high cardinality, include fields from common queries
6. **Multi-document transactions** work (since 4.0) but have overhead — design schema to minimize cross-document transactions
7. **Change Streams** enable event-driven patterns (CDC) without external tools like Debezium
8. **Start with PostgreSQL** unless your data is naturally document-shaped; MongoDB excels at nested/hierarchical data with variable schemas
