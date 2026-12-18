# Monitoring, audit and performance: quick revision

One page of the facts to know by heart for SAA-C03, in the order of the course deck (44 slides), with the exam topics the slides do not cover. Built from the voice study session of 18–19 December 2026 (27 of 37 quiz questions right). The interactive guide with animated diagrams is [`index.html`](index.html).

## Numbers and rules to know

- Metrics: up to **30 dimensions** · EC2 basic monitoring **5 min** (free), detailed **1 min** · high resolution **1, 5, 10, 30 s** · custom metric timestamps **2 weeks** back, **2 h** ahead.
- Alarm periods on high-resolution metrics: **10 s, 30 s or multiples of 60 s** · billing alarms only in **us-east-1**.
- Logs retention **1 day – 10 years**, or never expire (**the default**) · S3 export takes **up to 12 h** · **2** subscription filters per log group.
- No real-time way out for metrics: Metric Streams = **near real-time**, via Firehose only.
- EventBridge rule: **5** targets · archive captures only **from creation**.
- CloudTrail Event history **90 days** (management events, free) · data events and Insights **off by default**.
- Config: **per region**, off by default · **$0.003** per configuration item, **$0.001** per rule evaluation · **never prevents** (that is IAM, permission boundaries, SCPs).
- The trio: **CloudWatch** = how did it perform? **Config** = what does it look like? **CloudTrail** = who did it?

## 1. CloudWatch data

_Metrics are numbers, logs are text, and the agents bring both in from your servers. For each one, know how it gets in and how it gets out: Metric Streams for metrics, subscription filters (real-time) or S3 export (batch, up to 12 h) for logs._

**The big picture: data in, data out**
- **Metrics** = numbers (CPU at 70%). **Logs** = text lines. **Agents** = how logs and extra metrics get in from servers.
- Metrics leave through a **Metric Stream** (near real-time, Firehose only). Logs leave through a **subscription filter** (real-time) or an **S3 export** (batch).
- **Logs Insights** doesn't move logs anywhere: you query them where they are.
- **Where you got confused:**
  - Thought logs can be sent straight to S3, Kinesis, Lambda or OpenSearch. The logs slide only lists *where* they can go; the subscription slide shows *how*. There is no other direct way out.
  - Thought metrics are only for dashboards. They are also what alarms and auto scaling act on.
  - Called Logs Insights a dashboard. It is a query tool; you can pin its results to a dashboard.

**Slide 2, CloudWatch Metrics**
- CloudWatch provides metrics for **every** AWS service. A metric is a variable to monitor (CPUUtilization, NetworkIn).
- Metrics belong to **namespaces** and have **timestamps**.
- A **dimension** is an attribute of a metric (instance id, environment). Up to **30 dimensions** per metric.
- Dashboards of metrics, and **custom metrics** (e.g. RAM) are possible.
- **Exam trigger:** “memory / RAM is missing in CloudWatch” → it is never a default EC2 metric: Unified Agent or a custom metric.

**Slide 3, CloudWatch Metric Streams**
- Continually stream metrics in **near real-time** to Kinesis Data Firehose (then S3, Redshift, OpenSearch) or a 3rd-party provider (Datadog, Dynatrace, New Relic, Splunk, Sumo Logic).
- Option to **filter** metrics so only a subset streams (e.g. only the EC2 and RDS namespaces).
- There is **no real-time way** to get metrics out: Firehose is the only AWS destination, and partners are fed through it too. The other way is polling `GetMetricData`, which is slower and your own code.
- Need to react fast? Don't move the metrics: put an **alarm** on them, with high-resolution metrics if needed.
- **Where you got confused:**
  - Summarised metric streams as real-time. They are near real-time.

**Slides 4-5, CloudWatch Logs and sources**
- **Log group** = arbitrary name, usually one application. **Log stream** = an instance, log file or container within it.
- Retention: never expire, or 1 day to 10 years. **Never expire is the default**, so storage and cost keep growing until you set a policy.
- Encrypted by default; you can set up KMS encryption with your own keys (**customer managed key**, associated with the log group, key policy must allow the CloudWatch Logs service).
- Sources: SDK, CloudWatch Logs Agent, Unified Agent, Elastic Beanstalk, ECS (`awslogs` log driver), Lambda (automatic), VPC Flow Logs, API Gateway, CloudTrail (filtered), Route 53 (DNS query logs).
- Destinations listed on the slide (S3, KDS, Firehose, Lambda, OpenSearch) are reached through **export** or **subscriptions**, never directly.

**Slides 6-7, CloudWatch Logs Insights**
- Search and analyze log data stored in CloudWatch Logs, e.g. find an IP, count “ERROR” occurrences.
- Purpose-built query language: discovers fields automatically from AWS services and JSON logs; filter, aggregate (`stats count(*) by bin(5m)`), sort, limit.
- Save queries and add them to dashboards. Can query multiple log groups in **different AWS accounts**.
- **It's a query engine, not a real-time engine.**
- **Exam trigger:** “count X in the logs for the last 3 days, grouped by hour, right now” → Logs Insights. Lambda Insights and Container Insights are traps (performance metrics).

**Slides 8-9, S3 export vs subscriptions**
- **S3 export:** log data can take **up to 12 hours** to become available for export. API call: `CreateExportTask`. Not near real-time or real-time: it's a batch job. Schedule it with EventBridge + Lambda.
- **Subscriptions:** real-time log events to **Kinesis Data Streams, Firehose or Lambda**. OpenSearch through Lambda (real-time) or Firehose (near real-time).
- Every subscription **is** a **subscription filter**: the pattern picks which log events are delivered. An empty pattern sends everything. At most 2 filters per log group.
- Same account: the filter points straight at the target. Lambda only needs a resource permission allowing CloudWatch Logs to invoke it; no subscription destination needed.
- **Exam trigger:**
  - “real-time / near real-time logs” → subscription filter.
  - “logs in S3 fast” → subscription → Firehose → S3.
  - “copy to S3, cheapest, no rush” → `CreateExportTask`.
- **Where you got confused:**
  - Asked why a subscription filter is needed if logs can go directly. They can't: the filter is the subscription.

**Slides 10-11, Multi-account aggregation and cross-account**
- Aggregation: a subscription filter in each account and region → one **Kinesis Data Stream** → **Firehose** → **S3** (near real-time).
- Cross-account: the **sender** owns the logs and the subscription filter. The **recipient** creates a **subscription destination** in front of its Kinesis stream.
- Two permissions: the **destination access policy** lets the sender account call `logs:PutSubscriptionFilter`; an **IAM role** in the recipient lets CloudWatch Logs `kinesis:PutRecord` into the stream.

**Slides 12-14, Logs for EC2 and the agents**
- By default **no logs leave an EC2 instance**: run a CloudWatch agent to push the log files, and make sure IAM permissions are right. Agents also run **on-premises**.
- **CloudWatch Logs Agent:** old version, can only send to CloudWatch Logs.
- **CloudWatch Unified Agent:** logs plus system-level metrics: CPU (active, guest, idle, system, user, steal), disk and disk IO, **RAM**, netstat, processes, swap. Centralized configuration in **SSM Parameter Store**.
- Reminder: out-of-the-box EC2 metrics are disk, CPU and network (high level).

**Ways in and out**

| Data | Out | Speed | Use it for |
|---|---|---|---|
| Metrics | Metric Stream → Firehose / partner | Near real-time | Datadog, S3, Redshift, OpenSearch |
| Metrics | GetMetricData API | Polling | Your own code; rarely the answer |
| Logs | Subscription filter → Lambda / KDS | Real-time | Act on each line, aggregate across accounts |
| Logs | Subscription filter → Firehose | Near real-time | Logs in S3 / OpenSearch fast |
| Logs | CreateExportTask → S3 | Batch, up to 12 h | Cheap archive, no rush |
| Logs | Logs Insights | On demand | Query in place, nothing moves |

**Logs Agent vs Unified Agent**

|   | Logs Agent | Unified Agent |
|---|---|---|
| Version | Old | Current |
| Sends | Logs only | Logs + system metrics (RAM, disk, swap, processes, netstat) |
| Config | Per instance | Centralized in SSM Parameter Store |
| Runs on | EC2, on-premises | EC2, on-premises |

- **Exam topics the slides do not cover:**
  - **EC2 monitoring:** basic = every **5 minutes**, free; detailed = every **1 minute**, extra cost.
  - **Custom metrics** use `PutMetricData`. Standard resolution 1 minute; **high resolution 1, 5, 10 or 30 seconds** (StorageResolution = 1).
  - Custom metric timestamps are accepted up to **2 weeks in the past** and **2 hours in the future**.
  - **Metric filters** turn a log pattern into a metric (count “ERROR” lines) that an alarm can watch. Minutes, not seconds.
- **Where you got confused:**
  - Said “customer owned” KMS key. The term is **customer managed** key (automatic yearly rotation available).
- **Memory hook:** metrics = numbers, logs = text. Insights searches the text; export or subscriptions get the text out.

**Exam clue → answer**

| The question says | Answer |
|---|---|
| RAM missing for EC2 | **CloudWatch Unified Agent** · Custom metric; config in SSM Parameter Store. |
| Metrics into Datadog, almost live | **Metric Stream (filtered)** · Via Firehose. |
| Logs in real time / per line | **Subscription filter** · Lambda or KDS. |
| Logs in S3 fast | **Subscription → Firehose → S3** |
| Copy logs to S3, cheapest, no rush | **CreateExportTask** · Up to 12 h. |
| Count X in logs, last 3 days | **Logs Insights** |
| Logs from many accounts and regions | **Subscription filters → KDS → Firehose → S3** |
| Logs to another account | **Subscription destination + access policy + IAM role** |
| Logs bill keeps growing | **Set a retention policy** · Never expire is the default. |
| Encrypt logs with your key | **Customer managed KMS key on the log group** |
| React within 10 seconds | **High-resolution metric, 10 s period** |
| Metrics every minute on EC2 | **Detailed monitoring** · Basic is 5 min. |

## 2. Alarms and monitoring

_An alarm watches one metric and acts when it crosses a threshold: an EC2 action, auto scaling or SNS. Composite alarms combine alarms to cut noise, logs reach alarms only through a metric filter, and Network Synthetic Monitor is not the same thing as Synthetics canaries._

**Slide 15, CloudWatch Alarms**
- Alarms trigger notifications or actions for any metric. Options: sampling, %, max, min, etc.
- States: **OK**, **INSUFFICIENT_DATA**, **ALARM**.
- **Period** = length of time in seconds to evaluate the metric. High-resolution custom metrics: **10 s, 30 s or multiples of 60 s**.
- **Evaluation periods** (e.g. 3 out of 5 datapoints breaching) stop one-off spikes from firing the alarm.
- **One alarm watches one metric.** Exception: metric math (errors ÷ requests). To combine alarms → composite alarm.
- **Where you got confused:**
  - Said high-resolution periods are multiples of 6 seconds. It's multiples of **60**.

**Slide 16, Alarm targets**
- **EC2:** stop, terminate, reboot or recover an instance.
- **Auto Scaling action:** EC2 Auto Scaling, and also **ECS services through Application Auto Scaling** (your slide note: yes, it's possible). Target tracking policies create their alarms for you.
- **SNS:** from there you can do pretty much anything (email, Lambda, Slack webhook).

**Slide 17, Composite alarms**
- Composite alarms monitor the **states of multiple other alarms**, with AND / OR conditions.
- Helpful to reduce **alarm noise**: page only when CPU is high AND IOPS are high.
- Remove the actions from the child alarms, otherwise you still get the noise.

**Slide 18, EC2 instance recovery**
- Status checks: **instance status** = the EC2 VM / OS; **system status** = AWS's underlying hardware; **attached EBS status** = attached EBS volumes.
- Alarm on **`StatusCheckFailed_System`** with the **recover** action, plus SNS. The instance moves to healthy hardware with the **same private IP, public IP, Elastic IP, metadata and placement group**.
- Instance status failure = your OS: the usual action is reboot.
- **Where you got confused:**
  - Wasn't clear on recovery. System status = AWS hardware, not your fault → recover keeps the IPs.

**Slide 19, Good to know: alarms on logs, testing**
- Alarms can be created on **CloudWatch Logs metric filters**: log group → metric filter → custom metric → alarm → SNS. The filter lives on the log group, so it bridges Logs to Metrics.
- Metric filters are **not retroactive**: they only count log lines that arrive after you create them.
- Test alarms and notifications by setting the state from the CLI: `aws cloudwatch set-alarm-state --alarm-name "myalarm" --state-value ALARM --state-reason "testing purposes"`. It returns to its real state at the next evaluation. (You've used this at work to test the Slack message for auto scaling.)
- **Exam trigger:** “more than X matches in Y minutes” → metric filter + alarm, no code. “Act on each line within seconds” → subscription filter.
- **Where you got confused:**
  - Thought alarms only work on metrics. True: the metric filter turns the logs into a metric first.

**Slide 20, CloudWatch Network Synthetic Monitor**
- Monitors and detects network issues between apps hosted on AWS and your **on-premises** data center.
- Identifies performance degradation: packet loss, latency, jitter. **No agents** to install.
- Tests ICMP or TCP traffic to IPv4/IPv6 on-premises destinations over **Direct Connect or Site-to-Site VPN**. Publishes to CloudWatch Metrics.
- Not the same as **CloudWatch Synthetics canaries**: scripted fake users that check URLs, APIs and journeys (homepage → login → cart) on a schedule.

**Network Synthetic Monitor vs Synthetics canaries**

|   | Network Synthetic Monitor | Synthetics canaries |
|---|---|---|
| Checks | Network path AWS ↔ on-premises | URLs, APIs, user journeys |
| Measures | Packet loss, latency, jitter | Success, latency, screenshots |
| How | ICMP / TCP over DX or S2S VPN | Scheduled scripts acting like a user |
| Exam words | “on-premises”, “no agents”, “packet loss” | “simulate users”, “even with no traffic” |

**Which status check failed?**

| Check | Means | Alarm action |
|---|---|---|
| System status | AWS hardware under you | Recover (same IPs, metadata, placement group) |
| Instance status | Your OS / VM | Reboot |
| Attached EBS status | Attached volumes | Investigate the volume |

- **Exam topics the slides do not cover:**
  - Evaluation periods: M out of N datapoints.
  - **Billing alarms live only in us-east-1.**
  - **Anomaly detection alarms** learn the normal pattern, so no fixed threshold is needed.
  - Synthetics canaries vs Network Synthetic Monitor (table above).
- **Exam trigger:** count over a time window → metric filter + alarm. Combine conditions to cut noise → composite alarm. AWS hardware failed, keep the IP → recover action.

**Exam clue → answer**

| The question says | Answer |
|---|---|
| AWS hardware failed, keep the IP | **StatusCheckFailed_System + recover** |
| Page only when A and B | **Composite alarm** · Remove child actions. |
| More than X in Y minutes in logs | **Metric filter + alarm** |
| Test the alarm's notification | **set-alarm-state** |
| Ignore one-off spikes | **Evaluation periods (M of N)** |
| Packet loss to on-premises, no agents | **Network Synthetic Monitor** |
| Simulate a user journey on a schedule | **Synthetics canary** |
| Alarm on the bill | **Billing alarm in us-east-1** |
| No fixed threshold, learn normal | **Anomaly detection alarm** |
| Scale an ECS service on a metric | **Alarm → Application Auto Scaling** |

## 3. EventBridge and Insights

_EventBridge is the service, event buses are the mailboxes inside it, and a rule on a bus is a pattern (or schedule) plus targets. Then the four Insights services: Container, Lambda, Contributor and Application._

**Slides 21-22, EventBridge, rules and patterns**
- Formerly CloudWatch Events. Two kinds of rule: **schedule** (cron / rate, e.g. every hour → Lambda) and **event pattern** (react to a service doing something, e.g. root user sign-in → SNS email).
- **Every event is its own JSON document** (source, detail-type, detail). Example: EC2 sends a state-change event to the default bus.
- **Rule = pattern + up to 5 targets.** The pattern is the “if” part: a small JSON with only the fields you care about, e.g. source `aws.ec2`, detail-type “EC2 Instance State-change Notification”, state `stopped`. Matching events go to the targets; everything else is ignored.
- Sources: EC2, CodeBuild, S3, Trusted Advisor, **CloudTrail (any API call)**, schedules. Targets: Lambda, Batch, ECS task, SQS, SNS, Kinesis Data Streams, Step Functions, CodePipeline, CodeBuild, SSM, EC2 actions.
- **Why EventBridge when S3 can notify SQS/SNS directly?** (your slide note) Central router for many senders, content-based filtering, many targets / fan-out, scheduling, archive and replay, schema registry, cross-account and cross-region, loose coupling. Most important: **AWS services and SaaS partners already publish there**.
- SNS = fan-out of your own messages. SQS = buffering work. EventBridge = reacting to events, routing by content, schedules.
- **Memory hook:** EventBridge = the post office, buses = mailboxes, rules = sorters at each mailbox.
- **Where you got confused:**
  - Mixed up EventBridge and event bus: the bus is one channel inside the service.
  - Asked whether the JSON is per bus. It's per event; the rule has its own JSON pattern compared against each event.

**Slide 23, Event buses, archive and replay**
- **Default bus:** AWS services, automatically. **Partner bus:** SaaS partners (Zendesk, Datadog). **Custom bus:** your own apps via `PutEvents` (e.g. your battery service's “battery low”).
- Buses can be accessed by other AWS accounts using **resource-based policies**.
- **Archive** events (all or filtered) sent to a bus, indefinitely or for a set period, and **replay** them later. An archive only captures from the moment it's created.

**Slide 24, Schema registry**
- EventBridge analyzes the events in your bus and **infers the schema**: which fields an event has and their types.
- The **schema registry** is a catalogue of what each event type looks like. Download **code bindings** so your code knows the structure in advance.
- Schemas are **versioned**: a changed structure is saved as a new version, the old one stays.
- Descriptive, **not enforced**: EventBridge doesn't reject events that don't match.
- **Exam trigger:** “know the event structure ahead of time” / “generate code for events” → schema registry.
- **Where you got confused:**
  - Thought it was a predefined, enforced structure. It's inferred and only documents the shape.

**Slide 25, Resource-based policy**
- Like an S3 bucket policy, but on an event bus: manage permissions for a specific bus, allow or deny events from another account or region. The permission is **`events:PutEvents`**.
- Use case: aggregate all events from your AWS Organization in one account or region. Each account has a rule forwarding to the **central event bus**.
- To allow the whole organization, use a condition on the **organization ID** instead of listing accounts.

**Slides 26-30, CloudWatch Insights services**
- **Container Insights:** collect, aggregate, summarize metrics and logs from containers on ECS, EKS, Kubernetes on EC2, Fargate (ECS and EKS). On EKS / Kubernetes it uses a **containerized CloudWatch agent** to discover containers; on ECS (incl. Fargate) you just switch it on.
- **Lambda Insights:** system-level metrics (CPU time, memory, disk, network) and diagnostics (cold starts, worker shutdowns). Provided as a **Lambda layer**.
- **Contributor Insights:** top-N contributors from CloudWatch Logs: top talkers, heaviest network users, URLs with most errors. Works on AWS-generated logs (VPC, DNS); build rules or use samples. Logs must be **in CloudWatch Logs** first.
- **Application Insights:** automated dashboards for apps on EC2 with select technologies (Java, .NET, IIS, databases like SQL Server) and related AWS resources. **Powered by SageMaker**. Findings go to EventBridge and SSM OpsCenter.
- **Where you got confused:**
  - Said Fargate needs an agent. It's EKS / Kubernetes that runs the containerized agent.

**The three event buses**

| Bus | Who sends to it | Example |
|---|---|---|
| Default | AWS services automatically, plus CloudTrail API calls | EC2 stopped, root sign-in, security group change |
| Partner | SaaS partners | Zendesk ticket, Datadog alert |
| Custom | Your own apps via PutEvents | “battery low” from your service |

**The four Insights services**

| Service | Gives you | Giveaway |
|---|---|---|
| Container Insights | Metrics + logs per cluster, task, pod, container | EKS needs the containerized agent |
| Lambda Insights | CPU time, memory, cold starts per function | Lambda layer |
| Contributor Insights | Top-N contributors in logs | “top talkers”, “top 10 IPs” |
| Application Insights | Automatic dashboards + problem detection | Java / .NET / SQL Server on EC2, SageMaker |

- **Exam topics the slides do not cover:**
  - **EventBridge Scheduler:** dedicated service for one-off and cron/rate schedules at large scale, with time zones.
  - **EventBridge Pipes:** one source (SQS, DynamoDB Streams, Kinesis) to one target, with optional filtering and enrichment, no code.
  - **Archive and replay** re-runs events after a consumer bug is fixed, but only if the archive existed beforehand.
- **Exam trigger:** “react when someone does something in AWS” → EventBridge sees it through CloudTrail (any API call lands on the default bus).

**Exam clue → answer**

| The question says | Answer |
|---|---|
| Run Lambda every night at 2 a.m. | **EventBridge schedule** · Scheduler for scale or one-off. |
| Email on root sign-in | **EventBridge default bus → SNS** |
| Events from all accounts in one place | **Central bus + resource-based policy** · Condition on org ID. |
| Re-run events after a bug fix | **Archive and replay** · Archive must exist first. |
| Know event structure, generate code | **Schema registry** |
| SaaS tool sends events | **Partner event bus** |
| Your app publishes events | **Custom bus, PutEvents** |
| Java / .NET / SQL Server on EC2, auto monitoring | **Application Insights** |
| Top 10 IPs / top talkers | **Contributor Insights** · Logs in CloudWatch Logs first. |
| Lambda memory, cold starts | **Lambda Insights** · Lambda layer. |
| Per-pod metrics on EKS | **Container Insights** · Containerized agent. |
| One source to one target, filter + enrich, no code | **EventBridge Pipes** |

## 4. CloudTrail

_CloudTrail records who called which API in your account. Management events are on by default for 90 days; a trail sends them to S3 (and CloudWatch Logs) for longer. Data events and Insights are off by default and cost extra._

**Slides 31-32, CloudTrail and the diagram**
- Governance, compliance and audit for your AWS account. **Enabled by default.**
- History of events / API calls made through the Console, SDK, CLI and AWS services, by IAM users and roles.
- **Event history** (free, no setup): management events from the last 90 days in every region.
- A **trail** delivers events somewhere: an **S3 bucket** (log files every few minutes; the bucket policy must let CloudTrail write) and optionally **CloudWatch Logs**. A trail applies to **all regions (default)** or a single region.
- If a resource is deleted in AWS, investigate CloudTrail first.
- **Where you got confused:**
  - Asked how logs get to S3: you create a trail and point it at a bucket. Event history alone stays inside CloudTrail.

**Slide 33, CloudTrail events**
- **Management events:** operations performed on resources (IAM `AttachRolePolicy`, EC2 `CreateSubnet`, CloudTrail `CreateTrail`). **Logged by default.** Read and write events can be separated.
- **Data events:** high-volume operations on data inside resources: S3 `GetObject` / `DeleteObject` / `PutObject`, Lambda `Invoke`. **Not logged by default.** Read and write can be separated.
- “API call” doesn't mean data event: every CloudTrail event is an API call. Turn data events on only for object-level or invoke activity, scoped to the bucket or function to limit cost.
- **Where you got confused:**
  - Thought DynamoDB `DeleteTable` and `AssumeRole` are Insights events. They are single management events. Changing the table itself is management; touching items inside (`PutItem`) is data.

**Slide 34, CloudTrail Insights**
- Detects **unusual activity**: inaccurate resource provisioning, hitting service limits, bursts of IAM actions, gaps in periodic maintenance.
- Analyzes normal management events to build a **baseline**, then continuously analyzes **write** events to detect unusual patterns.
- Anomalies appear in the CloudTrail console, are sent to S3, and generate an **EventBridge** event for automation.
- **Off by default** and costs extra.
- **Exam trigger:** “unusual”, “burst”, “spike”, “anomaly” → Insights. One specific action → management event + EventBridge rule.

**Slide 35, Events retention**
- Events are stored **90 days** in CloudTrail.
- Keep them longer: log them to **S3** and analyze with **Athena**. Add an S3 lifecycle rule to Glacier for cheap multi-year retention.

**Slides 36-37, EventBridge intercepting API calls**
- User calls DynamoDB `DeleteTable` → CloudTrail logs the API call → event on EventBridge's default bus → your rule → SNS alert.
- Same flow for IAM `AssumeRole` and EC2 `AuthorizeSecurityGroupIngress` (someone edits security group inbound rules).
- You write the rule and the target. For “AWS API Call via CloudTrail” events, AWS requires a **trail with logging enabled** (Event history alone isn't enough).
- Recap from EventBridge: any API call recorded by CloudTrail reaches the default bus.

**CloudTrail event types**

| Type | What | Default | Examples |
|---|---|---|---|
| Management | Operations on resources | On | TerminateInstances, DeleteTable, AssumeRole, AuthorizeSecurityGroupIngress |
| Data | Operations on data inside resources | Off (extra cost) | S3 GetObject / PutObject, Lambda Invoke, DynamoDB PutItem |
| Insights | Unusual write activity vs baseline | Off (extra cost) | Burst of IAM actions, hitting service limits |

**Protecting and proving the logs**

| Need | Answer |
|---|---|
| Prove logs weren't changed or deleted | Log file integrity validation (hourly signed digests) |
| Stop anyone deleting them | S3 Object Lock / MFA delete |
| Encrypt with your own key | SSE-KMS on the trail (SSE-S3 is the default) |
| Query years of events with SQL | S3 + Athena, or CloudTrail Lake |

- **Exam topics the slides do not cover:**
  - **Organization trail:** one trail in the management account covers every account in AWS Organizations, including future ones.
  - **Log file integrity validation:** proves log files weren't tampered with. Exam words: “prove”, “tamper”, “integrity”.
  - **Protect the bucket:** SSE-S3 by default (SSE-KMS optional), MFA delete or S3 Object Lock. Glacier Vault Lock is for Glacier vaults.
  - **CloudTrail Lake:** managed event store queried with SQL inside CloudTrail, multi-year; the newer alternative to S3 + Athena.
  - **Alarms on API calls:** trail → CloudWatch Logs → metric filter → alarm → SNS (e.g. repeated failed console sign-ins).
- **Where you got confused:**
  - Said “Vault Lock” to prove logs weren't changed. Vault Lock and Object Lock prevent changes; integrity validation proves them.
  - Treated “every API call” as data events. Most API calls are management events.

**Exam clue → answer**

| The question says | Answer |
|---|---|
| Who deleted / terminated it? | **CloudTrail Event history** · 90 days, free. |
| Keep API calls for years, SQL | **Trail → S3 → Athena** · Or CloudTrail Lake. |
| Who read files in one bucket | **Data events, scoped to the bucket** |
| All accounts incl. future ones | **Organization trail** |
| Prove logs weren't tampered with | **Log file integrity validation** |
| Unusual burst of API activity | **CloudTrail Insights** |
| Alert on a specific API call | **EventBridge rule (via CloudTrail)** |
| Alarm on failed sign-ins count | **Trail → CW Logs → metric filter → alarm** |
| Stop deletion of log files | **S3 Object Lock / MFA delete** |

## 5. Config and the comparison

_Config records what each resource looks like over time and judges it against rules. It detects, and a remediation can fix afterwards, but it never prevents. Then the trio: CloudWatch = how it performed, Config = what it looks like, CloudTrail = who did it._

**Slide 38, AWS Config**
- Auditing and recording **compliance** of your AWS resources; records configurations and changes over time.
- Questions it answers: unrestricted SSH in my security groups? Buckets with public access? How has my ALB configuration changed?
- Alerts (SNS) for any change. Store configuration data in S3, analyze with Athena.
- **Per-region service:** it only records resources in the regions where it's enabled. **Can be aggregated** across regions and accounts (aggregator). Record global resources like IAM in one region only, to avoid duplicates.
- CloudTrail differs: one trail covers **all regions by default**.
- **Off by default**: you turn on the recorder per region.

**Slides 39-40, Config rules and the resource view**
- **AWS managed rules** (over 75) or **custom rules defined in Lambda** (e.g. every EBS disk is gp2, every EC2 instance is t2.micro).
- Evaluated **on each config change** and/or **at regular intervals**.
- **Config rules do not prevent actions (no deny).** Prevention = IAM policies, permission boundaries, SCPs. CloudTrail doesn't prevent either; it only records.
- Pricing: no free tier; $0.003 per configuration item recorded per region, $0.001 per rule evaluation per region.
- Resource view: compliance over time, configuration over time, and the **CloudTrail API calls** linked to each change.
- **Exam trigger:** “prevent” / “deny” → IAM, permission boundaries, SCPs. “Detect”, “audit”, “track changes”, “compliance” → Config.

**Slide 41, Remediations**
- Automate remediation of **non-compliant** resources using **SSM Automation documents** (a runbook of steps AWS runs for you).
- AWS-managed documents (e.g. `AWSConfigRemediation-RevokeUnusedIAMUserCredentials` deactivates an expired access key) or custom documents, which can invoke a Lambda.
- Runs **automatically or manually**. Set **remediation retries** if the resource is still non-compliant after auto-remediation.
- Still not prevention: the bad change happens first, Config notices, remediation fixes it afterwards. There's a short non-compliant window.

**Slide 42, Notifications**
- **EventBridge** to trigger notifications when resources are non-compliant: a rule matches only the compliance change you care about → Lambda, SNS, SQS.
- **SNS directly:** Config sends **all events** (configuration changes and compliance state). Use SNS subscription filtering or filter client-side.
- **Exam trigger:** “notify only when non-compliant” → EventBridge rule, not Config's SNS topic.
- **Where you got confused:**
  - Answered “use the rule and design the notification”. The key word is only: Config's SNS sends every change.

**Slides 43-44, CloudWatch vs CloudTrail vs Config**
- **CloudWatch:** performance monitoring (metrics, CPU, network) and dashboards, events and alerting, log aggregation and analysis.
- **CloudTrail:** records API calls made in your account by everyone, trails for specific resources, global service.
- **Config:** records configuration changes, evaluates resources against compliance rules, timeline of changes and compliance.
- **For an ELB:** CloudWatch monitors incoming connections, error codes as % over time and a performance dashboard. Config tracks security group rules and configuration changes, and ensures an SSL certificate is always assigned. CloudTrail tracks who made changes through API calls.
- **Memory hook:** CloudWatch = how did it perform? Config = what does it look like? CloudTrail = who did it?
- **Where you got confused:**
  - Said CloudTrail answers “did the instance type change?”. That's Config (configuration over time); CloudTrail answers who changed it.

**Two ways to get Config notifications**

| Way | What arrives | Use when |
|---|---|---|
| EventBridge rule | Only matching events (e.g. → NON_COMPLIANT) | Notify only when non-compliant |
| SNS topic on Config | Every configuration change and compliance update | A full feed; filter in SNS or the client |

**CloudWatch vs CloudTrail vs Config**

| Service | Question | Answers with |
|---|---|---|
| CloudWatch | How did it perform? | Metrics, logs, alarms, dashboards |
| CloudTrail | Who did what? | API calls by users, roles and services |
| Config | What does it look like, is it compliant? | Configuration timeline, rules, remediation |

- **Exam topics the slides do not cover:**
  - **Conformance packs:** a bundle of rules and remediations deployed as one unit across an organization. Exam words: “standard set of rules across all accounts”.
  - **Aggregator:** single view of compliance across accounts and regions (all accounts automatically with Organizations).
  - Config is off by default and paid per item recorded and per rule evaluation.

**Exam clue → answer**

| The question says | Answer |
|---|---|
| Is SSH open to the world? | **Config managed rule** |
| Fix non-compliant automatically | **Config remediation (SSM Automation)** · With retries. |
| What did it look like yesterday? | **Config timeline** |
| One compliance view, all accounts | **Config aggregator** |
| Notify only on non-compliant | **EventBridge rule** · Config's SNS sends everything. |
| Same rules across the organization | **Conformance pack** |
| Prevent the action up front | **SCP / IAM / permission boundary** · Config never denies. |
| How did it perform? | **CloudWatch** |
| Who changed it? | **CloudTrail** |

## Confused pairs

| Pair | Remember |
|---|---|
| Metric filter vs subscription filter | Count over a time window → metric filter + alarm. Act on each line in seconds → subscription filter. |
| S3 export vs subscription → Firehose | Batch, up to 12 h, cheapest vs near real-time. |
| Logs Insights vs Lambda / Container Insights | Searching logs vs performance metrics. |
| Network Synthetic Monitor vs Synthetics canaries | Network path to on-premises vs scripted user journeys. |
| EventBridge vs event bus | The service vs one mailbox inside it. Rule = pattern + targets. |
| Management vs data events | Changing the resource (DeleteTable) vs touching data inside it (GetObject, PutItem). |
| Single API call vs CloudTrail Insights | Specific action → EventBridge rule. “Unusual / burst” → Insights. |
| Integrity validation vs Object Lock | Prove nothing changed vs stop changes. |
| Config remediation vs SCP | Fixes after the fact vs prevents up front. |
| EventBridge rule vs Config’s SNS topic | Only non-compliant vs every change. |
