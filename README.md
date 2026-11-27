![Banner](images/banner.png)

# Centralized Hub & Spoke Architecture on AWS

![AWS](https://img.shields.io/badge/AWS-Hub%20%26%20Spoke-FF9900?logo=amazonaws&logoColor=white)
![Network Firewall](https://img.shields.io/badge/AWS-Network%20Firewall-DD344C?logo=amazonaws&logoColor=white)
![Transit Gateway](https://img.shields.io/badge/AWS-Transit%20Gateway-8C4FFF?logo=amazonaws&logoColor=white)
![Network Load Balancer](https://img.shields.io/badge/AWS-Network%20Load%20Balancer-8C4FFF?logo=amazonaws&logoColor=white)
![CloudFront %2B WAF](https://img.shields.io/badge/Edge-CloudFront%20%2B%20WAF-527FFF?logo=amazonaws&logoColor=white)
![RDS](https://img.shields.io/badge/Amazon%20RDS-Multi--AZ-2E27AD?logo=amazonrds&logoColor=white)

A hub-and-spoke network architecture for the **ShopNow** e-commerce platform: every byte of internet traffic, inbound and outbound, is inspected by **AWS Network Firewall** in a central **Hub VPC**, while the application tier (**Auto Scaling Group** of EC2 instances) and the **Multi-AZ RDS** database live in a **fully private Spoke VPC** reachable only through **AWS Transit Gateway**. An **internal Network Load Balancer** with **static private IP addresses** fronts the Auto Scaling Group inside the Spoke VPC, so the load balancers in the Hub always reach the current instances, including new ones launched by scale-out events. The edge is fronted by **Amazon CloudFront** protected by **AWS WAF**.

> Built and documented by **Marwan Hassan** as a hands-on AWS networking project (Task 8: Centralized Ingress, Egress & Inspection). The full assignment brief is preserved in [`docs/`](docs/).

---

## Table of Contents

- [Scenario](#scenario)
- [Architecture](#architecture)
- [Traffic Flows](#traffic-flows)
- [Network Design](#network-design)
- [Components](#components)
- [Network Firewall Policy](#network-firewall-policy)
- [Routing Design](#routing-design)
- [Security Groups](#security-groups)
- [Implementation Guide](#implementation-guide)
- [Monitoring with CloudWatch](#monitoring-with-cloudwatch)
- [Testing and Verification](#testing-and-verification)
- [How the NLB Solves the ASG / IP Target Group Limitation](#how-the-nlb-solves-the-asg--ip-target-group-limitation)
- [Repository Structure](#repository-structure)
- [Cost and Cleanup](#cost-and-cleanup)
- [Open Items](#open-items)
- [References](#references)

---

## Scenario

ShopNow serves two types of clients:

- **Web users** who access the website and REST API over HTTPS.
- **Business partners** who send TCP-based API calls and payment callbacks and require **static public IP addresses** to whitelist on their side.

Design goals:

1. Centralize all internet-facing components and security controls in the Hub VPC.
2. Keep application servers and the database in an isolated, fully private Spoke VPC.
3. Inspect all internet ingress and egress with AWS Network Firewall.
4. Publish the web app at Layer 7 with an Application Load Balancer.
5. Publish the partner API at Layer 4 with a Network Load Balancer using static Elastic IPs.
6. Run a highly available, auto-scaling application tier with a Multi-AZ database.
7. Allow administration only through a Bastion Host, and outbound internet only through a NAT Gateway, both inspected by the firewall.

Services intentionally **not** used: Amazon S3, AWS CloudFormation, Amazon EventBridge, AWS Systems Manager, Amazon SNS, AWS Lambda. Every resource is created manually and all logs go to CloudWatch Logs.

---

## Architecture

![Architecture Diagram](images/architecture-diagram.jpg)


| Layer | Component | Location | Purpose |
|---|---|---|---|
| Edge | Amazon CloudFront | Global | Distribution entry point for web users |
| Edge | AWS WAF + Shield | Edge | L7 filtering and DDoS protection in front of the platform |
| Hub | Internet Gateway | Main-VPC | Internet entry/exit point (hub only) |
| Hub | AWS Network Firewall | Firewall Subnet | Inspects all traffic entering/leaving through the IGW |
| Hub | Application Load Balancer | ALB-1a / ALB-1b | HTTPS traffic for web users, path-based routing |
| Hub | Network Load Balancer (internet-facing) | ALB-1a / ALB-1b | TCP 8443 for partners, one static Elastic IP per AZ |
| Spoke | Network Load Balancer (internal) | Spoke-App subnets | Static private IPs fronting the ASG; the fixed targets for the Hub load balancers |
| Hub | NAT Gateway | NAT Subnet | Controlled outbound internet for the Spoke VPC |
| Hub | Bastion Host | Bastion Subnet | Only administrative SSH entry point, with Elastic IP |
| Regional | AWS Transit Gateway | Region | Connects Hub and Spoke, Appliance Mode enabled |
| Spoke | Auto Scaling Group (EC2) | App subnets | Application servers, private IPs only, 2 AZs |
| Spoke | Amazon RDS (Multi-AZ) | RDS subnets | Database, encrypted, public access disabled |
| Regional | Amazon CloudWatch | Region | Logs, metrics, alarms, one dashboard |
| Org | AWS Firewall Manager | Organization | Central policy enforcement (instructor-provided) |

---

## Traffic Flows

**Inbound - web user:**
User → CloudFront → WAF → Internet Gateway → Network Firewall → ALB → Transit Gateway → NLB → EC2 (ASG)

The ALB's target group points at the internal NLB's two static private IPs (one per AZ). The NLB's target groups use the Instance target type with the ASG attached, so instances launched or terminated by the ASG are registered and deregistered automatically - the ALB always sees the current fleet.

**Inbound - partner:**
Partner (approved IP) → Internet Gateway → Network Firewall → NLB (static Elastic IPs) → Transit Gateway → internal NLB → EC2 (ASG, TCP 8443)

**Inbound - administrator:**
Admin (approved IP) → Internet Gateway → Network Firewall → Bastion Host → Transit Gateway → EC2 (SSH)

**Outbound - updates from the Spoke:**
EC2 → Transit Gateway → NAT Gateway → Network Firewall → Internet Gateway → Internet

Return traffic follows the reverse path through the **same firewall endpoint** (symmetric routing), enforced by the route tables below and by Transit Gateway Appliance Mode.

---

## Network Design

### Hub VPC - `Main-VPC` `10.0.0.0/16`

| Subnet | CIDR | AZ | Exposure |
|---|---|---|---|
| Hub-TGW-1a | 10.0.1.0/28 | AZ-a | TGW attachment |
| Hub-TGW-1b | 10.0.2.0/28 | AZ-b | TGW attachment |
| NAT Subnet | 10.0.3.0/28 | AZ-a | Public (NAT Gateway) |
| Firewall Subnet | 10.0.4.0/28 | AZ-a | Network Firewall endpoint |
| ALB-1a | 10.0.10.0/24 | AZ-a | Public, hosts ALB + NLB nodes |
| ALB-1b | 10.0.11.0/24 | AZ-b | Public, hosts ALB + NLB nodes |
| Bastion Subnet | 10.0.12.0/28 | AZ-b | Public (Bastion + Elastic IP) |

### Spoke VPC - `Spoke-VPC` `10.1.0.0/16`

| Subnet | CIDR | AZ | Exposure |
|---|---|---|---|
| Spoke-App1-Subnet-1a | 10.1.1.0/24 | AZ-a | Private, ASG instances |
| Spoke-App2-Subnet-1b | 10.1.2.0/24 | AZ-b | Private, ASG instances |
| Spoke-RDS-Subnet-1a | 10.1.3.0/24 | AZ-a | Private, RDS |
| Spoke-RDS-Subnet-1b | 10.1.4.0/24 | AZ-b | Private, RDS |
| Spoke-TGW-AZ-1a | 10.1.5.0/28 | AZ-a | TGW attachment |
| Spoke-TGW-AZ-1b | 10.1.6.0/28 | AZ-b | TGW attachment |

The internal NLB nodes live in the two Spoke application subnets, with **one static private IP address per AZ** that never changes for the lifetime of the load balancer.

**The Spoke VPC is fully private:** no Internet Gateway, no NAT Gateway, no public IP addresses, and no route in any Spoke route table points to an IGW.

---

## Components

### Edge: CloudFront + WAF

The platform is fronted by an **Amazon CloudFront** distribution protected by **AWS WAF** (and Shield), as shown in the architecture diagram. CloudFront terminates the user-facing endpoint; AWS WAF filters Layer 7 attacks before traffic reaches the hub. Detailed distribution and Web ACL configuration: see [Open Items](#open-items).

### Bastion Host

| Item | Value |
|---|---|
| VPC / Subnet | Main-VPC / Bastion Subnet |
| OS | Amazon Linux 2023 |
| Instance type | t3.micro |
| Public IP | Elastic IP |
| Security Group | Bastion-SG: SSH from the approved admin IP only |

The bastion is the only administrative entry point and can reach the private EC2 instances in the Spoke VPC over SSH through the Transit Gateway.

### Application Tier - Auto Scaling Group

| Item | Value |
|---|---|
| VPC / Subnets | Spoke-VPC / Spoke-App1-Subnet-1a + Spoke-App2-Subnet-1b |
| Launch Template | Amazon Linux 2023, t3.micro, private IP only |
| Min / Desired / Max | 2 / 2 / 4 |
| Scaling policy | Target tracking, average CPU 50%, driven by a CloudWatch alarm |

User Data installs and starts a web server (Nginx) that:

- Listens on **TCP 80** and serves a page showing the instance hostname and Availability Zone.
- Serves a JSON response on the path **`/api`** (path-based routing target).
- Listens on **TCP 8443** to simulate the partner API.

Package installation in User Data succeeds only through the NAT Gateway and the Network Firewall, which doubles as a validation of the outbound path.

### Database - Amazon RDS

| Item | Value |
|---|---|
| Engine | MySQL (or PostgreSQL) |
| Deployment | Multi-AZ |
| Subnets | Spoke-RDS-Subnet-1a / 1b via a DB Subnet Group |
| Public access | Disabled |
| Encryption | Enabled |
| Security Group | RDS-SG: inbound 3306 (or 5432) from App-SG only |

RDS is not reachable from the internet, from the Bastion Host, or from the load balancers.

### Load Balancers

Three load balancers, three distinct roles. The Network Load Balancer is the key piece: it is the only load balancer that provides **static IP addresses**, and in this design it is what lets the ALB reach a constantly changing Auto Scaling fleet.

**Network Load Balancer (internal, Spoke VPC) - the static-IP anchor in front of the ASG**

| Item | Value |
|---|---|
| Scheme | Internal |
| Subnets | Spoke-App1-Subnet-1a and Spoke-App2-Subnet-1b |
| IP addresses | One static private IP per AZ, fixed for the lifetime of the load balancer |
| Listeners | TCP 80 (web) and TCP 8443 (partner API) |
| Target Groups | **Instance target type**, the ASG is attached, registration and deregistration are automatic |
| Cross-Zone Load Balancing | Enabled |

**Application Load Balancer (internet-facing, Hub VPC)**

| Item | Value |
|---|---|
| Subnets | ALB-1a and ALB-1b |
| Listener | HTTPS 443 (ACM certificate, or HTTP 80 for lab simplicity) |
| Target Group | **IP target type**, TCP 80, targets = the two static private IPs of the internal NLB (across the Transit Gateway) |
| Routing | Path-based: `/` and `/api` |
| Security Group | ALB-SG |

**Network Load Balancer (internet-facing, Hub VPC) - partner API**

| Item | Value |
|---|---|
| Subnets | ALB-1a and ALB-1b |
| Elastic IPs | One per subnet: the static public IPs partners whitelist |
| Listener | TCP 8443 |
| Target Group | **IP target type**, TCP 8443, targets = the static private IPs of the internal NLB (across the Transit Gateway) |
| Cross-Zone Load Balancing | Enabled |
| Security Group | NLB-SG (different from ALB-SG) |

Why the chain is ALB / partner-NLB → internal NLB → ASG:

- The Hub load balancers and the ASG instances live in different VPCs across the Transit Gateway, so their target groups **must** use the IP target type, not Instance target type.
- An Auto Scaling Group **cannot** register instances in an IP-type target group automatically, so pointing the ALB directly at instance IPs would mean re-registering targets by hand after every scale-out.
- The internal NLB solves both sides at once: it presents **static IPs** the Hub load balancers can target once, while its own Instance-type target groups track the ASG automatically.

---

## Network Firewall Policy

The Network Firewall endpoint is deployed in the **Firewall Subnet (10.0.4.0/28)**. The firewall policy uses **strict rule order** with default actions **Drop established** and **Alert established**. Alert and Flow logs are sent to CloudWatch Logs.

### Stateful rule groups

| # | Direction | Source | Destination | Protocol / Port | Action |
|---|---|---|---|---|---|
| 1 | Inbound | Any | ALB-1a / ALB-1b subnets | TCP 443 | Allow |
| 2 | Inbound | Approved partner IPs | ALB-1a / ALB-1b subnets (NLB) | TCP 8443 | Allow |
| 3 | Inbound | Approved admin IP | Bastion Subnet | TCP 22 | Allow |
| 4 | Inbound | Any | Any other destination | Any | Deny + Alert |
| 5 | Outbound | Spoke-VPC (10.1.0.0/16) | Approved domains (e.g. `.amazonaws.com`, OS package repos) | HTTP / HTTPS | Allow |
| 6 | Outbound | Spoke-VPC (10.1.0.0/16) | All other domains | HTTP / HTTPS | Deny + Alert |

Key properties:

- Rules are **stateful**: return traffic of allowed connections is automatically permitted.
- **Strict ordering** matters: the Allow rules must evaluate before the Deny rules.
- Because outbound traffic is translated by the NAT Gateway, the firewall sees the NAT Gateway address as the source for internet-bound traffic. The outbound rules are built accordingly, and domain-based rules are recommended.

---

## Routing Design

### Transit Gateway

- Default route table association and propagation **disabled**.
- One attachment per VPC: Main-VPC via Hub-TGW-1a/1b, Spoke-VPC via Spoke-TGW-AZ-1a/1b.
- **Appliance Mode enabled on the Hub attachment**, so return traffic is kept in the same Availability Zone as forward traffic (required for the stateful firewall).

| TGW Route Table | Associated with | Destination | Target |
|---|---|---|---|
| Spoke-RT | Spoke attachment | 0.0.0.0/0 | Hub attachment |
| Spoke-RT | Spoke attachment | 10.0.0.0/16 | Hub attachment (propagated) |
| Hub-RT | Hub attachment | 10.1.0.0/16 | Spoke attachment (propagated) |

All Spoke traffic, including internet-bound traffic, is sent to the Hub VPC. The Spoke VPC is reachable only from the Hub VPC.

### Hub VPC route tables

| Route Table | Associated Subnets | Destination | Target |
|---|---|---|---|
| IGW Edge RT | Internet Gateway (edge association) | 10.0.10.0/24, 10.0.11.0/24 (ALB/NLB) | Firewall endpoint |
| IGW Edge RT | Internet Gateway (edge association) | 10.0.12.0/28 (Bastion) | Firewall endpoint |
| IGW Edge RT | Internet Gateway (edge association) | 10.0.3.0/28 (NAT) | Firewall endpoint |
| Firewall RT | Firewall Subnet | 0.0.0.0/0 | Internet Gateway |
| ALB RT | ALB-1a, ALB-1b | 0.0.0.0/0 | Firewall endpoint |
| ALB RT | ALB-1a, ALB-1b | 10.1.0.0/16 | Transit Gateway |
| Bastion RT | Bastion Subnet | 0.0.0.0/0 | Firewall endpoint |
| Bastion RT | Bastion Subnet | 10.1.0.0/16 | Transit Gateway |
| NAT RT | NAT Subnet | 0.0.0.0/0 | Firewall endpoint |
| NAT RT | NAT Subnet | 10.1.0.0/16 | Transit Gateway |
| Hub-TGW RT | Hub-TGW-1a, Hub-TGW-1b | 0.0.0.0/0 | NAT Gateway |

The internet-facing subnets (ALB, Bastion, NAT) never route directly to the IGW: their default route always points to the firewall endpoint, and the IGW edge route table steers inbound packets to the firewall before they reach any subnet.

### Spoke VPC route tables

| Route Table | Associated Subnets | Destination | Target |
|---|---|---|---|
| App RT | Spoke-App1-Subnet-1a, Spoke-App2-Subnet-1b | 0.0.0.0/0 | Transit Gateway |
| TGW RT | Spoke-TGW-AZ-1a, Spoke-TGW-AZ-1b | Local only | - |
| RDS RT | Spoke-RDS-Subnet-1a, Spoke-RDS-Subnet-1b | Local only | - |

---

## Security Groups

Least-privilege rules. Security Groups cannot reference other Security Groups across a Transit Gateway, so cross-VPC rules use CIDR ranges.

| Security Group | Direction | Protocol / Port | Source / Destination |
|---|---|---|---|
| ALB-SG | Inbound | TCP 443 | 0.0.0.0/0 |
| ALB-SG | Outbound | TCP 80 | 10.1.0.0/16 |
| NLB-SG | Inbound | TCP 8443 | Approved partner IPs |
| NLB-SG | Outbound | TCP 8443 | 10.1.0.0/16 |
| Bastion-SG | Inbound | TCP 22 | Approved admin IP only |
| Bastion-SG | Outbound | TCP 22 | 10.1.0.0/16 |
| App-SG | Inbound | TCP 80 | 10.0.10.0/24, 10.0.11.0/24 (LB subnets) |
| App-SG | Inbound | TCP 8443 | 10.0.10.0/24, 10.0.11.0/24 (LB subnets) |
| App-SG | Inbound | TCP 22 | 10.0.12.0/28 (Bastion Subnet) |
| App-SG | Outbound | TCP 3306 (or 5432) | RDS-SG |
| App-SG | Outbound | TCP 80 / 443 | 0.0.0.0/0 (controlled by the Network Firewall) |
| RDS-SG | Inbound | TCP 3306 (or 5432) | App-SG only |

The internal NLB preserves the client IP address toward its instance targets, so the ASG instances still see the Hub load balancer node IPs (10.0.10.0/24 and 10.0.11.0/24) as the source, which is what the App-SG inbound rules allow. If a security group is attached to the internal NLB itself, allow TCP 80 and 8443 from those same Hub LB subnets.

Security Groups must not unintentionally block traffic the Network Firewall is expected to allow, including load balancer health checks.

---

## Implementation Guide

High-level build order, condensed from the lab brief in [`docs/`](docs/):

1. **Network**: create Main-VPC and Spoke-VPC in one Region across two AZs, with the subnets from [Network Design](#network-design).
2. **Internet Gateway**: create and attach to Main-VPC only.
3. **Transit Gateway**: create the TGW, disable default association/propagation, attach both VPCs, enable Appliance Mode on the hub attachment, and build the Spoke-RT / Hub-RT route tables.
4. **Network Firewall**: create the firewall in the Firewall Subnet, the strict-order policy, and the stateful rule groups; enable Alert and Flow logging to CloudWatch Logs.
5. **NAT Gateway + Elastic IPs**: NAT Gateway in the NAT Subnet; Elastic IPs for the Bastion and the NLB.
6. **Bastion Host**: AL2023 t3.micro with an Elastic IP, SSH restricted to the admin IP.
7. **Application tier**: Launch Template (AL2023, t3.micro, private IP, User Data web server) and ASG (2/2/4, CPU 50% target tracking) across the two app subnets, attached to the internal NLB target groups so instance registration is automatic.
8. **Database**: Multi-AZ RDS in the RDS subnets, encrypted, public access disabled.
9. **Load balancers**: create the internal NLB first (Spoke app subnets, static private IPs, listeners TCP 80 and 8443, Instance-type target groups with the ASG attached). Then the internet-facing ALB (443, path-based `/` and `/api`) and the internet-facing NLB (TCP 8443, one Elastic IP per AZ, cross-zone enabled), both with IP-type target groups pointing at the internal NLB's static private IPs. Verify all targets are Healthy.
10. **Route tables**: wire every route table from [Routing Design](#routing-design), including the IGW edge association, so all paths traverse the firewall symmetrically.
11. **Security groups**: apply the matrix from [Security Groups](#security-groups).
12. **Monitoring**: CloudWatch Logs, VPC Flow Logs on both VPCs, the ASG CPU alarm, and one dashboard.
13. **Firewall Manager**: review the instructor-provided policies and confirm the account reports compliant.
14. **Test**: run the verification suite below.

---

## Monitoring with CloudWatch

No S3 bucket is used; everything stays in CloudWatch:

- Network Firewall **Alert logs** and **Flow logs** to CloudWatch Logs.
- **VPC Flow Logs** on Main-VPC and Spoke-VPC to CloudWatch Logs.
- ALB and both NLBs' metrics: request count, healthy host count, active flow count, processed bytes. The internal NLB's healthy host count is the quickest signal that ASG instances are registered and serving.
- A CloudWatch **alarm on ASG average CPU** that triggers the scale-out policy.
- One **dashboard** showing: firewall dropped/passed packets, ALB request count and target response time, NLB active flow count and healthy hosts, ASG CPU and instance count, RDS CPU and database connections.

---

## Testing and Verification

| # | Test | Expected result | Status |
|---|---|---|---|
| 1 | Open the ALB DNS name; refresh; open `/api` | Page shows instance hostname; responses alternate between AZ-a and AZ-b; `/api` returns the JSON response | To complete: attach evidence |
| 2 | Connect to NLB on TCP 8443 from an approved partner IP, then from any other IP | Approved IP succeeds; any other IP is blocked; NLB has static Elastic IPs in both AZs | To complete: attach evidence |
| 3 | SSH to the Bastion from the approved admin IP, then from another IP; then SSH Bastion → EC2 | Admin IP succeeds; other IP blocked; Bastion reaches the private instance | To complete: attach evidence |
| 4 | From a Spoke EC2 instance: package update; `curl` an approved domain; `curl` a non-approved domain | Update succeeds; approved domain succeeds; non-approved domain blocked; instances have no public IPs | To complete: attach evidence |
| 5 | Connect to the RDS endpoint from an app instance, then from the Bastion | App instance succeeds; Bastion blocked; RDS Multi-AZ with public access disabled | To complete: attach evidence |
| 6 | Stop one EC2 instance; generate CPU load | Target groups mark it Unhealthy and keep serving; the CloudWatch alarm fires and the ASG launches a new instance, which registers with the internal NLB automatically and starts serving through the ALB with no manual target registration | To complete: attach evidence |
| 7 | Review firewall policy, rule groups, and CloudWatch logs | Allowed traffic forwarded; blocked traffic denied and logged; ingress and egress pass through the firewall endpoint; return traffic follows the intended path | To complete: attach evidence |

### Evidence checklist (deliverables)

- [ ] Both VPCs and their subnets
- [ ] Internet Gateway, NAT Gateway and Elastic IP configuration
- [ ] Transit Gateway, VPC attachments (Appliance Mode) and TGW route tables
- [ ] All VPC route tables, including the IGW edge route table
- [ ] Network Firewall configuration, policy and stateful rule groups
- [ ] ALB configuration: listener, rules, target group health
- [ ] NLB configuration: public NLB Elastic IPs and listeners, internal NLB static IPs, target group health and ASG attachment
- [ ] Auto Scaling Group, Launch Template and scaling policy
- [ ] RDS configuration: Multi-AZ, encryption, public access disabled
- [ ] EC2 instances and security groups
- [ ] Firewall Manager policy and compliance status
- [ ] Successful and blocked tests (web, partner TCP, SSH, outbound, database)
- [ ] CloudWatch Logs showing firewall activity, and the dashboard
- [ ] CloudFront distribution and WAF Web ACL configuration

---

## How the NLB Solves the ASG / IP Target Group Limitation

An Auto Scaling Group **cannot automatically register instances in an IP-type target group**, and IP-type targets are mandatory for any load balancer whose targets live in another VPC across the Transit Gateway. Pointing the Hub load balancers directly at the ASG instance IPs would mean registering new IPs by hand after every scale-out, and the ALB would never see the new instances on its own.

The **internal NLB** is the piece that closes this gap:

- Each NLB node gets a **static private IP** that never changes for the lifetime of the load balancer. The ALB and the partner-facing NLB target those fixed IPs once, and never need an update when the fleet changes.
- The internal NLB's own target groups use the **Instance target type** with the ASG attached, so every instance the ASG launches or terminates is registered and deregistered automatically.
- Health checks run at the NLB, so only healthy instances receive traffic, and a failed instance stops receiving traffic in seconds.

The same static-IP property serves the partner API: the internet-facing NLB in the Hub binds one **Elastic IP per AZ**, the fixed public addresses partners whitelist.

In production this pattern can be extended with additional listeners and cross-zone load balancing, or replaced by placing the load balancers in the same VPC as the targets so Instance-type target groups can be used directly.

---

## Repository Structure

```
shopnow-hub-and-spoke/
├── README.md
├── docs/
│   └── task-8-centralized-ingress-egress-inspection.docx   # original lab brief
└── images/
    ├── banner.png
    ├── architecture-diagram.jpg                            # original session diagram
    └── architecture-diagram-redrawn.png                    # redrawn clean version
```

---

## Cost and Cleanup

AWS Network Firewall, Transit Gateway, NAT Gateway, NLB, ALB and RDS Multi-AZ **incur charges**. After the work is approved, release the Elastic IPs and delete all lab resources.

Do not expose SSH private keys, database passwords, or other credentials in screenshots.

---

## Open Items

Details that exist in the AWS account but are not captured in the source documents yet. To be filled from the live environment:

1. CloudFront distribution settings (origin, behaviors, TLS) and the WAF Web ACL rules.
2. The approved partner IP ranges and admin IP used in the firewall rules and security groups (publish redacted).
3. The exact approved outbound domain list in rule 5.
4. Console evidence for each deliverable in the checklist above, and the test results for Tests 1-7.
5. AWS Region and resource names/IDs used in the build (publish redacted where sensitive).

---

## References

- [AWS Network Firewall - Getting Started](https://docs.aws.amazon.com/network-firewall/latest/developerguide/getting-started.html)
- [AWS Network Firewall - Architecture](https://docs.aws.amazon.com/network-firewall/latest/developerguide/architectures.html)
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
