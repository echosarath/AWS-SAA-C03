# Security and encryption quick revision (SAA-C03)

A one-page sheet of the facts to know by heart, in the same 10-topic order as [`index.html`](index.html) (the AWS Security & Encryption deck, slides 1–49).
Each topic has the **must-remember facts**, then **trigger → answer** pairs, then the **traps**.
Use the interactive page for diagrams and quizzes; use this one for a 10-minute read-through.

**Jump to:** [Numbers](#numbers-to-know-by-heart) ·
[1 KMS keys](#1-encryption-basics-and-kms-keys) · [2 Copy and share](#2-copying-and-sharing-with-kms) · [3 Parameter Store](#3-parameter-store) ·
[4 Secrets Manager](#4-secrets-manager) · [5 ACM](#5-acm-and-api-gateway-certificates) · [6 CloudHSM](#6-cloudhsm) ·
[7 WAF, Shield, Firewall Manager](#7-waf-shield-and-firewall-manager) · [8 DDoS](#8-ddos-resiliency) ·
[9 GuardDuty, Inspector, Macie](#9-guardduty-inspector-and-macie) · [10 Beyond the slides](#10-exam-topics-the-slides-dont-cover) ·
[Confused pairs](#commonly-confused-pairs) · [Session results](#session-results-16-dec-2026)

---

## Numbers to know by heart

| Number | What it is |
|---|---|
| **$1 a month** | Customer managed KMS key (created or imported) |
| **$0.03 / 10,000** | KMS API calls |
| **1 year** | Automatic rotation of AWS managed keys |
| **4 KB** | Most that KMS encrypts directly |
| **7–30 days** | Waiting period before a KMS key is deleted |
| **10,000 / 4 KB** | Parameter Store standard: parameters / value size (free) |
| **100,000 / 8 KB** | Parameter Store advanced ($0.05 per parameter a month) |
| **~$0.40 a month** | Per secret in Secrets Manager |
| **45 days** | ACM expiry events for imported certificates start this long before expiry |
| **us-east-1** | Certificate Region for CloudFront and edge-optimized APIs |
| **10,000** | IP addresses per WAF IP set |
| **$3,000 a month** | Shield Advanced, per organization |

---

## 1. Encryption basics and KMS keys

**Remember**
- **In flight:** TLS, stops man-in-the-middle. **Server-side:** the server encrypts on arrival, decrypts on request. **Client-side:** the server can never read it
- **Symmetric** keys never leave KMS; AWS services use them. **Asymmetric:** download the **public** key
- Keys: **AWS owned** (free, invisible) · **AWS managed** (free, aws/service, policy can't be edited) · **customer managed** ($1, full control)
- Rotation: AWS managed yearly; customer managed once enabled, or on demand; imported never automatic (alias, or on demand since June 2025)
- **No key policy, no access.** The default policy opens the key to the whole account, and IAM decides the rest

**Trigger → answer**

| The question says | Answer |
|---|---|
| Who used the key, and when | CloudTrail |
| Encrypt outside AWS, can't call KMS | Asymmetric key, share the public key |
| Control policy or rotation, or share the key | Customer managed key |
| Provider must never see the data | Client-side encryption |

**Traps**
- CloudTrail logs **AWS managed** keys too, not only customer managed ones
- Cross-account needs **two doors**: the owner's key policy **and** an IAM policy in the other account

---

## 2. Copying and sharing with KMS

**One move: unlock with Key A, lock with Key B.** AWS does both inside the copy.

| Case | Who copies | Key policy change | Extra step |
|---|---|---|---|
| Snapshot, other Region, same account | You | None (default policy) | None |
| Snapshot, other account | They | Yours: allow their account | Share the snapshot |
| S3 replication (SSE-KMS), same account | S3, with your IAM role | None (default policy) | Switch on KMS replication |
| AMI, other account | They, at launch | Yours: allow their account | Launch permission |

**Remember**
- **Snapshot to another account:** customer managed key → key policy → share → they copy with their own key → volume
- **S3 replication role:** **decrypt** on the source key, **encrypt** on the destination key
- SSE-S3 and unencrypted objects replicate by default. Throttled by KMS: Service Quotas increase
- **Multi-Region keys:** same key ID and material, managed independently. For client-side encryption with DynamoDB Global Tables and Aurora Global Database

**Traps**
- **aws/ebs can't be shared.** Copy with a customer managed key first
- The copy has **one** lock (Key B), not two
- Multi-Region keys save nothing in S3 replication

---

## 3. Parameter Store

**Remember**
- String, StringList, **SecureString** (KMS). Versioned, IAM, EventBridge, CloudFormation
- **GetParametersByPath** reads a whole branch
- `/aws/service/…` = public values (latest AMI). `/aws/reference/secretsmanager/…` = read a Secrets Manager secret
- Policies (**advanced** only): **Expiration** deletes, **ExpirationNotification** warns before, **NoChangeNotification** warns when unchanged

**Traps**
- No automatic rotation
- "Hasn't changed in 90 days" = **NoChangeNotification**, not a TTL

---

## 4. Secrets Manager

**Remember**
- Rotates every X days with a **Lambda** function; updates RDS and Aurora passwords
- Always encrypted with **KMS**
- **Multi-Region secrets:** replicas stay in sync and can be promoted

| | Parameter Store (standard) | Secrets Manager |
|---|---|---|
| Cost | Free | ~$0.40 per secret a month |
| Rotation | No | Yes |
| Cross-Region replication | No | Yes |
| Encryption | Optional | Always |

---

## 5. ACM and API Gateway certificates

**Remember**
- Free public certificates with **automatic renewal** on ELB, CloudFront and API Gateway
- **DNS validation** (CNAME) for automation; email validation is manual
- **Imported** certificates: **no renewal**. Warnings from EventBridge or the AWS Config rule `acm-certificate-expiration-check`
- **Private** certificates (AWS Private CA) are for internal apps

| Endpoint | Certificate Region |
|---|---|
| CloudFront, API Gateway edge-optimized | **us-east-1** |
| API Gateway regional | **The API's Region** |
| API Gateway private | VPC only: interface endpoint + resource policy |

**Traps**
- Free ACM public certificates can't go on EC2 (paid exportable ones can, since June 2025)
- Imported ≠ private

---

## 6. CloudHSM

**Remember**
- Dedicated, **single-tenant** hardware in your VPC. You manage keys and users; AWS can't recover them
- **KMS custom key store** connects it to S3, EBS and RDS. CloudTrail still logs
- High availability: HSMs in **several AZs**

**Traps**
- **IAM** manages only the cluster, not the keys
- Slide 33 lists **both** KMS and CloudHSM at FIPS 140-2 Level 3: look for "single-tenant" or "dedicated"

---

## 7. WAF, Shield and Firewall Manager

**Remember**
- **WAF:** layer 7, on ALB, API Gateway, CloudFront, AppSync, Cognito user pools. SQL injection, XSS, geo match, **rate-based rules**
- **Shield Standard:** free, layers 3/4. **Advanced:** $3,000, 24/7 team, cost protection, automatic WAF rules
- **Firewall Manager:** rules across the **organization**, including new resources and accounts

**Trigger → answer**

| The question says | Answer |
|---|---|
| SQL injection, XSS | WAF |
| Too many requests from a few IPs | WAF rate-based rule |
| Fixed IP **and** WAF | Global Accelerator → ALB + WAF |
| Same rules in every account | Firewall Manager |
| DDoS experts, cost protection | Shield Advanced |

**Traps**
- No WAF on an **NLB**
- Web ACL in the **same Region** as the ALB (global only for CloudFront)

---

## 8. DDoS resiliency

- **Edge:** CloudFront (cache), Global Accelerator (TCP/UDP), Route 53
- **Infrastructure:** ELB spreads, **Auto Scaling adds capacity**
- **Application:** WAF rate-based and managed rules, Shield Advanced
- **Attack surface:** private subnets behind CloudFront / ALB, security groups that allow only the ALB, network ACLs to deny IPs, burst limits and API keys on APIs

---

## 9. GuardDuty, Inspector and Macie

| | GuardDuty | Inspector | Macie |
|---|---|---|---|
| Finds | Threats | Known vulnerabilities (CVEs) | Personal data (PII) |
| Looks at | CloudTrail, VPC Flow Logs, DNS logs | EC2, ECR images, Lambda | S3 |
| Exam words | Cryptocurrency, unusual API calls | CVE, scan on push | PII, card numbers |

**Traps**
- They **detect**, they don't block. React with **EventBridge → Lambda**
- Inspector never scans S3 or RDS

---

## 10. Exam topics the slides don't cover

| Topic | Remember | Exam cue |
|---|---|---|
| **Envelope encryption** | GenerateDataKey; store the encrypted data key with the file | "Encrypt a 2 GB file" |
| **S3 Bucket Keys** | Fewer calls from S3 to KMS | "Reduce SSE-KMS cost" |
| **Key deletion** | 7–30 days, can be cancelled; disable to stop use now | "Deleted by mistake" |
| **Encrypt an EBS volume / RDS DB** | Snapshot → encrypted copy → restore | "Existing, unencrypted" |
| **EBS encryption by default** | Account setting, per Region | "All new volumes" |
| **Security Hub** | All findings in one place, standards checks | "Single dashboard" |
| **Detective** | Root cause analysis | "Investigate a finding" |
| **AWS Config** vs **CloudTrail** | Configuration rules vs who made the API call | "Compliant?" vs "Who?" |
| **Network Firewall** | Filters a whole VPC, layers 3–7 | "Inspect VPC traffic" |
| **IAM Access Analyzer** | Resources shared outside the account or organization | "Externally shared" |
| **AWS Artifact** | AWS compliance reports | "Download the SOC report" |

---

## Commonly confused pairs

| Pair | The question it answers | Answer |
|---|---|---|
| Key policy vs IAM policy | Who edits what? | Owner edits the key policy; the other side uses IAM |
| Share vs copy | Who does it? | You share, they copy; the re-encryption happens in the copy |
| Snapshot copy vs S3 replication | Pull or push? | The other account pulls; S3 pushes with your role |
| Parameter Store vs Secrets Manager | Cheapest, or rotation? | Cheapest → Parameter Store; rotation → Secrets Manager |
| Edge-optimized vs regional certificate | Which Region? | us-east-1 / the API's Region |
| Imported vs private certificate | Where from, or who trusts it? | Imported = origin; private = trust |
| KMS vs CloudHSM | Shared or dedicated? | Dedicated, single-tenant → CloudHSM |
| WAF vs Shield | Layer 7, or 3/4? | HTTP → WAF; floods → Shield |
| Firewall Manager vs Network Firewall | Many accounts, or one VPC? | Accounts → Firewall Manager |
| Load balancer vs Auto Scaling | Spread, or add capacity? | Spread → ELB; add → Auto Scaling |
| GuardDuty vs Inspector vs Macie | Threat, vulnerability, or personal data? | In that order |

---

## Session results (16 Dec 2026)

Topic quizzes: **34 of 40 right**.

| Topic | Score | Missed |
|---|---|---|
| KMS | 4 / 5 | AMI encrypted with aws/ebs can't be shared |
| Parameter Store | 5 / 5 | |
| Secrets Manager | 5 / 5 | |
| ACM | 4 / 5 | Regional API: certificate in the API's Region |
| CloudHSM | 3 / 5 | IAM can't create HSM keys; multi-AZ, not multi-Region |
| WAF, Shield, Firewall Manager | 4 / 5 | Rate-based rule, not Shield |
| DDoS | 4 / 5 | Auto Scaling adds the capacity |
| GuardDuty, Inspector, Macie | 5 / 5 | |
