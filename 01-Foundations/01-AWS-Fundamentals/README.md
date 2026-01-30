# AWS Fundamentals \- The Complete Foundation

> **Start Here**: This guide covers everything you need to know before diving into specific AWS services.

## Table of Contents

* [What is Cloud Computing?](#what-is-cloud-computing)
* [AWS Global Infrastructure](#aws-global-infrastructure)
* [AWS Account Structure](#aws-account-structure)
* [AWS Pricing Models](#aws-pricing-models)
* [AWS Free Tier](#aws-free-tier)
* [Essential Tools](#essential-tools)
* [Core Concepts](#core-concepts)
* [Security Fundamentals](#security-fundamentals)
* [Hands\-On: Your First Steps](#hands-on-your-first-steps)

---

## What is Cloud Computing?

### The Simple Explanation

Imagine you want to bake a cake, but you don't own an oven. You have two choices:

1. **Buy an oven** (Traditional IT): Expensive upfront, takes time, need space, maintain it yourself
2. **Rent kitchen time** (Cloud): Pay only when baking, someone else maintains it, scale up for parties

**Cloud computing = Renting computing resources over the internet**

### Types of Cloud Services

```
┌────────────────────────────────────────────────────────────────────────────┐
│                      CLOUD SERVICE MODELS                                  │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                │
│   │              │    │              │    │              │                │
│   │    IaaS      │    │    PaaS      │    │    SaaS      │                │
│   │              │    │              │    │              │                │
│   │  You manage: │    │  You manage: │    │  You manage: │                │
│   │  \- Apps      │    │  \- Apps      │    │  \- Nothing   │                │
│   │  \- Runtime   │    │              │    │    (just use) │                │
│   │  \- OS        │    │              │    │              │                │
│   │              │    │              │    │              │                │
│   │  AWS gives:  │    │  AWS gives:  │    │  AWS gives:  │                │
│   │  \- VMs       │    │  \- Runtime   │    │  \- Everything│                │
│   │  \- Storage   │    │  \- OS        │    │              │                │
│   │  \- Network   │    │  \- VMs       │    │              │                │
│   │              │    │  \- Storage   │    │              │                │
│   └──────────────┘    └──────────────┘    └──────────────┘                │
│                                                                            │
│   Examples:           Examples:           Examples:                        │
│   \- EC2              \- Elastic Beanstalk \- WorkMail                       │
│   \- S3               \- RDS               \- Chime                          │
│   \- VPC              \- Lambda            \- QuickSight                     │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

### Cloud Deployment Models

| Model | Description | Use Case |
|:------|:------------|:---------|
| **Public Cloud** | Resources shared across customers | Most applications |
| **Private Cloud** | Dedicated infrastructure | Compliance\-heavy industries |
| **Hybrid Cloud** | Mix of public and on\-premise | Migration, specific workloads |
| **Multi\-Cloud** | Multiple cloud providers | Avoid vendor lock\-in |

---

## AWS Global Infrastructure

### Understanding Regions and Availability Zones

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AWS GLOBAL INFRASTRUCTURE                           │
└─────────────────────────────────────────────────────────────────────────────┘

                              WORLD MAP (Simplified)
    ┌──────────────────────────────────────────────────────────────────────┐
    │                                                                      │
    │     🌍 EUROPE              🌏 ASIA                                    │
    │     \- eu\-west\-1           \- ap\-southeast\-1                          │
    │     \- eu\-central\-1        \- ap\-northeast\-1                          │
    │                                                                      │
    │                           🌎 NORTH AMERICA                            │
    │     🌍 SOUTH AMERICA       \- us\-east\-1 (N. Virginia)                 │
    │     \- sa\-east\-1           \- us\-west\-2 (Oregon)                      │
    │                                                                      │
    └──────────────────────────────────────────────────────────────────────┘

                            DRILLING DOWN INTO A REGION
    ┌──────────────────────────────────────────────────────────────────────┐
    │                     REGION: us\-east\-1 (N. Virginia)                  │
    │  ┌────────────────────────────────────────────────────────────────┐  │
    │  │                                                                │  │
    │  │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │  │
    │  │   │     AZ\-1     │  │     AZ\-2     │  │     AZ\-3     │        │  │
    │  │   │  us\-east\-1a  │  │  us\-east\-1b  │  │  us\-east\-1c  │        │  │
    │  │   │              │  │              │  │              │        │  │
    │  │   │  Data Center │  │  Data Center │  │  Data Center │        │  │
    │  │   │  Data Center │  │  Data Center │  │  Data Center │        │  │
    │  │   │  Data Center │  │              │  │              │        │  │
    │  │   └──────────────┘  └──────────────┘  └──────────────┘        │  │
    │  │         │                  │                  │                │  │
    │  │         └──────────────────┼──────────────────┘                │  │
    │  │                  High\-speed, redundant connections             │  │
    │  │                       (< 1ms latency)                          │  │
    │  └────────────────────────────────────────────────────────────────┘  │
    └──────────────────────────────────────────────────────────────────────┘
```

### Key Terminology

| Term | Definition | Why It Matters |
|:-----|:-----------|:---------------|
| **Region** | Geographic area with multiple data centers | Data residency, latency |
| **Availability Zone (AZ)** | Isolated data center(s) within a region | High availability |
| **Edge Location** | CDN endpoints for content delivery | Low latency for users |
| **Local Zone** | Extension of region for ultra\-low latency | Real\-time applications |

### Choosing a Region

Consider these factors:

1. **Compliance**: Some data must stay in specific countries
2. **Latency**: Choose region closest to users
3. **Service availability**: Not all services available everywhere
4. **Cost**: Prices vary by region (us\-east\-1 usually cheapest)

```
┌─────────────────────────────────────────────────────────────────┐
│                    REGION SELECTION FLOWCHART                   │
└─────────────────────────────────────────────────────────────────┘

Start
  │
  ▼
┌─────────────────────────┐     Yes    ┌─────────────────────────┐
│ Data residency          │───────────▶│ Use required region     │
│ requirements?           │            └─────────────────────────┘
└───────────┬─────────────┘
            │ No
            ▼
┌─────────────────────────┐     Yes    ┌─────────────────────────┐
│ Need specific services  │───────────▶│ Check service           │
│ (Bedrock, etc.)?        │            │ availability            │
└───────────┬─────────────┘            └─────────────────────────┘
            │ No
            ▼
┌─────────────────────────┐
│ Choose closest region   │
│ to your users           │
└─────────────────────────┘
```

---

## AWS Account Structure

### Single Account vs Multi\-Account

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AWS ACCOUNT STRATEGIES                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SINGLE ACCOUNT (Small teams/learning)    MULTI\-ACCOUNT (Enterprise)       │
│                                                                             │
│  ┌─────────────────────────┐             ┌─────────────────────────┐       │
│  │     AWS Account         │             │    AWS Organization     │       │
│  │  ┌──────┐ ┌──────┐     │             │         (Root)          │       │
│  │  │ Dev  │ │ Prod │     │             └───────────┬─────────────┘       │
│  │  └──────┘ └──────┘     │                         │                      │
│  │                        │             ┌───────────┼───────────┐          │
│  │  * Simple              │             │           │           │          │
│  │  * Lower cost          │             ▼           ▼           ▼          │
│  │  * Limited isolation   │         ┌───────┐  ┌───────┐  ┌───────┐       │
│  └─────────────────────────┘         │  Dev  │  │ Stage │  │ Prod  │       │
│                                      │Account│  │Account│  │Account│       │
│                                      └───────┘  └───────┘  └───────┘       │
│                                      * Strong isolation                     │
│                                      * Better security                      │
│                                      * Separate billing                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Root User vs IAM User

> ⚠️ **CRITICAL**: Never use root user for daily tasks!

| Aspect | Root User | IAM User |
|:-------|:----------|:---------|
| **Access** | Full account access | Configurable permissions |
| **Use for** | Account setup, billing only | Daily operations |
| **MFA** | **REQUIRED** | Strongly recommended |
| **API Access** | Should be disabled | As needed |

---

## AWS Pricing Models

### The Four Pricing Models

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AWS PRICING MODELS                                   │
└─────────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│   ON\-DEMAND      │  │    RESERVED      │  │      SPOT        │  │    SAVINGS       │
│                  │  │                  │  │                  │  │     PLANS        │
├──────────────────┤  ├──────────────────┤  ├──────────────────┤  ├──────────────────┤
│                  │  │                  │  │                  │  │                  │
│  Pay by hour/    │  │  1\-3 year        │  │  Bid on unused   │  │  Commit to $     │
│  second          │  │  commitment      │  │  capacity        │  │  spend/hour      │
│                  │  │                  │  │                  │  │                  │
│  * Most flexible │  │  * Up to 72%     │  │  * Up to 90%     │  │  * Up to 72%     │
│  * No commitment │  │    savings       │  │    savings       │  │    savings       │
│  * Highest cost  │  │  * Less flexible │  │  * Can be        │  │  * More flexible │
│                  │  │                  │  │    interrupted   │  │    than Reserved │
│                  │  │                  │  │                  │  │                  │
│  Best for:       │  │  Best for:       │  │  Best for:       │  │  Best for:       │
│  \- Testing       │  │  \- Steady        │  │  \- Batch jobs    │  │  \- Variable      │
│  \- Unpredictable │  │    workloads     │  │  \- Fault\-tolerant│  │    workloads     │
│    workloads     │  │  \- Known usage   │  │    applications  │  │                  │
│                  │  │                  │  │                  │  │                  │
└──────────────────┘  └──────────────────┘  └──────────────────┘  └──────────────────┘

                         COST COMPARISON (Example: m5.large)

    On\-Demand:     $0.096/hr  ████████████████████████████████████████ 100%
    Savings Plan:  $0.058/hr  ████████████████████████                  60%
    Reserved:      $0.058/hr  ████████████████████████                  60%
    Spot:          $0.029/hr  ████████████                              30%
```

### Free Tier Types

| Type | Description | Example |
|:-----|:------------|:--------|
| **Always Free** | Never expires | Lambda: 1M requests/month |
| **12 Months Free** | First year only | EC2: 750 hrs/month t2.micro |
| **Trials** | Short\-term trials | SageMaker: 2 months |

---

## AWS Free Tier

### What's Included (12 Months)

| Service | Free Tier Limit |
|:--------|:----------------|
| **EC2** | 750 hours/month of t2.micro or t3.micro |
| **S3** | 5 GB storage |
| **RDS** | 750 hours/month of db.t2.micro or db.t3.micro |
| **Lambda** | 1 million requests/month (always free) |
| **CloudWatch** | 10 custom metrics, 10 alarms |
| **DynamoDB** | 25 GB storage (always free) |

### Avoiding Unexpected Charges

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     FREE TIER GOTCHAS TO AVOID                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. WRONG REGION                                                            │
│     \- Free tier applies per account, not per region                         │
│     \- Running t2.micro in us\-east\-1 AND us\-west\-2 = 2x hours              │
│                                                                             │
│  2. WRONG INSTANCE TYPE                                                     │
│     \- t2.micro is free, t2.small is NOT                                     │
│     \- Always verify instance type before launching                          │
│                                                                             │
│  3. FORGOTTEN RESOURCES                                                     │
│     \- EBS volumes persist after EC2 termination                             │
│     \- Elastic IPs cost money when NOT attached                              │
│     \- NAT Gateways cost ~$0.045/hour (not free!)                            │
│                                                                             │
│  4. DATA TRANSFER                                                           │
│     \- Data IN is free                                                       │
│     \- Data OUT charges apply after 100GB/month                              │
│                                                                             │
│  TIP: Set up billing alerts at $0.01, $1, $10, $50                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Essential Tools

### AWS Management Console

The web\-based GUI at https://console.aws.amazon.com

**Pros**: Visual, beginner\-friendly, good for exploration
**Cons**: Not repeatable, slow for complex tasks

### AWS CLI (Command Line Interface)

```bash
# Install AWS CLI
# macOS
brew install awscli

# Windows
# Download from https://aws.amazon.com/cli/

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Configure credentials
aws configure
# Enter: Access Key ID, Secret Access Key, Region (us-east-1), Output (json)

# Test connection
aws sts get-caller-identity
```

### AWS SDKs

Code libraries for your favorite language:

| Language | SDK |
|:---------|:----|
| Python | boto3 |
| JavaScript | aws\-sdk |
| Java | AWS SDK for Java |
| Go | aws\-sdk\-go |
| .NET | AWS SDK for .NET |

### Infrastructure as Code (IaC)

| Tool | Description | When to Use |
|:-----|:------------|:------------|
| **CloudFormation** | AWS native IaC | AWS\-only environments |
| **CDK** | Code\-based CloudFormation | Developers who prefer code |
| **Terraform** | Multi\-cloud IaC | Multi\-cloud environments |
| **Pulumi** | Multi\-language IaC | Modern infrastructure |

---

## Core Concepts

### ARN (Amazon Resource Name)

Every AWS resource has a unique identifier:

```
arn:aws:service:region:account-id:resource-type/resource-id

Examples:
arn:aws:s3:::my-bucket
arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0
arn:aws:iam::123456789012:user/johndoe
arn:aws:rds:us-east-1:123456789012:db:mydb
```

### Tags

Key\-value pairs for organizing resources:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         TAGGING BEST PRACTICES                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  REQUIRED TAGS (Industry Standard):                                         │
│  ┌─────────────────────┬────────────────────────────────────────────┐      │
│  │ Tag Key             │ Example Values                              │      │
│  ├─────────────────────┼────────────────────────────────────────────┤      │
│  │ Environment         │ dev, staging, prod                         │      │
│  │ Project             │ mypath, website, api                       │      │
│  │ Owner               │ team\-platform, john@company.com            │      │
│  │ CostCenter          │ engineering, marketing                     │      │
│  │ Application         │ frontend, backend, database                │      │
│  └─────────────────────┴────────────────────────────────────────────┘      │
│                                                                             │
│  WHY TAG?                                                                   │
│  * Cost allocation \- Know what costs what                                   │
│  * Access control \- IAM policies can use tags                               │
│  * Automation \- Scripts can target tagged resources                         │
│  * Compliance \- Track resources by regulation                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Resource Limits (Service Quotas)

AWS has default limits on resources. Examples:

| Service | Default Limit | Can Increase? |
|:--------|:--------------|:--------------|
| VPCs per region | 5 | Yes |
| EC2 instances | Varies by type | Yes |
| S3 buckets | 100 per account | Yes |
| IAM users | 5,000 | No |

---

## Security Fundamentals

### Shared Responsibility Model

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SHARED RESPONSIBILITY MODEL                              │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                        CUSTOMER RESPONSIBILITY                              │
│                     "Security IN the Cloud"                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Customer Data                                                       │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │  Platform, Applications, Identity & Access Management                │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │  Operating System, Network & Firewall Configuration                  │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │  Client\-side Data      Server\-side         Networking Traffic       │   │
│  │  Encryption            Encryption           Protection              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────────────────┐
│                          AWS RESPONSIBILITY                                 │
│                       "Security OF the Cloud"                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Software: Compute, Storage, Database, Networking                    │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │  Hardware/AWS Global Infrastructure                                  │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │  Regions        Availability Zones        Edge Locations             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Security Best Practices

1. **Never use root account** for daily tasks
2. **Enable MFA** on all accounts
3. **Use IAM roles** instead of access keys when possible
4. **Follow principle of least privilege**
5. **Encrypt data** at rest and in transit
6. **Enable CloudTrail** for audit logging
7. **Use VPC** for network isolation
8. **Regular security audits** with AWS tools

---

## Hands\-On: Your First Steps

### Step 1: Create AWS Account

1. Go to https://aws.amazon.com
2. Click "Create an AWS Account"
3. Provide email, password, account name
4. Add payment method (won't be charged for free tier)
5. Verify phone number
6. Select support plan (Free/Basic)

### Step 2: Secure Your Account

```bash
# In AWS Console:

# 1. Enable MFA on root account
# IAM → Dashboard → Add MFA for root user

# 2. Create IAM Admin User
# IAM → Users → Create user
# - Username: admin
# - Enable Console access
# - Attach policy: AdministratorAccess
# - Download credentials

# 3. Create billing alarm
# CloudWatch → Alarms → Create alarm
# - Metric: EstimatedCharges
# - Threshold: $1
# - Notification: Your email
```

### Step 3: Install and Configure CLI

```bash
# After installing AWS CLI:

# Configure with your IAM user credentials
aws configure

# Output:
# AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
# AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
# Default region name [None]: us-east-1
# Default output format [None]: json

# Verify connection
aws sts get-caller-identity
# Should return your account ID and user ARN
```

### Step 4: Create Your First S3 Bucket

```bash
# Create bucket (name must be globally unique)
aws s3 mb s3://my-first-bucket-devang-2024

# Upload a file
echo "Hello AWS!" > hello.txt
aws s3 cp hello.txt s3://my-first-bucket-devang-2024/

# List bucket contents
aws s3 ls s3://my-first-bucket-devang-2024/

# Download file
aws s3 cp s3://my-first-bucket-devang-2024/hello.txt downloaded.txt

# Clean up
aws s3 rm s3://my-first-bucket-devang-2024/hello.txt
aws s3 rb s3://my-first-bucket-devang-2024
```

---

## Common Abbreviations

| Abbreviation | Full Form |
|:-------------|:----------|
| **AZ** | Availability Zone |
| **ARN** | Amazon Resource Name |
| **IAM** | Identity and Access Management |
| **VPC** | Virtual Private Cloud |
| **EC2** | Elastic Compute Cloud |
| **S3** | Simple Storage Service |
| **RDS** | Relational Database Service |
| **ECS** | Elastic Container Service |
| **EKS** | Elastic Kubernetes Service |
| **ALB** | Application Load Balancer |
| **NLB** | Network Load Balancer |
| **NAT** | Network Address Translation |
| **CDN** | Content Delivery Network |
| **SG** | Security Group |
| **NACL** | Network Access Control List |

---

## Official Documentation

* [AWS Getting Started](https://aws.amazon.com/getting-started/)
* [AWS Documentation Home](https://docs.aws.amazon.com/)
* [AWS Architecture Center](https://aws.amazon.com/architecture/)
* [AWS Well\-Architected Labs](https://wellarchitectedlabs.com/)
* [AWS Skill Builder (Free Training)](https://explore.skillbuilder.aws/)

---

**Next**: [IAM \- Identity and Access Management](../02-IAM/README.md) →
