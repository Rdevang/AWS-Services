# AWS Services Learning Guide

> **From Zero to AWS Professional** \- A comprehensive guide organized for optimal learning progression.

## What is AWS?

**Amazon Web Services (AWS)** is the world's leading cloud computing platform, providing on\-demand computing resources over the internet.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRADITIONAL vs CLOUD                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   TRADITIONAL (On\-Premise):          CLOUD (AWS):                          │
│                                                                             │
│   * Buy servers upfront               * Pay only for what you use           │
│   * Guess capacity needs              * Scale up/down instantly             │
│   * Maintain hardware                 * AWS maintains everything            │
│   * Fixed costs                       * Variable costs                      │
│   * Months to deploy                  * Minutes to deploy                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Learning Path

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AWS LEARNING ROADMAP                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PHASE 1: FOUNDATIONS (Start Here!)                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  01\-Foundations/                                                     │   │
│  │    ├── AWS\-Fundamentals  ← What is cloud? Regions, accounts          │   │
│  │    └── IAM               ← Identity & permissions (CRITICAL!)        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│           │                                                                 │
│           ▼                                                                 │
│  PHASE 2: CORE INFRASTRUCTURE                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  02\-Networking/    03\-Compute/    04\-Storage/    05\-Database/       │   │
│  │    └── VPC           └── EC2         ├── S3         └── RDS          │   │
│  │    (Network base)    (Servers)       └── EFS        (PostgreSQL)     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│           │                                                                 │
│           ▼                                                                 │
│  PHASE 3: SECURITY DEEP DIVE                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  06\-Security/                                                        │   │
│  │    ├── KMS              ← Encryption keys                            │   │
│  │    ├── Secrets\-Manager  ← Store passwords/API keys                   │   │
│  │    └── Cognito          ← User authentication                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│           │                                                                 │
│           ▼                                                                 │
│  PHASE 4: CONTAINERS (Modern Deployment)                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  07\-Containers/                                                      │   │
│  │    ├── ECR     ← Docker image registry                               │   │
│  │    ├── ECS     ← Container orchestration                             │   │
│  │    ├── Fargate ← Serverless containers                               │   │
│  │    └── ALB     ← Load balancing                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│           │                                                                 │
│           ▼                                                                 │
│  PHASE 5: OBSERVABILITY                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  08\-Monitoring/                                                      │   │
│  │    ├── CloudWatch\-Logs      ← Centralized logging                    │   │
│  │    ├── CloudWatch\-Metrics   ← Performance monitoring                 │   │
│  │    └── CloudWatch\-Dashboard ← Visualization                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│           │                                                                 │
│           ▼                                                                 │
│  PHASE 6: ADVANCED                                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  02\-Networking/         09\-Serverless\-CICD/                          │   │
│  │    ├── VPC\-Endpoints       ├── Lambda      ← Serverless functions    │   │
│  │    ├── VPC\-Flow\-Logs       ├── EventBridge ← Event routing           │   │
│  │    └── Cloud\-Map           └── CodeBuild   ← CI/CD builds            │   │
│  │                                                                      │   │
│  │  10\-AI\-ML/              11\-Messaging/                                │   │
│  │    └── Bedrock             └── SES         ← Email service           │   │
│  │        (AI models)                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```
AWS Services/
│
├── 01-Foundations/                    ← START HERE
│   ├── 01-AWS-Fundamentals/           Cloud basics, regions, pricing
│   └── 02-IAM/                        Users, roles, policies
│
├── 02-Networking/                     ← Network foundation
│   ├── 01-VPC/                        Virtual Private Cloud
│   ├── 02-VPC-Endpoints/              Private AWS connectivity
│   ├── 03-VPC-Flow-Logs/              Network traffic logging
│   └── 04-Cloud-Map/                  Service discovery
│
├── 03-Compute/                        ← Basic compute
│   └── 01-EC2/                        Virtual machines
│
├── 04-Storage/                        ← Data storage
│   ├── 01-S3/                         Object storage
│   └── 02-EFS/                        Shared file system
│
├── 05-Database/                       ← Databases
│   └── 01-RDS/                        PostgreSQL, MySQL
│
├── 06-Security/                       ← Security services
│   ├── 01-KMS/                        Encryption keys
│   ├── 02-Secrets-Manager/            Password/secret storage
│   └── 03-Cognito/                    User authentication
│
├── 07-Containers/                     ← Container deployment
│   ├── 01-ECR/                        Docker registry
│   ├── 02-ECS/                        Container orchestration
│   ├── 03-Fargate/                    Serverless containers
│   └── 04-ALB/                        Load balancer
│
├── 08-Monitoring/                     ← Observability
│   ├── 01-CloudWatch-Logs/            Log management
│   ├── 02-CloudWatch-Metrics-Alarms/  Metrics & alerts
│   └── 03-CloudWatch-Dashboard/       Dashboards
│
├── 09-Serverless-CICD/                ← Automation
│   ├── 01-Lambda/                     Serverless functions
│   ├── 02-EventBridge/                Event scheduling
│   └── 03-CodeBuild/                  Build automation
│
├── 10-AI-ML/                          ← Artificial Intelligence
│   └── 01-Bedrock/                    Foundation models
│
└── 11-Messaging/                      ← Communication
    └── 01-SES/                        Email service
```

---

## Quick Start Checklist

- [ ] **Read**: `01-Foundations/01-AWS-Fundamentals/` \- Understand cloud basics
- [ ] **Create**: AWS Free Tier account at https://aws.amazon.com/free
- [ ] **Learn**: `01-Foundations/02-IAM/` \- This is CRITICAL for everything else
- [ ] **Practice**: `02-Networking/01-VPC/` \- Create your first VPC
- [ ] **Build**: Follow the learning path above

---

## Typical Web Application Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AWS ARCHITECTURE (Typical Web App)                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   INTERNET                                                                  │
│       │                                                                     │
│       ▼                                                                     │
│   ┌───────────────────────────────────────────────────────────────┐        │
│   │                    VPC (Your Private Network)                  │        │
│   │                                                                │        │
│   │   ┌────────────────────────────────────────────────────────┐  │        │
│   │   │              PUBLIC SUBNETS                             │  │        │
│   │   │                                                         │  │        │
│   │   │   ┌─────────────────────────────────────────────────┐  │  │        │
│   │   │   │         Application Load Balancer (ALB)          │  │  │        │
│   │   │   │         Distributes traffic to containers        │  │  │        │
│   │   │   └─────────────────────────────────────────────────┘  │  │        │
│   │   │                          │                              │  │        │
│   │   └──────────────────────────│──────────────────────────────┘  │        │
│   │                              │                                 │        │
│   │   ┌──────────────────────────│──────────────────────────────┐  │        │
│   │   │              PRIVATE SUBNETS                             │  │        │
│   │   │                          │                               │  │        │
│   │   │   ┌──────────────────────▼──────────────────────────┐   │  │        │
│   │   │   │              ECS/Fargate (Containers)            │   │  │        │
│   │   │   │   ┌─────────┐  ┌─────────┐  ┌─────────┐         │   │  │        │
│   │   │   │   │  API    │  │  API    │  │  API    │         │   │  │        │
│   │   │   │   │ Task 1  │  │ Task 2  │  │ Task 3  │         │   │  │        │
│   │   │   │   └─────────┘  └─────────┘  └─────────┘         │   │  │        │
│   │   │   └─────────────────────────────────────────────────┘   │  │        │
│   │   │                          │                               │  │        │
│   │   │   ┌──────────────────────▼──────────────────────────┐   │  │        │
│   │   │   │                 RDS (Database)                   │   │  │        │
│   │   │   │                  PostgreSQL                      │   │  │        │
│   │   │   └─────────────────────────────────────────────────┘   │  │        │
│   │   │                                                          │  │        │
│   │   └──────────────────────────────────────────────────────────┘  │        │
│   │                                                                │        │
│   └───────────────────────────────────────────────────────────────┘        │
│                                                                             │
│   SUPPORTING SERVICES:                                                      │
│   ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐             │
│   │    S3      │ │    ECR     │ │ CloudWatch │ │  Secrets   │             │
│   │  (Files)   │ │  (Images)  │ │   (Logs)   │ │  Manager   │             │
│   └────────────┘ └────────────┘ └────────────┘ └────────────┘             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Official AWS Resources

| Resource | URL |
|:---------|:----|
| **AWS Documentation** | https://docs.aws.amazon.com/ |
| **AWS Free Tier** | https://aws.amazon.com/free/ |
| **AWS Well\-Architected** | https://aws.amazon.com/architecture/well-architected/ |
| **AWS Pricing Calculator** | https://calculator.aws/ |

---

## Industry Best Practices

| Principle | Description |
|:----------|:------------|
| **Least Privilege** | Grant minimum permissions needed |
| **Defense in Depth** | Multiple security layers |
| **Automate Everything** | Use Infrastructure as Code |
| **Monitor Everything** | CloudWatch for all resources |
| **Plan for Failure** | Multi\-AZ, backups, disaster recovery |

---

**Start your journey**: [AWS Fundamentals](./01-Foundations/01-AWS-Fundamentals/README.md) →
