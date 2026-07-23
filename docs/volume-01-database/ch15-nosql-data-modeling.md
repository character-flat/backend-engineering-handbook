# Chapter 15: NoSQL Databases, Normalization, and Data Modeling

---

**Volume:** I — Database Internals
**Reviewed On:** July 2026
**Primary References:**
- *Designing Data-Intensive Applications*, Chapters 2-3
- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [Apache Cassandra Documentation](https://cassandra.apache.org/doc/latest/)
- [Redis Documentation](https://redis.io/docs/) (covered in Vol III, Ch 9)
- [Neo4j Documentation](https://neo4j.com/docs/)

---

## Problem Statement

Your examination platform stores everything in MySQL. It works — until it doesn't. You need to store:

1. **Exam question metadata** — deeply nested JSON (options, sub-questions, images, hints). Relational schema becomes 8 tables with JOINs.
2. **Student session data** — temporary, schema-less, key-value lookups. MySQL overhead is unnecessary.
3. **Cheating detection** — relationships between students, IPs, answer similarity. Graph traversal across N students.
4. **Event timeline** — billions of timestamped events (clicks, views, pauses). Write-heavy, time-range queries.

Forcing all of this into a relational database is like using a hammer for screws. Different data shapes need different storage engines.

---

## Internal Mechanism

### Normalization (Relational Data Modeling)

**Normalization** organizes data to eliminate redundancy. The goal: each fact is stored exactly once.

**Normal Forms (practical summary):**

| Form | Rule | Example Violation |
|------|------|-------------------|
| **1NF** | No repeating groups; atomic values | Storing `"Math,English"` in one column |
| **2NF** | No partial dependencies on composite key | Student name stored in an exam_scores table (depends only on student_id, not full key) |
| **3NF** | No transitive dependencies | Storing department_name alongside department_id (name depends on dept, not on student) |

**Production reality:** Most systems are **3NF** with strategic **denormalization** for read performance.

### Denormalization

Intentionally adding redundancy to speed up reads:

```
  Normalized (3NF):
  students: {id, name, department_id}
  departments: {id, name, building}
  
  Query: SELECT s.name, d.name FROM students s JOIN departments d ON s.department_id = d.id
  → JOIN required every time
  
  Denormalized:
  students: {id, name, department_id, department_name}
  
  Query: SELECT name, department_name FROM students
  → No JOIN. Faster. But department_name must be updated in two places.
```

**When to denormalize:**
- Read-heavy workloads (100:1 read:write ratio)
- Queries always need the same joined data
- JOIN cost is measurable in production

**When NOT to denormalize:**
- Write-heavy workloads (redundant updates are expensive)
- Data consistency is critical (two copies can diverge)
- Early in development (premature denormalization is tech debt)

### SQL vs NoSQL Decision Framework

| Factor | SQL (Relational) | NoSQL |
|--------|-----------------|-------|
| **Schema** | Fixed, enforced | Flexible, dynamic |
| **Relationships** | JOINs, foreign keys | Application-level joins or embedded |
| **Transactions** | ACID | Usually BASE (eventual consistency) |
| **Scaling** | Vertical (primarily) | Horizontal (built for it) |
| **Query language** | SQL (standardized) | Varies per database |
| **Best for** | Structured data, complex queries, transactions | Semi-structured, high write throughput, flexible schema |

**Decision guide:**

```
  Need ACID transactions?              → SQL (PostgreSQL, MySQL)
  Need complex JOINs?                  → SQL
  Schema changes frequently?           → Document DB (MongoDB)
  Simple key-value lookups at scale?    → Key-Value (Redis, DynamoDB)
  Relationship-heavy queries?           → Graph DB (Neo4j)
  Time-series data at massive scale?    → Time-Series DB (InfluxDB, TimescaleDB)
  Wide-column, write-heavy?             → Cassandra, ScyllaDB
```

### NoSQL Database Types

**1. Document Store (MongoDB, CouchDB, Amazon DocumentDB)**

Stores JSON/BSON documents. Each document can have a different structure. Good for content management, catalogs, user profiles.

```json
// MongoDB document — no fixed schema
{
  "_id": "exam_1042",
  "title": "Data Structures Final",
  "questions": [
    {
      "id": 1,
      "text": "What is a B+ Tree?",
      "type": "multiple_choice",
      "options": ["A", "B", "C", "D"],
      "correct": "A",
      "marks": 5,
      "hints": ["Think about disk I/O", "Related to databases"]
    }
  ],
  "metadata": {
    "created_by": "prof_42",
    "difficulty": "hard",
    "tags": ["trees", "databases", "indexing"]
  }
}
```

**When to use:** Nested/hierarchical data, evolving schemas, content management, catalogs.
**When NOT to use:** Need cross-document transactions (improving in MongoDB 4.0+), many-to-many relationships, heavy JOINs.

**2. Key-Value Store (Redis, DynamoDB, Memcached)**

Simplest model: key → value. O(1) lookups. Covered extensively in [Volume III, Chapter 9](../volume-03-caching/ch09-redis-cluster.md).

```
  SET "session:user_7891" '{"exam_id": 1042, "current_question": 5, "started_at": "..."}'
  GET "session:user_7891"  → returns the JSON blob
```

**When to use:** Caching, session storage, leaderboards, rate limiting, real-time data.
**When NOT to use:** Complex queries, relationships, data that needs secondary indexes.

**3. Wide-Column Store (Cassandra, ScyllaDB, HBase)**

Data stored in column families. Optimized for write-heavy workloads and time-series data. Distributed by design.

```
  Cassandra: 
  Row key: student_7891
  Column family: exam_events
  
  | timestamp           | event_type | exam_id | data                |
  |---------------------|-----------|---------|---------------------|
  | 2026-07-23T14:30:00 | answer    | 1042    | {"q":1, "opt":"C"}  |
  | 2026-07-23T14:30:05 | navigate  | 1042    | {"from":1, "to":2}  |
  | 2026-07-23T14:30:12 | answer    | 1042    | {"q":2, "opt":"A"}  |
```

**When to use:** Time-series data, IoT events, write-heavy workloads, data that's naturally partitioned.
**When NOT to use:** Need ACID transactions, complex queries, frequent schema changes.

**4. Graph Database (Neo4j, Amazon Neptune, ArangoDB)**

Nodes and edges. Optimized for traversing relationships.

```
  (Student:7891)-[:SUBMITTED]->(Exam:1042)
  (Student:7891)-[:SAME_IP_AS]->(Student:4521)
  (Student:4521)-[:SIMILAR_ANSWERS]->(Student:7891)
  
  Query: "Find all students connected to student 7891 by shared IP 
          AND similar answers within 2 hops"
  
  In SQL: multiple self-joins, N+1 queries, extremely slow
  In Neo4j: MATCH path = (s1)-[:SAME_IP_AS|SIMILAR_ANSWERS*1..2]-(s2) 
            WHERE s1.id = 7891 RETURN s2
            → milliseconds, regardless of data size
```

**When to use:** Social networks, fraud detection, recommendation engines, knowledge graphs.
**When NOT to use:** Simple CRUD, data without meaningful relationships, high write throughput.

**5. Time-Series Database (InfluxDB, TimescaleDB, QuestDB)**

Optimized for timestamped data: metrics, IoT sensors, financial ticks.

```sql
  -- TimescaleDB (PostgreSQL extension)
  SELECT time_bucket('1 minute', timestamp) AS minute,
         avg(cpu_usage), max(memory_usage)
  FROM server_metrics
  WHERE timestamp > NOW() - INTERVAL '1 hour'
  GROUP BY minute
  ORDER BY minute;
```

**When to use:** Monitoring metrics, IoT sensor data, financial data, event tracking.
**When NOT to use:** General-purpose CRUD, data without a timestamp dimension.

### Polyglot Persistence

Production systems use **multiple databases** for different workloads:

```
  Examination Platform:
  
  PostgreSQL    → Exam config, student records, grades (relational, ACID)
  MongoDB       → Question bank (nested documents, flexible schema)
  Redis         → Session state, caching, leaderboards (key-value, speed)
  Cassandra     → Event tracking, audit logs (time-series, write-heavy)
  Neo4j         → Cheating detection (graph relationships)
  Elasticsearch → Full-text search across questions and answers
  
  Each database does what it does best. No single database is optimal for everything.
```

---

## Production Example

**Exam Question Bank: SQL vs Document**

In SQL (normalized):
```
  questions (id, text, type, marks)
  question_options (id, question_id, label, text, is_correct)
  question_hints (id, question_id, hint_text, order)
  question_images (id, question_id, url, caption)
  question_tags (question_id, tag_id)
  tags (id, name)
  question_subquestions (id, parent_question_id, text, marks)
  subquestion_options (id, subquestion_id, label, text, is_correct)
  
  → 8 tables, 7 JOINs to load one question. Schema change = migration.
```

In MongoDB (document):
```json
  {
    "_id": "q_42",
    "text": "Explain B+ Trees",
    "type": "composite",
    "marks": 15,
    "options": [...],
    "hints": [...],
    "images": [...],
    "tags": ["trees", "indexing"],
    "subquestions": [
      {"text": "Part A...", "marks": 5, "options": [...]},
      {"text": "Part B...", "marks": 10, "options": [...]}
    ]
  }
  → 1 document, 1 read. Adding a field = just add it (no migration).
```

---

## Common Mistakes

**Mistake 1: "NoSQL means no schema."**

NoSQL means no *enforced* schema. Your application still has an implicit schema. If you store documents with no consistency, you'll have a debugging nightmare. Use schema validation (MongoDB schema validation, Avro for Kafka).

**Mistake 2: Choosing NoSQL to avoid learning SQL.**

SQL is the most powerful query language ever created. If your data is relational, use SQL. Most production data IS relational. NoSQL is for specific workloads, not a SQL replacement.

**Mistake 3: Using MongoDB for everything.**

"MongoDB is web-scale" became a meme for a reason. MongoDB is excellent for document data but poor for highly relational data, complex transactions, or analytics. Use the right tool.

**Mistake 4: Denormalizing too early.**

Denormalization is an optimization. Optimize after you have evidence (slow queries, measured JOIN cost), not before. Premature denormalization creates consistency bugs.

---

## Interview Translation

**Question: "SQL or NoSQL — how do you decide?"**

**Principal answer:** "It's not SQL vs NoSQL — it's about matching the data model to the access pattern. Relational data with complex JOINs and transactions → SQL (PostgreSQL). Document data with nested structures and flexible schema → MongoDB. Key-value lookups at extreme speed → Redis/DynamoDB. Time-series at write-heavy scale → Cassandra/TimescaleDB. Graph traversal → Neo4j. Most production systems use polyglot persistence — multiple databases, each optimized for its workload. The decision factors are: data structure (tabular vs nested vs graph), consistency requirements (ACID vs BASE), read/write ratio, scale requirements, and query complexity. I start with PostgreSQL for the core domain model and add specialized stores as specific workloads demand them."

---

## Revision Box

- **Normalization** (1NF→3NF): eliminate redundancy, each fact stored once
- **Denormalization**: add redundancy for read performance; only when measured, not premature
- **SQL**: structured data, JOINs, ACID transactions, complex queries
- **Document DB** (MongoDB): nested/hierarchical data, flexible schema, content management
- **Key-Value** (Redis, DynamoDB): O(1) lookups, caching, sessions, leaderboards
- **Wide-Column** (Cassandra): write-heavy, time-series, distributed by design
- **Graph DB** (Neo4j): relationship-heavy queries, fraud detection, social networks
- **Time-Series** (InfluxDB, TimescaleDB): timestamped data, metrics, IoT
- **Polyglot persistence**: use multiple databases, each for its optimal workload
- Start with PostgreSQL; add specialized stores as specific workloads demand them

---

## Connections

This chapter introduces non-relational alternatives. The next chapters cover database federation (Ch 16) and MongoDB internals (Ch 17) to complete Volume I.

Volume II applies these storage concepts to distributed systems — where data lives on multiple machines and consistency becomes a spectrum.

**Next Volume: [Distributed Systems →](../volume-02-distributed/README.md)**
