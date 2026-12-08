# VPC quick revision (SAA-C03)

A one-page sheet of the facts to know by heart, in the same 21-topic order as the deck and [`index.html`](index.html).
Each topic has the **must-remember facts**, then **trigger → answer** pairs, then the **trap**.
Use the interactive page for diagrams and quizzes; use this one for a 10-minute read-through.

**Jump to:** [Numbers](#numbers-to-know-by-heart) ·
[1 CIDR](#1-cidr-blocks-vpc-basics-and-ip-addressing) · [2 Subnets](#2-subnets-public-vs-private-reserved-ips) · [3 IGW & routes](#3-internet-gateway-and-route-tables) · [4 Bastion/SSM](#4-bastion-session-manager-ec2-instance-connect-endpoint) · [5 NAT](#5-nat-gateway-vs-nat-instance) · [6 SG vs NACL](#6-security-groups-vs-nacls) · [7 Reachability](#7-vpc-reachability-analyzer) · [8 Peering](#8-vpc-peering) · [9 Endpoints](#9-vpc-endpoints-gateway-vs-interface-endpoint-policies) · [10 PrivateLink](#10-privatelink-and-endpoint-services) · [11 Flow Logs](#11-vpc-flow-logs-with-athena) · [12 S2S VPN](#12-site-to-site-vpn-vgw-and-cgw) · [13 CloudHub/Client VPN](#13-vpn-cloudhub-and-client-vpn) · [14 Direct Connect](#14-direct-connect) · [15 Transit Gateway](#15-transit-gateway-and-sharing-with-ram) · [16 VPC sharing](#16-vpc-sharing-with-ram) · [17 R53 Resolver](#17-route-53-resolver-endpoints-hybrid-dns) · [18 Mirroring](#18-traffic-mirroring) · [19 IPv6](#19-ipv6-and-egress-only-internet-gateway) · [20 Costs](#20-networking-costs) · [21 Firewall/GWLB](#21-network-firewall-and-gateway-load-balancer) ·
[Which service?](#which-service-the-final-decision-table) · [Confused pairs](#commonly-confused-pairs)

---

## Numbers to know by heart

| Number | What it is |
|---|---|
| **/16 to /28** | Allowed VPC and subnet size (65,536 down to 16 addresses) |
| **2^(32 − prefix)** | Addresses in a CIDR: /24 = 256, /26 = 64, /27 = 32, /28 = 16 |
| **5** | IPs AWS reserves per subnet: .0 network, .1 router, .2 DNS, .3 future, last = broadcast |
| **11** | Usable IPs in a /28 (16 − 5). Trap answer: 14 |
| **5** | VPCs per region (soft limit); IPv4 CIDRs per VPC (add a secondary when full) |
| **10/8, 172.16/12, 192.168/16** | RFC 1918 private ranges |
| **1** | IGW per VPC, and one VPC per IGW |
| **1024–65535** | Ephemeral ports to allow outbound on a NACL (exam range) |
| **100, 200 … `*`** | NACL rules: lowest number first, first match wins, `*` = final deny |
| **100 Gbps** | NAT gateway max (scales by itself) |
| **~60 s** | Lifetime of the temporary SSH key pushed by EC2 Instance Connect |
| **1.25 Gbps** | Per Site-to-Site VPN tunnel |
| **2** | Tunnels per Site-to-Site VPN connection, always, in different AZs |
| **2.5 / 5 / 7.5 Gbps** | Transit Gateway + ECMP with 1 / 2 / 3 VPN connections |
| **UDP 4500** | NAT traversal (router behind NAT) |
| **1, 10, 100, 400 Gbps** | Direct Connect dedicated ports |
| **50 Mbps – 10 Gbps** | Direct Connect hosted (via partner) |
| **> 1 month** | Direct Connect lead time |
| **10 / 100 Gbps** | Dedicated Direct Connect speeds where MACsec fits |
| **2 locations** | DX high resiliency = 1 connection at each; maximum = 2 at each (4 total) |
| **169.254.169.254** | Instance metadata. Not in Flow Logs (nor Amazon DNS, DHCP, Time Sync) |
| **/56 and /64** | IPv6: VPC gets a /56, each subnet a /64 |
| **GENEVE 6081** | Gateway Load Balancer protocol and port |
| **$0.01/GB each way** | Cross-AZ transfer. Same-AZ over private IP = free |

---

## 1. CIDR blocks, VPC basics and IP addressing

**Remember**
- Addresses = 2^(32 − prefix). /32 = 1 IP, /0 = everything
- VPC is **regional**; size **/16 to /28**; up to **5 IPv4 CIDRs** per VPC
- Use RFC 1918 ranges; **never overlap** with peered VPCs or on-prem
- You **can't change the primary CIDR** or resize a subnet; you **add** a secondary CIDR

| Trigger | Answer |
|---|---|
| Need N usable IPs, smallest subnet | Add 5, round up to a power of 2. 29 → /26 (a /27 gives 27) |
| VPC out of IPs, least disruptive | Add a secondary CIDR |
| Peering won't set up | Overlapping CIDRs |
| Merger, overlapping CIDRs, only one API needed | PrivateLink (NLB + interface endpoint) |
| New VPC for hybrid with on-prem 10/8 and 192.168/16 | Pick 172.16/12 range; never a public range like 54.x |

---

## 2. Subnets, public vs private, reserved IPs

**Remember**
- Reserved: **.0** network, **.1** VPC router, **.2** Amazon DNS, **.3** future, **last** broadcast (.255 on a /24, .15 on a /28)
- A subnet lives in **exactly one AZ** → HA = one subnet of each tier **per AZ**
- "Public" = route table has **0.0.0.0/0 → IGW**. No public checkbox
- Instance also needs a **public IP or Elastic IP**
- Bastion = way **in** (admins); NAT = way **out**. Both sit in the public subnet

| Trigger | Answer |
|---|---|
| Can't assign 10.0.1.3 | Reserved by AWS (.3) |
| Public-subnet instance unreachable | Missing IGW route or public IP |
| DB must not reach or be reached from internet | Private subnet with **only the local route** |

**Trap:** "a subnet spanning two AZs" is impossible.

---

## 3. Internet Gateway and route tables

**Remember**
- IGW: 1 per VPC, two-way, AWS-managed, HA, no sizing, **free** (pay data only)
- IGW translates private IP ↔ public IP, so the instance still needs a public IP
- Route = destination + target; **longest prefix (most specific) wins**
- **Main route table**: unassociated subnets fall back to it → keep it **private**
- Each subnet → exactly one route table; one table → many subnets
- **Local route** for the VPC CIDR: always there, can't edit or delete
- Public RT: `0.0.0.0/0 → igw`. Private RT: `0.0.0.0/0 → nat` (same AZ). Only that line differs

**4-point checklist, "public instance has no internet":** IGW attached · 0.0.0.0/0 → IGW · public IP · SG + NACL allow it

| Trigger | Answer |
|---|---|
| New subnets come out public by accident | Remove IGW route from the **main** RT; associate public subnets explicitly |
| Two routes match, which wins | The more specific one (/16 beats /0) |
| HA internet access | Nothing to do; IGW is already HA (you can't add a second) |

**Trap:** pointing a private subnet's 0.0.0.0/0 at the IGW makes it public.

---

## 4. Bastion, Session Manager, EC2 Instance Connect Endpoint

**Remember**
- **Bastion**: public subnet; SG = port 22 from **corporate IP range** only; private SG = 22 from the **bastion's SG** (not an IP)
- **Session Manager**: agent connects **outbound** over HTTPS → **no inbound ports, no keys, no bastion, no public IP**; IAM controls access; sessions logged to **S3 / CloudWatch Logs**
  - Needs: SSM agent + IAM role (managed-instance policy) + a way out (NAT **or** interface endpoints **ssm, ssmmessages, ec2messages**)
- **EC2 Instance Connect**: still SSH on 22, temporary key (~60 s); plain version needs a public IP
- **EC2 Instance Connect Endpoint**: SSH/RDP to private instances, **no agent**, no public IP; port 22 open **to the endpoint**

| Trigger | Answer |
|---|---|
| No inbound ports, audit every session, least overhead | **Session Manager** |
| SSH to private instances, no bastion, **no agent** | **EC2 Instance Connect Endpoint** |
| Session Manager can't see instances, no NAT, no internet allowed | Interface endpoints ssm + ssmmessages + ec2messages |
| Bastion is replaced by ASG, rule keeps breaking | Reference the bastion's **SG**, not its IP |

---

## 5. NAT Gateway vs NAT Instance

**Remember**
- Outbound-only for private subnets; NAT sits in a **public** subnet with an **Elastic IP**
- Private RT: `0.0.0.0/0 → NAT`. Public-subnet instances don't use it
- **NAT gateway**: AWS-managed, HA **within its AZ**, up to **100 Gbps**, **no SGs** (NACL only), per hour + **per GB**
- **NAT instance**: EC2 you run; **turn off source/destination check**; **can have SGs**; bandwidth = instance type; HA is your job; can port-forward / double as bastion
- HA = **one NAT gateway per AZ**, each private subnet routes to the one in **its own AZ**

| Trigger | Answer |
|---|---|
| HA outbound, least overhead | NAT gateway in **each AZ** |
| NAT instance not passing traffic | Disable **source/destination check** |
| Need an SG on the NAT itself | NAT **instance** |
| NAT instance bottleneck, no ops time | Replace with NAT gateway |
| High NAT charges for S3/DynamoDB | **Gateway endpoint** |
| IPv6 outbound only | **Egress-only IGW**, not NAT |

**Trap:** "NAT gateway with a security group" doesn't exist. One NAT gateway for 3 AZs = single point of failure + cross-AZ charges.

---

## 6. Security Groups vs NACLs

| | Security group | NACL |
|---|---|---|
| Level | ENI (instance, RDS, Lambda in VPC, LB) | Subnet |
| State | **Stateful** (replies auto-allowed) | **Stateless** (allow return traffic yourself) |
| Rules | **Allow only** | **Allow and deny** |
| Evaluation | All rules together; any allow wins | **Lowest number first, first match wins**; `*` denies the rest |
| Source | CIDR **or another SG** | CIDR only |
| Default | New SG: deny all in, allow all out | **Default NACL: allow all**; **custom NACL: deny all** |
| Per subnet / ENI | Several per ENI | Exactly **one per subnet** (one NACL → many subnets) |

**Order:** inbound traffic hits the **NACL first**, then the SG.

**SG referencing = ID badge, not house numbers:** "allow 3306 from sg-app" lets in any ENI wearing sg-app, whatever its IP; Auto Scaling instances join and leave automatically.

| Trigger | Answer |
|---|---|
| Block one malicious IP | NACL **deny** with a **lower number** than the allows |
| Inbound allowed, replies never come back | NACL outbound **1024–65535** missing |
| Only app tier may reach DB, IPs change (ASG) | DB SG rule referencing **app SG** |
| New custom NACL attached, everything stopped | Custom NACL denies all by default |
| Deny #200 after allow #100 for same traffic | **Allow wins** (100 checked first) |

---

## 7. VPC Reachability Analyzer

**Remember**
- "Can A reach B? If not, **what blocks it**?" Pick source + destination (+ protocol/port)
- **Sends no packets**: static analysis of RTs, SGs, NACLs, gateways, peering
- Result: hop by hop, or names the **exact blocking component**
- "Reachable" ≠ app works: can't see OS firewall, app not listening, DNS

| Tool | Question it answers |
|---|---|
| **Reachability Analyzer** | *Could* traffic get through? (the map) |
| **Flow Logs** | What traffic *did* happen, ACCEPT/REJECT (CCTV log) |
| **Traffic Mirroring** | What's *inside* the packets |

| Trigger | Answer |
|---|---|
| Troubleshoot, find misconfigured component, without sending traffic, least effort | Reachability Analyzer |
| Record / audit / SQL over traffic history | Flow Logs → S3 + Athena |
| Inspect packet contents | Traffic Mirroring |

---

## 8. VPC Peering

**Remember**
- Private IPs over the AWS network; works **cross-account** and **cross-region**
- **Not transitive** (A↔B + B↔C ≠ A↔C)
- **No overlapping CIDRs**
- **Routes on both sides** (target `pcx-…`) + SGs/NACLs must allow
- Same region: SG can reference the **peer's SG** (even cross-account)
- **No edge-to-edge**: can't use the peer's IGW, NAT or VPN
- Many VPCs → mesh explodes (n(n−1)/2 links) → Transit Gateway

| Trigger | Answer |
|---|---|
| Connect two VPCs, cheapest, simplest | **Peering** |
| Dozens of VPCs, hub-and-spoke, transitive | **Transit Gateway** |
| Peered but can't connect | Missing route on **one side**, or SG/NACL |
| Use the other VPC's NAT/IGW | **Not possible** → own NAT, or central egress VPC behind TGW |
| Rule allows the peer's Elastic IP, still blocked | Peering uses **private** IPs |

---

## 9. VPC Endpoints: gateway vs interface, endpoint policies

| | Gateway endpoint | Interface endpoint |
|---|---|---|
| Services | **S3 and DynamoDB only** | Most services (incl. S3, DynamoDB) |
| What it is | **Route table target** (prefix list) | **ENI with private IP** (PrivateLink) |
| Cost | **Free** | Per hour + per GB |
| Security group | No | **Yes** (allow 443) |
| From on-prem / peered VPC / TGW | **No** | **Yes** |
| Region | Same region only | Same region only |

**Remember**
- Saves **NAT gateway per-GB charges**
- Private DNS on → normal service name resolves to the endpoint's private IP (on-prem: use endpoint DNS name or Route 53 Resolver)
- **Endpoint policy** = bouncer at the door: limits *what* can be reached through it (e.g. only org buckets via `aws:ResourceOrgID`). Default allows all; **grants nothing**, only narrows IAM
- **Bucket policy** the other way: explicit **Deny unless `aws:SourceVpce` / `aws:SourceVpc`**
- Endpoint policy = what can **leave**; bucket policy = who can **come in**
- No-NAT service endpoints: SSM → ssm, ssmmessages, ec2messages · ECR → ecr.api + ecr.dkr **+ S3 gateway** · SQS → sqs · logs → logs

| Trigger | Answer |
|---|---|
| High NAT charges for S3/DynamoDB, most cost-effective | **Gateway endpoint** |
| On-prem over DX/VPN needs private S3 | **S3 interface endpoint** |
| Stop copying data to buckets outside the company | **Endpoint policy** |
| Bucket reachable only from this VPC | Bucket policy + `aws:SourceVpce` |
| Private subnet, no NAT, SSM/SQS/ECR calls fail | Interface endpoints for those services |

**Trap:** `aws:SourceIp` doesn't work through an endpoint (traffic has private IPs). SGs can't tell one bucket from another.

---

## 10. PrivateLink and endpoint services

**Remember**
- Exposes **one service**, not the network; no peering, no route tables; **overlapping CIDRs OK**
- Provider: service behind an **NLB** → **endpoint service**. Consumer: **interface endpoint** (ENI)
- **One-way**: consumer → provider only
- Why NLB: PrivateLink is layer 4. Need ALB features → ALB as the NLB's target
- Access control: **allowed principals** + ⭐ **acceptance required** (requests stay *pending* until approved)
- Scales to thousands of consumer VPCs → SaaS pattern
- Private DNS name (api.partner.com): provider proves ownership with a **TXT record**
- Interface endpoints (topic 9) **are** PrivateLink; gateway endpoints are **not**

| Trigger | Answer |
|---|---|
| Expose one service to many accounts/customers privately, SaaS, overlapping CIDRs | **PrivateLink + NLB** |
| Approve each consumer before it connects | **Acceptance required** |
| Consumer must not see the rest of the VPC | PrivateLink (not peering) |
| Full two-way network access | Peering or Transit Gateway |

---

## 11. VPC Flow Logs with Athena

**Remember**
- **Metadata only**: src/dst IP, ports, protocol, bytes, **ACCEPT/REJECT**. Never payload
- Scope: **VPC, subnet or ENI** (covers NAT gateway, RDS, LBs via their ENIs)
- Captures traffic **inside** the VPC too
- Destinations: **S3** (+ Athena, cheapest ad hoc SQL) · **CloudWatch Logs** (metric filter + alarm) · **Kinesis Data Firehose** (SIEM/OpenSearch)
- Not real-time (batches every few minutes); **can't edit** a flow log → create new, delete old
- Custom format: vpc-id, subnet-id, instance-id, tcp-flags, flow-direction, **pkt-srcaddr/pkt-dstaddr** (real IPs behind NAT)
- **Not captured**: Amazon DNS queries, 169.254.169.254, DHCP, Time Sync

| Trigger | Answer |
|---|---|
| Ad hoc SQL over months, lowest cost, serverless | Flow Logs → **S3 + Athena** |
| Alert within minutes on rejected connections | → **CloudWatch Logs** + metric filter + alarm + SNS |
| Inbound ACCEPT, outbound REJECT | **NACL** (stateless) |
| Need DNS query logs | **Route 53 Resolver query logging** |
| Need packet contents | **Traffic Mirroring** |

---

## 12. Site-to-Site VPN, VGW and CGW

**Remember**
- On-prem ↔ VPC over the **internet**, **IPsec** encrypted
- **VGW** = AWS end, attaches to the **VPC**. **CGW** = AWS *resource describing your router* (public IP + BGP **ASN**)
- Router behind NAT → NAT device's public IP + **NAT-T (UDP 4500)**
- **2 tunnels** per connection (different AZs, AWS side)
- Minutes to set up; ~**1.25 Gbps per tunnel**, no guaranteed latency
- Tunnels up ≠ routed: add routes or enable **route propagation** (BGP)
- End on a **TGW** instead of VGW for many VPCs; **Accelerated VPN** (Global Accelerator) = **TGW only**

| Trigger | Answer |
|---|---|
| Connect on-prem within a day, encrypted, low cost | **Site-to-Site VPN** |
| Tunnels up, no traffic | Missing route / **route propagation** |
| Router behind NAT | NAT public IP + **NAT-T** |
| Cheapest backup for Direct Connect | **Site-to-Site VPN** |

---

## 13. VPN CloudHub and Client VPN

**Remember**
- **CloudHub**: several offices, each with a S2S VPN to the **same VGW**, **BGP with different ASNs** → offices talk to each other (hub and spoke over internet)
- **Site-to-Site** = a whole office. **Client VPN** = **individual people** (laptops)
- Client VPN: **OpenVPN**-based, AWS-managed endpoint; **target network association** (subnets); **client CIDR must not overlap** the VPC
- Auth: **Active Directory**, **SAML** (Okta), or **mutual certificates**; then **authorization rules** per group
- **Split tunnel** off by default (everything goes via AWS); turn on to send only AWS traffic through the VPN

| Trigger | Answer |
|---|---|
| Remote staff, laptops, work from home | **Client VPN** |
| Company SSO / Okta | Client VPN + **SAML** |
| Browsing slow, VPN data costs up | **Split tunnel** |
| Branch offices talk to each other cheaply | **VPN CloudHub** |

---

## 14. Direct Connect

**Remember**
- Dedicated private link at a **DX location**, not over the internet; consistent performance, **cheaper data out** at volume
- Lead time **> 1 month** → if needed this week, use VPN
- **VIFs**: **public VIF** → public services (S3, DynamoDB) · **private VIF** → one VPC via **VGW** · **transit VIF** → **TGW via DX Gateway**
- **DX Gateway**: one DX → VPCs in **many regions/accounts**; no overlapping CIDRs; VPCs **can't talk to each other** through it
- **Dedicated**: 1/10/100/400 Gbps port. **Hosted**: via partner, 50 Mbps – 10 Gbps, change on demand
- **Not encrypted by default** (but private):
  - **VPN over DX**: IPsec, simplest, any connection, ~1.25 Gbps/tunnel
  - **MACsec**: layer 2, dedicated **10/100 Gbps**, near-zero overhead
- Resiliency: **high** = 1 connection at each of **2 locations**; **maximum** = 2 connections on separate devices at each of 2 locations (4); cheapest backup = **VPN**

| Trigger | Answer |
|---|---|
| Consistent bandwidth, large volumes, lower transfer cost | **Direct Connect** |
| One DX, VPCs in several regions | **DX Gateway** |
| Encrypt, minimal performance hit, dedicated 10/100G | **MACsec** |
| Encrypt, simplest | **VPN over DX** |
| Maximum resiliency | 2 connections × 2 locations |
| S3 public endpoints over DX | **Public VIF** |

---

## 15. Transit Gateway and sharing with RAM

**Remember**
- **Regional hub-and-spoke** router, thousands of VPCs + on-prem, **transitive routing**
- **Attachments**: VPC attachment (ENI in a subnet), **VPN attachment**, DX via **DX Gateway + transit VIF**, **TGW peering** (cross-region, **static routes only**)
- With a TGW there's **no VGW**: VPN goes CGW → TGW directly
- **TGW route tables** = segmentation ("dev and prod both reach shared services, not each other")
- **No overlapping CIDRs** between attached VPCs; supports **IP multicast**
- **ECMP** (TGW only, needs **BGP**): all tunnels active → 1 connection ≈ 2.5 Gbps, 2 ≈ 5, 3 ≈ 7.5. On a VGW only one tunnel carries traffic (~1.25)
- Share across accounts with **AWS RAM** (not KMS!)
- Cost: per **attachment-hour + per GB**

| Trigger | Answer |
|---|---|
| Dozens/hundreds of VPCs, transitive, simplify | **Transit Gateway** |
| VPN throughput > 1.25 Gbps | **TGW + ECMP + more VPN connections** |
| Isolate dev from prod, both reach shared | **TGW route tables** |
| Share the TGW with other accounts | **RAM** |
| VPCs in different regions | **TGW peering** |
| Same region + same Organization, cheapest | **Not TGW** → VPC sharing (topic 16) |

---

## 16. VPC sharing with RAM

**Remember**
- Owner account shares **subnets** (not the whole VPC) via **RAM** within the **same Organization**, same region
- **Owner** manages VPC, subnets, RTs, NACLs, gateways. **Participants** only launch their own resources (EC2, RDS, Lambda, Fargate), can't change networking
- Each account owns and **pays for its own resources**; SGs belong to their creator
- **No extra cost**: local routing, same-AZ traffic free; no peering/TGW needed; saves CIDR space

| Trigger | Answer |
|---|---|
| Centrally managed network, many accounts, same org, least overhead, without peering | **VPC sharing** |
| Same region, same org, **cheapest** | **VPC sharing** (TGW charges per attachment + GB) |
| Each team needs own VPC/routing, on-prem, multi-region, isolate dev/prod | **Transit Gateway** |

---

## 17. Route 53 Resolver endpoints (hybrid DNS)

**Remember**
- Direction is seen **from the VPC**:
  - **Inbound** = on-prem resolves **AWS** names (private hosted zones) → on-prem DNS forwards to the endpoint's **ENI IPs**
  - **Outbound** = VPC resolves **on-prem** names → needs **forwarding rules** (e.g. `corp.example.com → on-prem DNS IPs`)
- **DNS only**; data still needs VPN or DX
- HA: endpoint IPs in **at least 2 AZs**
- Forwarding rules shareable via **RAM**

| Trigger | Answer |
|---|---|
| On-prem servers must resolve private hosted zone names | **Inbound** endpoint |
| EC2 must resolve corp.local names | **Outbound** endpoint + forwarding rule |
| Outbound endpoint created, still no resolution | Missing **forwarding rule** |

---

## 18. Traffic Mirroring

**Remember**
- Copies **real packets incl. payload** from an **ENI**; original traffic untouched
- **Source** = ENI · **Target** = ENI, **NLB** or **GWLB endpoint** · **Filter** = what to copy (e.g. TCP 443)
- Uses: IDS/IPS (e.g. Suricata behind an NLB), threat detection, deep troubleshooting

| Trigger | Answer |
|---|---|
| Inspect packet contents, capture actual traffic | **Traffic Mirroring** |
| Only who-talked-to-whom, ACCEPT/REJECT | Flow Logs |

---

## 19. IPv6 and egress-only Internet Gateway

**Remember**
- **All IPv6 addresses are public** → no NAT for IPv6
- **Egress-only IGW** = IPv6 version of NAT: outbound only, **stateful**, IPv6 only
- Private RT: `::/0 → eigw` (IPv6) and `0.0.0.0/0 → nat` (IPv4)
- **Dual-stack**: IPv4 always present, can't be turned off; VPC gets a **/56**, subnets **/64**

| Trigger | Answer |
|---|---|
| IPv6 instances must reach internet, not be reachable | **Egress-only IGW** |
| Can't launch in a dual-stack subnet | Out of **IPv4** addresses → add an IPv4 CIDR |

---

## 20. Networking costs

| Free | Cheap | Expensive |
|---|---|---|
| Data **into** AWS | **Cross-AZ** (~$0.01/GB each way) | Data **out to internet** |
| Same AZ over **private** IP | | **Cross-region** |
| Gateway endpoints | | **NAT gateway** per-GB processing |

**Remember**
- Always use **private IPs**; public/Elastic IP traffic costs more even inside AWS
- Save with: **gateway endpoint** (S3/DynamoDB) · keep chatty services **same AZ** (vs HA) · **CloudFront** for user downloads · **Direct Connect** for large hybrid transfer

| Trigger | Answer |
|---|---|
| Reduce NAT costs for S3 access | **Gateway endpoint** |
| Cut data-out cost to global users | **CloudFront** |
| Large steady on-prem transfer, lower cost | **Direct Connect** |

---

## 21. Network Firewall and Gateway Load Balancer

**Remember**
- **AWS Network Firewall**: managed, whole VPC, **layers 3–7**, filters by **domain name**, **IPS** with Suricata-compatible rules; lives in its own **firewall subnet**, RTs point at its endpoints; many VPCs → central **inspection VPC** behind a TGW
- **Gateway Load Balancer**: puts **third-party appliances** (Palo Alto, Fortinet) inline and scales them; layer 3, **GENEVE 6081**; reached through **GWLB endpoints** in route tables
- SGs and NACLs **can't** filter by domain or inspect payloads

| Trigger | Answer |
|---|---|
| Managed, least overhead, filter outbound by domain, IPS | **Network Firewall** |
| Third-party firewall appliances, GENEVE | **Gateway Load Balancer** |

---

## Which service? The final decision table

| Need | Pick |
|---|---|
| Two VPCs, cheap, simple | VPC peering |
| Many VPCs, transitive, segmentation | Transit Gateway (+ route tables) |
| Many accounts, one region, one org, cheapest | VPC sharing with RAM |
| One service to many consumers, overlapping CIDRs | PrivateLink (NLB) |
| Private S3/DynamoDB from inside the VPC | Gateway endpoint (free) |
| Private AWS service from on-prem/other VPC | Interface endpoint |
| On-prem fast, cheap, encrypted | Site-to-Site VPN |
| On-prem consistent, high bandwidth | Direct Connect (+ VPN backup) |
| One DX to many regions | DX Gateway |
| Individual remote users | Client VPN |
| Offices talking to each other | VPN CloudHub |
| Admin shell, no inbound ports | Session Manager |
| SSH to private, no agent, no bastion | EC2 Instance Connect Endpoint |
| Private IPv4 outbound | NAT gateway (one per AZ) |
| Private IPv6 outbound | Egress-only IGW |
| Block a specific IP | NACL deny |
| Tier-to-tier with changing IPs | SG referencing SG |
| Why can't A reach B? | Reachability Analyzer |
| Traffic history / SQL | Flow Logs → S3 + Athena |
| Packet payload | Traffic Mirroring |
| Hybrid DNS | Route 53 Resolver endpoints |
| Domain filtering / IPS, managed | Network Firewall |
| Third-party appliances | Gateway Load Balancer |

## Commonly confused pairs

- **Bastion vs NAT**: bastion = admins **in**; NAT = instances **out**
- **SG vs NACL**: stateful/allow-only/instance vs stateless/allow+deny/subnet
- **Gateway vs interface endpoint**: route table, free, S3+DDB, VPC-only vs ENI, paid, many services, reachable from on-prem
- **Endpoint policy vs bucket policy**: what leaves through the door vs who may come in
- **PrivateLink vs peering**: one service, one-way, overlap OK vs whole network, two-way, no overlap
- **Peering vs TGW**: non-transitive, free-ish vs transitive, per-attachment cost
- **TGW vs VPC sharing**: separate VPCs with routing vs one shared VPC, no extra cost
- **VGW vs TGW for VPN**: one active tunnel (~1.25 Gbps) vs ECMP across all tunnels
- **Site-to-Site vs Client VPN vs CloudHub**: office ↔ VPC · person ↔ VPC · office ↔ office
- **DX high vs maximum resiliency**: 1 per location × 2 vs 2 per location × 2 (locations, not regions)
- **VPN over DX vs MACsec**: simplest, 1.25 Gbps/tunnel vs layer 2, dedicated 10/100 Gbps, fast
- **Reachability Analyzer vs Flow Logs vs Traffic Mirroring**: could it? · did it? · what was inside?
- **Resolver inbound vs outbound**: on-prem asks AWS vs AWS asks on-prem
- **NAT gateway vs egress-only IGW**: IPv4 vs IPv6
- **Network Firewall vs GWLB**: AWS-managed vs third-party appliances
- **RAM vs KMS**: RAM shares resources (TGW, subnets, resolver rules); KMS shares keys
