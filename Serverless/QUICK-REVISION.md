# Serverless in AWS: quick revision

One page of the facts to know by heart for SAA-C03, in the order of the course deck (53 slides), with the cross-topic recaps and the exam topics the slides do not cover. Built from the voice study session of 18 December 2026 (23 of 31 quiz questions right).

## Numbers and rules to know

- Lambda: **15 min** max · **128 MB – 10 GB** memory (more memory = more CPU) · **1,000** concurrent per account **per region** (soft) · **50 MB** zipped / **250 MB** unzipped · **10 GB** container image and /tmp · env vars **4 KB**.
- Async throttles retried up to **6 h** (backoff 1 s → 5 min), then DLQ/destination. Async function errors: **2** retries.
- Free tier: **1M** requests + **400,000 GB-s** per month.
- Provisioned concurrency ≤ reserved concurrency; provisioned is billed while idle; SnapStart is free (Java, Python, .NET).
- CloudFront Functions **< 1 ms**, viewer events only · Lambda@Edge **5 s / 30 s**, authored in **us-east-1**.
- DynamoDB item **400 KB** · Streams **24 h** vs Kinesis **1 year** · PITR **35 days** · DAX TTL **5 min** · restore = **new table**.
- API Gateway **29 s** timeout · **10,000** req/s per region (soft) · cache **300 s** default, max **1 h** (REST only).
- Step Functions Standard **1 year** · Express **5 min**.

## 1. AWS Lambda

_Short, event-driven functions with no servers: 15 minutes max, billed per request and GB-second. The exam lives in the details: concurrency and throttling, cold starts (provisioned vs SnapStart), edge functions, and what changes once Lambda sits in your VPC._

**Slide 1-2, What's serverless**
- Serverless does not mean no servers: AWS provisions, scales and patches them, and you pay per use.
- Started as FaaS (Lambda), now covers anything managed: databases, messaging, storage.
- **Exam trigger:** “least operational overhead” / “no servers to manage” → pick from the serverless list.

**Slide 3, Serverless in AWS**
- Lambda, DynamoDB, Cognito, API Gateway, S3, SNS & SQS, Kinesis Data Firehose, Aurora Serverless, Step Functions, Fargate.
- Diagram: users get static content from S3, call a REST API on API Gateway → Lambda → DynamoDB, and log in with Cognito.
- Trap: Firehose is in the list, Kinesis Data Streams is not. Provisioned KDS means you size shards yourself.
- Recap (KDS): provisioned = per shard 1 MB/s or 1,000 records/s in, 2 MB/s out, scaled manually, billed per shard-hour. On-demand = 4 MB/s default, scales on the last 30 days' peak, still billed per stream-hour, so never zero.

**Slide 4, Why Lambda**
- EC2: virtual servers, limited by RAM and CPU, always running, scaling needs intervention.
- Lambda: virtual functions, limited by time (**15 min max**), on demand, scaling automated.
- Longer than 15 min → Fargate, AWS Batch, or Step Functions to chain steps. Container + long-running → Fargate.

**Slide 5, Benefits**
- Pay per request and compute time. Free tier: 1M requests and **400,000 GB-seconds** per month.
- Integrated with the whole AWS suite and many languages, monitored with CloudWatch.
- Up to 10 GB RAM. **More RAM also means more CPU and network**, so a slow CPU-bound function → increase memory.

**Slide 6, Language support**
- Node.js, Python, Java, C# / PowerShell, Ruby, plus a custom runtime (Rust, Go).
- Container images (up to 10 GB) must implement the Lambda Runtime API. Arbitrary Docker images → ECS / Fargate.

**Slide 7, Integrations**
- Don't memorise the list. Learn how each source calls Lambda:
  - **Synchronous** (caller waits): API Gateway, ALB.
  - **Asynchronous** (fire and forget): S3, SNS, EventBridge.
  - **Poll-based** (Lambda polls the source): SQS, Kinesis, DynamoDB Streams.
- Target-group oddities: an ALB can target Lambda, an NLB cannot. An NLB can target an ALB.

**Slide 8-9, Examples: thumbnail and CRON**
- Thumbnail: new image in S3 → Lambda → thumbnail to S3 + metadata (name, size, date) to DynamoDB.
- CRON: an EventBridge scheduled rule triggers Lambda every hour.

**Slide 10, Pricing**
- $0.20 per 1M requests after the free 1M. Duration billed in 1 ms steps: $1.00 per 600,000 GB-s after the free 400,000.
- 400,000 GB-s = 400,000 s at 1 GB, or 3,200,000 s at 128 MB.
- Cost angle: Lambda wins for spiky or low traffic. Steady, heavy traffic all day → EC2 / Fargate is usually cheaper.

**Slide 11, Limits (per region)**
- Memory 128 MB – 10 GB in 1 MB steps (128 MB is the floor; tiny scripts still fit and cost almost nothing).
- Timeout 900 s. Env vars 4 KB. /tmp 512 MB – 10 GB.
- **Concurrency 1,000 per account per region** (soft limit). Two regions = 1,000 each.
- Deployment: 50 MB zipped, 250 MB unzipped. Use /tmp to load other files at startup.

**Slide 12, Concurrency and throttling**
- **Reserved concurrency** (per function) caps the function and also guarantees it that much.
- Over the limit → throttle. Sync → 429 ThrottleError to the caller. Async → retried automatically, then the DLQ.
- DLQ = an SQS queue (keeps messages up to 14 days) or an SNS topic. Async *function errors* get 2 retries by default.
- Newer answers prefer **Lambda destinations** over a DLQ: they also cover success.

**Slide 13, Concurrency issue**
- Without a reserved limit, one busy function (behind the ALB) can take all 1,000 and throttle API Gateway and SDK/CLI callers.
- Fix: reserved concurrency on the noisy function, or SQS in front to absorb the spike.

**Slide 14, Concurrency and async invocations**
- Throttles (429) and system errors (500s): Lambda puts the event back on its own internal queue and retries for **up to 6 hours**.
- Backoff grows exponentially from 1 s to at most 5 min. The caller (e.g. S3) never sees the 429.

**Slide 15, Cold starts and provisioned concurrency**
- Lifecycle: Init → Invoke → Shutdown. **Init runs only when a new environment starts**. Warm environments go straight to invoke, so create DB connections and SDK clients outside the handler.
- Cold start: big init (code, dependencies, SDK) → the first request on a new instance is slow.
- **Provisioned concurrency**: environments initialised in advance and kept ready, so zero cold starts. Billed even when idle. Set on a version or alias, never $LATEST. Application Auto Scaling can manage it (schedule or target utilisation).
- **Memory hook (seats):** reserved = how many seats the function owns. Provisioned = how many of those seats are already warm. Provisioned ≤ reserved. E.g. reserved 200, provisioned 50: requests 1-50 are instant, 51-200 may cold start, 201 is throttled.

**Slide 16, Reserved vs provisioned diagram**
- Reserved carves a fixed slice out of the account pool for DEV and PROD functions. Other functions share what's left (unreserved).
- Both are set per function, not per caller. To give callers different warm capacity, point each at its own alias with its own provisioned number.

**Slide 17, SnapStart**
- Java, Python, .NET. Up to 10× faster startup, no extra cost.
- At publish, Lambda initialises the function and snapshots memory and disk. On a cold start it restores from the snapshot instead of running init.
- Nothing sits idle (unlike provisioned). Much faster, but not quite zero. Can't be combined with provisioned concurrency on the same version.
- **Exam trigger:** Java/Python/.NET + slow startup + lowest cost → SnapStart. Consistent low latency in any language, cost no object → provisioned concurrency.

**Slide 18-19, Customization at the edge**
- Edge functions are code attached to CloudFront that runs close to users. Two kinds: CloudFront Functions and Lambda@Edge. Serverless, deployed globally, pay per use.
- Use cases list (security, SEO, routing, bot mitigation, image transforms, A/B testing, auth, analytics): don't memorise. What matters is which of the two fits.
- Recap: CloudFront = layer 7, caching, HTTP, WAF + Shield. Global Accelerator = layer 4 (transport), 2 static anycast IPs, UDP/non-HTTP, gaming, fast regional failover, Shield only. For WAF with GA, put WAF on the ALB behind it.

**Slide 20-23, CloudFront Functions vs Lambda@Edge**
- **CloudFront Functions**: JavaScript, millions of req/s, < 1 ms, 2 MB memory, 10 KB package, viewer request/response only, **no network, no request body**, about 1/6 the price, free tier.
- **Lambda@Edge**: Node.js/Python, thousands of req/s, 5 s (viewer) / 30 s (origin), 128 MB – 10 GB, viewer **and origin** triggers, network and file system access, request body, 3rd-party libraries (AWS SDK). No free tier.
- Viewer request = after CloudFront receives the client's request. Viewer response = before CloudFront answers the client. Origin request/response = between CloudFront and the origin.
- **Exam trigger:** header rewrite, redirect, cache-key normalisation, simple JWT check at huge scale and cheap → CloudFront Functions. Needs to call a DB or external service, read the body, or touch origin events → Lambda@Edge.
- Lambda@Edge is authored in **us-east-1** and replicated. Recap: CloudFront's control plane is in us-east-1, so its ACM cert lives there too. Same for an edge-optimized API Gateway. A regional API or ALB uses a cert in its own region.

**Slide 24, Lambda by default**
- By default Lambda runs in an AWS-owned VPC. It has internet and reaches DynamoDB, but not your private RDS, ElastiCache or internal ELB.

**Slide 25, Lambda in VPC**
- Give it the VPC ID, subnets and security groups. Lambda creates ENIs in your subnets.
- **Trap:** in your VPC, Lambda has **no internet**, even in a public subnet (it never gets a public IP). Fix: private subnet + NAT gateway in a public subnet.
- Recap: S3 / DynamoDB privately → **gateway endpoint** (free, route-table entry, only those two). Everything else → interface endpoint (paid).
- Recap: PrivateLink exposes a service to many VPCs, overlapping CIDRs fine, no peering. The provider needs an NLB, the consumer creates an interface endpoint, and traffic flows one way.

**Slide 26, Lambda with RDS Proxy**
- Many Lambdas → too many DB connections. RDS Proxy pools and shares them.
- Cuts failover time by up to 66% and keeps connections. Enforces IAM auth with credentials in Secrets Manager.
- **Never publicly accessible**, so the Lambda must be in your VPC. The proxy's security group allows inbound from the Lambda's security group.

**Slide 27, Invoking Lambda from RDS & Aurora**
- The DB itself calls Lambda on data events (e.g. an INSERT → Lambda → SES welcome email).
- Only **RDS for PostgreSQL** and **Aurora MySQL**. The DB needs outbound network access to Lambda (public, NAT GW, VPC endpoint) and permissions (Lambda resource-based policy + IAM).

**Slide 28, RDS Event Notifications**
- About the **instance**, not the data: created, stopped, started, failover, snapshot, parameter group, security group, RDS Proxy, custom engine version.
- Near real-time (up to 5 min), delivered to SNS or EventBridge (then SQS, Lambda…). Data events → invoke Lambda from the DB instead.

**Provisioned concurrency vs SnapStart vs reserved**

|   | Reserved | Provisioned | SnapStart |
|---|---|---|---|
| What it does | Caps and guarantees concurrency | Keeps environments initialised and warm | Restores from a snapshot on cold start |
| Cold start | No effect | Zero | Much shorter, not zero |
| Cost | Free | Paid all the time it's on | No extra cost |
| Languages | Any | Any | Java, Python, .NET |
| Set on | Function | Version or alias | Published version |

**CloudFront Functions vs Lambda@Edge**

|   | CloudFront Functions | Lambda@Edge |
|---|---|---|
| Runtime | JavaScript | Node.js, Python |
| Scale | Millions req/s | Thousands req/s |
| Triggers | Viewer request/response | Viewer + origin request/response |
| Max time | < 1 ms | 5 s viewer / 30 s origin |
| Memory / package | 2 MB / 10 KB | 128 MB – 10 GB / 1 – 50 MB |
| Network, file system, body | No | Yes |
| Price | Free tier, ~1/6 of @Edge | Per request + duration |

**Who is denied? Execution role vs resource-based policy**

| Symptom | Fix |
|---|---|
| Lambda can't write to DynamoDB / read S3 | Execution role (what Lambda can do) |
| S3 / SNS / another account can't invoke Lambda | Resource-based policy on the function (who can call it) |
| Lambda in a private subnet can't reach the internet | NAT gateway; IAM can't open a network path |

- **Exam topics the slides do not cover:**
  - **Layers**: share common code or dependencies (e.g. pandas) across functions. Trigger: “share libraries across functions”.
  - **Function URLs**: built-in HTTPS endpoint for one function, no API Gateway. Simplest and cheapest, but no API keys, usage plans or caching.
  - **EFS with Lambda**: shared, persistent files across invocations (/tmp is per environment). Function must be in a VPC, connects through an EFS access point.
  - **Execution role vs resource-based policy**: the role is what Lambda can do. The resource policy is who can invoke Lambda (S3, SNS, API Gateway, other accounts).
  - **Versions and aliases**: a published version is frozen. An alias (e.g. prod) points at a version and can split traffic 90/10 for a canary. CodeDeploy automates the shift.
- **Exam trigger:** “gradually shift traffic to a new Lambda version” → weighted alias. Route 53 is DNS (cached, imprecise), and Lambda isn't a DNS target.
- **Where you got confused:**
  - DLQ retention: 6 h is how long Lambda retries a throttled async event, not how long messages sit in the DLQ (SQS keeps them up to 14 days).
  - Thought init runs on every invoke. It only runs on a new environment.
  - Reserved vs provisioned: both are per function, not per caller. Provisioned sits inside reserved.
  - Thought an ENI gets Lambda out to DynamoDB. It only puts Lambda in the VPC; use a gateway endpoint.
  - Q2: used a DLQ for a traffic spike. A DLQ is for failed messages; the fix is reserved concurrency.
  - Q4: picked the bucket policy, then the execution role. S3 is the caller, so the function's resource-based policy must allow it.
  - Swapped the supported engines: it's RDS for PostgreSQL and Aurora MySQL.

**Quiz (9), answers**

1. Java cold starts, lowest cost → **Enable SnapStart** ✅
2. Noisy SQS function starves login → **Reserved concurrency** ❌
3. Private Lambda calls a 3rd-party API → **B. A NAT gateway in a public subnet, with a route from the private subnet** ✅
4. S3 uploads don't trigger the function → **The function's resource-based policy** ❌
5. 40-minute nightly job, serverless → **B. An EventBridge schedule that triggers an ECS task on Fargate** ✅
6. CPU-heavy function is slow → **A. Increase the function's memory** ⚠️
7. Send 10% to the new version → **B. Publish a new version and point an alias at both versions with a 90/10 weighted split** ✅
8. Security header at millions of req/s → **CloudFront Functions** ✅
9. Lambda exhausts Aurora connections → **RDS Proxy** ✅

## 2. Amazon DynamoDB

_Serverless NoSQL with single-digit-millisecond latency. Know the keys and indexes, the two capacity modes, DAX vs ElastiCache, Streams vs Kinesis, and Global Tables against Aurora Global Database._

**Slide 29, Amazon DynamoDB**
- Fully managed, highly available, replicated across multiple AZs. NoSQL, not relational, with transaction support.
- Millions of req/s, trillions of rows, 100s of TB. Single-digit-ms latency. IAM for security. Low cost, auto scaling, no patching.
- Table classes: Standard and Infrequent Access (IA).

**Slide 30, Basics**
- Made of tables. Each table has a primary key chosen at creation. Infinite items (rows); attributes can be added over time and can be null.
- **Max item size 400 KB.** Bigger objects (images) go in S3, with the S3 pointer stored in DynamoDB.
- Types: scalar (String, Number, Binary, Boolean, Null), document (List, Map), set (String, Number, Binary set).
- **So schemas can evolve rapidly**, the key NoSQL point.

**Slide 31, Table example**
- Primary key = partition key alone, or partition key + sort key (e.g. User_ID + Game_ID). The same partition key can repeat; the combination must be unique.
- Pick a high-cardinality partition key (e.g. user ID) so traffic spreads and no partition gets hot.

**Slide 32, Read/write capacity modes**
- **Provisioned (default)**: you set reads/writes per second (RCU/WCU), plan ahead, can add auto scaling. Steady, predictable traffic → provisioned + auto scaling, the cheaper option.
- **On-demand**: scales automatically, no planning, pay per request, more expensive. Unpredictable, spiky or brand-new workloads.
- Recap: provisioned vs on-demand also appears in Kinesis (shards vs on-demand, which still bills per stream-hour), Aurora (provisioned vs Serverless), EFS throughput (provisioned vs elastic), EBS io1/io2 (Provisioned IOPS), Redshift and MSK (provisioned vs serverless). Same rule: steady → provisioned, unpredictable → on-demand. In Lambda, “provisioned” means warm environments, not throughput.

**Slide 33, DAX**
- Fully managed, highly available, in-memory cache for DynamoDB. Solves read congestion. **Microsecond** latency for cached data.
- Compatible with the DynamoDB API: you swap in the DAX client, but no caching logic in your code. 5-minute default TTL.
- **Reads only**: no help for write-heavy tables. Strongly consistent reads bypass it.

**Slide 34, DAX vs ElastiCache**
- DAX: individual objects and query/scan results.
- ElastiCache: results you computed, like aggregations, with caching logic you write in the app.

**Slide 35, Stream processing**
- An ordered stream of item-level changes (create/update/delete).
- Use cases: react in real time (welcome email), usage analytics, insert into derivative tables, cross-region replication, invoke Lambda.
- **DynamoDB Streams**: 24 h retention, limited number of consumers, processed by Lambda triggers or the Kinesis adapter (KCL).
- **Kinesis Data Streams (newer)**: 1 year retention, many consumers, processed by Lambda, Kinesis Data Analytics, Firehose, Glue Streaming ETL.

**Slide 36, DynamoDB Streams diagram**
- Processing layer (KCL adapter or Lambda) → SNS for notifications, another DynamoDB table for filtered/transformed data, OpenSearch.
- **Trap:** DynamoDB Streams can't go straight into Firehose. To land changes in S3, Redshift or OpenSearch with no code: table → Kinesis Data Streams → Firehose.
- Recap (Firehose): delivers to S3, Redshift (via S3 + COPY), OpenSearch, Splunk, HTTP endpoints. Near real-time because it buffers. Fully managed, scales automatically, optional Lambda transform. No storage, so no replay; replay needs Data Streams.

**Slide 37, Global Tables**
- Low-latency access in multiple regions. **Active-active**: apps read and write in any region.
- Replication is asynchronous (usually under a second); last writer wins on conflicts.
- **Must enable DynamoDB Streams first**: each region's stream is replayed into the other regions. No stream, nothing to replicate from.
- **⚠ Big point: Global Tables vs Aurora Global Database.** DynamoDB: every region takes writes; if one fails, send traffic elsewhere, no promotion step. Aurora Global: one primary region takes writes, up to 5 read-only secondaries; if the primary fails you promote a secondary (under a minute). Write forwarding only passes writes to the primary. “Write in multiple regions” → DynamoDB Global Tables. “Relational + cross-region DR” → Aurora Global.

**Slide 38, TTL**
- Automatically deletes items after an expiry timestamp (epoch). Use cases: keep only current items, regulatory rules, web sessions.
- TTL deletes are **free** (no WCU) but **not instant**: can take days, so filter expired items out of reads.
- Deletes appear in the stream: archive expired items to S3 = TTL + Streams + Lambda.
- Recap (TTL elsewhere): CloudFront cache TTL, Route 53 record TTL, DAX (5 min default), ElastiCache key TTL, API Gateway cache (300 s default, max 1 h). Everywhere it means how long data counts as fresh. Only in DynamoDB does it delete the item.

**Slide 39, Backups for disaster recovery**
- **PITR**: continuous, optional, last 35 days, restore to any time in the window.
- **On-demand**: full backups kept until deleted, no performance impact, can be managed in AWS Backup (cross-region copy).
- **A restore always creates a new table.**
- Recap (AWS Backup): central, automated backups across EC2, EBS, S3, RDS, Aurora, DynamoDB and more. Backup plans set frequency, window, cold-storage transition and retention. Cross-account and cross-region. **Backup Vault Lock** in compliance mode = WORM: nobody can delete backups, not even root.

**Slide 40, Integration with S3**
- **Export to S3**: **requires PITR**, any point in the last 35 days, **uses no read capacity**, DynamoDB JSON or ION. Then Athena for analysis, snapshots for auditing, ETL before importing back.
- **Import from S3**: CSV, DynamoDB JSON or ION. **Uses no write capacity**, creates a new table, errors logged to CloudWatch Logs.

**Slide 41, Example: serverless API**
- Client → (REST API) API Gateway → (proxy requests) Lambda → (CRUD) DynamoDB.

**GSI vs LSI (not in the slides)**

|   | GSI (global secondary index) | LSI (local secondary index) |
|---|---|---|
| Partition key | Any attribute, new key | Same as the table |
| Sort key | Any | Different from the table |
| When | Any time, even on an existing table | Only at table creation |
| Capacity | Its own | Shares the table's |
| Consistency | Eventually consistent only | Strong or eventual |
| Exam wording | “New query pattern on an existing table” | “Same customer, sorted by date instead” |

**DynamoDB Streams vs Kinesis Data Streams for DynamoDB**

|   | DynamoDB Streams | Kinesis Data Streams |
|---|---|---|
| Retention | 24 hours | Up to 1 year |
| Consumers | A few | Many |
| Feeds Firehose | No | Yes |
| Exam wording | Trigger a Lambda on each change | Keep months of changes, many teams consume |

**Multi-region databases**

|   | DynamoDB Global Tables | Aurora Global Database |
|---|---|---|
| Writes | Every region (active-active) | Primary region only |
| Regional failure | Send traffic elsewhere, nothing to promote | Promote a secondary (< 1 min) |
| Replication | Async, < 1 s, last writer wins | Async, < 1 s |
| Prerequisite | DynamoDB Streams | Aurora engine |
| Exam wording | “Write in multiple regions” | “Relational, cross-region DR” |

- **Exam topics the slides do not cover:**
  - **GSI / LSI**: query by another attribute; GSI any time, LSI only at creation (see table).
  - **Consistency**: reads are eventually consistent by default. Strongly consistent reads cost 2× RCU.
  - **Large objects**: over 400 KB → S3, keep the pointer in DynamoDB.
  - **Hot partitions**: pick a well-spread partition key.
- **Exam trigger:** microseconds + no code changes → DAX. Cache an aggregation → ElastiCache. Expire items for free → TTL. Analyse with Athena without hurting the table → export to S3 (PITR on).
- **Where you got confused:**
  - Expected indexes in the slides; they aren't there, but the exam tests them.
  - Mixed up Aurora read replicas / Multi-AZ with Aurora Global. Aurora Global has one writer region.
  - Said Backup Vault policy for WORM; it's Backup Vault Lock.
  - Q2: chose an LSI for an existing table and a new key. LSIs are creation-time only and keep the same partition key.
  - Q7: chose DynamoDB Streams for 6 months and many consumers. Streams keep 24 h; it's Kinesis Data Streams.

**Quiz (8), answers**

1. Hot leaderboard, microseconds → **DAX** ✅
2. Query by a new attribute → **B. Add a global secondary index on product ID** ❌
3. Athena without hurting the table → **Export to S3, then Athena** ✅
4. Expired sessions → **DynamoDB TTL** ✅
5. Writes from Europe and the US → **Global Tables** ✅
6. Welcome email on new user → **DynamoDB Streams → Lambda → email** ✅
7. Six months of changes, many teams → **B. Kinesis Data Streams for DynamoDB** ❌
8. Unpredictable new app → **On-demand** ✅

## 3. Amazon API Gateway

_A fully managed front door that exposes and protects your APIs: auth, throttling, API keys, caching, versions and routing in front of Lambda, HTTP backends or AWS services. Know the 29-second limit, REST vs HTTP API, the endpoint types and where the certificate lives._

**Slide 42, AWS API Gateway**
- **In one line:** a fully managed front door that exposes and protects your APIs. Clients only talk to the door and never see what's behind it.
- Lambda + API Gateway = no infrastructure. WebSocket support, API versions (v1, v2), environments/stages (dev, test, prod).
- Auth, API keys, request throttling, Swagger/OpenAPI import, request/response transform and validation, SDK generation, response caching.

**Slide 43, Integrations**
- **Lambda**: the easy way to put a REST API in front of Lambda.
- **HTTP**: any HTTP backend (on-prem, ALB), to add rate limiting, caching, auth and API keys.
- **AWS service**: expose any AWS API, e.g. start a Step Functions workflow or post to SQS, with auth, public access and rate control.
- **Private integration (VPC link, not in the slides)**: an HTTP integration over a private tunnel into your VPC. API Gateway → VPC link → NLB (REST) or ALB/NLB (HTTP API) → a private service such as Fargate. No internet.
- Call these integrations, not target groups. Target groups belong to load balancers.

**Slide 44, Kinesis Data Streams example**
- Client → API Gateway → (send) Kinesis Data Streams → (records) Firehose → (.json files) S3. No Lambda in the path.

**Slide 45, Endpoint types**
- The endpoint type is the **front door**: where the API's own address lives. Integrations are the **back door**: what it calls. The two are independent.
- **Edge-optimized (default)**: global clients, routed through CloudFront edge locations, but the API still lives in one region. AWS manages that CloudFront; you can't configure it.
- **Regional**: clients in the same region. Can be combined with your own CloudFront for full control of caching and WAF.
- **Private**: only from your VPC through an **interface VPC endpoint (ENI)**, with a **resource policy** that allows it.

**Slide 46, Security**
- **IAM**: internal AWS callers (users, roles, other services).
- **Cognito user pools**: your app's users. API Gateway checks the token itself, no code.
- **Lambda (custom) authorizer**: your own logic, e.g. 3rd-party tokens.
- Custom domain over HTTPS through ACM: edge-optimized → cert in **us-east-1**, regional → cert in the API's region. Needs a CNAME or A-alias in Route 53.

**REST API vs HTTP API (not in the slides)**

|   | REST API | HTTP API |
|---|---|---|
| Price / latency | Higher | Cheaper, faster |
| API keys + usage plans | Yes | No |
| Caching | Yes (300 s default, max 1 h) | No |
| WAF | Yes | No |
| Private endpoint | Yes | No |
| Exam wording | Quotas per customer, caching, WAF | Cheapest simple proxy to Lambda |

**Which authorizer?**

| Caller | Use |
|---|---|
| AWS users, roles, services | IAM |
| Your app's users (mobile, web) | Cognito user pool authorizer |
| Custom or 3rd-party tokens | Lambda authorizer |

- **Exam topics the slides do not cover:**
  - **29-second max integration timeout**: long jobs must go async (API Gateway → SQS → Lambda, return straight away).
  - **Throttling**: 10,000 req/s per region by default, soft limit; throttled clients get 429.
  - **Usage plans + API keys**: per-customer quotas and rate limits, REST only.
  - **Caching**: REST only, default TTL 300 s, max 1 h.
  - **VPC link** for private backends (see integrations).
- **Exam trigger:** “sell API access in tiers / per-customer quota” → REST API + API keys + usage plans. “Global users + full control of caching and WAF” → regional API + your own CloudFront with WAF.
- **Where you got confused:**
  - Called integrations “target groups”.
  - Endpoint types read like user types. The type sets where the API's address lives; you choose it based on where clients are.
  - Q2: chose Cognito for per-customer quotas. Cognito is identity, not quotas.
  - Q6: chose edge-optimized for “full control”. Its CloudFront is AWS-managed, so you can't set its caching or add WAF.

**Quiz (6), answers**

1. 5-minute Lambda behind API Gateway → **C. Have API Gateway put the request on SQS and return straight away; a Lambda processes the queue asynchronously** ✅
2. Sell API access with quotas → **B. A REST API with API keys and usage plans** ❌
3. Internal-only API → **Private endpoint** ✅
4. Check the user's token, least code → **A Cognito user pool authorizer** ✅
5. Repeated identical reads → **A. Enable API Gateway caching** ✅
6. Global latency + full control → **B. Keep it regional and put their own CloudFront distribution in front, with WAF on it** ❌

## 4. AWS Step Functions

_Serverless workflows that orchestrate Lambda and other services with sequence, parallel, choice, retries and timeouts, defined in Amazon States Language. Know Standard vs Express and the task token for human approval._

**Slide 47, AWS Step Functions**
- Build serverless visual workflows to orchestrate Lambda functions.
- Features: sequence, parallel, conditions, timeouts, error handling (retry, catch).
- Integrates with EC2, ECS, on-prem servers, API Gateway, SQS queues and more.
- Human approval is possible. Use cases: order fulfillment, data processing, web apps, any workflow.
- The graph isn't just a picture: the workflow is JSON (**Amazon States Language**), and Step Functions actually calls each step, waits, retries and branches. While it runs, each step turns green or red.

**Standard vs Express (not in the slides)**

|   | Standard | Express |
|---|---|---|
| Max duration | 1 year | 5 minutes |
| Execution | Exactly once | At least once |
| Volume / price | Lower volume, per state transition | Very high volume, cheaper |
| History | Full, auditable | CloudWatch Logs |
| Exam wording | Long-running, auditable, human approval | IoT, streaming, event bursts |

- **Exam topics the slides do not cover:**
  - **Standard vs Express** (see table).
  - **Human approval** → **task token** (`.waitForTaskToken`): the workflow pauses until someone sends the token back.
- **Exam trigger:** “orchestrate”, “coordinate multiple Lambdas”, “retries and branching with no custom code” → Step Functions, not SQS chaining or one big Lambda.
- **Where you got confused:**
  - Wondered if the visual workflow was only a diagram. It's executable.

**Quiz (3), answers**

1. Orchestrate five steps with approval → **Step Functions** ✅
2. Hundreds of thousands of short workflows → **Express** ✅
3. Weeks-long auditable workflow → **Standard** ✅

## 5. Amazon Cognito

_Identity for your app's users. A user pool answers “who are you?” and returns a token. An identity pool swaps that token (or a guest session) for temporary AWS credentials so the app can call AWS directly, down to row-level access in DynamoDB._

**Slide 48, Amazon Cognito**
- Gives your app's users an identity for your web or mobile app.
- **User pools**: sign-in for app users. Integrate with API Gateway and ALB.
- **Identity pools (federated identity)**: AWS credentials so users can access AWS resources directly. Can use user pools as the identity provider.
- Cognito vs IAM wording: “hundreds of users”, “mobile users”, “authenticate with SAML” → Cognito.
- **In your words:** user pools = sign-in for app users. Identity pools = let your app's users reach AWS resources with **temporary credentials**.

**Slide 49, User pools: user features**
- A serverless database of users for web and mobile apps.
- Username or email + password, password reset, email and phone verification, MFA, federated identities (Facebook, Google, SAML).

**Slide 50, User pools: integrations**
- API Gateway: the client authenticates, gets a token, passes it with the REST call, and API Gateway evaluates the token before calling the backend.
- ALB: a listener rule with an **authenticate action** checks the login before forwarding to the target group (EC2, Lambda, ECS), so the backend never sees users who aren't logged in.

**Slide 51, Identity pools**
- Get identities for users so they obtain **temporary AWS credentials** (STS).
- User sources: Cognito user pools, 3rd-party logins (Google, Facebook, SAML, OIDC).
- Users then access AWS directly or through API Gateway. IAM policies are defined in Cognito and can use the user_id for fine-grained control.
- Default IAM roles for **authenticated and guest (unauthenticated)** users.

**Slide 52, Identity pools diagram**
- App logs in with the IdP and gets a token → exchanges it at the identity pool (which validates it) for temporary AWS credentials → direct access to a private S3 bucket or DynamoDB table.

**Slide 53, Row-level security in DynamoDB**
- IAM condition `dynamodb:LeadingKeys` = `${cognito-identity.amazonaws.com:sub}`: each user only touches items whose partition key is their own Cognito ID.
- Same idea in S3: put the Cognito ID variable in the object path so each user has their own folder.

**Who signs in where?**

| Need | Use |
|---|---|
| App users sign up / log in / MFA | Cognito user pool |
| App users call S3 or DynamoDB directly | Cognito identity pool (temporary credentials) |
| Guests read some content before signing up | Identity pool with unauthenticated access |
| ALB blocks users who aren't logged in | ALB authenticate action + user pool |
| Your own employees into many AWS accounts | IAM Identity Center (formerly AWS SSO) |
| Each user only their own DynamoDB items | Identity pool + LeadingKeys |

- **Exam topics the slides do not cover:**
  - **User pool vs identity pool**: user pool = “who are you?” → token. Identity pool = token → temporary AWS credentials.
  - **IAM Identity Center** is for your own staff signing in to AWS accounts; Cognito is for your app's customers.
  - Never embed IAM user access keys in an app.
- **Exam trigger:** “directly” / “straight from the app” to S3 or DynamoDB → identity pool. “Through an API” → user pool + API Gateway. “Guests” / “before signing up” → unauthenticated identity pool.
- **Where you got confused:**
  - Thought identity pools were for employees. Employees → IAM Identity Center.
  - Q4: read “straight from the app” as going through a backend.
  - Q5: chose a public bucket for “some” public content. That exposes the whole bucket.

**Quiz (5), answers**

1. Login for a million mobile users → **A Cognito user pool** ✅
2. Upload to their own S3 folder → **A Cognito identity pool** ✅
3. ALB blocks users who aren't logged in → **A. Add an authenticate action with a Cognito user pool on the ALB listener rule** ✅
4. Players own their DynamoDB items → **B. A Cognito identity pool with an IAM policy using the dynamodb:LeadingKeys condition set to the user's Cognito ID** ❌
5. Guests read some public content → **B. A Cognito identity pool with unauthenticated access turned on** ❌
