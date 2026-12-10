# CloudFront and Global Accelerator quick revision (SAA-C03)

A one-page sheet of the facts to know by heart, in the same 2-topic order as the study doc and [`index.html`](index.html).
Each topic has the **must-remember facts**, then **trigger → answer** pairs, then the **traps**.
Use the interactive page for diagrams and quizzes; use this one for a 10-minute read-through.

**Jump to:** [Numbers](#numbers-to-know-by-heart) · [1 CloudFront](#1-amazon-cloudfront) · [2 Global Accelerator](#2-aws-global-accelerator) ·
[Which service?](#which-service-the-final-decision-table) · [Confused pairs](#commonly-confused-pairs) · [Still to study](#still-to-study)

---

## Numbers to know by heart

| Number | What it is |
|---|---|
| **2** | Static Anycast IPs per Global Accelerator |
| **< 1 minute** | Global Accelerator regional failover, with no DNS change |
| **0–100%** | Global Accelerator traffic dial, per endpoint group (region) |
| **100 / 200 / All** | CloudFront price classes: NA + Europe / most regions / every edge |
| **403** | What CloudFront returns to a viewer blocked by geo restriction |
| **500, 502, 503, 504** | Typical errors that trigger origin group failover |
| **GET, HEAD, OPTIONS** | The only requests an origin group fails over |
| **1,000 paths a month** | Free invalidation paths; after that you pay per path |
| **15 minutes, 99.99%** | S3 Replication Time Control guarantee (plain CRR isn't instant) |
| **us-east-1** | Where the ACM certificate for a CloudFront custom domain must live |
| **~$3,000 a month** | Shield Advanced (Shield Standard is free) |

---

## 1. Amazon CloudFront

**Remember**
- **CDN:** caches content at **edge locations** (hundreds of points of presence) to improve read performance
- **Shield Standard** is free and on by default (network-level DDoS such as SYN floods); **WAF web ACL on the distribution** filters requests (SQL injection, rate-based rules)
- **Origins:** **S3 bucket** (secured with **OAC**), **VPC origin** (private ALB, NLB, EC2 reached by ARN; VPC needs an **IGW attached**), **custom origin** (S3 website endpoint, public ALB, any HTTP backend)
- **OAC:** bucket policy allows `cloudfront.amazonaws.com` with `AWS:SourceArn` = your distribution; Block Public Access on; with **SSE-KMS** also a **KMS key policy** that lets CloudFront decrypt
- **OAC replaces OAI.** OAI can't use SSE-KMS objects
- OAC only works with the bucket's **REST endpoint**, not a static website endpoint
- **Geo restriction:** allow list **or** block list (one at a time), third-party GeoIP database, blocked viewers get **403**
- **Price classes:** All, 200 (drops South America, Australia, NZ), 100 (North America and Europe only). Users outside are **still served**, from the nearest included edge
- **Invalidation:** `/*` or specific paths; costs money past the free tier, takes time, empties caches
- **Versioned file names** (`app.v43.js`): new name = new cache key; long TTL on bundles, short TTL on `index.html`
- **Origin group:** primary + secondary; fails over on 5xx or timeout, for GET, HEAD, OPTIONS
- **CloudFront vs S3 CRR:** CloudFront caches for the TTL, global, static content; CRR copies in near real time to the regions you set up, dynamic content, read-only replicas

**Trigger → answer**

| The question says | Answer |
|---|---|
| Users must reach S3 **only through CloudFront** | OAC + bucket policy with `AWS:SourceArn` |
| …and the objects are **SSE-KMS** | OAC (not OAI) **+ KMS key policy** |
| Private ALB / EC2, **never reachable from the internet**, no IP lists or secret headers | **VPC origin** |
| S3 **static website hosting** behind CloudFront | Custom origin; bucket stays public |
| Content only in **a few countries** | Geo restriction, **allow list** |
| **Frequent deploys**, latest version immediately, **most cost-effective** | **Versioned file names** |
| **SQL injection / HTTP floods at the edge** | **WAF web ACL on the distribution** (managed SQLi rules + rate-based rule) |
| DDoS protection at **no extra cost** | Shield Standard (already on) |
| Data changes every few seconds, **never stale**, **two regions** | **S3 Cross-Region Replication** |
| Guaranteed replication time | **S3 Replication Time Control** |
| **Cut the CloudFront bill**, users mostly NA/EU, others must still reach it | **Price Class 100** |
| CloudFront with **automatic failover** | **Origin group** |

**Traps**
- "Configure OAC" alone is half an answer: bucket policy **and**, for SSE-KMS, the **KMS key policy**
- Restricting the bucket to CloudFront's **IP prefix list** lets **any** distribution in
- A **lower TTL** still serves stale files and drops the cache hit ratio
- **WAF on the ALB** blocks only once traffic has reached the region; "at the edge" = WAF on the distribution
- Shield Standard does **not** stop SQL injection or HTTP floods
- **Geo restriction blocks** users; price classes don't
- **S3 Transfer Acceleration** speeds up uploads, not reads

---

## 2. AWS Global Accelerator

**Remember**
- Problem: global users reach an app over the **public internet**, through many hops → latency
- **Anycast IP:** many servers share one IP and the **nearest** answers (unicast = one server, one IP)
- **2 static Anycast IPs** → nearest **edge location** → **AWS network** → your app
- **Endpoints:** Elastic IP, EC2, ALB, NLB, public or private. **Not S3.** **No caching**
- **Benefits:** consistent performance, **no client cache issues** (IPs never change), **health checks** with failover in **under a minute**, only **2 IPs to allow-list**, **Shield** DDoS protection
- **No WAF** on Global Accelerator
- **Client IP preservation:** endpoints see the real source IP
- **Endpoint group** per region; **traffic dial** shifts a % **between regions**; **endpoint weights** split **within** a region

**Trigger → answer**

| The question says | Answer |
|---|---|
| **UDP** / non-HTTP TCP, global users, lag | Global Accelerator |
| A **fixed set of IPs** partners can allow-list | Global Accelerator (2 static Anycast IPs) |
| Fail over between regions **within a minute**, **no client or DNS change** | Global Accelerator health checks |
| Send **10% of traffic** to a new region, then increase | **Traffic dial** |
| Split traffic between endpoints **in one region** | **Endpoint weights** |
| Endpoints must see the **client's source IP** | Global Accelerator client IP preservation |
| Gaming (UDP), **IoT (MQTT)**, **VoIP** | Global Accelerator |
| Static files from **S3** worldwide | **CloudFront** (GA can't point at S3) |
| **Cache** + **WAF** + failover for an HTTP app | **CloudFront + WAF + origin group** |

**Traps**
- It's **Anycast**, not unicast
- **Route 53 weighted/failover** records depend on DNS caching and bypass the accelerator's static IPs
- "Global Accelerator + WAF" is impossible; WAF goes on the ALB or on CloudFront

---

## Which service? The final decision table

| | CloudFront | Global Accelerator |
|---|---|---|
| Content | Caches at the edge (static and dynamic) | No caching; proxies packets |
| Protocols | HTTP and HTTPS | TCP and UDP (HTTP too) |
| IP addresses | Changing IPs behind a DNS name | Two static Anycast IPs |
| WAF | Yes, on the distribution | No (only Shield) |
| Targets | S3, ALB, EC2, VPC origins, custom HTTP | EC2, ALB, NLB, Elastic IPs; not S3 |
| Failover | Origin groups, per request | Health checks, regional, under a minute |
| Typical use | Websites, APIs, media, WAF at the edge | Gaming (UDP), IoT (MQTT), VoIP, static IPs, fast failover |

**One-line rule:** caching, WAF or S3 → **CloudFront**. Static IPs, UDP/TCP, client IP or sub-minute regional failover → **Global Accelerator**.

---

## Commonly confused pairs

| Pair | The question it answers | Answer |
|---|---|---|
| OAC vs OAI | Is the bucket SSE-KMS encrypted? | Always OAC; OAI can't use SSE-KMS |
| Invalidation vs versioned names | Frequent deploys, cost-effective? | Versioned file names; invalidation for the odd emergency |
| CloudFront vs S3 CRR | Static and global, or dynamic in a few regions? | Static/global → CloudFront; dynamic, never stale, few regions → CRR |
| Price class vs geo restriction | Cut cost, or block users? | Cost → price class; block → geo restriction |
| Shield vs WAF | Network DDoS, or bad requests? | SYN floods → Shield; SQL injection, HTTP floods → WAF |
| Traffic dial vs endpoint weights | Between regions, or within one? | Between → dial; within → weights |
| Origin group vs Global Accelerator failover | Need caching or WAF too? | Yes → CloudFront origin group; no, need static IPs/UDP → GA |

---

## Still to study

Not covered in the session yet, but tested on the exam:

- **Signed URLs vs signed cookies:** one file vs many files, for paying or logged-in users
- **CloudFront Functions vs Lambda@Edge:** lightweight header and URL tweaks vs heavier logic at the edge
- **Cache behaviours:** different settings or origins per path (`/api/*` vs `/images/*`)
- **HTTPS:** the ACM certificate for a custom domain on CloudFront must be in **us-east-1**
- **Field-level encryption:** encrypts sensitive form fields at the edge
