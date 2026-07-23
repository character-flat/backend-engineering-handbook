# Chapter 2: AWS Database Services

---

**Volume:** X — AWS & Cloud Infrastructure
**Reviewed On:** July 2026

---

## Decision Tree

```
  Need a database?
  │
  ├── Relational (SQL, ACID, JOINs)?
  │   ├── Standard MySQL/PostgreSQL → Amazon RDS
  │   └── High performance, auto-scaling → Amazon Aurora
  │
  ├── Key-value, document, <10ms latency?
  │   └── Amazon DynamoDB (serverless, auto-scales)
  │
  ├── In-memory cache/session store?
  │   ├── Redis-compatible → Amazon ElastiCache (Redis) or MemoryDB
  │   └── Memcached-compatible → Amazon ElastiCache (Memcached)
  │
  ├── Document (MongoDB-compatible)?
  │   └── Amazon DocumentDB
  │
  ├── Graph (relationships)?
  │   └── Amazon Neptune
  │
  ├── Time-series (IoT, metrics)?
  │   └── Amazon Timestream
  │
  ├── Wide-column (Cassandra-compatible)?
  │   └── Amazon Keyspaces
  │
  └── Search (full-text, analytics)?
      └── Amazon OpenSearch Service (Elasticsearch)
```

## Handbook Mapping

| Handbook Concept | AWS Service | Notes |
|-----------------|-------------|-------|
| MySQL/PostgreSQL (Vol I) | **RDS** / **Aurora** | Aurora = 5× MySQL throughput, auto-scaling storage |
| Read replicas (Vol I Ch 14) | RDS Read Replicas | Up to 15 replicas (Aurora), 5 (RDS MySQL) |
| Redis cache (Vol III) | **ElastiCache (Redis)** | Cluster mode, auto-failover |
| Redis as primary (durable) | **MemoryDB** | Redis-compatible, durable (multi-AZ replication) |
| DynamoDB (Vol I Ch 15, NoSQL) | **DynamoDB** | Serverless, single-digit ms, auto-scales. Pay per read/write. |
| MongoDB (Vol I Ch 15) | **DocumentDB** | MongoDB 5.0/6.0 compatible. Managed. |
| Sharding (Vol VI Ch 4) | **DynamoDB** (auto-partitioned), **Aurora** (writer endpoints) | DynamoDB shards automatically. Aurora uses a distributed storage layer. |

## RDS vs Aurora

| | RDS | Aurora |
|---|-----|--------|
| Engines | MySQL, PostgreSQL, MariaDB, Oracle, SQL Server | MySQL-compatible, PostgreSQL-compatible |
| Storage | EBS (you manage) | Distributed, auto-scaling (up to 128TB) |
| Replication | Async, 5 read replicas max | 6-way replication across 3 AZs, 15 replicas |
| Failover | ~60-120s | ~30s (Aurora) |
| Performance | Standard | ~5× MySQL, ~3× PostgreSQL |
| Cost | Lower baseline | ~20% more than RDS, but better perf/$ |
| **Use when** | Standard workload, specific engine needed | High performance, auto-scaling, MySQL/PostgreSQL |

## DynamoDB Key Concepts

```
  Table: "exam_responses"
  Partition key: exam_id (determines shard/partition)
  Sort key: student_id (ordering within partition)
  
  Read Capacity: On-demand (auto-scale) or Provisioned (cheaper, predictable)
  Write Capacity: Same options
  
  DAX (DynamoDB Accelerator): in-memory cache in front of DynamoDB (~microsecond reads)
  Global Tables: multi-region, active-active replication
  Streams: CDC (change data capture) → trigger Lambda or push to Kinesis
  
  Consistency: Eventually consistent (default, 2× cheaper reads) or Strongly consistent
```

---

## Revision Box

- **RDS**: managed relational DB. MySQL, PostgreSQL, etc. You choose instance type, manage storage.
- **Aurora**: AWS-optimized MySQL/PostgreSQL. 5× throughput, auto-scaling storage, 15 replicas, ~30s failover.
- **DynamoDB**: serverless NoSQL. Auto-scales, single-digit ms, pay per operation. Partition key critical.
- **ElastiCache (Redis)**: managed Redis. For caching (Vol III). Cluster mode for sharding.
- **MemoryDB**: Redis-compatible but durable (multi-AZ). Use when Redis is primary data store.
- **DocumentDB**: managed MongoDB-compatible. For document workloads.
- Choose Aurora over RDS for MySQL/PostgreSQL unless cost-constrained.
- DynamoDB for predictable, high-scale key-value/document. RDS/Aurora for relational.
