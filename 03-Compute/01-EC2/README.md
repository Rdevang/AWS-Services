# Amazon EC2 (Elastic Compute Cloud)

> **Official Documentation**: https://docs.aws.amazon.com/ec2/

## Table of Contents

* [What is EC2?](#what-is-ec2)
* [Why Use EC2?](#why-use-ec2)
* [Instance Types](#instance-types)
* [AMIs (Amazon Machine Images)](#amis-amazon-machine-images)
* [Instance Lifecycle](#instance-lifecycle)
* [Storage Options](#storage-options)
* [Networking](#networking)
* [Security](#security)
* [Pricing Models](#pricing-models)
* [Auto Scaling](#auto-scaling)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)

---

## What is EC2?

**Amazon Elastic Compute Cloud (EC2)** provides resizable virtual servers (instances) in the cloud. It's like renting a computer that you can configure exactly how you need it.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EC2 = VIRTUAL COMPUTER IN THE CLOUD                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Physical Server (Traditional)        EC2 Instance (Cloud)                 │
│   ┌─────────────────────────┐         ┌─────────────────────────┐          │
│   │                         │         │                         │          │
│   │  * Buy upfront ($$$)    │         │  * Pay per hour/second  │          │
│   │  * Wait weeks           │         │  * Launch in minutes    │          │
│   │  * Fixed capacity       │         │  * Scale up/down        │          │
│   │  * You maintain it      │         │  * AWS maintains it     │          │
│   │  * Stuck with it        │         │  * Terminate anytime    │          │
│   │                         │         │                         │          │
│   └─────────────────────────┘         └─────────────────────────┘          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use EC2?

| Use Case | Description |
|:---------|:------------|
| **Web Servers** | Host websites and web applications |
| **Application Servers** | Run backend services |
| **Development/Testing** | Spin up environments quickly |
| **Batch Processing** | Process large amounts of data |
| **High\-Performance Computing** | Scientific simulations |
| **Machine Learning** | Training ML models with GPU instances |

---

## Instance Types

EC2 instances are grouped into families based on their optimization:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      EC2 INSTANCE TYPE NAMING                               │
└─────────────────────────────────────────────────────────────────────────────┘

    Example: m5.2xlarge
             │ │  │
             │ │  └── Size (micro, small, medium, large, xlarge, 2xlarge...)
             │ │
             │ └── Generation (5th generation of M family)
             │
             └── Family (M = General Purpose)


    ┌─────────────────────────────────────────────────────────────────────┐
    │  FAMILY      │ OPTIMIZED FOR         │ USE CASES                    │
    ├──────────────┼───────────────────────┼──────────────────────────────┤
    │  T (t3, t4g) │ Burstable CPU         │ Dev/test, small apps         │
    │  M (m5, m6i) │ General Purpose       │ Web servers, app servers     │
    │  C (c5, c6i) │ Compute               │ Batch processing, gaming     │
    │  R (r5, r6i) │ Memory                │ Databases, caching           │
    │  P (p4d)     │ GPU (ML)              │ Deep learning, ML training   │
    │  G (g4dn)    │ GPU (Graphics)        │ Video encoding, streaming    │
    │  I (i3)      │ Storage               │ Data warehousing, OLTP       │
    │  D (d2)      │ Dense Storage         │ Hadoop, data lakes           │
    └──────────────┴───────────────────────┴──────────────────────────────┘
```

### Instance Sizes Comparison

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    t3 INSTANCE SIZES (Example)                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Instance     vCPUs    Memory    Network        Price (On\-Demand)          │
│  ────────────────────────────────────────────────────────────────────────  │
│  t3.nano        2      0.5 GB    Up to 5 Gbps   ~$0.0052/hr               │
│  t3.micro       2      1 GB      Up to 5 Gbps   ~$0.0104/hr  ← Free Tier  │
│  t3.small       2      2 GB      Up to 5 Gbps   ~$0.0208/hr               │
│  t3.medium      2      4 GB      Up to 5 Gbps   ~$0.0416/hr               │
│  t3.large       2      8 GB      Up to 5 Gbps   ~$0.0832/hr               │
│  t3.xlarge      4      16 GB     Up to 5 Gbps   ~$0.1664/hr               │
│  t3.2xlarge     8      32 GB     Up to 5 Gbps   ~$0.3328/hr               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Burstable Instances (T\-Series)

T\-series instances use CPU credits:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    T3 CPU CREDITS EXPLAINED                                 │
└─────────────────────────────────────────────────────────────────────────────┘

    CPU Credit System:
    * Earn credits when below baseline
    * Spend credits when above baseline
    * Max credits: 144\-576 (varies by size)

    ┌─────────────────────────────────────────────────────────────────────┐
    │                                                                     │
    │  CPU                                                                │
    │   %                    ┌────────┐                                   │
    │  100 ─ ─ ─ ─ ─ ─ ─ ─ ─│BURST   │─ ─ ─ ─ ─ ─ ─                      │
    │                        │Using   │                                   │
    │   40 ════════════════╗ │Credits │═══════════════  ← Baseline       │
    │                      ║ └────────┘                                   │
    │   20 ────────────────╨──────────────────────────  ← Earning Credits│
    │                                                                     │
    │       ────────────────────────────────────────▶ Time               │
    │                                                                     │
    └─────────────────────────────────────────────────────────────────────┘

    T3 Unlimited:
    * Can burst beyond credit balance
    * Charged ~$0.05 per vCPU\-hour for extra burst
    * Good for unpredictable workloads
```

---

## AMIs (Amazon Machine Images)

An AMI is a template containing the OS and software configuration.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AMI COMPONENTS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                           AMI                                        │  │
│   │  ┌─────────────────────────────────────────────────────────────────┐│  │
│   │  │  Root Volume Template                                           ││  │
│   │  │  * Operating System (Amazon Linux, Ubuntu, Windows, etc.)       ││  │
│   │  │  * Application Software                                         ││  │
│   │  │  * Configuration                                                ││  │
│   │  └─────────────────────────────────────────────────────────────────┘│  │
│   │  ┌─────────────────────────────────────────────────────────────────┐│  │
│   │  │  Launch Permissions                                             ││  │
│   │  │  * Public / Private / Shared with specific accounts             ││  │
│   │  └─────────────────────────────────────────────────────────────────┘│  │
│   │  ┌─────────────────────────────────────────────────────────────────┐│  │
│   │  │  Block Device Mapping                                           ││  │
│   │  │  * Which volumes to attach at launch                            ││  │
│   │  └─────────────────────────────────────────────────────────────────┘│  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### AMI Types

| Source | Description | Cost |
|:-------|:------------|:-----|
| **AWS\-provided** | Amazon Linux, Ubuntu, Windows | Some free, some paid |
| **Marketplace** | Third\-party software pre\-installed | Usually paid |
| **Community** | Shared by other users | Free (use with caution) |
| **Custom** | Created by you | Storage cost only |

---

## Instance Lifecycle

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      EC2 INSTANCE LIFECYCLE                                 │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────────┐
    │  Pending │────▶│ Running  │────▶│ Stopping │────▶│   Stopped    │
    │          │     │          │     │          │     │              │
    │ (booting)│     │(billed)  │     │          │     │(not billed   │
    │          │     │          │     │          │     │ for compute) │
    └──────────┘     └─────┬────┘     └──────────┘     └──────┬───────┘
                           │                                   │
                           │         ┌──────────────────┐      │
                           │         │                  │      │
                           ▼         ▼                  │      ▼
                     ┌──────────┐           ┌──────────────────────┐
                     │Shutting  │           │      Starting        │
                     │  Down    │           │                      │
                     └────┬─────┘           └──────────────────────┘
                          │
                          ▼
                    ┌──────────┐
                    │Terminated│
                    │          │
                    │(deleted) │
                    └──────────┘

    STATE           │ BILLED?        │ CAN RECOVER?
    ────────────────┼────────────────┼──────────────
    Pending         │ No             │ N/A
    Running         │ Yes            │ N/A
    Stopping        │ No             │ N/A
    Stopped         │ No (EBS billed)│ Yes (Start)
    Shutting\-down   │ No             │ No
    Terminated      │ No             │ No
```

### Stop vs Terminate

| Action | Data | EBS Volumes | Billing | Use Case |
|:-------|:-----|:------------|:--------|:---------|
| **Stop** | Preserved | Preserved | EBS only | Temporarily pause |
| **Terminate** | Lost | Deleted (default) | Stops | Permanent removal |

---

## Storage Options

### EBS (Elastic Block Store)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         EBS VOLUME TYPES                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SSD\-Backed (Random I/O)                                                    │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ gp3 (General Purpose)    │ io2 (Provisioned IOPS)                     │ │
│  │ * 3,000\-16,000 IOPS      │ * Up to 256,000 IOPS                       │ │
│  │ * 125\-1,000 MB/s         │ * 99.999% durability                       │ │
│  │ * $0.08/GB\-month         │ * $0.125/GB\-month + IOPS                   │ │
│  │ * Default choice         │ * Databases, critical apps                 │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  HDD\-Backed (Sequential I/O)                                                │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │ st1 (Throughput Opt.)    │ sc1 (Cold HDD)                             │ │
│  │ * 500 MB/s max           │ * 250 MB/s max                             │ │
│  │ * $0.045/GB\-month        │ * $0.015/GB\-month                          │ │
│  │ * Big data, log processing│ * Infrequent access                       │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Instance Store vs EBS

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  INSTANCE STORE vs EBS                                      │
├──────────────────────────────────┬──────────────────────────────────────────┤
│       INSTANCE STORE             │              EBS                          │
├──────────────────────────────────┼──────────────────────────────────────────┤
│                                  │                                          │
│  Physically attached to host     │  Network\-attached storage                │
│  ┌───────────┐                   │  ┌───────────┐     ┌───────────┐        │
│  │   EC2     │                   │  │   EC2     │────▶│   EBS     │        │
│  │ ┌───────┐ │                   │  │           │     │  Volume   │        │
│  │ │ NVMe  │ │                   │  └───────────┘     └───────────┘        │
│  │ │ Disk  │ │                   │                                          │
│  │ └───────┘ │                   │                                          │
│  └───────────┘                   │                                          │
│                                  │                                          │
│  * Very fast (NVMe)              │  * Persistent                            │
│  * Data lost on stop/terminate   │  * Data survives stop                    │
│  * Cannot detach                 │  * Can detach and attach                 │
│  * Free (included)               │  * Pay per GB                            │
│  * Use for: cache, temp data     │  * Use for: OS, databases, apps          │
│                                  │                                          │
└──────────────────────────────────┴──────────────────────────────────────────┘
```

---

## Networking

### ENI (Elastic Network Interface)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EC2 NETWORKING COMPONENTS                                │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                         EC2 Instance                                 │
    │  ┌────────────────────────────────────────────────────────────────┐ │
    │  │                   Primary ENI (eth0)                            │ │
    │  │  * Private IP: 10.0.1.50                                        │ │
    │  │  * (Optional) Public IP: 54.123.45.67                           │ │
    │  │  * (Optional) Elastic IP: 52.200.100.50                         │ │
    │  │  * MAC Address: 0a:1b:2c:3d:4e:5f                               │ │
    │  │  * Security Groups: [sg\-web, sg\-app]                            │ │
    │  └────────────────────────────────────────────────────────────────┘ │
    │                                                                      │
    │  ┌────────────────────────────────────────────────────────────────┐ │
    │  │                Secondary ENI (eth1) \- Optional                  │ │
    │  │  * Private IP: 10.0.2.100                                       │ │
    │  │  * Different subnet possible                                    │ │
    │  │  * Different security groups                                    │ │
    │  └────────────────────────────────────────────────────────────────┘ │
    └─────────────────────────────────────────────────────────────────────┘

    USE CASES for multiple ENIs:
    * Management network separation
    * Network appliances (firewalls)
    * Failover (move ENI to new instance)
```

### IP Address Types

| Type | Description | Persistence | Cost |
|:-----|:------------|:------------|:-----|
| **Private IP** | Internal VPC communication | Until terminated | Free |
| **Public IP** | Internet access | Changes on stop/start | Free |
| **Elastic IP** | Static public IP | Until released | Free when attached |

---

## Security

### Security Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EC2 SECURITY LAYERS                                      │
└─────────────────────────────────────────────────────────────────────────────┘

    LAYER 1: Network Level
    ┌─────────────────────────────────────────────────────────────────────┐
    │  * VPC isolation                                                     │
    │  * NACLs (subnet level)                                              │
    │  * Private subnets for sensitive instances                           │
    └─────────────────────────────────────────────────────────────────────┘

    LAYER 2: Instance Level
    ┌─────────────────────────────────────────────────────────────────────┐
    │  * Security Groups (instance level firewall)                         │
    │  * Limit open ports                                                  │
    │  * Use Security Group references (not IP ranges)                     │
    └─────────────────────────────────────────────────────────────────────┘

    LAYER 3: OS Level
    ┌─────────────────────────────────────────────────────────────────────┐
    │  * Key pairs for SSH (never use passwords)                           │
    │  * Regular patching                                                  │
    │  * Host\-based firewall                                               │
    │  * Disable root login                                                │
    └─────────────────────────────────────────────────────────────────────┘

    LAYER 4: Application Level
    ┌─────────────────────────────────────────────────────────────────────┐
    │  * WAF for web applications                                          │
    │  * Input validation                                                  │
    │  * HTTPS/TLS encryption                                              │
    └─────────────────────────────────────────────────────────────────────┘
```

### Key Pairs

```bash
# Create key pair
aws ec2 create-key-pair --key-name my-key --query 'KeyMaterial' --output text > my-key.pem

# Set permissions (Linux/Mac)
chmod 400 my-key.pem

# Connect to instance
ssh -i my-key.pem ec2-user@<public-ip>
```

---

## Pricing Models

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EC2 PRICING COMPARISON                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                 ON\-DEMAND  RESERVED   SAVINGS PLAN  SPOT                    │
│  ───────────────────────────────────────────────────────────────────────   │
│  Commitment      None       1\-3 years   1\-3 years   None                   │
│  Savings         0%         Up to 72%   Up to 72%   Up to 90%              │
│  Flexibility     High       Low         Medium      Medium                  │
│  Interruption    No         No          No          Yes                     │
│  Best For        Testing    Steady      Variable    Flexible               │
│                  Variable   workloads   workloads   workloads              │
│                                                                             │
│  COST EXAMPLE (m5.large, us\-east\-1, 1 year):                               │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                                                                    │    │
│  │  On\-Demand:     $0.096/hr = ~$841/year  ████████████████████ 100% │    │
│  │  Reserved:      $0.058/hr = ~$508/year  ████████████         60%  │    │
│  │  Savings Plan:  $0.058/hr = ~$508/year  ████████████         60%  │    │
│  │  Spot:          ~$0.029/hr = ~$254/year ██████               30%  │    │
│  │                                                                    │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Spot Instances Deep Dive

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SPOT INSTANCE INTERRUPTION FLOW                          │
└─────────────────────────────────────────────────────────────────────────────┘

    AWS needs capacity back
           │
           ▼
    ┌─────────────────┐
    │ 2\-minute warning│     What you can do:
    │ sent to instance│     * Save state
    └────────┬────────┘     * Checkpoint work
             │              * Graceful shutdown
             ▼
    ┌─────────────────┐
    │   Instance      │
    │  Terminated     │
    └─────────────────┘

    STRATEGIES for Spot:
    * Use for stateless workloads
    * Implement checkpointing
    * Mix with On\-Demand (Spot Fleet)
    * Use Spot Blocks for short jobs
```

---

## Auto Scaling

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AUTO SCALING ARCHITECTURE                                │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                     AUTO SCALING GROUP                               │
    │                                                                      │
    │   Launch Template                    Scaling Policies                │
    │   ┌─────────────────┐                ┌─────────────────┐            │
    │   │ * AMI ID        │                │ Target Tracking  │            │
    │   │ * Instance Type │                │ CPU = 70%        │            │
    │   │ * Security Group│                │                  │            │
    │   │ * Key Pair      │                │ Step Scaling     │            │
    │   │ * User Data     │                │ +2 if CPU > 80%  │            │
    │   └─────────────────┘                │ \-1 if CPU < 30%  │            │
    │                                      └─────────────────┘            │
    │   Capacity Settings                                                  │
    │   ┌─────────────────┐                                               │
    │   │ Min: 2          │                                               │
    │   │ Desired: 4      │     ┌───┐ ┌───┐ ┌───┐ ┌───┐                  │
    │   │ Max: 10         │     │EC2│ │EC2│ │EC2│ │EC2│                  │
    │   └─────────────────┘     └───┘ └───┘ └───┘ └───┘                  │
    │                            Currently: 4 instances                    │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
    ┌─────────────────────────────────────────────────────────────────────┐
    │                      LOAD BALANCER                                   │
    │              (Distributes traffic to instances)                      │
    └─────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

### Industry Standards

| Category | Best Practice |
|:---------|:--------------|
| **Instance Selection** | Right\-size instances, use compute optimizer |
| **Availability** | Multi\-AZ deployment, use Auto Scaling |
| **Security** | IMDSv2, no SSH in production, use SSM |
| **Cost** | Reserved/Savings Plan for steady, Spot for flexible |
| **Monitoring** | CloudWatch detailed monitoring, alarms |
| **Patching** | Use SSM Patch Manager, golden AMI strategy |
| **Access** | IAM roles instead of credentials, no root |

---

## Hands\-On Examples

### Launch EC2 with AWS CLI

```bash
# Launch instance
aws ec2 run-instances \
    --image-id ami-0c55b159cbfafe1f0 \
    --instance-type t3.micro \
    --key-name my-key \
    --security-group-ids sg-12345678 \
    --subnet-id subnet-12345678 \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=my-server}]'

# Check instance status
aws ec2 describe-instances --instance-ids i-1234567890abcdef0

# Stop instance
aws ec2 stop-instances --instance-ids i-1234567890abcdef0

# Start instance
aws ec2 start-instances --instance-ids i-1234567890abcdef0

# Terminate instance
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0
```

### User Data Script (Bootstrap)

```bash
#!/bin/bash
# Install and start Apache web server
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
```

---

## Official Documentation

* [EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/)
* [EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
* [EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
* [EC2 FAQs](https://aws.amazon.com/ec2/faqs/)

---

**Next**: [S3 \- Simple Storage Service](../../04-Storage/01-S3/README.md) →
