# Chapter 5: AWS Storage & Data

---

**Volume:** X — AWS & Cloud Infrastructure
**Reviewed On:** July 2026

---

## Storage Decision

| Need | Service | Cost (approx) |
|------|---------|---------------|
| Object storage (files, images, backups) | **S3** | $0.023/GB/month |
| Block storage (EC2 disk) | **EBS** | $0.08-0.125/GB/month |
| Shared file system (NFS) | **EFS** | $0.30/GB/month |
| Archive (rarely accessed) | **S3 Glacier** | $0.004/GB/month |
| High-throughput analytics | **S3 + Athena** | Pay per query |

## S3 (Simple Storage Service)

```
  Unlimited storage. 99.999999999% (11 nines) durability.
  
  Storage classes:
  S3 Standard:            Frequently accessed. $0.023/GB.
  S3 Infrequent Access:   ~$0.0125/GB. Retrieval fee.
  S3 Glacier Instant:     Archive, ms retrieval. $0.004/GB.
  S3 Glacier Deep:        Archive, 12-48hr retrieval. $0.00099/GB.
  S3 Intelligent-Tiering: Auto-moves between tiers based on access patterns.
  
  Lifecycle rules: automatically transition objects between classes.
  Example: after 30 days → IA, after 90 days → Glacier, after 365 → Deep Archive.
  
  Versioning: keep all versions of an object (protect against accidental delete).
  Server-side encryption: AES-256 (SSE-S3) or KMS-managed (SSE-KMS).
```

**S3 for Data Lake:**
```
  Raw data → S3 (Parquet/ORC format)
  Query with: Athena (serverless SQL), Redshift Spectrum, EMR (Spark)
  
  This replaces traditional data warehouses for many analytics workloads.
  Cost: pennies per GB stored, dollars per TB scanned.
```

## EBS (Elastic Block Store)

```
  Block storage attached to EC2. Like a hard drive for a VM.
  
  gp3 (General Purpose SSD): 3,000 IOPS base, up to 16,000. Most workloads.
  io2 (Provisioned IOPS):    Up to 256,000 IOPS. Databases requiring consistent perf.
  st1 (Throughput HDD):      Sequential reads (big data, logs).
  
  Snapshots: point-in-time backup to S3. Incremental. Use for DB backups.
```

---

## Revision Box

- **S3**: unlimited object storage, 11 nines durability. Use for files, backups, data lake.
- **S3 classes**: Standard → IA → Glacier → Deep Archive. Lifecycle rules auto-transition.
- **EBS**: block storage for EC2. gp3 for most, io2 for high-IOPS databases.
- **EFS**: shared NFS file system. Multiple EC2/containers mount the same FS.
- **Data lake pattern**: S3 (Parquet) + Athena (serverless SQL) = cheap analytics at scale.
- Always enable S3 **versioning** and **encryption** for production buckets.
