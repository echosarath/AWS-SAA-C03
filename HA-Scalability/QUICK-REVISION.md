# High availability and scalability quick revision (SAA-C03)

A one-page sheet of the facts to know by heart, in the same 6-topic order as the study doc and [`index.html`](index.html) (course slides 119–160).
Each topic has the **must-remember facts**, then **trigger → answer** pairs, then the **traps**.
Use the interactive page for diagrams and quizzes; use this one for a 10-minute read-through.

**Jump to:** [Numbers](#numbers-to-know-by-heart) ·
[1 Scalability and HA](#1-scalability-and-high-availability) · [2 Load balancers](#2-load-balancers) · [3 Sticky and cross-zone](#3-sticky-sessions-and-cross-zone-load-balancing) ·
[4 SSL and draining](#4-ssltls-sni-and-connection-draining) · [5 ASG](#5-auto-scaling-groups) · [6 Beyond the slides](#6-exam-topics-the-slides-dont-cover) ·
[Which load balancer?](#which-load-balancer-the-final-decision-table) · [Confused pairs](#commonly-confused-pairs)

---

## Numbers to know by heart

| Number | What it is |
|---|---|
| **2+ AZs** | Minimum for high availability |
| **200** | Default success code for a healthy target |
| **~100 ms vs ~400 ms** | NLB vs ALB latency |
| **6081** | GENEVE port (Gateway Load Balancer) |
| **300 s** | Default deregistration delay (range **1–3600 s**, **0** = off) |
| **300 s** | Default ASG scaling cooldown |
| **300 s** | Console default health check grace period |
| **1 hour** | Default lifecycle hook pause |
| **60 s** | Default ALB idle timeout (504 if the target is slower) |
| **2** | Static anycast IPs from Global Accelerator |
| **10% vs 25% / 6.25%** | 2 + 8 instances: cross-zone on vs off |

---

## 1. Scalability and High Availability

**Remember**
- **Vertical** = scale **up/down** (bigger instance, stop → change type → start); for **RDS, ElastiCache**, non-distributed apps; hardware ceiling
- **Horizontal** = scale **out/in** (more instances); for distributed systems; done by an **ASG + load balancer**
- **An ASG never changes instance size** (horizontal only)
- **HA** = at least **2 AZs**. **Passive:** standby waits (**RDS Multi-AZ**). **Active:** every copy serves (ASG + ELB across AZs)
- **Multi-AZ = HA. Multi-region = disaster recovery** (and global latency)
- Read replicas = scaling reads, not HA

**Trigger → answer**

| The question says | Answer |
|---|---|
| Survive an AZ / data center failure | ASG across 2+ AZs + ELB in the same AZs |
| App can't run on more than one server | Vertical scaling |
| Daily spike, pay only for what you use | Horizontal scaling with an ASG |
| DB fails over automatically, no reads on standby | RDS Multi-AZ (passive) |
| Survive a whole region outage | DR: backup & restore → pilot light → warm standby → active-active |

**Traps**
- "Multi-region for high availability": it's DR
- "ASG scales the instance up": it can't

---

## 2. Load balancers

**Remember**
- ELB = **managed** by AWS (upgrades, maintenance, HA): the least-overhead answer
- Health checks: **port + path**, healthy only on **200** (by default); ALB health checks are **per target group**
- **LB SG:** 80/443 from `0.0.0.0/0`. **EC2 SG:** 80 from **the LB's security group ID**
- **CLB:** deprecated, 4+7, one per app. **ALB:** layer 7. **NLB:** layer 4. **GWLB:** layer 3
- **ALB listener rules:** path, host, query string, headers, source IP; **redirect** 80 → 443; targets EC2, ECS, **Lambda** (HTTP ↔ JSON event), private IPs; **dynamic port mapping** for ECS; client IP in **X-Forwarded-For** (-Port, -Proto)
- **NLB:** TCP/UDP/TLS, millions of req/s, **static IP per AZ + Elastic IP**, targets EC2, IPs, **ALB**; keeps the client IP
- **GWLB:** third-party firewalls/IDS/IPS via **route tables**, **GENEVE 6081**, targets EC2/IPs

**Trigger → answer**

| The question says | Answer |
|---|---|
| Instances only reachable through the LB | EC2 SG source = LB SG |
| `/orders` and `/payments` to different services | ALB **path-based** rules |
| `api.` and `shop.` to different services | ALB **host-based** rules |
| UDP, millions of requests, ultra-low latency | NLB |
| Partners allowlist fixed IPs | NLB with Elastic IPs (or Global Accelerator) |
| Static IPs **and** ALB routing | NLB → ALB, or Global Accelerator → ALB |
| Expose a service with PrivateLink | Endpoint service on an **NLB** (in front of the ALB) |
| Inline firewalls, deep packet inspection | GWLB |
| Real client IP behind an ALB | X-Forwarded-For |
| Several CLBs, cut cost | One ALB with rules and target groups |
| Force HTTPS | Redirect action on the port 80 listener |

**Traps**
- "Routing policy" on an ALB: they're **listener rules** (routing policies are Route 53)
- An ALB can't have an Elastic IP
- PrivateLink endpoint service directly on an ALB: not possible
- WAF attaches to the ALB, **not** the NLB

---

## 3. Sticky sessions and cross-zone load balancing

**Remember**
- Stickiness on **CLB, ALB, NLB**; CLB/ALB use a **cookie** you set the expiry of; **NLB has no cookie** (connection-based)
- Downside: **uneven load**. Most scalable alternative: sessions in **ElastiCache / DynamoDB**
- Cookies: **AWSALB** (duration, ALB), **AWSELB** (duration, CLB), **AWSALBAPP** (app, LB-made), custom = any name except **AWSALB, AWSALBAPP, AWSALBTG**
- Cross-zone **on**: every instance gets the same share. **Off**: every AZ gets the same share
- **ALB:** on by default, free, can be off **per target group**. **NLB / GWLB:** off by default, **inter-AZ data charged** when on. **CLB:** off, free

> **The NLB cross-zone cost is inter-AZ data transfer per GB, not an hourly fee.**

**Trigger → answer**

| The question says | Answer |
|---|---|
| Users lose carts, quickest fix | Sticky sessions |
| Most scalable session handling | ElastiCache or DynamoDB |
| Uneven traffic across AZs | Turn on cross-zone |
| Higher bill after NLB cross-zone | Inter-AZ data transfer |
| One ALB target group must stay in-AZ | Cross-zone off on that target group |

**Traps**
- Naming your cookie AWSALBAPP
- "NLB cross-zone has an hourly fee"

---

## 4. SSL/TLS, SNI and connection draining

**Remember**
- Certificate on the load balancer (from **ACM**); **SSL termination** frees instance CPU; HTTP to targets inside the VPC (or re-encrypt)
- **SNI:** client sends the hostname in the TLS handshake → LB picks the certificate. **ALB, NLB, CloudFront**: yes. **CLB**: no (one certificate)
- NLB does SNI on TLS listeners but **can't route per host**
- **Deregistration delay** (ALB/NLB) = **connection draining** (CLB): no new requests, in-flight ones finish; **1–3600 s**, default **300**, **0** off

**Trigger → answer**

| The question says | Answer |
|---|---|
| Several HTTPS sites, one load balancer | ALB with SNI + host-based rules |
| Instances burn CPU on TLS | Terminate TLS on the LB, ACM certificate |
| CLB with two certificates | Move to an ALB |
| 10-minute uploads cut off on scale-in | Deregistration delay ≥ 600 s |
| Sub-second requests, instances linger | Deregistration delay a few seconds / 0 |

**Traps**
- "An NLB can't serve HTTPS": it can (TLS listener + SNI)

---

## 5. Auto Scaling Groups

**Remember**
- ASG is free; scales out/in between **min** and **max** (hard limits); **desired** moves in between
- Registers instances in the **target group** automatically; replaces unhealthy ones
- **Launch template:** AMI, instance type, user data, EBS, security groups, key pair, IAM role, subnets, LB info (launch configurations are legacy)
- **Health checks:** EC2 status (default, misses crashed apps) · **ELB** (replaces crashed apps) · custom
- **Policies:** **target tracking** (least setup) · simple · step · **scheduled** (known time) · **predictive** (recurring pattern)
- **Metrics:** CPUUtilization, **RequestCountPerTarget**, Network In/Out, custom; SQS → **backlog per instance** (ApproximateNumberOfMessagesVisible ÷ instances)
- **Cooldown** 300 s (target tracking/step: **instance warmup**); pre-baked AMI → shorter cooldown
- **Lifecycle hooks:** **Pending:Wait** (install, register) and **Terminating:Wait** (copy logs); 1 h default; complete-lifecycle-action
- **Instance refresh:** new launch template version → rolling replacement with **minimum healthy %** and warm-up

**Trigger → answer**

| The question says | Answer |
|---|---|
| Keep CPU at ~40%, least setup | Target tracking |
| Spike every Friday 6 pm | Scheduled action before 6 pm |
| Recurring pattern, scale ahead | Predictive scaling |
| Crashed app not replaced | ELB health checks on the ASG |
| ASG overshoots | Cooldown / instance warmup |
| Policy wants fewer than min | Stays at min |
| SQS backlog, CPU low | Backlog per instance, target tracking |
| Install before traffic / copy logs before termination | Lifecycle hooks |
| Roll out a new AMI gradually | Instance refresh |

**Traps**
- Launch template ≠ lifecycle hook (what to launch vs pause to run steps)
- Detaching/reattaching the ASG doesn't replace instances

---

## 6. Exam topics the slides don't cover

| Topic | Remember | Trigger |
|---|---|---|
| **Termination policy** | AZ with most instances → oldest launch template → closest to billing hour | "Which instance goes first?" |
| **Health check grace period** | Wait before acting on health checks | "New instances killed before the app starts" |
| **Warm pools** | Pre-initialised **Stopped** instances; pay only EBS | "Long boot, faster scale-out, lowest cost" |
| **Mixed instances** | On-Demand base + % above base, rest **Spot** (price-capacity-optimized), several types | "Cheap stateless tier with a baseline" |
| **Scale-in protection / Standby / suspend** | Protect on scale-in; Standby to troubleshoot; suspend ReplaceUnhealthy | "Debug without the ASG killing it" |
| **ALB authentication** | Cognito user pools or OIDC on the HTTPS listener | "Add login, least code" |
| **WAF** | On ALB, API Gateway, CloudFront, AppSync; **not NLB** | "SQL injection / XSS on the ALB" |
| **Weighted target groups** | 90/10 split in one forward action | "Canary, quick rollback" |
| **5xx codes** | **502** bad response · **503** no healthy targets · **504** timeout | "503 from the ALB" |
| **Logs and metrics** | Access logs → S3 (off by default); HealthyHostCount, TargetResponseTime; CLB SurgeQueueLength/SpilloverCount | "Audit every request" |
| **Global Accelerator** | 2 static anycast IPs in front of ALB/NLB, fast regional failover | "Static IPs for an ALB app worldwide" |

Also: **slow start** (30–900 s ramp-up), **least outstanding requests** routing, **NLB security groups**, **X-Amzn-Trace-Id**.

---

## Which load balancer? The final decision table

| | ALB | NLB | GWLB | CLB |
|---|---|---|---|---|
| Layer | 7 | 4 | 3 | 4 + 7 |
| Protocols | HTTP, HTTPS, HTTP/2, WebSocket | TCP, UDP, TLS | IP (GENEVE 6081) | HTTP, HTTPS, TCP, SSL |
| Static IP | No | Yes (+ Elastic IP) | No | No |
| Targets | EC2, ECS, Lambda, IPs | EC2, IPs, ALB | EC2, IPs | EC2 |
| Client IP | X-Forwarded-For | Preserved | Transparent | X-Forwarded-For |
| Cross-zone default | On, free | Off, data charged | Off, data charged | Off, free |
| SNI | Yes | Yes | n/a | No |
| WAF | Yes | No | No | No |

**One-line rule:** HTTP routing → **ALB**; TCP/UDP, speed, static IPs, PrivateLink → **NLB**; inline appliances → **GWLB**; CLB → never for anything new.

---

## Commonly confused pairs

| Pair | The question it answers | Answer |
|---|---|---|
| Multi-AZ vs multi-region | AZ failure, or region failure? | AZ → HA (Multi-AZ); region → DR |
| RDS Multi-AZ vs read replicas | Failover, or read scaling? | Failover → Multi-AZ; reads → replicas |
| Path-based vs host-based | `/orders` or `orders.example.com`? | Path vs host listener rules |
| Listener rules vs routing policies | ALB or Route 53? | ALB → rules; Route 53 → policies |
| X-Forwarded-For vs NLB | Need the client IP? | ALB → header; NLB keeps it |
| Sticky sessions vs ElastiCache | Quickest, or most scalable? | Quickest → sticky; scalable → shared store |
| Cross-zone cost ALB vs NLB | Who charges? | NLB/GWLB charge inter-AZ data; ALB free |
| Deregistration delay vs cooldown | LB draining, or ASG pause? | Draining → delay (LB); scaling pause → cooldown (ASG) |
| Cooldown vs grace period | Stop overshooting, or don't kill booting instances? | Overshoot → cooldown; booting → grace period |
| Lifecycle hook vs launch template | Pause to run steps, or what to launch? | Steps → hook; config → template |
| Instance refresh vs new ASG | Roll a new AMI in place? | Instance refresh |
| Scheduled vs predictive | Known time, or recurring pattern? | Known → scheduled; recurring → predictive |
