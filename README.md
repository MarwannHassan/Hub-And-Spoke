![Banner](images/banner.png)

# Centralized Hub & Spoke Architecture on AWS

![AWS](https://img.shields.io/badge/AWS-Hub%20%26%20Spoke-FF9900?logo=amazonaws&logoColor=white)
![Network Firewall](https://img.shields.io/badge/AWS-Network%20Firewall-DD344C?logo=amazonaws&logoColor=white)
![Transit Gateway](https://img.shields.io/badge/AWS-Transit%20Gateway-8C4FFF?logo=amazonaws&logoColor=white)
![Network Load Balancer](https://img.shields.io/badge/AWS-Network%20Load%20Balancer-8C4FFF?logo=amazonaws&logoColor=white)
![CloudFront + WAF](https://img.shields.io/badge/Edge-CloudFront%20%2B%20WAF-527FFF?logo=amazonaws&logoColor=white)
![RDS](https://img.shields.io/badge/Amazon%20RDS-Multi--AZ-2E27AD?logo=amazonrds&logoColor=white)

A centralized AWS Hub-and-Spoke network and application architecture for the **ShopNow e-commerce platform**.

The project focuses on centralized network connectivity, traffic inspection, and secure application delivery. A central **Hub VPC** hosts the network inspection and internet-facing components, while the application and database tiers run in a private **Spoke VPC** connected through **AWS Transit Gateway**.

The extended architecture combines:

- Amazon CloudFront and AWS WAF
- AWS Network Firewall
- AWS Transit Gateway
- Application Load Balancer (ALB)
- Internal Network Load Balancer (NLB)
- Amazon EC2 Auto Scaling Group
- Amazon RDS Multi-AZ
- NAT Gateway and Bastion Host
- Amazon CloudWatch

An internal Network Load Balancer provides stable private IP addresses in front of the application Auto Scaling Group. The Hub ALB targets these stable addresses, while the NLB uses an Instance-type target group associated with the Auto Scaling Group.

> Designed, implemented, and documented by **Marwan Hassan** as a hands-on AWS networking and cloud architecture project.

---

## Table of Contents

- [Project Scope and Status](#project-scope-and-status)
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
- [Documentation Gaps and Design Considerations](#documentation-gaps-and-design-considerations)
- [References](#references)

---

## Project Scope and Status

This project evolved from a core Hub-and-Spoke network inspection implementation into a larger application architecture.

The core implementation focused on:

- AWS Transit Gateway connectivity.
- Centralized inspection through AWS Network Firewall.
- Explicit Transit Gateway route tables.
- Stateful firewall rules.
- Controlled inter-spoke communication.
- Bastion-to-spoke SSH access.
- Firewall logging through Amazon CloudWatch.

The architecture was subsequently extended with CloudFront, AWS WAF, ALB, an internal NLB, EC2 Auto Scaling, and Amazon RDS.

These are stages of the same project, not two unrelated projects.

### Implementation status

| Area | Status |
|---|---|
| Core Hub-and-Spoke networking | Implemented |
| Transit Gateway and attachments | Implemented |
| AWS Network Firewall | Implemented |
| Core directional connectivity tests | Passed |
| CloudFront and AWS WAF | Implemented and operational |
| Application Load Balancer | Implemented and operational |
| Internal Network Load Balancer | Implemented and operational |
| EC2 Auto Scaling Group | Implemented and operational |
| Amazon RDS Multi-AZ | Implemented and operational |
| Extended architecture console evidence | Not retained |

**Evidence scope:** The six directional network tests documented below belong to the core network inspection stage. The extended application architecture was implemented and its components were working, but a complete set of console screenshots and saved test logs for that extended stage was not retained.

The network addressing and VPC layout of the core testing stage differ from the final extended architecture documented in this README. The two configurations should not be treated as one identical deployment.

---

## Architecture

![Architecture Diagram](images/architecture-diagram.jpg)

The extended architecture separates internet-facing services, centralized network inspection, and private application resources.

| Layer | Component | Location | Purpose |
|---|---|---|---|
| Edge | Amazon CloudFront | Global | Entry point for web users |
| Edge | AWS WAF | CloudFront edge | Layer 7 web traffic filtering |
| Hub | Internet Gateway | Main-VPC | Internet connectivity for the Hub VPC |
| Hub | AWS Network Firewall | Firewall Subnet | Centralized network traffic inspection |
| Hub | Application Load Balancer | ALB-1a / ALB-1b | Layer 7 application traffic distribution |
| Spoke | Internal Network Load Balancer | Spoke application subnets | Stable private IP targets in front of the ASG |
| Hub | NAT Gateway | NAT Subnet | Outbound internet connectivity for private workloads |
| Hub | Bastion Host | Bastion Subnet | Administrative entry point |
| Regional | AWS Transit Gateway | Region | Hub-and-Spoke connectivity |
| Spoke | EC2 Auto Scaling Group | Private application subnets | Application compute tier |
| Spoke | Amazon RDS Multi-AZ | Private RDS subnets | Relational database tier |
| Regional | Amazon CloudWatch | Region | Logs, metrics, alarms, and dashboards |
| Organization | AWS Firewall Manager | Organization | Instructor-provided policy management |

### Architecture principles

1. Centralize internet-facing network and security components in the Hub VPC.
2. Keep application instances and the database in private Spoke subnets.
3. Use Transit Gateway for Hub-and-Spoke connectivity.
4. Use AWS Network Firewall for centralized traffic inspection.
5. Use an ALB for web application delivery.
6. Use an internal NLB to provide stable private addresses in front of the ASG.
7. Use a Bastion Host for administrative access.
8. Use CloudWatch for network, firewall, and application monitoring.

---

## Traffic Flows

### Inbound web traffic

```text
Web User
   |
   v
CloudFront
   |
   v
AWS WAF
   |
   v
Internet Gateway
   |
   v
AWS Network Firewall
   |
   v
Application Load Balancer
   |
   v
Transit Gateway
   |
   v
Internal Network Load Balancer
   |
   v
EC2 Auto Scaling Group
```

CloudFront is the public entry point. AWS WAF filters web requests before they reach the application entry point. The Hub ALB forwards application traffic toward the private application tier through the Transit Gateway and internal NLB.

### Administrative traffic

```text
Administrator
   |
   v
Internet Gateway
   |
   v
AWS Network Firewall
   |
   v
Bastion Host
   |
   v
Transit Gateway
   |
   v
Private EC2 Instance
```

The Bastion Host provides the administrative access path to private application instances. SSH access should be restricted to the approved administrator source IP.

### Outbound application traffic

```text
Private EC2 Instance
   |
   v
Transit Gateway
   |
   v
Hub VPC
   |
   v
NAT Gateway
   |
   v
AWS Network Firewall
   |
   v
Internet Gateway
   |
   v
Internet
```

The intended design routes private workload internet-bound traffic through the centralized Hub networking components and Network Firewall.

Return traffic must follow the intended symmetric inspection path. The routing configuration is documented in the Routing Design section below.

---

## Network Design

The following CIDRs describe the **extended application architecture** documented in this README. They are separate from the addressing used in the earlier core network testing stage.

### Hub VPC — `Main-VPC` — `10.0.0.0/16`

| Subnet | CIDR | AZ | Exposure / Purpose |
|---|---|---|---|
| Hub-TGW-1a | `10.0.1.0/28` | AZ-a | Transit Gateway attachment |
| Hub-TGW-1b | `10.0.2.0/28` | AZ-b | Transit Gateway attachment |
| NAT Subnet | `10.0.3.0/28` | AZ-a | NAT Gateway |
| Firewall Subnet | `10.0.4.0/28` | AZ-a | Network Firewall endpoint |
| ALB-1a | `10.0.10.0/24` | AZ-a | Public ALB subnet |
| ALB-1b | `10.0.11.0/24` | AZ-b | Public ALB subnet |
| Bastion Subnet | `10.0.12.0/28` | AZ-b | Public Bastion subnet |

### Spoke VPC — `Spoke-VPC` — `10.1.0.0/16`

| Subnet | CIDR | AZ | Exposure / Purpose |
|---|---|---|---|
| Spoke-App1-Subnet-1a | `10.1.1.0/24` | AZ-a | Private application instances |
| Spoke-App2-Subnet-1b | `10.1.2.0/24` | AZ-b | Private application instances |
| Spoke-RDS-Subnet-1a | `10.1.3.0/24` | AZ-a | Private RDS subnet |
| Spoke-RDS-Subnet-1b | `10.1.4.0/24` | AZ-b | Private RDS subnet |
| Spoke-TGW-AZ-1a | `10.1.5.0/28` | AZ-a | Transit Gateway attachment |
| Spoke-TGW-AZ-1b | `10.1.6.0/28` | AZ-b | Transit Gateway attachment |

The internal NLB is deployed in the two Spoke application subnets and uses one static private IP address per enabled Availability Zone.

The application instances and database are hosted in private subnets. The Spoke VPC does not use a direct Internet Gateway route.

---

## Components

### 1. Amazon CloudFront and AWS WAF

Amazon CloudFront provides the public web distribution endpoint.

AWS WAF protects the CloudFront distribution by evaluating incoming web requests against the configured Web ACL rules.

The exact CloudFront origin, cache behaviors, TLS configuration, and individual WAF rules are not recorded in the current repository documentation.

### 2. AWS Network Firewall

AWS Network Firewall provides centralized network inspection in the Hub VPC.

Its role in the architecture includes:

- Inspecting traffic routed through the central firewall endpoint.
- Applying stateful network rules.
- Allowing approved traffic.
- Denying traffic that does not match the permitted policy.
- Publishing Flow and Alert logs to Amazon CloudWatch.

The extended architecture documents one Firewall Subnet in AZ-a. This README describes that existing deployment design and does not claim a multi-AZ firewall deployment.

### 3. Transit Gateway

AWS Transit Gateway connects the Hub VPC and Spoke VPC.

The design uses explicit Transit Gateway route tables and attachment configuration to control connectivity between the VPCs.

Appliance Mode is enabled on the Hub attachment in the documented design to support symmetric traffic inspection through the centralized appliance path.

### 4. Bastion Host

| Item | Value |
|---|---|
| VPC / Subnet | Main-VPC / Bastion Subnet |
| Operating System | Amazon Linux 2023 |
| Instance Type | `t3.micro` |
| Public Connectivity | Elastic IP |
| Security Group | Bastion-SG |
| SSH Access | Approved administrator IP only |

The Bastion Host is the administrative entry point used to access private EC2 instances through the Transit Gateway.

### 5. Application Tier — EC2 Auto Scaling Group

| Item | Value |
|---|---|
| VPC | Spoke-VPC |
| Subnets | Spoke-App1-Subnet-1a and Spoke-App2-Subnet-1b |
| Launch Template | Amazon Linux 2023 |
| Instance Type | `t3.micro` |
| Public IP | Disabled |
| Minimum Capacity | 2 |
| Desired Capacity | 2 |
| Maximum Capacity | 4 |
| Scaling Policy | Target tracking |
| CPU Target | 50% |

The application instances run a web server configured through EC2 User Data.

The application page displays instance information such as hostname and Availability Zone. The `/api` path returns a JSON response.

Outbound package installation and updates depend on the configured outbound network path.

### 6. Amazon RDS — Multi-AZ

| Item | Value |
|---|---|
| Deployment | Multi-AZ |
| VPC | Spoke-VPC |
| DB Subnets | Spoke-RDS-Subnet-1a and Spoke-RDS-Subnet-1b |
| Public Access | Disabled |
| Encryption | Enabled |
| Security Group | RDS-SG |
| Database Engine | Exact deployed engine not recorded in current repository documentation |

RDS is placed in private database subnets and is intended to accept database connections only from the application tier.

The database port must match the engine actually deployed. The exact engine and port should be confirmed from the deployed RDS configuration before publishing more specific values.

### 7. Load Balancers

The architecture uses two load balancers with different responsibilities.

#### Internal Network Load Balancer — Spoke VPC

| Item | Value |
|---|---|
| Scheme | Internal |
| Subnets | Spoke-App1-Subnet-1a and Spoke-App2-Subnet-1b |
| Private IPs | One static private IP per enabled AZ |
| Listener | TCP : 80 |
| Target Group Type | Instance |
| Target Registration | Auto Scaling Group |
| Cross-Zone Load Balancing | Enabled |

The internal NLB provides stable private IP addresses for the Hub ALB to target.

Its Instance-type target group is associated with the Auto Scaling Group so instances can be registered and deregistered as the group scales.

#### Application Load Balancer — Hub VPC

| Item | Value |
|---|---|
| Scheme | Internet-facing |
| Subnets | ALB-1a and ALB-1b |
| Listener | HTTPS : 443, or HTTP : 80 in the lab configuration |
| Target Group Type | IP |
| Target Group Protocol | HTTP |
| Target Group Port | 80 |
| Targets | Static private IP addresses of the internal NLB |
| Routing | Path-based routing for `/` and `/api` |
| Security Group | ALB-SG |

The ALB target group uses HTTP on port 80 to forward application requests to the internal NLB. The NLB accepts the connection through its TCP port 80 listener.

The configured ALB listener and Network Firewall rules must use matching ports.

---

## Network Firewall Policy

The Network Firewall endpoint is deployed in the Hub VPC Firewall Subnet (`10.0.4.0/28`).

The extended architecture documents strict stateful rule ordering, with stateful default actions and logging configured for firewall activity.

### Stateful rule groups

| # | Direction | Source | Destination | Protocol / Port | Action |
|---|---|---|---|---|---|
| 1 | Inbound | Any | ALB subnets | Configured ALB listener port | Allow |
| 2 | Inbound | Approved administrator IP | Bastion Subnet | TCP 22 | Allow |
| 3 | Inbound | Any | Other destinations | Any | Deny and Alert |
| 4 | Outbound | Spoke VPC (`10.1.0.0/16`) | Approved domains | HTTP / HTTPS | Allow |
| 5 | Outbound | Spoke VPC (`10.1.0.0/16`) | Other domains | HTTP / HTTPS | Deny and Alert |

The exact approved outbound domain list and the final firewall rule values should be checked against the deployed policy before publishing specific domain names or IP addresses.

### Policy considerations

- Stateful rules track permitted connections and their return traffic.
- Strict rule ordering ensures rule evaluation follows the intended order.
- Flow logs and Alert logs provide visibility into network activity.
- Security Group rules must allow the traffic that the Network Firewall policy is intended to inspect and permit.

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

Security Groups provide an additional layer of workload access control.

Security Group references cannot be used across different VPCs through a Transit Gateway, so cross-VPC traffic rules use CIDR ranges where required.

| Security Group | Direction | Protocol / Port | Source / Destination |
|---|---|---|---|
| ALB-SG | Inbound | TCP 443 | 0.0.0.0/0 |
| ALB-SG | Outbound | TCP 80 | 10.1.0.0/16 |
| Bastion-SG | Inbound | TCP 22 | Approved administrator IP only |
| Bastion-SG | Outbound | TCP 22 | 10.1.0.0/16 |
| App-SG | Inbound | TCP 80 | 10.0.10.0/24 and 10.0.11.0/24 |
| App-SG | Inbound | TCP 22 | 10.0.12.0/28 |
| App-SG | Outbound | Database listener port | RDS-SG |
| App-SG | Outbound | TCP 80 / 443 | 0.0.0.0/0, controlled by Network Firewall |
| RDS-SG | Inbound | Database listener port | App-SG only |

The internal NLB forwards connections to its registered instance targets. The application Security Group must allow the intended application traffic and health checks.

The ALB inbound rule shown above permits direct access to the ALB from the internet. If CloudFront and WAF are intended to be the only public entry point, direct ALB access should be restricted and verified. This is listed as a documentation and security verification item below.

---

## Implementation Guide

The following is the high-level implementation sequence for the extended architecture.

1. **Create the VPCs and subnets:** Build Main-VPC and Spoke-VPC using the network design above.
2. **Create the Internet Gateway:** Attach the Internet Gateway to Main-VPC.
3. **Create Transit Gateway:** Disable default route table association and propagation, create the VPC attachments, and configure the explicit route tables.
4. **Configure Network Firewall:** Create the firewall, policy, and stateful rule groups. Configure Flow and Alert logging.
5. **Create NAT Gateway and Elastic IPs:** Deploy the NAT Gateway in the Hub VPC and allocate the Bastion Elastic IP.
6. **Deploy the Bastion Host:** Launch the administrative instance in the Bastion Subnet and restrict SSH access.
7. **Create the internal NLB:** Deploy the internal NLB in the Spoke application subnets, create its Instance-type target group, and configure its listener.
8. **Create the application Auto Scaling Group:** Build the Launch Template and Auto Scaling Group across the two application subnets. Associate the ASG with the internal NLB target group.
9. **Deploy Amazon RDS:** Create the DB Subnet Group and Multi-AZ database in the private RDS subnets, with public access disabled and encryption enabled.
10. **Create the Hub ALB:** Deploy the internet-facing ALB, configure the listener and path-based rules, and create an IP-type target group for the internal NLB's static private IPs.
11. **Configure CloudFront and WAF:** Configure CloudFront with the application entry point as its origin and associate the intended WAF Web ACL.
12. **Configure VPC route tables:** Apply the route table design and verify the intended inspection paths.
13. **Apply Security Groups:** Configure access between the ALB, Bastion, application tier, and database.
14. **Configure monitoring:** Enable CloudWatch logging, VPC Flow Logs, relevant load balancer metrics, alarms, and dashboards.
15. **Review Firewall Manager:** Check the instructor-provided policy and its compliance status.
16. **Run validation tests:** Test the core network policies and the extended application components.

---

## Monitoring with CloudWatch

Amazon CloudWatch is used for centralized visibility into firewall activity and application health.

The monitoring design includes:

- AWS Network Firewall Flow logs.
- AWS Network Firewall Alert logs.
- VPC Flow Logs for Main-VPC and Spoke-VPC.
- ALB request and target health metrics.
- NLB active flow and healthy target metrics.
- Auto Scaling Group CPU utilization and instance count.
- RDS CPU utilization and database connections.
- A CloudWatch dashboard to bring the key metrics together.

The Network Firewall logs help identify traffic that matched pass or drop rules, while load balancer and Auto Scaling metrics help monitor application availability and scaling behavior.

---

## Testing and Verification

### Core network inspection tests

The following directional tests were part of the core Hub-and-Spoke network inspection stage.

| # | Test | Expected Result | Result |
|---|---|---|---|
| 1 | VM-01 → VM-02 ICMP | Allowed | Passed |
| 2 | VM-02 → VM-01 ICMP | Denied | Passed |
| 3 | VM-02 → VM-01 SSH | Allowed | Passed |
| 4 | VM-01 → VM-02 SSH | Denied | Passed |
| 5 | Jump Server → VM-01 SSH | Allowed | Passed |
| 6 | Jump Server → VM-02 SSH | Allowed | Passed |

These results demonstrate directional rule enforcement for the core network inspection stage.

### Extended application architecture

The extended architecture components were implemented and were working:

- CloudFront and AWS WAF.
- Application Load Balancer.
- Internal Network Load Balancer.
- EC2 Auto Scaling Group.
- Amazon RDS Multi-AZ.

A full saved test matrix and console screenshot set for this extended stage is not available in the repository. Therefore, this README does not claim that every extended test scenario has archived evidence.

### Evidence status

The repository currently contains the architecture diagram, banner, and supporting lab document.

A screenshot gallery for the core network implementation may be added in a separate update after reviewing the source material for publication permission and removing any sensitive account details.

---

## How the NLB Solves the ASG / IP Target Group Limitation

The Hub ALB and the application instances are located in different VPCs and communicate through the Transit Gateway.

The ALB therefore uses an IP-type target group to reach the private application-side endpoint.

If the ALB targeted individual EC2 instance IP addresses directly, the target list would need to be updated when Auto Scaling launches or terminates instances.

The internal NLB solves this by providing stable private IP addresses:

- The ALB targets the NLB's static private IP addresses.
- The NLB uses an Instance-type target group.
- The Auto Scaling Group is associated with the NLB target group.
- New instances can be registered automatically as the ASG scales.
- Terminated instances can be deregistered from the target group.
- NLB health checks determine which registered instances can receive traffic.

This design keeps the ALB target addresses stable while the application fleet changes.

---

## Repository Structure

```text
Hub-And-Spoke/
├── README.md
├── docs/
│   └── AWS_Hub_and_Spoke.docx
└── images/
    ├── banner.png
    └── architecture-diagram.jpg
```

---

## Cost and Cleanup

The architecture uses services that can incur ongoing charges, including:

- AWS Network Firewall.
- AWS Transit Gateway and data processing.
- NAT Gateway and Elastic IP addresses.
- Application Load Balancer.
- Network Load Balancer.
- Amazon EC2 instances and Auto Scaling.
- Amazon RDS Multi-AZ.
- Amazon CloudWatch.
- Amazon CloudFront and AWS WAF, depending on usage and configuration.

Costs depend on the selected Region, running time, traffic volume, and service configuration.

After completing the lab, remove resources that are no longer required. Check for running instances, load balancers, NAT Gateways, Transit Gateway attachments, Network Firewall resources, RDS databases, and allocated Elastic IPs.

Never publish SSH private keys, database passwords, access tokens, or unredacted account-sensitive information.

---

## Documentation Gaps and Design Considerations

The following details should be confirmed before treating the repository documentation as a complete record of every deployed setting.

1. **RDS engine and port:** The exact database engine and listener port are not recorded in the current README.
2. **CloudFront and WAF configuration:** The exact origin settings, cache behaviors, TLS configuration, and Web ACL rules are not documented.
3. **ALB origin protection:** The documented ALB Security Group allows inbound TCP 443 from `0.0.0.0/0`. If CloudFront and WAF must be the only public entry point, direct ALB access should be restricted and verified.
4. **Administrator source IP:** The approved administrator IP must remain private or be redacted in public documentation.
5. **Outbound allow-list:** The exact approved outbound domains should be recorded only after checking the deployed firewall rules.
6. **Partner connectivity:** The original scenario mentions partners that require static public IP addresses. The internal NLB provides private IP addresses and does not by itself satisfy that public partner-access requirement. A partner-facing path is not documented in this architecture.
7. **Extended-stage evidence:** Console screenshots and saved test logs for the extended application architecture were not retained.
8. **Region and resource identifiers:** Confirm the Region and redact account-specific resource IDs before publishing additional deployment evidence.
9. **Firewall Manager:** The policy is instructor-provided; its exact organization-level configuration and compliance result are not included in this repository.

---

## References

- [AWS Network Firewall — Getting Started](https://docs.aws.amazon.com/network-firewall/latest/developerguide/getting-started.html)
- [AWS Network Firewall — Architecture](https://docs.aws.amazon.com/network-firewall/latest/developerguide/architectures.html)
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Application Load Balancer Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)
- [Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Network Load Balancer Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-target-groups.html)
- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [Amazon RDS Multi-AZ Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
