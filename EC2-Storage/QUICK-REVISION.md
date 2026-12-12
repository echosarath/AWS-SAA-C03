# EC2 instance storage quick revision (SAA-C03)

A one-page sheet of the facts to know by heart, in the same 8-topic order as the study doc and [`index.html`](index.html).
Each topic has the **must-remember facts**, then **trigger → answer** pairs, then the **traps**.
Use the interactive page for diagrams and quizzes; use this one for a 10-minute read-through.

**Jump to:** [Numbers](#numbers-to-know-by-heart) ·
[1 EBS volumes](#1-ebs-volumes-and-delete-on-termination) · [2 Snapshots](#2-ebs-snapshots) · [3 AMIs](#3-amis) · [4 Instance store](#4-ec2-instance-store) ·
[5 Volume types](#5-ebs-volume-types) · [6 Multi-Attach](#6-ebs-multi-attach) · [7 Encryption](#7-ebs-encryption) · [8 EFS](#8-amazon-efs) ·
[Which storage?](#which-storage-the-final-decision-table) · [Confused pairs](#commonly-confused-pairs) · [Not on the slides](#exam-topics-the-slides-didnt-cover)

---

## Numbers to know by heart

| Number | What it is |
|---|---|
| **3,000 IOPS · 125 MiB/s** | gp3 baseline at any size |
| **80,000 IOPS** | gp3 maximum since September 2025 (older material and many practice exams say **16,000**) |
| **64,000 IOPS** | io1/io2 maximum on Nitro instances |
| **~256,000 IOPS** | io2 Block Express |
| **99.999%** | io2 durability |
| **~20%** | gp3 cheaper per GB than gp2 |
| **16** | Instances per Multi-Attach volume (io1/io2, same AZ) |
| **~75% / 24–72 hours** | EBS Snapshots Archive saving / restore time |
| **1 day – 1 year** | Recycle Bin retention |
| **2049** | NFS port for EFS mount targets |
| **~3x** | EFS price per GB vs gp2 |
| **> 90%** | Saving with EFS One Zone + Infrequent Access |

---

## 1. EBS volumes and Delete on Termination

**Remember**
- **Elastic Block Store**: a **network drive**, bound to **one AZ**
- One volume → **one instance at a time** (except Multi-Attach); one instance → **many volumes**
- **Persists** after termination; detach and re-attach within the AZ
- Billed for **provisioned** GB and IOPS; **grow** live, **never shrink**
- **Delete on Termination:** root **on** (deleted), extra volumes **off** (kept, still billed)
- **Termination protection** protects the instance, not the volume

**Trigger → answer**

| The question says | Answer |
|---|---|
| Data must survive accidental termination, least overhead | Delete on Termination **off** on the root volume |
| EBS data needed in **another AZ** | Snapshot → create volume in that AZ |
| EBS data needed in **another Region** | Snapshot → **copy snapshot** → create volume |
| Extra volumes pile up after termination | Delete on Termination **on** in the launch template |
| Keep data volume, delete root | **Nothing to change** (defaults) |

**Traps**
- Detach and attach across AZs: impossible
- Termination protection doesn't keep a volume
- A volume restored from a snapshot can't be smaller than the snapshot

---

## 2. EBS snapshots

**Remember**
- Point-in-time backup; detaching first is **recommended**, not required; not tied to an AZ
- **Archive:** ~75% cheaper, **24–72 h** restore · **Recycle Bin:** recover deleted snapshots/AMIs · **Fast Snapshot Restore:** no first-read latency, expensive
- **Lazy loading:** a new volume pulls each block from S3 on **first read**; io2 doesn't fix it; FSR or **pre-warming** (read every block) does
- **Data Lifecycle Manager:** free, **EBS only**, schedules create/copy/delete across Regions and accounts · **AWS Backup:** many services
- Cross-Region copy → **re-encrypt with a key in the target Region**
- Snapshots encrypted with **aws/ebs can't be shared**; use a **customer managed key**

**Trigger → answer**

| The question says | Answer |
|---|---|
| Keep for years, cheapest, days to restore OK | **Snapshots Archive** (+ DLM) |
| Recover accidentally deleted snapshots | **Recycle Bin** retention rule |
| Full performance immediately, cost no concern | **Fast Snapshot Restore** |
| Automate snapshots / cross-Region DR copies, least overhead | **DLM** (EBS) or **AWS Backup** (many services) |
| Share encrypted snapshots with a partner | Customer managed key + key policy + share |

**Traps**
- io2 for slow first reads (it's the S3 fetch, not the disk)
- A Lambda on an EventBridge schedule when "least overhead" is asked
- Exporting snapshots to Glacier yourself (not possible)

---

## 3. AMIs

**Remember**
- **Amazon Machine Image**: software and config baked in → fast boot
- **Region-bound**; **copy** to other Regions (re-encrypt there)
- Create: customise → **stop** → create image (+ EBS snapshots) → launch. "No reboot" = no consistency guarantee
- **User data** installs on every boot; an **AMI** is already installed
- Share: **launch permissions** + **KMS key policy** (if encrypted with a CMK)
- Public (AWS), your own, **Marketplace** (vendors, billed on your AWS bill)

**Trigger → answer**

| The question says | Answer |
|---|---|
| ASG scales too slowly because of installs | **Custom (golden) AMI** |
| Launch quickly in another Region for DR | **Copy the AMI** there |
| Another account must launch our encrypted AMI | **Launch permissions + key policy** |
| Consistent file systems in the AMI | **Stop the instance** first |
| Vendor hardened image, pay as you go | **AWS Marketplace** |

**Traps**
- Sharing only the key (forgetting launch permissions)
- "No reboot"
- Building your own AMI when a vendor image with usage billing is asked for

---

## 4. EC2 instance store

**Remember**
- **Physical disk on the host**; millions of IOPS; included in the instance price
- Survives **reboot**; lost on **stop, terminate, hardware failure**
- For buffers, caches, scratch data; backups are your job
- **Hibernate** saves **RAM** to the encrypted **EBS root**; instance store is still wiped
- Stopped instance: no instance-hour charge, **EBS still billed**

**Trigger → answer**

| The question says | Answer |
|---|---|
| Millions of IOPS, data can be regenerated | **Instance store** |
| App replicates data itself, losing a node OK, max I/O, min cost | **Instance store** |
| Data must survive stop or hardware failure | **EBS** (EFS if shared) |
| Keep in-memory state across a stop | **Hibernate** |
| Sessions shared by many instances | **ElastiCache / DynamoDB** |

**Traps**
- io2 Block Express for "millions of IOPS" (caps ~256,000, costs more)
- Hibernate keeping instance store data
- **Read for facts vs requirements:** present tense = how it already works; "needs / must / most cost-effective / acceptable" = what to solve

---

## 5. EBS volume types

**Remember**

| Type | Disk | Use | Boot? |
|---|---|---|---|
| **gp3** (gp2 legacy) | SSD | Most workloads, boot, dev/test; IOPS independent of size | Yes |
| **io1 / io2** | SSD | Critical DBs, sub-millisecond, Multi-Attach | Yes |
| **st1** | HDD | Big data, logs, data warehouse, sequential throughput | No |
| **sc1** | HDD | Cold data, lowest EBS cost | No |

- **Elastic Volumes:** change size/type/IOPS with no downtime (gp2 → gp3)

**Trigger → answer**

| The question says | Answer |
|---|---|
| More IOPS, no more space, cheapest | **gp3** |
| Mission-critical, sub-millisecond | **io2** |
| Large sequential reads, cheap | **st1** |
| Read a few times a year, cheapest block | **sc1** (or S3 Glacier if it needn't be EBS) |
| Cheapest boot volume | **gp3** |

**Traps**
- Growing a gp2 volume for IOPS
- sc1 for throughput, or any HDD as a boot volume

---

## 6. EBS Multi-Attach

**Remember**
- **io1/io2 only**, **same AZ**, up to **16** instances, all read/write
- Needs a **cluster-aware file system** (not ext4/XFS)

**Trigger → answer**

| The question says | Answer |
|---|---|
| Shared block storage, one AZ, concurrent writes | **io2 Multi-Attach** |
| Shared across AZs, or > 16 instances | **EFS** |
| Data corrupted with ext4 | Cluster-aware file system |
| Share an existing gp3 volume | Change to **io2** (Elastic Volumes), then Multi-Attach |

---

## 7. EBS encryption

**Remember**
- Encrypts at rest, in flight to the instance, snapshots, and volumes from them; KMS, AES-256, transparent
- **Encrypt existing:** snapshot → **copy with encryption** → new volume → attach (or create the volume with encrypt ticked)
- **Encryption by default:** per Region, new volumes only, preventive
- **No decrypting** via snapshots or copies; only a manual file copy
- **KMS keys stay in their Region:** cross-Region copy = two keys, AWS re-encrypts, data protected in transit
- **Multi-Region keys:** for **app-encrypted** data replicated byte for byte (DynamoDB Global Tables, Global Aurora)

**Trigger → answer**

| The question says | Answer |
|---|---|
| Encrypt an existing volume | Snapshot → encrypted copy → new volume |
| All new volumes encrypted, least overhead | **Encryption by default** |
| Copy an encrypted snapshot to another Region | Key in the **destination** Region |
| Field-level encryption + cross-Region replication | **Multi-Region keys** |
| Encrypted root volumes from an unencrypted AMI | **Copy the AMI** with encryption (or default / launch template) |

**Traps**
- Encryption by default doesn't touch existing volumes
- AWS Config only **detects** unencrypted volumes
- Multi-Region keys are **not** needed for EBS snapshot copies

---

## 8. Amazon EFS

**Remember**
- Managed **NFSv4.1**, **Linux only**, many instances across **AZs in one Region**
- **Pay per GB used**; mount target SG allows **2049** from the app SG
- **Performance mode:** General Purpose (default) or **Max I/O** (parallel, higher latency)
- **Throughput mode:** Bursting (credits), **Provisioned** (steady), **Elastic** (spiky, pay per use)
- **Classes:** Standard → **IA** → **Archive** (needs Elastic) via **lifecycle policies**; **One Zone** for cheap dev/test

**Trigger → answer**

| The question says | Answer |
|---|---|
| Shared files across AZs (WordPress) | **EFS** |
| Files cool after a month, still instant | Lifecycle → **IA** |
| Rarely read, must stay on EFS | Lifecycle → **Archive** |
| Hundreds of instances, max throughput, latency OK | **Max I/O** |
| Spiky / steady throughput | **Elastic** / **Provisioned** |
| Dev/test, cheapest | **One Zone** |
| Windows, SMB | **FSx for Windows File Server** |
| Single-instance DB, low latency | **EBS io2**, not EFS |

**Traps**
- Elastic is a **throughput** mode, Max I/O a **performance** mode
- Changing classes by hand instead of a lifecycle policy
- EFS for Windows

---

## Which storage? The final decision table

| | EBS | EFS | Instance store |
|---|---|---|---|
| Type | Block disk (network) | Network file system | Physical disk on host |
| Sharing | One instance (Multi-Attach: 16, same AZ) | Many, across AZs | One instance |
| Scope | One AZ | One Region | The host |
| Billing | Provisioned | Per GB used | Included |
| Survives stop | Yes | Yes | No |
| OS | Any | Linux | Any |

**One-line rule:** persistent block for one instance → **EBS**; shared Linux files → **EFS**; fastest and disposable → **instance store**.

---

## Commonly confused pairs

| Pair | The question it answers | Answer |
|---|---|---|
| Termination protection vs Delete on Termination | Protect the instance, or keep the volume? | Volume → Delete on Termination off |
| FSR vs io2 | Slow first reads from a snapshot? | FSR (or pre-warm); io2 doesn't help |
| DLM vs AWS Backup | EBS only, or many services? | EBS → DLM; many/compliance → AWS Backup |
| AMI vs user data | Slow installs at boot? | Bake into the AMI; keep user data small |
| Hibernate vs instance store | Keep RAM, or local disk data? | RAM → Hibernate; instance store never survives a stop |
| Multi-Attach vs EFS | One AZ block, or files across AZs? | One AZ ≤ 16 → Multi-Attach; else EFS |
| Cross-Region key vs multi-Region key | AWS re-encrypts, or bytes copied as they are? | EBS copy → destination key; app-encrypted replication → multi-Region key |
| Performance vs throughput mode | Latency/scale, or how throughput is provided? | GP / Max I/O vs Bursting / Provisioned / Elastic |

---

## Exam topics the slides didn't cover

- **EC2 Image Builder:** automatically builds, tests, patches and distributes AMIs; "keep golden AMIs patched, least overhead"
- **Elastic Volumes:** change size, type, IOPS live; grow only; about one change every 6 hours
- **AWS Backup Vault Lock:** immutable (WORM) backups for compliance
- **EBS-optimized instances:** the instance's EBS bandwidth can be the bottleneck; "faster volume didn't help" → bigger or EBS-optimized instance
- **RAID 0** across volumes for more IOPS/throughput (one failure loses all); **RAID 1** mirrors (rarely needed)
- **EBS-backed vs instance store-backed AMIs:** only EBS-backed can stop/start and hibernate
- **Share AMIs with an Organization or OU** through launch permissions
- **EFS access points:** per-application root directory and POSIX user
- **EFS replication:** managed read-only copy in another Region, RPO of minutes
- **EFS from on premises:** mount over Direct Connect or VPN; migrate files with **DataSync**
- **EFS vs FSx:** Windows/SMB → FSx for Windows; HPC → FSx for Lustre; multi-protocol NetApp → FSx for ONTAP; ZFS → FSx for OpenZFS
