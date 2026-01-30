# Amazon VPC (Virtual Private Cloud)

> **Official Documentation**: https://docs.aws.amazon.com/vpc/

## Table of Contents

* [What is VPC?](#what-is-vpc)
* [Why Do We Need VPC?](#why-do-we-need-vpc)
* [Core Concepts](#core-concepts)
* [VPC Architecture](#vpc-architecture)
* [Subnets](#subnets)
* [Route Tables](#route-tables)
* [Internet Gateway](#internet-gateway)
* [NAT Gateway](#nat-gateway)
* [Security Groups vs NACLs](#security-groups-vs-nacls)
* [VPC Peering](#vpc-peering)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)
* [Common Interview Questions](#common-interview-questions)

---

## What is VPC?

**Amazon Virtual Private Cloud (VPC)** is a logically isolated section of the AWS cloud where you can launch AWS resources in a virtual network that you define.

### The Simple Explanation

Think of VPC as your own **private apartment building** in AWS:

* **VPC** = Your apartment building
* **Subnets** = Individual apartments
* **Internet Gateway** = Main entrance door
* **NAT Gateway** = Back door for residents (private resources) to go out
* **Security Groups** = Door locks on each apartment
* **Route Tables** = Building directory showing how to get places

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           WITHOUT VPC vs WITH VPC                           │
├────────────────────────────────────┬────────────────────────────────────────┤
│          WITHOUT VPC               │              WITH VPC                   │
│                                    │                                         │
│    ┌───┐ ┌───┐ ┌───┐ ┌───┐        │    ┌─────────────────────────────────┐  │
│    │EC2│ │EC2│ │EC2│ │EC2│        │    │           YOUR VPC              │  │
│    └───┘ └───┘ └───┘ └───┘        │    │  ┌─────────────────────────┐   │  │
│      All mixed together           │    │  │    Private Network      │   │  │
│      No isolation                 │    │  │  ┌───┐ ┌───┐ ┌───┐     │   │  │
│      Security nightmare           │    │  │  │EC2│ │EC2│ │RDS│     │   │  │
│                                    │    │  │  └───┘ └───┘ └───┘     │   │  │
│                                    │    │  └─────────────────────────┘   │  │
│                                    │    └─────────────────────────────────┘  │
│                                    │    Complete isolation & control         │
└────────────────────────────────────┴────────────────────────────────────────┘
```

---

## Why Do We Need VPC?

| Reason | Explanation |
|:-------|:------------|
| **Security** | Isolate your resources from other AWS customers |
| **Control** | Define your own IP ranges, subnets, routing |
| **Compliance** | Meet regulatory requirements for network isolation |
| **Connectivity** | Connect to on\-premises networks securely |
| **Segmentation** | Separate environments (dev/staging/prod) |

---

## Core Concepts

### CIDR Blocks (IP Address Ranges)

CIDR (Classless Inter\-Domain Routing) defines your VPC's IP address range.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CIDR NOTATION EXPLAINED                           │
└─────────────────────────────────────────────────────────────────────────────┘

    10.0.0.0/16
    ────┬───  ─┬
        │      │
        │      └── Number of fixed bits (16 = first 16 bits are fixed)
        │
        └── Network address

    ┌─────────────────────────────────────────────────────────────────────────┐
    │  CIDR        │ IP Range                    │ # of IPs  │ Use Case       │
    ├──────────────┼─────────────────────────────┼───────────┼────────────────┤
    │  /16         │ 10.0.0.0 \- 10.0.255.255     │ 65,536    │ Large VPC      │
    │  /20         │ 10.0.0.0 \- 10.0.15.255      │ 4,096     │ Medium VPC     │
    │  /24         │ 10.0.0.0 \- 10.0.0.255       │ 256       │ Single Subnet  │
    │  /28         │ 10.0.0.0 \- 10.0.0.15        │ 16        │ Small Subnet   │
    └─────────────────────────────────────────────────────────────────────────┘

    Common Private IP Ranges (RFC 1918):
    * 10.0.0.0/8       (10.0.0.0 \- 10.255.255.255)    \- Class A
    * 172.16.0.0/12    (172.16.0.0 \- 172.31.255.255)  \- Class B
    * 192.168.0.0/16   (192.168.0.0 \- 192.168.255.255) \- Class C
```

### VPC Limits

| Resource | Default Limit |
|:---------|:--------------|
| VPCs per region | 5 |
| Subnets per VPC | 200 |
| IPv4 CIDR blocks per VPC | 5 |
| Internet Gateways per VPC | 1 |
| NAT Gateways per AZ | 5 |

---

## VPC Architecture

### Basic Three\-Tier Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              INTERNET                                           │
└─────────────────────────────────────┬───────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           INTERNET GATEWAY                                      │
└─────────────────────────────────────┬───────────────────────────────────────────┘
                                      │
┌─────────────────────────────────────┼───────────────────────────────────────────┐
│                               VPC: 10.0.0.0/16                                  │
│                                     │                                           │
│   ┌─────────────────────────────────┼─────────────────────────────────────┐     │
│   │              AVAILABILITY ZONE A │        AVAILABILITY ZONE B         │     │
│   │                                 │                                     │     │
│   │  ┌───────────────────────┐      │   ┌───────────────────────┐        │     │
│   │  │  PUBLIC SUBNET        │      │   │  PUBLIC SUBNET        │        │     │
│   │  │  10.0.1.0/24          │      │   │  10.0.2.0/24          │        │     │
│   │  │                       │      │   │                       │        │     │
│   │  │  ┌─────────────────┐  │      │   │  ┌─────────────────┐  │        │     │
│   │  │  │  NAT Gateway    │  │      │   │  │  NAT Gateway    │  │        │     │
│   │  │  │  (for HA)       │  │      │   │  │  (for HA)       │  │        │     │
│   │  │  └─────────────────┘  │      │   │  └─────────────────┘  │        │     │
│   │  │                       │      │   │                       │        │     │
│   │  │  ┌─────────────────┐  │      │   │  ┌─────────────────┐  │        │     │
│   │  │  │  Load Balancer  │  │      │   │  │  Load Balancer  │  │        │     │
│   │  │  └─────────────────┘  │      │   │  └─────────────────┘  │        │     │
│   │  └───────────┬───────────┘      │   └───────────┬───────────┘        │     │
│   │              │                  │               │                     │     │
│   │  ┌───────────▼───────────┐      │   ┌───────────▼───────────┐        │     │
│   │  │  PRIVATE SUBNET       │      │   │  PRIVATE SUBNET       │        │     │
│   │  │  10.0.3.0/24          │      │   │  10.0.4.0/24          │        │     │
│   │  │                       │      │   │                       │        │     │
│   │  │  ┌──────┐  ┌──────┐   │      │   │  ┌──────┐  ┌──────┐   │        │     │
│   │  │  │ EC2  │  │ EC2  │   │      │   │  │ EC2  │  │ EC2  │   │        │     │
│   │  │  │ App  │  │ App  │   │      │   │  │ App  │  │ App  │   │        │     │
│   │  │  └──────┘  └──────┘   │      │   │  └──────┘  └──────┘   │        │     │
│   │  └───────────┬───────────┘      │   └───────────┬───────────┘        │     │
│   │              │                  │               │                     │     │
│   │  ┌───────────▼───────────┐      │   ┌───────────▼───────────┐        │     │
│   │  │  ISOLATED SUBNET      │      │   │  ISOLATED SUBNET      │        │     │
│   │  │  10.0.5.0/24          │      │   │  10.0.6.0/24          │        │     │
│   │  │                       │      │   │                       │        │     │
│   │  │  ┌──────────────────┐ │      │   │  ┌──────────────────┐ │        │     │
│   │  │  │  RDS Database    │ │      │   │  │  RDS Database    │ │        │     │
│   │  │  │  (Primary)       │◀┼──────┼───┼─▶│  (Standby)       │ │        │     │
│   │  │  └──────────────────┘ │      │   │  └──────────────────┘ │        │     │
│   │  └───────────────────────┘      │   └───────────────────────┘        │     │
│   │                                 │                                     │     │
│   └─────────────────────────────────┼─────────────────────────────────────┘     │
│                                     │                                           │
└─────────────────────────────────────┴───────────────────────────────────────────┘
```

---

## Subnets

A subnet is a range of IP addresses in your VPC. Each subnet must reside in a single Availability Zone.

### Types of Subnets

| Type | Internet Access | Use Case |
|:-----|:----------------|:---------|
| **Public** | Direct via Internet Gateway | Load balancers, bastion hosts |
| **Private** | Via NAT Gateway | Application servers, containers |
| **Isolated** | None | Databases, sensitive data |

### Reserved IP Addresses

AWS reserves **5 IP addresses** in each subnet:

```
Example: Subnet 10.0.1.0/24

Reserved IPs:
* 10.0.1.0   \- Network address
* 10.0.1.1   \- VPC router
* 10.0.1.2   \- DNS server
* 10.0.1.3   \- Future use
* 10.0.1.255 \- Broadcast (not supported in VPC)

Available IPs: 256 \- 5 = 251 usable addresses
```

---

## Route Tables

Route tables control where network traffic is directed.

### Route Table Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ROUTE TABLE EXAMPLE                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PUBLIC SUBNET ROUTE TABLE                                                  │
│  ┌────────────────────────┬─────────────────────────────────────────────┐  │
│  │ Destination            │ Target                                       │  │
│  ├────────────────────────┼─────────────────────────────────────────────┤  │
│  │ 10.0.0.0/16            │ local        (within VPC)                   │  │
│  │ 0.0.0.0/0              │ igw\-xxx     (Internet Gateway)              │  │
│  └────────────────────────┴─────────────────────────────────────────────┘  │
│                                                                             │
│  PRIVATE SUBNET ROUTE TABLE                                                 │
│  ┌────────────────────────┬─────────────────────────────────────────────┐  │
│  │ Destination            │ Target                                       │  │
│  ├────────────────────────┼─────────────────────────────────────────────┤  │
│  │ 10.0.0.0/16            │ local        (within VPC)                   │  │
│  │ 0.0.0.0/0              │ nat\-xxx     (NAT Gateway)                   │  │
│  └────────────────────────┴─────────────────────────────────────────────┘  │
│                                                                             │
│  ISOLATED SUBNET ROUTE TABLE                                                │
│  ┌────────────────────────┬─────────────────────────────────────────────┐  │
│  │ Destination            │ Target                                       │  │
│  ├────────────────────────┼─────────────────────────────────────────────┤  │
│  │ 10.0.0.0/16            │ local        (within VPC only)              │  │
│  └────────────────────────┴─────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Internet Gateway

An Internet Gateway (IGW) allows communication between your VPC and the internet.

### Key Points

* One IGW per VPC
* Horizontally scaled, redundant, highly available
* No bandwidth constraints
* Free to use (you pay for data transfer)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     INTERNET GATEWAY FLOW                                   │
└─────────────────────────────────────────────────────────────────────────────┘

    INBOUND TRAFFIC (from Internet to EC2)
    ────────────────────────────────────────
    
    Internet User
         │
         ▼
    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
    │ Public  │───▶│  IGW    │───▶│ Route   │───▶│  EC2    │
    │   IP    │    │         │    │ Table   │    │ (Public │
    │         │    │         │    │         │    │ Subnet) │
    └─────────┘    └─────────┘    └─────────┘    └─────────┘
    
    
    OUTBOUND TRAFFIC (from EC2 to Internet)
    ────────────────────────────────────────
    
    EC2 (Public Subnet)
         │
         ▼
    ┌─────────┐    ┌─────────┐    ┌─────────┐
    │ Route   │───▶│  IGW    │───▶│ Internet│
    │ Table   │    │         │    │         │
    │ 0.0.0.0 │    │         │    │         │
    └─────────┘    └─────────┘    └─────────┘
```

---

## NAT Gateway

NAT (Network Address Translation) Gateway allows instances in private subnets to connect to the internet while preventing inbound connections.

### NAT Gateway vs NAT Instance

| Feature | NAT Gateway | NAT Instance |
|:--------|:------------|:-------------|
| **Managed** | AWS managed | You manage |
| **Availability** | Highly available in AZ | Single point of failure |
| **Bandwidth** | Up to 100 Gbps | Depends on instance type |
| **Cost** | $0.045/hour + data | Instance cost + data |
| **Maintenance** | None | Patching, updates |
| **Security Groups** | Not supported | Supported |

### NAT Gateway Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         NAT GATEWAY FLOW                                    │
└─────────────────────────────────────────────────────────────────────────────┘

    Private Instance Accessing Internet
    ────────────────────────────────────

    ┌──────────────────────────────────────────────────────────────────────┐
    │                              VPC                                      │
    │                                                                       │
    │   PRIVATE SUBNET                    PUBLIC SUBNET                     │
    │   ┌───────────────┐                 ┌───────────────┐                │
    │   │               │                 │               │                │
    │   │  ┌─────────┐  │    Step 1       │  ┌─────────┐  │    Step 2      │
    │   │  │   EC2   │──┼────────────────▶│  │   NAT   │──┼────────────▶ IGW ──▶ Internet
    │   │  │ Private │  │                 │  │ Gateway │  │                │
    │   │  │ IP only │  │                 │  │ Public  │  │                │
    │   │  └─────────┘  │                 │  │ IP      │  │                │
    │   │               │                 │  └─────────┘  │                │
    │   └───────────────┘                 └───────────────┘                │
    │                                                                       │
    │   Route: 0.0.0.0/0 → NAT Gateway    Route: 0.0.0.0/0 → IGW           │
    │                                                                       │
    └──────────────────────────────────────────────────────────────────────┘

    * Private EC2 cannot receive traffic initiated from internet
    * NAT Gateway translates private IP to public IP for outbound
    * Response traffic is routed back through NAT
```

### High Availability NAT Design

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    HIGH AVAILABILITY NAT SETUP                              │
└─────────────────────────────────────────────────────────────────────────────┘

    For production: Deploy NAT Gateway in each AZ

              AZ\-A                              AZ\-B
    ┌─────────────────────┐          ┌─────────────────────┐
    │  PUBLIC SUBNET      │          │  PUBLIC SUBNET      │
    │  ┌───────────────┐  │          │  ┌───────────────┐  │
    │  │ NAT Gateway A │  │          │  │ NAT Gateway B │  │
    │  └───────┬───────┘  │          │  └───────┬───────┘  │
    └──────────┼──────────┘          └──────────┼──────────┘
               │                                │
    ┌──────────┼──────────┐          ┌──────────┼──────────┐
    │  PRIVATE SUBNET     │          │  PRIVATE SUBNET     │
    │          │          │          │          │          │
    │  Route Table:       │          │  Route Table:       │
    │  0.0.0.0/0 → NAT\-A  │          │  0.0.0.0/0 → NAT\-B  │
    │                     │          │                     │
    │  ┌───────────────┐  │          │  ┌───────────────┐  │
    │  │   EC2 App     │  │          │  │   EC2 App     │  │
    │  └───────────────┘  │          │  └───────────────┘  │
    └─────────────────────┘          └─────────────────────┘

    * If NAT\-A fails, only AZ\-A private instances lose internet access
    * AZ\-B continues to operate independently
    * Cost: ~$65/month per NAT Gateway
```

---

## Security Groups vs NACLs

### Comparison

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SECURITY GROUPS vs NACLs                                 │
├──────────────────────────────────┬──────────────────────────────────────────┤
│         SECURITY GROUPS          │              NACLs                        │
├──────────────────────────────────┼──────────────────────────────────────────┤
│                                  │                                          │
│  * Instance level (ENI)          │  * Subnet level                          │
│  * Stateful (return traffic      │  * Stateless (must explicitly allow     │
│    automatically allowed)        │    return traffic)                       │
│  * Allow rules only              │  * Allow AND deny rules                  │
│  * All rules evaluated           │  * Rules processed in order              │
│  * Applied to instances you      │  * Automatically applies to all         │
│    specify                       │    instances in subnet                   │
│                                  │                                          │
├──────────────────────────────────┼──────────────────────────────────────────┤
│                                  │                                          │
│  USE FOR:                        │  USE FOR:                                │
│  * Application\-level control     │  * Subnet\-level control                  │
│  * Controlling traffic to        │  * Blocking specific IPs                │
│    individual instances          │  * Compliance requirements              │
│  * Most common use case          │  * Additional layer of security         │
│                                  │                                          │
└──────────────────────────────────┴──────────────────────────────────────────┘
```

### Security Group Rules Example

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SECURITY GROUP: Web\-Server\-SG                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  INBOUND RULES                                                              │
│  ┌────────────┬──────────────┬─────────────────┬───────────────────────┐   │
│  │ Type       │ Port Range   │ Source          │ Description           │   │
│  ├────────────┼──────────────┼─────────────────┼───────────────────────┤   │
│  │ HTTP       │ 80           │ 0.0.0.0/0       │ Allow HTTP from all   │   │
│  │ HTTPS      │ 443          │ 0.0.0.0/0       │ Allow HTTPS from all  │   │
│  │ SSH        │ 22           │ 10.0.0.0/16     │ SSH from VPC only     │   │
│  └────────────┴──────────────┴─────────────────┴───────────────────────┘   │
│                                                                             │
│  OUTBOUND RULES                                                             │
│  ┌────────────┬──────────────┬─────────────────┬───────────────────────┐   │
│  │ Type       │ Port Range   │ Destination     │ Description           │   │
│  ├────────────┼──────────────┼─────────────────┼───────────────────────┤   │
│  │ All Traffic│ All          │ 0.0.0.0/0       │ Allow all outbound    │   │
│  └────────────┴──────────────┴─────────────────┴───────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### NACL Rules Example

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    NACL: Public\-Subnet\-NACL                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  INBOUND RULES (processed in order by rule number)                          │
│  ┌────────┬────────────┬──────────┬────────────────┬────────────────────┐  │
│  │ Rule # │ Type       │ Port     │ Source         │ Allow/Deny         │  │
│  ├────────┼────────────┼──────────┼────────────────┼────────────────────┤  │
│  │ 100    │ HTTP       │ 80       │ 0.0.0.0/0      │ ALLOW              │  │
│  │ 110    │ HTTPS      │ 443      │ 0.0.0.0/0      │ ALLOW              │  │
│  │ 120    │ SSH        │ 22       │ 10.0.0.0/16    │ ALLOW              │  │
│  │ 130    │ Custom TCP │ 1024\-65535│ 0.0.0.0/0     │ ALLOW (ephemeral) │  │
│  │ *      │ All Traffic│ All      │ 0.0.0.0/0      │ DENY (default)     │  │
│  └────────┴────────────┴──────────┴────────────────┴────────────────────┘  │
│                                                                             │
│  OUTBOUND RULES                                                             │
│  ┌────────┬────────────┬──────────┬────────────────┬────────────────────┐  │
│  │ Rule # │ Type       │ Port     │ Destination    │ Allow/Deny         │  │
│  ├────────┼────────────┼──────────┼────────────────┼────────────────────┤  │
│  │ 100    │ HTTP       │ 80       │ 0.0.0.0/0      │ ALLOW              │  │
│  │ 110    │ HTTPS      │ 443      │ 0.0.0.0/0      │ ALLOW              │  │
│  │ 120    │ Custom TCP │ 1024\-65535│ 0.0.0.0/0     │ ALLOW (responses) │  │
│  │ *      │ All Traffic│ All      │ 0.0.0.0/0      │ DENY (default)     │  │
│  └────────┴────────────┴──────────┴────────────────┴────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## VPC Peering

VPC Peering allows you to connect two VPCs privately.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          VPC PEERING                                        │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────┐         ┌─────────────────────────┐
    │   VPC A (Dev)           │         │   VPC B (Prod)          │
    │   10.0.0.0/16           │         │   10.1.0.0/16           │
    │                         │         │                         │
    │   ┌─────────────┐       │         │       ┌─────────────┐   │
    │   │   EC2       │       │         │       │   RDS       │   │
    │   │ 10.0.1.10   │◀──────┼─────────┼──────▶│ 10.1.2.20   │   │
    │   └─────────────┘       │         │       └─────────────┘   │
    │                         │   pcx   │                         │
    │   Route Table:          │  \-xxx   │   Route Table:          │
    │   10.1.0.0/16 → pcx     │         │   10.0.0.0/16 → pcx     │
    │                         │         │                         │
    └─────────────────────────┘         └─────────────────────────┘

    RULES:
    * No overlapping CIDR blocks
    * No transitive peering (A\-B, B\-C does NOT mean A\-C)
    * Can peer across regions
    * Can peer across accounts
```

---

## Best Practices

### Industry Standard VPC Design

| Practice | Recommendation |
|:---------|:---------------|
| **CIDR Planning** | Use /16 for VPC, /24 for subnets, plan for growth |
| **Multi\-AZ** | Always deploy across at least 2 AZs |
| **Subnet Types** | Use Public, Private, and Isolated subnets |
| **NAT Gateway** | One per AZ for high availability in production |
| **Security Groups** | Principle of least privilege, reference other SGs |
| **NACLs** | Use as additional security layer, not primary |
| **VPC Flow Logs** | Enable for all traffic for auditing |
| **VPC Endpoints** | Use for AWS services to reduce NAT costs |
| **Tagging** | Tag all resources with Environment, Project, Owner |

### CIDR Planning Example

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CIDR PLANNING EXAMPLE                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Production VPC: 10.0.0.0/16 (65,536 IPs)                                   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Subnet Type     │ AZ\-A           │ AZ\-B           │ AZ\-C           │   │
│  ├─────────────────┼────────────────┼────────────────┼────────────────┤   │
│  │ Public          │ 10.0.1.0/24    │ 10.0.2.0/24    │ 10.0.3.0/24    │   │
│  │ Private (App)   │ 10.0.11.0/24   │ 10.0.12.0/24   │ 10.0.13.0/24   │   │
│  │ Private (DB)    │ 10.0.21.0/24   │ 10.0.22.0/24   │ 10.0.23.0/24   │   │
│  │ Reserved        │ 10.0.100.0/24  │ 10.0.101.0/24  │ 10.0.102.0/24  │   │
│  └─────────────────┴────────────────┴────────────────┴────────────────┘   │
│                                                                             │
│  Staging VPC: 10.1.0.0/16                                                   │
│  Development VPC: 10.2.0.0/16                                               │
│                                                                             │
│  * Leave gaps for future subnets                                            │
│  * Use consistent pattern across environments                               │
│  * Don't overlap if you need VPC peering                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create VPC with AWS CLI

```bash
# Create VPC
aws ec2 create-vpc \
    --cidr-block 10.0.0.0/16 \
    --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=my-vpc},{Key=Environment,Value=dev}]'

# Store VPC ID
VPC_ID=$(aws ec2 describe-vpcs --filters "Name=tag:Name,Values=my-vpc" --query "Vpcs[0].VpcId" --output text)

# Enable DNS hostnames
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames

# Create Internet Gateway
aws ec2 create-internet-gateway \
    --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=my-igw}]'

IGW_ID=$(aws ec2 describe-internet-gateways --filters "Name=tag:Name,Values=my-igw" --query "InternetGateways[0].InternetGatewayId" --output text)

# Attach IGW to VPC
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID

# Create Public Subnet
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.1.0/24 \
    --availability-zone us-east-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-1a}]'

# Create Private Subnet
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.11.0/24 \
    --availability-zone us-east-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-subnet-1a}]'

# Create Route Table for Public Subnet
aws ec2 create-route-table \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=public-rt}]'

PUBLIC_RT_ID=$(aws ec2 describe-route-tables --filters "Name=tag:Name,Values=public-rt" --query "RouteTables[0].RouteTableId" --output text)

# Add Internet route
aws ec2 create-route \
    --route-table-id $PUBLIC_RT_ID \
    --destination-cidr-block 0.0.0.0/0 \
    --gateway-id $IGW_ID
```

### Create VPC with Terraform

```hcl
# main.tf
provider "aws" {
  region = "us-east-1"
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "my-vpc"
    Environment = "production"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "my-igw"
  }
}

# Public Subnets
resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.${count.index + 1}.0/24"
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet-${count.index + 1}"
    Type = "Public"
  }
}

# Private Subnets
resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 11}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "private-subnet-${count.index + 1}"
    Type = "Private"
  }
}

# NAT Gateway
resource "aws_eip" "nat" {
  domain = "vpc"
}

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id

  tags = {
    Name = "my-nat"
  }
}
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **VPC** | Free |
| **Subnets** | Free |
| **Internet Gateway** | Free |
| **Route Tables** | Free |
| **Security Groups** | Free |
| **NAT Gateway** | ~$0.045/hour + $0.045/GB processed |
| **Elastic IP (attached)** | Free |
| **Elastic IP (unattached)** | ~$0.005/hour |
| **VPC Peering** | Data transfer charges only |

### Cost Optimization Tips

1. Use VPC Endpoints instead of NAT for AWS services
2. Use NAT Instance for dev/test (not production)
3. Delete unused Elastic IPs
4. Use VPC Peering instead of VPN when possible

---

## Common Interview Questions

1. **What is the difference between Security Groups and NACLs?**
2. **How do you make a subnet public?**
3. **What is a NAT Gateway and when would you use it?**
4. **Can you explain VPC Peering limitations?**
5. **How do you design a highly available VPC?**
6. **What are VPC Endpoints and why use them?**
7. **How do you troubleshoot connectivity issues in a VPC?**

---

## Official Documentation

* [VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/)
* [VPC Quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
* [VPC Pricing](https://aws.amazon.com/vpc/pricing/)
* [VPC FAQs](https://aws.amazon.com/vpc/faqs/)

---

**Next**: [EC2 \- Elastic Compute Cloud](../../03-Compute/01-EC2/README.md) →
