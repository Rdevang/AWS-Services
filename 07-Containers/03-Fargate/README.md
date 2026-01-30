# AWS Fargate

> **Official Documentation**: https://docs.aws.amazon.com/AmazonECS/latest/userguide/what-is-fargate.html

## Table of Contents

* [What is Fargate?](#what-is-fargate)
* [Why Use Fargate?](#why-use-fargate)
* [How Fargate Works](#how-fargate-works)
* [Fargate Task Configuration](#fargate-task-configuration)
* [Networking](#networking)
* [Storage](#storage)
* [Security](#security)
* [Fargate Spot](#fargate-spot)
* [Best Practices](#best-practices)
* [Pricing](#pricing)

---

## What is Fargate?

**AWS Fargate** is a serverless compute engine for containers. You don't manage servers \- just define your containers and run them.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EC2 LAUNCH TYPE vs FARGATE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   WITH EC2 (Traditional):                                                   │
│                                                                             │
│   You: "I need to run containers"                                           │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  1. Choose EC2 instance type                                         │  │
│   │  2. Configure AMI                                                    │  │
│   │  3. Set up auto\-scaling for EC2                                      │  │
│   │  4. Manage capacity                                                  │  │
│   │  5. Patch and update OS                                              │  │
│   │  6. Monitor instance health                                          │  │
│   │  7. THEN deploy containers                                           │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ─────────────────────────────────────────────────────────────────────    │
│                                                                             │
│   WITH FARGATE (Serverless):                                                │
│                                                                             │
│   You: "I need to run containers"                                           │
│   Fargate: "Just give me the container, I'll handle the rest"               │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  1. Define container (CPU, memory, image)                            │  │
│   │  2. Run it                                                           │  │
│   │                                                                      │  │
│   │  ✅ No servers to manage                                             │  │
│   │  ✅ No capacity planning                                             │  │
│   │  ✅ No patching                                                      │  │
│   │  ✅ Pay only for what you use                                        │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use Fargate?

| Benefit | Description |
|:--------|:------------|
| **No Server Management** | Focus on applications, not infrastructure |
| **Right\-sized Resources** | Pay exactly for CPU/memory you request |
| **Security Isolation** | Each task runs in its own kernel |
| **Seamless Scaling** | Scale from 0 to thousands of tasks |
| **Built\-in Integrations** | Works with ALB, CloudWatch, IAM |
| **Quick Deployments** | Start tasks in seconds |

---

## How Fargate Works

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FARGATE ARCHITECTURE                                     │
└─────────────────────────────────────────────────────────────────────────────┘

                              YOU PROVIDE:
    ┌─────────────────────────────────────────────────────────────────────┐
    │                                                                      │
    │   Task Definition:                                                   │
    │   * Container image                                                  │
    │   * CPU: 512 (0.5 vCPU)                                              │
    │   * Memory: 1024 MB                                                  │
    │   * Port mappings                                                    │
    │   * Environment variables                                            │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                              FARGATE PROVIDES:
    ┌─────────────────────────────────────────────────────────────────────┐
    │                        Fargate Platform                              │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │                   Isolated VM (microVM)                      │   │
    │   │                                                              │   │
    │   │   ┌────────────────────────────────────────────────────┐    │   │
    │   │   │                    Your Task                        │    │   │
    │   │   │                                                     │    │   │
    │   │   │   ┌─────────────┐    ┌─────────────┐               │    │   │
    │   │   │   │ Container 1 │    │ Container 2 │               │    │   │
    │   │   │   │    (app)    │    │  (sidecar)  │               │    │   │
    │   │   │   └─────────────┘    └─────────────┘               │    │   │
    │   │   │                                                     │    │   │
    │   │   └────────────────────────────────────────────────────┘    │   │
    │   │                                                              │   │
    │   │   * Dedicated kernel                                         │   │
    │   │   * Isolated compute                                         │   │
    │   │   * Managed networking                                       │   │
    │   └──────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    │   AWS manages:                                                       │
    │   * Provisioning    * Patching    * Scaling    * Security           │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘
```

---

## Fargate Task Configuration

### Valid CPU and Memory Combinations

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FARGATE CPU/MEMORY COMBINATIONS                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  CPU (vCPU)  │  Memory Options (GB)                                        │
│  ────────────┼───────────────────────────────────────────────────────────  │
│  0.25        │  0.5, 1, 2                                                   │
│  0.5         │  1, 2, 3, 4                                                  │
│  1           │  2, 3, 4, 5, 6, 7, 8                                         │
│  2           │  4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16               │
│  4           │  8\-30                                                        │
│  8           │  16\-60                                                       │
│  16          │  32\-120                                                      │
│                                                                             │
│  COMMON CONFIGURATIONS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Use Case              │ CPU    │ Memory │ Monthly Cost (~)          │   │
│  ├───────────────────────┼────────┼────────┼───────────────────────────┤   │
│  │ Small API/Worker      │ 0.25   │ 0.5 GB │ $9                        │   │
│  │ Medium API            │ 0.5    │ 1 GB   │ $18                       │   │
│  │ Standard Application  │ 1      │ 2 GB   │ $36                       │   │
│  │ Memory\-intensive      │ 2      │ 8 GB   │ $80                       │   │
│  │ Large workload        │ 4      │ 16 GB  │ $150                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Task Definition Example

```json
{
  "family": "web-app",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "runtimePlatform": {
    "cpuArchitecture": "X86_64",
    "operatingSystemFamily": "LINUX"
  },
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/myTaskRole",
  "containerDefinitions": [
    {
      "name": "web",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/web:v1.0.0",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 3000,
          "hostPort": 3000,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {"name": "NODE_ENV", "value": "production"}
      ],
      "secrets": [
        {
          "name": "DATABASE_URL",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:db-url"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/web-app",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "web"
        }
      }
    }
  ]
}
```

---

## Networking

### Fargate Networking (awsvpc Only)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FARGATE NETWORKING                                       │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                              VPC                                     │
    │                                                                      │
    │   ┌───────────────────────────┐   ┌───────────────────────────┐    │
    │   │    PUBLIC SUBNET (AZ\-a)   │   │    PUBLIC SUBNET (AZ\-b)   │    │
    │   │                           │   │                           │    │
    │   │   ┌─────────────────┐     │   │     ┌─────────────────┐   │    │
    │   │   │  Load Balancer  │     │   │     │  Load Balancer  │   │    │
    │   │   └────────┬────────┘     │   │     └────────┬────────┘   │    │
    │   │            │              │   │              │            │    │
    │   └────────────┼──────────────┘   └──────────────┼────────────┘    │
    │                │                                 │                  │
    │   ┌────────────┼──────────────┐   ┌──────────────┼────────────┐    │
    │   │   PRIVATE SUBNET (AZ\-a)  │   │   PRIVATE SUBNET (AZ\-b)  │    │
    │   │            │              │   │              │            │    │
    │   │   ┌────────▼────────┐     │   │     ┌────────▼────────┐   │    │
    │   │   │  Fargate Task   │     │   │     │  Fargate Task   │   │    │
    │   │   │  ┌────────────┐ │     │   │     │  ┌────────────┐ │   │    │
    │   │   │  │ Container  │ │     │   │     │  │ Container  │ │   │    │
    │   │   │  └────────────┘ │     │   │     │  └────────────┘ │   │    │
    │   │   │  ENI: 10.0.1.50│     │   │     │  ENI: 10.0.2.50│   │    │
    │   │   │  SG: sg\-abc    │     │   │     │  SG: sg\-abc    │   │    │
    │   │   └─────────────────┘     │   │     └─────────────────┘   │    │
    │   │                           │   │                           │    │
    │   └───────────────────────────┘   └───────────────────────────┘    │
    │                                                                      │
    │   KEY POINTS:                                                        │
    │   * Each task gets its own ENI with private IP                       │
    │   * Security Groups apply at task level                              │
    │   * For internet access, use NAT Gateway or assign public IP         │
    │   * For AWS services, use VPC Endpoints                              │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘
```

### Public vs Private Subnet Deployment

| Configuration | Use Case | Internet Access |
|:--------------|:---------|:----------------|
| **Private subnet + NAT** | Production workloads | Outbound only via NAT |
| **Private subnet + VPC Endpoints** | Secure, no internet | Only to AWS services |
| **Public subnet + Public IP** | Dev/test only | Direct bidirectional |

---

## Storage

### Fargate Storage Options

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FARGATE STORAGE                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  EPHEMERAL STORAGE (Default: 20 GB, Max: 200 GB)                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Temporary storage                                                 │   │
│  │  * Lost when task stops                                              │   │
│  │  * Good for: temp files, caches                                      │   │
│  │  * Included in base price (20 GB)                                    │   │
│  │  * Additional: $0.000111/GB/hour                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  EFS (Elastic File System) \- PERSISTENT STORAGE                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐            │   │
│  │  │ Fargate Task │   │ Fargate Task │   │ Fargate Task │            │   │
│  │  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘            │   │
│  │         │                  │                  │                     │   │
│  │         └──────────────────┴──────────────────┘                     │   │
│  │                           │                                         │   │
│  │                    ┌──────▼──────┐                                  │   │
│  │                    │    EFS      │                                  │   │
│  │                    │  (shared)   │                                  │   │
│  │                    └─────────────┘                                  │   │
│  │                                                                     │   │
│  │  * Persistent across task restarts                                  │   │
│  │  * Shared between tasks                                             │   │
│  │  * Good for: shared data, Redis persistence                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Security

### Security Features

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FARGATE SECURITY                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. KERNEL ISOLATION                                                        │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  Each task runs in its own microVM                               │    │
│     │  No kernel sharing between customers                             │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  2. IAM ROLES                                                               │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │                                                                  │    │
│     │  Execution Role:         Task Role:                              │    │
│     │  * Pull images from ECR  * Your app's AWS API calls              │    │
│     │  * Push logs to CW       * S3, DynamoDB, Secrets Manager         │    │
│     │  * Get secrets           * Custom permissions                    │    │
│     │                                                                  │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  3. SECURITY GROUPS                                                         │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  * Each task can have its own Security Group                     │    │
│     │  * Limit inbound to ALB only                                     │    │
│     │  * Limit outbound to required services                           │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  4. SECRETS MANAGEMENT                                                      │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  * Inject secrets from Secrets Manager                           │    │
│     │  * Inject parameters from Parameter Store                        │    │
│     │  * Never hardcode credentials                                    │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Fargate Spot

Save up to 70% with interruptible capacity.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FARGATE SPOT                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  REGULAR FARGATE         FARGATE SPOT                                       │
│  ───────────────         ────────────                                       │
│  Full price              Up to 70% discount                                 │
│  Always available        Can be interrupted                                 │
│                          2\-minute warning                                   │
│                                                                             │
│  CAPACITY PROVIDER STRATEGY:                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  "capacityProviderStrategy": [                                       │   │
│  │    {"capacityProvider": "FARGATE", "weight": 1, "base": 2},          │   │
│  │    {"capacityProvider": "FARGATE_SPOT", "weight": 3}                 │   │
│  │  ]                                                                   │   │
│  │                                                                      │   │
│  │  Result: 2 tasks always on regular Fargate                           │   │
│  │          Additional tasks: 75% Spot, 25% regular                     │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  BEST FOR:                                                                  │
│  * Batch processing                                                         │
│  * Dev/test environments                                                    │
│  * Fault\-tolerant workloads                                                 │
│  * Workloads that can handle interruption                                   │
│                                                                             │
│  NOT RECOMMENDED FOR:                                                       │
│  * Production APIs (use mix)                                                │
│  * Long\-running jobs without checkpointing                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

### Industry Standards

| Category | Best Practice |
|:---------|:--------------|
| **Resource Sizing** | Start small, use Container Insights to right\-size |
| **Networking** | Use private subnets + VPC Endpoints |
| **Security** | Task roles with least privilege |
| **Logging** | CloudWatch Logs with awslogs driver |
| **Scaling** | Use Application Auto Scaling |
| **Cost** | Mix Fargate and Fargate Spot |
| **Availability** | Deploy across multiple AZs |

---

## Pricing

### Fargate Pricing (us\-east\-1)

| Resource | Linux Price | Windows Price |
|:---------|:------------|:--------------|
| **vCPU/hour** | $0.04048 | $0.09148 |
| **GB memory/hour** | $0.004445 | $0.01005 |

### Cost Calculator

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FARGATE COST EXAMPLES                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  EXAMPLE 1: Small API (0.5 vCPU, 1 GB)                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  vCPU:   0.5 × $0.04048 × 730 hours = $14.78                        │   │
│  │  Memory: 1 × $0.004445 × 730 hours = $3.24                          │   │
│  │  ─────────────────────────────────────                              │   │
│  │  Per task/month: $18.02                                             │   │
│  │  4 tasks: $72.08/month                                              │   │
│  │                                                                      │   │
│  │  With Fargate Spot (70% savings): ~$22/month for 4 tasks            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  EXAMPLE 2: Standard App (1 vCPU, 2 GB)                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  vCPU:   1 × $0.04048 × 730 hours = $29.55                          │   │
│  │  Memory: 2 × $0.004445 × 730 hours = $6.49                          │   │
│  │  ─────────────────────────────────────                              │   │
│  │  Per task/month: $36.04                                             │   │
│  │  4 tasks: $144.16/month                                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Official Documentation

* [What is Fargate](https://docs.aws.amazon.com/AmazonECS/latest/userguide/what-is-fargate.html)
* [Fargate Task Configuration](https://docs.aws.amazon.com/AmazonECS/latest/userguide/fargate-task-defs.html)
* [Fargate Platform Versions](https://docs.aws.amazon.com/AmazonECS/latest/userguide/platform_versions.html)
* [Fargate Pricing](https://aws.amazon.com/fargate/pricing/)

---

**Next**: [ALB \- Application Load Balancer](../04-ALB/README.md) →
