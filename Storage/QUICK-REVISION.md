# Storage extras quick revision (SAA-C03)

A one-page sheet of the facts to know by heart, in the same 4-topic order as the study doc and [`index.html`](index.html).
Each topic has the **must-remember facts**, then **trigger → answer** pairs, then the **trap**.
Use the interactive page for diagrams and quizzes; use this one for a 10-minute read-through.

**Jump to:** [Numbers](#numbers-to-know-by-heart) ·
[1 Snowball](#1-snowball) · [2 FSx](#2-amazon-fsx) · [3 Storage Gateway](#3-hybrid-cloud-storage-and-storage-gateway) · [4 Transfer Family & DataSync](#4-transfer-family-and-datasync) ·
[Which service?](#which-service-the-final-decision-table) · [Confused pairs](#commonly-confused-pairs)

---

## Numbers to know by heart

| Number | What it is |
|---|---|
| **~1 week** | If the network transfer takes longer, use Snowball |
| **210 TB** | Snowball Edge Storage Optimized capacity (500 TB → 3 devices) |
| **104 vCPUs · 416 GB RAM · 28 TB** | Snowball Edge Compute Optimized |
| **100 TB: 124 days / 12 days / 30 hours** | Over 100 Mbps / 1 Gbps / 10 Gbps |
| **1 PB: 3 years / 124 days / 12 days** | Over 100 Mbps / 1 Gbps / 10 Gbps |
| **0 days** | Lifecycle transition from S3 Standard to Glacier after a Snowball import |
| **1-year / 3-year** | Discounted terms for long-term Snowball edge deployments |
| **~6x** | Lustre scratch burst vs persistent |
| **1,000,000 IOPS, < 0.5 ms** | FSx for OpenZFS |
| **10 Gbps** | Per DataSync agent (gigabits, not gigabytes) |
| **Hourly / daily / weekly** | DataSync task schedules |

---

## 1. Snowball

**Remember**
- Portable, secure devices to **collect and process data at the edge** and **migrate data into and out of AWS**
- **Storage Optimized** (210 TB) for migrations; **Compute Optimized** (104 vCPUs, 416 GB RAM, 28 TB) for heavy edge work
- Process: order in console → install **Snowball client or AWS OpsHub** → copy locally → ship back (E Ink label) → AWS imports into **S3** → AWS **wipes** the device
- **AWS OpsHub** = desktop GUI to unlock, configure and monitor devices
- Edge computing = **EC2 instances (your AMIs) or Lambda functions on the device**. There is no separate "Edge Computing" service
- Snowball **cannot import into Glacier**: import into **S3 Standard**, then a **lifecycle rule** after 0 days

| Trigger | Answer |
|---|---|
| Transfer would take weeks or months, limited or shared bandwidth | Snowball Edge Storage Optimized; count devices at 210 TB each |
| Network finishes in a few days (e.g. 50 TB on an idle 1 Gbps ≈ 5 days) | DataSync or S3 multipart upload, not Snowball |
| Remote site, no internet, run ML | Snowball Edge Compute Optimized running EC2 or Lambda |
| Data must end up in Glacier Deep Archive | Snowball → S3 Standard → lifecycle rule to Deep Archive after 0 days |
| Manage devices without the CLI | AWS OpsHub |

**Trap:** every option may say "Snowball". Win on the details: device type, device count, S3 Standard as the landing place, the exact storage class (Deep Archive) and 0 days. OpsHub, not Step Functions.

---

## 2. Amazon FSx

**Remember**
- Fully managed **third-party** file systems: FSx is to file systems what RDS is to databases
- **Protocol vs file system:** the protocol is how a client asks over the network (SMB, NFS, iSCSI, Lustre); the file system is how the server lays data on disk (NTFS, ext4/XFS, ZFS). Clients only see the protocol
- **Windows File Server:** SMB + NTFS, Active Directory, ACLs, user quotas, DFS Namespaces, mountable from Linux (CIFS client), SSD or HDD, VPN/DX from on-prem, **Multi-AZ** (active + standby, sync copy, automatic failover, same address), daily backups to S3
- **Lustre:** Linux + cluster; HPC, ML, video, financial modelling, EDA; hundreds of GB/s; **S3 integration** (lazy load on first read, export back to S3); **Linux only**, own Lustre client (no NFS); no Multi-AZ
- **Lustre scratch:** temporary, not replicated, ~6x burst, cheapest. **Persistent:** long-term, replicated within one AZ, failed servers replaced in minutes. Both single-AZ
- **NetApp ONTAP:** NetApp = vendor, ONTAP = its storage OS. **NFS + SMB + iSCSI**; Linux, Windows, macOS, VMware Cloud, WorkSpaces, AppStream, EC2, ECS, EKS; auto-grow/shrink; snapshots, replication, compression, **deduplication**, instant clones
- **OpenZFS:** ZFS (Sun Microsystems, open source). **NFS only**; 1M IOPS, < 0.5 ms; snapshots, compression, instant clones; **no deduplication**

| Trigger | Answer |
|---|---|
| SMB, Active Directory, Windows share | FSx for Windows File Server |
| Survive an AZ failure | FSx for Windows **Multi-AZ** |
| Several Windows shares under one path | DFS Namespaces |
| HPC, ML training, process S3 data at high speed | FSx for Lustre |
| Short job, cheapest, data can be rebuilt from S3 | Lustre **scratch** |
| Long-term, sensitive, can't be recreated | Lustre **persistent** |
| Migrate NetApp, or NFS + SMB + iSCSI together | FSx for NetApp ONTAP |
| Migrate ZFS, NFS only, sub-millisecond | FSx for OpenZFS |

**Memory hook:** Windows means SMB, Lustre means speed and S3, ONTAP means everything, ZFS means NFS.

**Trap:** Lustre does **not** speak NFS. "Cost-effective" + "can be recreated" = scratch, not persistent.

---

## 3. Hybrid cloud storage and Storage Gateway

**Remember**
- Hybrid reasons: long migrations, security, compliance, **IT strategy**
- S3 is an **HTTP API**, not NFS/SMB, so on-prem servers reach it through **Storage Gateway**
- Cloud-native storage types (not gateway types): **Block** EBS, instance store · **File** EFS, FSx · **Object** S3, Glacier
- Storage Gateway = on-prem translator with a **local cache**; runs as a VM (VMware, Hyper-V…) or a **hardware appliance**
- **S3 File Gateway:** NFS + SMB → **one S3 object per file**; S3 Standard, Standard-IA, One Zone-IA, Intelligent-Tiering; Glacier via **lifecycle**; **IAM role** per gateway; SMB with **AD** auth
- **Volume Gateway:** **iSCSI** block, backed by **EBS snapshots** (restore on prem or onto EC2). **Cached** = full copy in S3, hot data local (cloud-first). **Stored** = full copy local, scheduled backups to S3 (site-first)
- **Tape Gateway:** **virtual tape library** over iSCSI, same backup software; active tapes in **S3**, ejected tapes in the **tape archive** (Glacier / Deep Archive)

| Trigger | Answer |
|---|---|
| On-prem apps use cloud storage without changing access | Storage Gateway |
| Files over NFS/SMB must become S3 objects (Athena) | S3 File Gateway |
| iSCSI, all data must be fast locally, backups in AWS | Volume Gateway **stored** |
| iSCSI, little local space, recent data matters | Volume Gateway **cached** |
| Restore on-prem volumes onto EC2 in a disaster | Volume Gateway (EBS snapshots) |
| Replace physical tapes, keep backup software | Tape Gateway |
| Keep old tapes for years, cheapest | Eject to the tape archive in Glacier Deep Archive |
| No virtualisation on premises | Hardware appliance |

**Trap:** "cached volumes" belong to **Volume Gateway**, not File Gateway. 100 TB of data with 10 TB local can't be stored volumes.

---

## 4. Transfer Family and DataSync

**Remember**
- **Transfer Family:** managed **FTP, FTPS, SFTP** (plus AS2) into and out of **S3 or EFS**; Multi-AZ; pay per endpoint-hour + per GB; users in the service or via **AD, LDAP, Okta, Cognito, custom** (Lambda/API GW). **Plain FTP only inside a VPC**
- Why it exists: for clients you **can't change** (a bank that only speaks SFTP). They upload over SFTP; the file lands in **your** bucket
- **DataSync:** move and sync whole datasets on a schedule (**hourly, daily, weekly**), keeping **permissions and metadata**
- Sources: NFS, SMB, **HDFS** (Hadoop), S3 API (other clouds). **Agent** needed from on-prem or another cloud; **no agent** AWS → AWS
- Targets: S3 (any class, incl. Glacier), EFS, FSx (all four)
- **10 Gbps** per agent, bandwidth limit available; slides show a Snow device (Snowcone, now discontinued) with the agent pre-installed

| Trigger | Answer |
|---|---|
| Partners upload over SFTP into S3, least operational overhead | Transfer Family (not SFTP on EC2) |
| SFTP users sign in with Active Directory | Transfer Family + AD |
| Plain FTP from the internet | Not allowed; FTP only inside a VPC |
| Sync on-prem NFS/SMB to EFS nightly, keep permissions | DataSync + on-prem agent |
| Copy EFS → FSx (AWS to AWS) | DataSync, **no agent** |
| Move data off a Hadoop cluster | DataSync (HDFS) |
| Network far too slow | Snowball |

**Trap:** "no agent" only applies AWS → AWS. Transfer Family vs DataSync is not "single files vs big data": it's outsiders uploading over FTP-style protocols vs you syncing datasets.

---

## Which service? The final decision table

| The question says | Answer |
|---|---|
| Move data offline, > ~1 week on the network | Snowball Edge Storage Optimized |
| Compute at a disconnected site | Snowball Edge Compute Optimized |
| Windows share, SMB, AD | FSx for Windows File Server |
| HPC / ML with data in S3 | FSx for Lustre |
| NFS + SMB + iSCSI, NetApp | FSx for NetApp ONTAP |
| ZFS, NFS only, < 0.5 ms | FSx for OpenZFS |
| On-prem files must become S3 objects | S3 File Gateway |
| On-prem iSCSI disks backed up to AWS | Volume Gateway |
| Replace physical tapes | Tape Gateway |
| Partners upload over SFTP / FTP | Transfer Family |
| Scheduled sync of whole datasets, keep metadata | DataSync |

## Commonly confused pairs

- **Snowball Storage vs Compute Optimized**: 210 TB for migrations vs 104 vCPUs / 416 GB / 28 TB for edge processing
- **OpsHub vs Step Functions**: manage Snow devices from your desktop vs orchestrate cloud workflows
- **Protocol vs file system**: SMB/NFS/iSCSI over the network vs NTFS/ext4/ZFS on the disk
- **Lustre vs NFS**: own parallel client, many servers at once vs one server
- **Scratch vs persistent**: can I afford to lose it? yes → scratch, no → persistent
- **Cached vs stored volumes**: full copy in S3 (cloud-first) vs full copy local (site-first)
- **File Gateway vs Volume Gateway**: browsable S3 objects vs raw blocks and EBS snapshots
- **ONTAP vs OpenZFS**: every protocol + dedup vs NFS only, no dedup
- **Transfer Family vs DataSync**: outsiders upload over FTP-style protocols vs you sync datasets on a schedule
- **DataSync agent**: on-prem or other cloud → yes; AWS → AWS → no
- **Glacier rule**: Snowball and File Gateway never write straight to Glacier; land in S3, then a lifecycle rule
