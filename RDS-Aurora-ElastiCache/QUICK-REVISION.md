# RDS, Aurora and ElastiCache quick revision (SAA-C03)

A one-page sheet of the facts to know by heart, in the same 5-topic order as the study doc and [`index.html`](index.html) (course slides 161–193).
Each topic has the **must-remember facts**, then **trigger → answer** pairs, then the **traps**.
Use the interactive page for diagrams and quizzes; use this one for a 10-minute read-through.

**Jump to:** [Numbers](#numbers-to-know-by-heart) ·
[1 RDS core](#1-rds-core) · [2 Aurora](#2-aurora) · [3 Backups, security, Proxy](#3-backups-restore-security-and-rds-proxy) ·
[4 ElastiCache](#4-elasticache) · [5 Beyond the slides](#5-exam-topics-the-slides-dont-cover) ·
[Which option?](#which-option-the-final-decision-table) · [Confused pairs](#commonly-confused-pairs) · [Mock re-test](#mock-exam-re-test-13-dec-2026)

---

## Numbers to know by heart

| Number | What it is |
|---|---|
| **15** | Read replicas (RDS) / Aurora Replicas |
| **< 10% free, 5 min, 6 h** | Storage auto scaling triggers (all three) |
| **60–120 s** | RDS Multi-AZ (instance) failover |
| **~35 s** | Multi-AZ DB cluster failover |
| **< 30 s** | Aurora failover |
| **< 10 ms** | Aurora replica lag |
| **6 copies / 3 AZs** | Aurora storage; **4 of 6** for writes, **3 of 6** for reads |
| **10 GB → 256 TB** | Aurora storage growth steps and limit (older mock answers say 128 TB) |
| **~20%** | Aurora price premium over RDS |
| **10 / 16 / < 1 s / < 1 min** | Global DB: secondary Regions / replicas per secondary / lag / RTO |
| **1–35 days** | Backup retention (RDS: 0 disables; Aurora can't disable) |
| **5 min** | Transaction log backups → point-in-time restore |
| **7 days** | A stopped RDS DB restarts automatically |
| **−66%** | RDS Proxy failover time |
| **15 min** | IAM DB authentication token lifetime |

---

## 1. RDS core

**Remember**
- Managed SQL: Postgres, MySQL, MariaDB, Oracle, SQL Server, DB2, Aurora. AWS patches, backs up, monitors; storage on **EBS**; **no SSH** (except RDS Custom)
- **Storage auto scaling:** set a **maximum storage threshold**; for unpredictable workloads; all engines
- **Read replicas:** up to 15, **ASYNC**, same AZ / cross-AZ / **cross-Region**, SELECT only, own connection string; promote = standalone DB, breaks replication
- **Network cost:** replication **free in-Region** (even across AZs), **charged cross-Region**
- **Multi-AZ:** **SYNC** standby in another AZ, **one DNS name**, automatic failover, **not readable**, not for scaling, **one Region only**
- Single-AZ → Multi-AZ: **modify, zero downtime** (snapshot → restore in new AZ → sync)
- **RDS Custom:** Oracle and SQL Server with OS access (SSH / SSM), pause automation mode, supports Multi-AZ

**Trigger → answer**

| The question says | Answer |
|---|---|
| Reports slow production | Read replica for the reports |
| Every transaction on two nodes, no data loss | Multi-AZ |
| Survive an AZ failure, automatic, no connection string change | Multi-AZ |
| Region outage, cheap, keep the engine | Cross-Region read replica, promote |
| Storage running out, least effort | Storage auto scaling |
| Custom agents / patches on the DB host, managed | RDS Custom (+ Multi-AZ) |
| Keep SQL Server, regulated, least burden | Multi-AZ RDS for SQL Server + KMS encryption |
| Engine upgrade on Multi-AZ | Both instances together, downtime |

**Traps**
- "Read replica that replicates synchronously": doesn't exist
- "Multi-AZ across Regions": doesn't exist
- Reading from the Multi-AZ standby: impossible (use replicas or a Multi-AZ DB cluster)
- Magnetic storage: legacy, never the answer

---

## 2. Aurora

**Remember**
- AWS engine, **MySQL / PostgreSQL compatible**; 5x MySQL, 3x Postgres; ~20% more than RDS
- Shared cluster volume: 6 copies in 3 AZs, self-healing, auto-grows to 256 TB
- One **writer**; up to **15 replicas** sharing the volume; failover **< 30 s**
- **Writer endpoint**, **reader endpoint** (load balanced), **custom endpoint** (subset); replica **auto scaling**
- **Serverless (v2):** scales on usage, pay per second, no capacity planning
- **Global Database:** 1 primary + up to 10 secondary Regions, < 1 s lag, promote < 1 min (RPO ~1 s)
- **Aurora ML:** SageMaker + Comprehend from SQL. **Babelfish:** T-SQL on Aurora PostgreSQL (+ SCT, DMS)

**Trigger → answer**

| The question says | Answer |
|---|---|
| Replica lag < 1 s, MySQL, minimal code change | Migrate to Aurora MySQL + Aurora Replicas + Auto Scaling |
| Separate reads from writes in Aurora | Aurora Replica + reader endpoint |
| Analytics only on the big replicas | Custom endpoint |
| Unpredictable / intermittent, no capacity planning | Aurora Serverless v2 |
| ASG + ALB app, MySQL-compatible, scaling DB, least overhead | Aurora Serverless v2 for MySQL |
| Global reads, RPO seconds, RTO a minute | Aurora Global Database |
| One table global, others regional, minimal refactoring | Global DB for that table + regional Aurora |
| SQL Server app → Aurora PostgreSQL, no rewrite | Babelfish + SCT/DMS |
| Predictions from SQL, no ML skills | Aurora ML |
| Dev DB each morning without slowing users | Restore from automated backups (or clone) |

**Traps**
- Aurora has **no standby instance**; it promotes a replica
- No built-in read-through cache; you can't link another DB as a replica
- **Multi-master** is retired; a distractor
- **mysqldump** to build a dev DB still loads the primary
- Anything with DynamoDB when the app is SQL = major refactoring

---

## 3. Backups, restore, security and RDS Proxy

**Remember**
- **Automated backups:** daily full + logs every 5 min → PITR up to ~5 min ago; 1–35 days
- **Manual snapshots:** kept forever. Stopped DB still pays storage and restarts after 7 days → snapshot + delete
- **Every restore creates a new DB** (new endpoint)
- Restore from S3: RDS MySQL (native backup); **Aurora MySQL with Percona XtraBackup**
- **Cloning** (Aurora): copy-on-write, faster than snapshot/restore, no impact on prod
- Encryption at rest (KMS) **at launch**; unencrypted master → no encrypted replicas; fix = **snapshot → encrypted copy → restore**
- In flight: TLS; **IAM authentication**; security groups; audit logs → CloudWatch Logs
- **RDS Proxy:** pools connections, serverless, Multi-AZ, −66% failover, IAM auth + Secrets Manager, **VPC only**

**Trigger → answer**

| The question says | Answer |
|---|---|
| Deleted a table at 2:47 pm | Point-in-time restore to 2:46, new instance |
| Idle for months | Snapshot, delete, restore later |
| Encrypt an existing DB | Snapshot → encrypted copy → restore |
| Thousands of Lambdas, too many connections | RDS Proxy |
| No DB passwords in Lambda env vars | RDS Proxy + IAM auth + Secrets Manager |
| Fast physical migration to Aurora MySQL | Percona XtraBackup → S3 → Aurora |
| Test copy of prod, fast and cheap | Aurora cloning |

**Traps**
- A read replica is **not** a backup: the delete replicates
- "Enable encryption in the console" on an existing DB: impossible
- "Encrypted read replica of an unencrypted DB": impossible
- Multi-AZ is for HA, not encryption

---

## 4. ElastiCache

**Remember**
- Managed **Redis** or **Memcached**; in memory, sub-ms; read-intensive workloads; stateless apps
- **Needs heavy application code changes**
- **Redis:** Multi-AZ auto-failover, read replicas, AOF persistence, backup/restore, sorted sets
- **Memcached:** sharding, no replication/HA, not persistent, multi-threaded
- **Lazy loading** (stale possible) · **write-through** (never stale, churn) · **session store** (TTL)
- Security: IAM = **API actions only**; **Redis AUTH** password + TLS; IAM auth for Redis (newer); Memcached SASL

**Trigger → answer**

| The question says | Answer |
|---|---|
| Real-time leaderboard, HA | Redis sorted sets |
| In-memory, choose two | ElastiCache for Redis + DynamoDB with DAX |
| Sessions lost on another instance | Sessions in ElastiCache |
| Cache must always be current | Write-through |
| Password on Redis + encryption in transit | Redis AUTH + TLS |
| Why ElastiCache? | Read-heavy and compute-intensive workloads |
| Read load, **no code changes** | Read replicas (DynamoDB → DAX) |

**Traps**
- Neptune, Aurora, plain DynamoDB are not in-memory
- ETL, write-heavy, complex JOINs: not a cache job
- A longer TTL makes staleness worse

---

## 5. Exam topics the slides don't cover

| Topic | Remember | Trigger |
|---|---|---|
| **Multi-AZ DB cluster** | 1 writer + 2 **readable** standbys, 3 AZs, reader endpoint, ~35 s failover | "HA and read from the standbys" |
| **Maintenance** | Engine upgrade: both together, downtime. OS patching: standby first | "What happens during the window?" |
| **Blue/Green Deployments** | Synced green copy, test, switch over in ~1 min, same endpoints | "Major upgrade, minimal downtime" |
| **Aurora Backtrack** | Rewind the same Aurora MySQL cluster in place | "Undo a bad DELETE quickly" |
| **Serverless v2** | Fine-grained instant scaling, Multi-AZ, replicas, Global DB | "Variable load, managed, MySQL" |
| **Aurora I/O-Optimized** | Pick when I/O > ~25% of the bill | "I/O-heavy Aurora costs" |
| **Encrypted snapshots** | Cross-Region copy re-encrypts with a target-Region key; cross-account sharing needs a customer managed key | "Share with the audit account" |
| **Credentials** | Secrets Manager rotation; IAM DB auth (15-min tokens); rds.force_ssl | "Rotate DB passwords automatically" |
| **Monitoring** | Enhanced Monitoring = OS / per-process; Performance Insights = DB load, top SQL; events → SNS/EventBridge | "Which process uses the memory?" |
| **AWS Backup** | Central, cross-Region, cross-account backup plans | "Org-wide backup policy" |
| **Storage / cost** | gp3; io1/io2 Provisioned IOPS for heavy I/O; Reserved Instances for 24/7 | "Consistent high IOPS" |
| **Redis cluster mode** | Enabled = shards to scale writes and memory | "Writes exceed one node" |
| **Global Datastore** | Cross-Region Redis | "Redis DR across Regions" |
| **MemoryDB** | Durable Redis-compatible primary DB | "In-memory and durable" |
| **DAX vs ElastiCache** | DynamoDB, no code change → DAX; computed results → ElastiCache | "Microsecond DynamoDB reads" |

---

## Which option? The final decision table

| | Read replica | Multi-AZ instance | Multi-AZ DB cluster | Aurora |
|---|---|---|---|---|
| Purpose | Scale reads | HA | HA + reads | HA + reads |
| Replication | Async | Sync | Sync (semi-sync) | Shared storage, 6 copies |
| Readable copies | Up to 15 | 0 | 2 | Up to 15 |
| Where | AZ, cross-AZ, cross-Region | 2 AZs, one Region | 3 AZs, one Region | 3 AZs (+ Global DB) |
| Failover | Manual promotion | 60–120 s | ~35 s | < 30 s |

| | Redis | Memcached |
|---|---|---|
| HA / replication | Multi-AZ, replicas | None |
| Persistence / backups | AOF, backup/restore | None (backups on Serverless) |
| Data types | Sets, sorted sets… | Key-value |
| Threads | Single | Multi |
| Auth | Redis AUTH, IAM, TLS | SASL |

**One-line rule:** availability → **Multi-AZ** (sync, one Region); reads → **replicas** (async, anywhere); Region DR → **cross-Region replica** or **Aurora Global**; cache → **ElastiCache** only if code changes are allowed.

---

## Commonly confused pairs

| Pair | The question it answers | Answer |
|---|---|---|
| Multi-AZ vs read replica | Failover, or read scaling? | Failover → Multi-AZ; reads → replica |
| Sync vs async | Multi-AZ or replica? | Multi-AZ sync; replicas (and anything cross-Region) async |
| Multi-AZ vs multi-Region | AZ or Region failure? | AZ → Multi-AZ (HA); Region → DR (replica / Global DB) |
| Engine upgrade vs OS patching | Both down, or standby first? | Engine → both, downtime; OS → standby first |
| Reader vs custom endpoint | All replicas, or a subset? | All → reader; subset → custom |
| Cross-Region replica vs Global DB | Simple DR, or RPO 1 s / RTO 1 min? | Simple → replica; strict → Global DB |
| Clone vs snapshot restore vs replica | Writable copy, fast? | Clone (fast) / restore (new DB) / replica is read-only |
| PITR vs Backtrack | New DB, or rewind in place? | PITR new DB; Backtrack in place (Aurora MySQL) |
| IAM policy vs Redis AUTH | API actions, or data password? | API → IAM; data → Redis AUTH |
| ElastiCache vs DAX | Any DB with code changes, or DynamoDB without? | ElastiCache / DAX |
| Lazy loading vs write-through | Simple, or never stale? | Simple → lazy; current → write-through |

---

## Mock exam re-test (13 Dec 2026)

19 questions from practice tests 1–3: **17 right** (first attempt: 14 of 19).

| Question | Result | Remember |
|---|---|---|
| T1-Q13 Multi-AZ vs replicas | Fixed | Multi-AZ sync, replicas async |
| T1-Q47 In-memory leaderboard | Fixed | Redis + DynamoDB/DAX, not Neptune |
| T2-Q4 Multi-AZ engine upgrade | Fixed (label slip) | Engine upgrade, not OS patching |
| T3-Q23 Why ElastiCache | Fixed | Read-heavy + compute-intensive |
| **T2-Q43 Dev DB from prod** | **Missed twice** | Restore from automated backups; mysqldump loads the primary |
| **T2-Q56 Sensitive SQL Server** | **New miss** | Multi-AZ RDS for SQL Server + KMS; not EC2, not Aurora |
