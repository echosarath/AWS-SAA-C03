# Advanced identity in AWS: quick revision

One page of the facts to know by heart for SAA-C03, in the order of the course deck (slides 1–29), plus the exam topics the slides do not cover. Built from the study doc of 17 December 2026 and the 11 mock exam questions on this section.

## Numbers and rules to know

- SCPs never apply to the **management account**; they do apply to the **root user of member accounts**; they do not affect **service-linked roles**.
- A permission boundary attaches to **users and roles**, never groups, and never grants anything.
- Effective permissions = intersection of SCP, permission boundary and identity policy. An explicit **Deny** anywhere wins.
- Same account: an allow in the identity policy **or** the resource policy is enough. Cross-account: **both** must allow.
- Managed Microsoft AD: trusts, MFA, over 5,000 users. AD Connector: stores nothing. Simple AD: cheapest, no trust, no MFA.
- Control Tower creates two shared accounts: **log archive** and **audit**. New accounts come from **Account Factory**.

## 1. Organizations, OUs, SCPs, Tag Policies (slides 2-8)

**Slide 2, AWS Organizations**
- Global service. One management account, many member accounts; a member account belongs to only one organization.
- Consolidated billing with a single payment method. Aggregated usage gives volume discounts (EC2, S3). Reserved Instances and Savings Plans discounts are shared across accounts.
- API to automate account creation. The management account pays the bill.

**Slide 3-4, OUs**
- OUs nest under the root OU; the management account sits in the root. Common layouts: business unit, environment lifecycle, project-based.
- Policies attach to the root, an OU or an account and are inherited downward.

**Slide 5-6, SCPs**
- SCPs never grant permissions; they set the ceiling. Users still need an IAM allow.
- Effective permissions = intersection of every level from the root down to the account. An explicit Deny anywhere in the chain wins.
- Apply to member-account users, roles and the member-account root user. Do not apply to the management account and do not affect service-linked roles.
- Exam trap: a Deny Athena SCP attached to the management account does nothing.
- Other Organizations benefits: multi-account instead of one account with many VPCs, tagging standards for billing, CloudTrail on all accounts to a central S3 bucket, CloudWatch Logs to a central logging account, cross-account admin roles.
- **Service-linked roles are not affected by SCPs (not in the slides).** A service-linked role is predefined by an AWS service (Auto Scaling, Config, Organizations) so the service can work in your account; you cannot edit its permissions or attach conditions to it. If an SCP could block it, the service could break itself. So SCPs affect all users and roles in member accounts, including the root user, with two exceptions: service-linked roles and the management account.
- **Test to apply on the exam: who can undo the control?** An IAM policy attached to the member-account root user can be edited or detached by that root user, and a trail in the account can be changed by it. An SCP sits in the organization above the account, so even that root user cannot remove it. Developers with root access plus a restriction that must stick means SCP.

**Slide 7, SCP strategies**
- Block list: keep the default FullAWSAccess, add explicit Deny statements. Default and easier to manage; new services are allowed automatically.
- Allow list: remove FullAWSAccess, allow only listed services (for example ec2:* and cloudwatch:*); everything else is implicitly denied, including future services.
- Exam cue: “only these services” is an allow list; “block this one service” is a block list.
- **Default setting: when SCPs are enabled, AWS attaches the FullAWSAccess policy** (allow all actions on all resources) to the root, every OU and every account. So by default SCPs block nothing, and you start from a block list. For an allow list, detach FullAWSAccess first, otherwise everything stays allowed. Every level from the root down needs an allow; detach FullAWSAccess from an OU and attach nothing, and its accounts can do nothing at all.

**Slide 8, Tag Policies**
- Standardize tag keys, casing and allowed values across the organization (example: CostCenter with values 100 and 200).
- Enforcement can block non-compliant tagging operations for chosen services (example: secretsmanager:*).
- No effect on resources that have no tags. Compliance report lists tagged and non-compliant resources; EventBridge can monitor non-compliant tags.
- Supports cost allocation tags and ABAC.
- Missing tags: AWS Config required-tags rule detects them, with auto-remediation through Systems Manager Automation or EventBridge plus Lambda. An SCP can also deny resource creation when a required tag is absent from the request.
- **Tag policies do not prevent developers from creating a resource without a tag.** They only check tags that already exist. To block untagged creation, use an SCP with a Deny on the create action when the request tag is missing.

### Block list vs allow list

|  | Block list (default) | Allow list |
|---|---|---|
| FullAWSAccess | Keep it | Detach it first |
| Statements | Explicit Deny for what to block | Explicit Allow for what to permit |
| New AWS services | Allowed automatically | Blocked automatically |
| Exam wording | “Block this service” | “Only these services” |

### Tags: which tool?

| Need | Use |
|---|---|
| Standardize keys, casing and values of tags that exist | Tag policy |
| Find resources with no tag | AWS Config required-tags rule |
| Stop a resource being created without a tag | SCP with a condition on aws:RequestTag |
| React to a non-compliant tag | EventBridge, then SNS or Lambda |

### Trigger → answer

| The question says | Answer |
|---|---|
| Only these services allowed, future services too | **Allow-list SCP, detach FullAWSAccess** |
| Block one service | **Block-list SCP, keep FullAWSAccess** |
| SCP and the management account | **No effect there** Root user of member accounts is affected. |
| Block creation without a tag | **SCP, not a tag policy** |
| Find untagged resources | **AWS Config required-tags** |
| Unused Reserved Instances shared | **Consolidated billing** Switch off in the management account. |
| Same rules for every new account, least effort | **SCP on the OU** |
| SCP and service-linked roles | **Not affected** Predefined by the service; not in the slides. |
| Developers have root, restriction must stick | **SCP** Root can edit or detach an IAM policy in its own account. |

### Traps and where you got confused

- Said “source control policy”; the name is service control policy.
- Missed on Organizations: global service, consolidated billing, shared RI and Savings Plans discounts, account-creation API.
- Missed on SCPs: they never grant, they intersect down the tree, they hit the member-account root user.
- Missed on allow lists: FullAWSAccess must be removed first.
- Tag policies ignore untagged resources; Config finds untagged ones.
- Region restriction: `aws:RequestedRegion` in an SCP, with exceptions for global services; `aws:SourceIp` cannot do it.
- Mock review: you eliminated the SCP option because you thought SCPs attach only to OUs. They attach to the root, OUs and individual accounts. Not to users or roles, but nothing in that option attached them there.
- Mock review: you mixed up the “developer account” with a login like Gmail or Outlook. An AWS account is the whole container, with its own users, roles and resources.
- Mock review: you said SCPs affect service-linked roles, and swapped the answers twice. They do not. This is not in the slides.

### Exam topics the slides do not cover

- AWS Resource Access Manager (RAM): share resources across accounts without duplication. Subnets of a VPC shared with accounts in the same organization (they launch their own resources into it; only the owner changes the VPC), Transit Gateway, Route 53 Resolver rules, managed prefix lists. Less common: License Manager configurations, Capacity Reservations.
- Organizations: all-features mode is needed for SCPs; consolidated-billing-only mode has no SCPs. Other policy types: tag, backup and AI services opt-out policies.
- Organization CloudTrail: one trail for all accounts to a central S3 bucket.
- CloudFormation StackSets: deploy the same stack to many accounts and Regions.
- AWS Config aggregator: Config data from many accounts and Regions in one place.
- Delegated administrator: let a member account run a service such as GuardDuty or Config for the whole organization.

## 2. IAM conditions and S3 permissions (slides 9-11)

**Slide 9, aws:SourceIp and aws:RequestedRegion**
- `aws:SourceIp`: restricts the client IP the API call comes from. Slide example: Deny with NotIpAddress, so calls from outside the listed ranges are blocked.
- It is the caller’s public IP. It breaks when an AWS service calls on your behalf (for example CloudFormation), because the call comes from AWS IPs. Fix: add `aws:ViaAWSService` set to false so the deny applies only to direct calls. Through a VPC endpoint there is no public IP; use `aws:SourceVpc` or `aws:SourceVpce` (common in S3 bucket policies).
- `aws:RequestedRegion`: the Region the call targets, not where it comes from. Slide example: Deny ec2, rds and dynamodb actions with StringEquals on eu-central-1 and eu-west-1. In practice it is usually written with StringNotEquals to allow only certain Regions.

**Slide 10, ec2:ResourceTag and aws:MultiFactorAuthPresent**
- `ec2:ResourceTag/Project` is the tag on the instance; `aws:PrincipalTag/Department` is the tag on the user or role. Both conditions in one block are an AND. Matching them is ABAC (attribute-based access control): scale permissions without a new policy per project.
- MFA example: Allow ec2:*, plus a Deny on StopInstances and TerminateInstances when MFA is not present. `BoolIfExists` is used because calls with plain access keys carry no MFA key at all; BoolIfExists treats a missing key as a match, so the deny still applies. Plain Bool would let those calls through.

**Slide 11, IAM for S3**
- Bucket-level actions such as `s3:ListBucket` apply to the bucket ARN `arn:aws:s3:::test`.
- Object-level actions (`s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`) apply to `arn:aws:s3:::test/*`.
- Exam trap: ListBucket on the `/*` ARN, or GetObject on the bucket ARN, gives Access Denied even though the policy looks right. The slide has a typo: `arn:awn:s3:::test/*` should be `aws`.

### Which condition key?

| Key | Looks at | Typical use |
|---|---|---|
| aws:SourceIp | Public IP the call comes from | Only from the office network (add aws:ViaAWSService = false) |
| aws:SourceVpce / aws:SourceVpc | VPC endpoint or VPC the call came through | S3 bucket policy: only through the endpoint |
| aws:RequestedRegion | Region the call targets | Allow only eu-central-1 and eu-west-1 (StringNotEquals) |
| ec2:ResourceTag vs aws:PrincipalTag | Tag on the resource vs tag on the caller | ABAC: one policy for many projects |
| aws:MultiFactorAuthPresent | Whether MFA was used | Deny stop/terminate without MFA (BoolIfExists) |
| aws:PrincipalOrgID | Organization of the caller | Share a bucket with the whole organization |

### Trigger → answer

| The question says | Answer |
|---|---|
| Calls fail from CloudFormation under an IP deny | **aws:ViaAWSService = false** |
| Only through the VPC endpoint | **aws:SourceVpce** SourceIp has nothing to match. |
| Allow only some Regions | **aws:RequestedRegion** |
| One policy, many projects | **ABAC with PrincipalTag** |
| MFA deny misses access-key calls | **BoolIfExists** |
| ListBucket vs GetObject | **Bucket ARN vs bucket/*** |

### Traps and where you got confused

- Source IP: missed the AWS-service-call problem and VPC endpoints.
- RequestedRegion: missed that it is the target Region, and the usual StringNotEquals form.
- MFA: missed why BoolIfExists is used.

## 3. PrincipalOrgID, roles vs resource policies, EventBridge security (slides 12-15)

**Slide 12, Resource policies and aws:PrincipalOrgID**
- `aws:PrincipalOrgID` goes in a resource policy (for example an S3 bucket policy) and allows only principals from accounts in that organization. Slide example: bucket 2022-financial-data, condition `aws:PrincipalOrgID` equals the organization ID.
- Exam reason: no need to list every account ID. New accounts get access automatically, accounts that leave lose it. For a single OU, use `aws:PrincipalOrgPaths`.

**Slide 13, IAM roles vs resource-based policies (cross account)**
- Two ways: attach a resource-based policy to the resource (for example an S3 bucket policy), or use a role as a proxy. Using the role means assuming it.

**Slide 14, IAM roles vs resource-based policies (the difference)**
- When you assume a role (user, application or service), you give up your original permissions and take the role’s.
- With a resource-based policy, the principal keeps its own permissions.
- Example: a user in account A scans a DynamoDB table in account A and dumps it into an S3 bucket in account B. A role in account B would lose access to the DynamoDB table; a bucket policy on the account B bucket works.
- Supported by S3 buckets, SNS topics, SQS queues and others.
- A cross-account role needs a trust policy naming the other account, plus `sts:AssumeRole` permission for the caller.

**Slide 15, EventBridge security**
- When a rule runs it needs permissions on the target. Assuming the role is the API action `AssumeRole` on the STS service.
- Resource-based policy targets: Lambda, SNS, SQS, S3 buckets, API Gateway (example: Lambda with a policy allowing EventBridge).
- IAM role targets: EC2 Auto Scaling, Systems Manager Run Command, ECS task.

### Role or resource-based policy?

|  | Assume a role | Resource-based policy |
|---|---|---|
| Your own permissions | Given up | Kept |
| Copy from your bucket to another account | Fails: source access is lost | Works |
| Set up | Trust policy + sts:AssumeRole | Policy on the resource naming the principal |
| EventBridge targets | EC2 Auto Scaling, SSM Run Command, ECS task | Lambda, SNS, SQS, S3, API Gateway |

### Trigger → answer

| The question says | Answer |
|---|---|
| Whole organization, no account list | **aws:PrincipalOrgID** One OU: PrincipalOrgPaths. |
| Copy between accounts keeping source access | **Resource-based policy** A role gives up your permissions. |
| Lambda in account A, bucket in account B | **Execution role + bucket policy** |
| EventBridge to Lambda or SNS | **Resource-based policy** |
| EventBridge to ECS task | **IAM role** |

### Traps and where you got confused

- PrincipalOrgID: missed the exam reason (no account ID lists) and `aws:PrincipalOrgPaths` for one OU.
- Roles vs resource policies: missed the trust policy and `sts:AssumeRole` requirement.

### Exam topics the slides do not cover

- STS: AssumeRole returns temporary credentials; AssumeRoleWithSAML and AssumeRoleWithWebIdentity for federation; GetSessionToken for MFA sessions.
- EC2 instance profile: how an IAM role is attached to an EC2 instance, never access keys on the instance.
- Lambda: execution role (what the function can do) versus resource-based policy (who can invoke it).
- S3 bucket policy vs ACLs; Block Public Access overrides public grants.
- SQS and SNS access policies: resource-based policies that let other accounts or services (S3 events, SNS to SQS) send messages.
- KMS key policy: cross-account use of encrypted data needs both the key policy and IAM permissions (your earlier confusion from the Security deck).
- Service-linked roles: predefined by a service, not affected by SCPs.

## 4. Permission boundaries and policy evaluation logic (slides 16-19)

**Slide 16, IAM permission boundaries**
- Supported for users and roles, not groups.
- Advanced feature: a managed policy sets the maximum permissions an IAM entity can get. It only sets the ceiling, it never grants.
- Slide example: boundary allows s3, cloudwatch and ec2; identity policy allows iam:CreateUser. No overlap, so the result is no permissions.

**Slide 17, boundaries with Organizations SCPs**
- Effective permissions = the intersection of the SCP, the permissions boundary and the identity-based policy (the Venn diagram).
- Use cases: delegate responsibilities to non-administrators within their boundary (for example creating IAM users); let developers self-assign policies and manage their own permissions without escalating to admin; restrict one specific user instead of a whole account with Organizations and SCPs.

**Slide 18, IAM policy evaluation logic**
- Order: explicit Deny check, then Organizations SCPs, then resource-based policies, then identity-based policies, then permissions boundaries, then session policies.
- Everything starts as an implicit deny; an explicit Deny anywhere wins.
- **Same account: an allow in either the identity policy or the resource policy is enough. Cross-account: both sides must allow.**

**Slide 19, example policy**
- Policy: Deny `sqs:*` on all resources plus Allow `sqs:DeleteQueue`.
- sqs:CreateQueue: no, explicit Deny. sqs:DeleteQueue: no, the explicit Deny wins over the Allow. ec2:DescribeInstances: no, implicit deny because nothing allows it.

### Who limits what

| Control | Attaches to | Grants? | Notes |
|---|---|---|---|
| SCP | Root, OU, account | No | Not the management account; service-linked roles unaffected |
| Permission boundary | User or role, never a group | No | Ceiling for one identity |
| Identity policy | User, group, role | Yes |  |
| Resource policy | The resource | Yes | Same account: either side allows; cross-account: both |
| Session policy | An assumed-role session | No | Only narrows |

### Trigger → answer

| The question says | Answer |
|---|---|
| Limit what created roles can do | **Permission boundary required on new roles** |
| Boundary on a group | **Not supported** Users and roles only. |
| One user restricted, rest of account free | **Permission boundary** SCP hits the whole account. |
| Cross-account | **Both sides must allow** Same account: either side. |
| Explicit Deny vs Allow | **Deny always wins** |

### Traps and where you got confused

- Boundaries never attach to groups; this cost you T2-Q52.
- A boundary never grants permissions; the allow must still come from an identity policy.
- Resource-policy versus identity-policy rules differ in one account versus cross-account.

### Exam topics the slides do not cover

- Managed vs inline policies: AWS managed (maintained by AWS), customer managed (reusable, versioned), inline (embedded in one identity, one-to-one).
- Session policies: passed when assuming a role or federating; they only narrow the permissions further, they never grant (the last step of the slide 18 flow).
- IAM Access Analyzer: finds resources shared outside your account or organization, and can generate least-privilege policies from CloudTrail activity.
- IAM Access Advisor and the credential report: last-used permissions per user, and an account-wide report of credential age and MFA status.
- IAM policy simulator: tests what a policy allows or denies before applying it.
- Least privilege: start with minimum permissions and widen; prefer roles over long-term access keys.

## 5. IAM Identity Center (slides 20-24)

**Slide 20, IAM Identity Center (successor to AWS Single Sign-On)**
- One login (single sign-on) for all AWS accounts in AWS Organizations, business cloud apps (Salesforce, Box, Microsoft 365), SAML 2.0 apps and EC2 Windows instances (sign-in through Systems Manager Fleet Manager, no shared local passwords).
- Identity providers: the built-in identity store in Identity Center (users and groups created there), or third party such as Active Directory, OneLogin, Okta. One identity source at a time.

**Slide 21, login flow**
- Users sign in at the AWS access portal (a company URL such as `yourcompany.awsapps.com/start`), then see tiles for each assigned account and permission set; they open the console or take CLI credentials (`aws sso login`).
- The username and password depend on the identity source: a built-in user, or the normal work login with AD or Okta.

**Slide 22, architecture**
- Browser login goes to Identity Center, which holds permission sets and retrieves identities from Active Directory (on premises or cloud) or the built-in store, then gives SSO to AWS accounts, Windows EC2, business cloud apps and custom SAML 2.0 apps.

**Slide 23, permission sets**
- Identity Center lives in the management account (or a delegated administrator account). A group (Bob and Alice, the Developers) is assigned permission sets per account: ReadOnlyAccess on the production accounts, FullAccess on the development accounts.
- An assignment is three things: who, which permission set, which account. Each permission set becomes an IAM role in every account it is assigned to, and the user assumes it at login.

**Slide 24, fine-grained permissions and assignments**
- Multi-account permissions: a permission set is one or more IAM policies assigned to users and groups (slide example: Database Admins get a DB Admins permission set that becomes a role in Dev and Prod to manage RDS and Aurora).
- Application assignments: SSO into SAML 2.0 business apps (Salesforce, Box, Microsoft 365); you supply URLs, certificates and metadata.
- ABAC: permissions based on user attributes in the identity store (cost center, title, locale); define permissions once, change access by changing the attribute.

### Trigger → answer

| The question says | Answer |
|---|---|
| On-premises AD, least overhead, many accounts | **Identity Center + AD Connector** Not Managed AD with a trust. |
| Different access per account for one group | **Group + permission sets** Not ABAC. |
| SSO to Salesforce, Microsoft 365 | **Application assignments (SAML 2.0)** |
| Access follows a cost-center attribute | **ABAC** |
| Keep work out of the management account | **Delegated administrator** |
| Customers of your app | **Cognito, not Identity Center** |

### Traps and where you got confused

- Missed that Identity Center cannot connect to on-premises AD directly: it needs AD Connector (a proxy) or AWS Managed Microsoft AD with a trust.
- Missed one identity source at a time, and that Identity Center runs in the management account or a delegated administrator.
- Missed that a permission set becomes an IAM role per account.

### Exam topics the slides do not cover

- Delegated administrator: member account that runs Identity Center (and services like GuardDuty, Config) on behalf of the organization.
- Entra ID (Microsoft’s cloud directory) plugs in as an external identity provider, like Okta; on-premises AD connects through AD Connector or AWS Managed Microsoft AD.
- Identity Center vs Amazon Cognito: Identity Center is for your workforce signing in to AWS accounts and business apps; Cognito is for the customers and users of your own applications.
- Identity Center vs IAM users and SAML federation: Identity Center is the least-overhead choice for many accounts; IAM users in each account is the high-overhead anti-pattern.
- MFA can be enforced in Identity Center for all users.

## 6. Active Directory and Directory Services (slides 25-27)

**Slide 25, what is Microsoft Active Directory (AD)**
- Runs on Windows Server with AD Domain Services. A database of objects: user accounts, computers, printers, file shares, security groups.
- Centralized security management: create accounts, assign permissions; a domain controller checks logins centrally.
- Objects are organized in trees; a group of trees is a forest.

**Slide 26, AWS Directory Services**
- AWS Managed Microsoft AD: your own AD in AWS, users managed locally, supports MFA, trust connections with the on-premises AD. Runs directory-aware workloads (for example SQL Server); the choice for trusts and for more than 5,000 users.
- AD Connector: directory gateway (proxy) that redirects to the on-premises AD, supports MFA; users are managed on-premises. Stores nothing in AWS; if the link to on-premises goes down, logins fail.
- Simple AD: AD-compatible managed directory on AWS; cannot be joined with on-premises AD; cheapest, for small setups, no trust and no MFA.

**Slide 27, IAM Identity Center with Active Directory**
- AWS Managed Microsoft AD: integration out of the box.
- Self-managed directory: either a two-way trust relationship using AWS Managed Microsoft AD, or an AD Connector.

### Which directory?

|  | Managed Microsoft AD | AD Connector | Simple AD |
|---|---|---|---|
| What it is | Real AD running in AWS | Proxy to on-premises AD | AD-compatible (Samba 4) |
| Stores users | In AWS | Nothing in AWS | In AWS |
| Trust with on-premises AD | Yes | Not needed | No |
| MFA | Yes | Yes | No |
| Pick it when | AWS workloads need AD (SQL Server), a trust, more than 5,000 users | Users only sign in to AWS with on-premises credentials | Small, cheapest, no on-premises AD |

### Trigger → answer

| The question says | Answer |
|---|---|
| SQL Server needs real AD, with a trust | **AWS Managed Microsoft AD** |
| Small, cheap, no on-premises AD | **Simple AD** |
| Nothing stored or cached in AWS | **AD Connector** |
| Over 5,000 users or a trust | **Managed Microsoft AD** |
| Amazon Cloud Directory | **Not Active Directory** A mock distractor. |

### Traps and where you got confused

- Missed what AD stores and the tree and forest structure (slide 25).
- Rule of thumb: workloads in AWS that need a directory use Managed AD; users who only sign in to AWS with on-premises credentials use AD Connector.

### Exam topics the slides do not cover

- Trusts: AWS Managed Microsoft AD supports one-way and two-way trusts with on-premises AD; AD Connector and Simple AD support no trust.
- Simple AD is built on Samba 4 and has user limits (small and large sizes); Managed AD is the choice above 5,000 users or when you need AD features.
- Amazon Cloud Directory is a cloud-native store for application-specific hierarchical data, not Active Directory (a mock distractor).
- Managed AD joins EC2 instances to the domain and supports services such as RDS for SQL Server and FSx for Windows File Server.
- Entra ID is Microsoft’s cloud directory; it connects to Identity Center as an external identity provider, not through these directory services.

## 7. Control Tower (slides 28-29)

**Slide 28, AWS Control Tower**
- Easy way to set up and govern a secure, compliant multi-account AWS environment based on best practices. It uses AWS Organizations to create accounts.
- Benefits: automate the setup in a few clicks; automate ongoing policy management with guardrails; detect policy violations and remediate them; monitor compliance through an interactive dashboard.

**Slide 29, guardrails**
- Ongoing governance for the Control Tower environment (AWS accounts).
- Preventive guardrail: uses SCPs (example: restrict Regions across all accounts).
- Detective guardrail: uses AWS Config (example: identify untagged resources). Flow on the slide: Config monitors untagged resources in member accounts, a NON_COMPLIANT result triggers SNS, SNS notifies the admin and invokes a Lambda that remediates by adding tags.

### Control types

| Type | Built on | Acts | Example |
|---|---|---|---|
| Preventive | SCP | Before the action | Restrict Regions |
| Detective | AWS Config | After, reports | Find untagged resources |
| Proactive | CloudFormation hooks | Before the resource exists | Check a resource before it is created |

### Trigger → answer

| The question says | Answer |
|---|---|
| Multi-account best practices, fast | **Control Tower** |
| Stop a Region or disable CloudTrail | **Preventive control (SCP)** |
| Find non-compliant resources | **Detective control (Config)** |
| Check before creation | **Proactive control (CloudFormation hooks)** |
| Where do new accounts come from | **Account Factory** |
| Central logs and security | **Log archive and audit accounts** |

### Traps and where you got confused

- The environment Control Tower builds is called a landing zone. It creates two shared accounts: a log archive account (central CloudTrail and Config logs) and an audit account (security).
- New accounts come from Account Factory, already configured with the guardrails.
- Guardrails are now called controls, with a third type, proactive (CloudFormation hooks that check resources before they are created). Controls are graded mandatory, strongly recommended or elective.
- Exam keyword: set up a multi-account environment following best practices, fast, means Control Tower, not hand-built Organizations.

### Exam topics the slides do not cover

- Control Tower vs Organizations alone: Control Tower adds the landing zone, Account Factory, controls and dashboard on top of Organizations.
- Control Tower vs AWS Config conformance packs and Security Hub: Control Tower governs the multi-account setup; Security Hub aggregates security findings across accounts.
- Account Factory for Terraform and Customizations for Control Tower exist for custom account baselines.
- AWS Config auto-remediation through Systems Manager Automation is the lower-overhead alternative to a Lambda for fixing non-compliant resources.
