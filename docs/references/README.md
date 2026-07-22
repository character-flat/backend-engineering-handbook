# References

Authoritative sources cited throughout the Backend Engineering Handbook, ordered by priority.

---

## Official Documentation

### MySQL
- [MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/) — LTS version, primary reference for InnoDB internals
- [MySQL 9.7 Reference Manual](https://dev.mysql.com/doc/refman/9.7/en/) — Innovation track
- [MySQL 8.4 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/) — Version history and changes
- [InnoDB Storage Engine](https://dev.mysql.com/doc/refman/8.4/en/innodb-storage-engine.html)
- [MySQL Optimization](https://dev.mysql.com/doc/refman/8.4/en/optimization.html)
- [MySQL Replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html)

### PostgreSQL
- [PostgreSQL 18 Documentation](https://www.postgresql.org/docs/18/) — Current stable
- [PostgreSQL Indexes](https://www.postgresql.org/docs/18/indexes.html)
- [PostgreSQL MVCC](https://www.postgresql.org/docs/18/mvcc.html)
- [PostgreSQL WAL](https://www.postgresql.org/docs/18/wal.html)
- [PostgreSQL Streaming Replication](https://www.postgresql.org/docs/18/warm-standby.html)

---

## Books

- Petrov, A. (2019). *Database Internals: A Deep Dive into How Distributed Data Systems Work.* O'Reilly Media.
- Schwartz, B., Zaitsev, P., & Tkachenko, V. (2022). *High Performance MySQL*, 4th Edition. O'Reilly Media.
- Kleppmann, M. (2017). *Designing Data-Intensive Applications.* O'Reilly Media.
- Beyer, B., Jones, C., Petoff, J., & Murphy, N.R. (2016). *Site Reliability Engineering.* O'Reilly Media.
- Burns, B. (2018). *Designing Distributed Systems.* O'Reilly Media.
- Winand, M. *Use The Index, Luke.* Available at: https://use-the-index-luke.com/

---

## Papers and RFCs

- Mohan, C., Haderle, D., Lindsay, B., Pirahesh, H., & Schwarz, P. (1992). "ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging." *ACM Transactions on Database Systems.*
- Comer, D. (1979). "The Ubiquitous B-Tree." *ACM Computing Surveys.*
- Ongaro, D. & Ousterhout, J. (2014). "In Search of an Understandable Consensus Algorithm (Raft)." *USENIX ATC.*
- Lamport, L. (1998). "The Part-Time Parliament (Paxos)." *ACM Transactions on Computer Systems.*
- RFC 9562 (2024). "Universally Unique IDentifiers (UUIDs)." — Defines UUIDv7.

---

## Version Tracking

| Technology | LTS/Stable | Latest | Common in Production | As Of |
|------------|-----------|--------|---------------------|-------|
| MySQL | 8.4 LTS | 8.4.10 | 8.0.x, 8.4.x | July 2026 |
| MySQL Innovation | 9.7 | 9.7.1 | Rare | July 2026 |
| PostgreSQL | 18 | 18.4 | 16, 17, 18 | July 2026 |
| PostgreSQL Dev | 19 | Beta 2 | N/A | July 2026 |
| Redis | 8.8 | 8.8.0 | 7.x, 8.x | July 2026 |
| etcd | 3.7 | 3.7.x | 3.5 (K8s) | July 2026 |
| Valkey (Redis fork) | 8.x | 8.x | Growing | July 2026 |

---

## Papers and RFCs (continued)

### Volume II: Distributed Systems
- Ongaro, D. & Ousterhout, J. (2014). "In Search of an Understandable Consensus Algorithm (Raft)." USENIX ATC.
- Brewer, E. (2000). "Towards Robust Distributed Systems." ACM PODC Keynote.
- Gilbert, S. & Lynch, N. (2002). "Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services."
- Lamport, L. (1998). "The Part-Time Parliament (Paxos)." ACM TOCS.
- Garcia-Molina, H. & Salem, K. (1987). "Sagas." ACM SIGMOD.
- Helland, P. (2012). "Idempotence Is Not a Medical Condition." ACM Queue.

### Volume III: Caching
- Nishtala et al. (2013). "Scaling Memcache at Facebook." NSDI.
- Vattani et al. (2015). "Optimal Probabilistic Cache Stampede Prevention." VLDB.
- Karger et al. (1997). "Consistent Hashing and Random Trees." STOC.
- DeCandia et al. (2007). "Dynamo: Amazon's Highly Available Key-Value Store." SOSP.

---

*References for Volumes IV-VIII will be added as those volumes are written.*
