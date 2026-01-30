# Amazon ECR (Elastic Container Registry)

> **Official Documentation**: https://docs.aws.amazon.com/ecr/

## Table of Contents

* [What is ECR?](#what-is-ecr)
* [Why Use ECR?](#why-use-ecr)
* [Core Concepts](#core-concepts)
* [Repository Types](#repository-types)
* [Image Security](#image-security)
* [Lifecycle Policies](#lifecycle-policies)
* [Cross\-Account and Cross\-Region](#cross-account-and-cross-region)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is ECR?

**Amazon Elastic Container Registry (ECR)** is a fully managed Docker container registry that makes it easy to store, manage, and deploy Docker container images.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ECR = DOCKER HUB, BUT PRIVATE & AWS\-NATIVE               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Docker Hub (Public):            ECR (Private AWS):                        │
│                                                                             │
│   ┌─────────────────────┐         ┌─────────────────────┐                  │
│   │     Docker Hub      │         │         ECR         │                  │
│   │  ┌───────────────┐  │         │  ┌───────────────┐  │                  │
│   │  │   nginx       │  │         │  │  myapp/api    │  │                  │
│   │  │   python      │  │         │  │  myapp/web    │  │                  │
│   │  │   node        │  │         │  │  myapp/worker │  │                  │
│   │  └───────────────┘  │         │  └───────────────┘  │                  │
│   │                     │         │                     │                  │
│   │  * Public images    │         │  * Private images   │                  │
│   │  * Rate limited     │         │  * Unlimited pulls  │                  │
│   │  * Internet access  │         │  * VPC Endpoint     │                  │
│   │  * Manual security  │         │  * Auto scanning    │                  │
│   │  * No IAM           │         │  * IAM integration  │                  │
│   └─────────────────────┘         └─────────────────────┘                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use ECR?

| Benefit | Description |
|:--------|:------------|
| **Fully Managed** | No registry infrastructure to manage |
| **AWS Integration** | Works seamlessly with ECS, EKS, Lambda |
| **Security** | IAM authentication, image scanning |
| **High Availability** | Multi\-AZ storage |
| **Encryption** | Images encrypted at rest with KMS |
| **Private** | No exposure to public internet |

---

## Core Concepts

### ECR Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ECR ARCHITECTURE                                    │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                     ECR REGISTRY                                     │
    │                (one per AWS account per region)                      │
    │                                                                      │
    │   123456789012.dkr.ecr.us\-east\-1.amazonaws.com                       │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │               REPOSITORY: myapp/api                          │   │
    │   │                                                              │   │
    │   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │   │
    │   │   │   IMAGE     │  │   IMAGE     │  │   IMAGE     │        │   │
    │   │   │  Tag: v1.0  │  │  Tag: v1.1  │  │  Tag: latest│        │   │
    │   │   │  SHA: abc123│  │  SHA: def456│  │  SHA: def456│        │   │
    │   │   └─────────────┘  └─────────────┘  └─────────────┘        │   │
    │   └──────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │               REPOSITORY: myapp/web                          │   │
    │   │                                                              │   │
    │   │   ┌─────────────┐  ┌─────────────┐                          │   │
    │   │   │   IMAGE     │  │   IMAGE     │                          │   │
    │   │   │  Tag: v2.0  │  │  Tag: latest│                          │   │
    │   │   └─────────────┘  └─────────────┘                          │   │
    │   └──────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘

    NAMING CONVENTION:
    {account}.dkr.ecr.{region}.amazonaws.com/{repository}:{tag}

    Example:
    123456789012.dkr.ecr.us\-east\-1.amazonaws.com/myapp/api:v1.0
```

### Image vs Tag vs Digest

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    IMAGE IDENTIFICATION                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  IMAGE DIGEST (Immutable):                                                  │
│  sha256:abc123def456...                                                     │
│  * Unique fingerprint of image content                                      │
│  * Never changes                                                            │
│  * Use for production deployments                                           │
│                                                                             │
│  TAG (Mutable):                                                             │
│  v1.0, latest, production                                                   │
│  * Human\-readable label                                                     │
│  * Can be moved to different images                                         │
│  * Convenient but not for production                                        │
│                                                                             │
│  EXAMPLE:                                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  Day 1: Build v1.0                                                   │   │
│  │  myapp:latest → sha256:aaa111                                        │   │
│  │  myapp:v1.0   → sha256:aaa111                                        │   │
│  │                                                                      │   │
│  │  Day 2: Build v1.1                                                   │   │
│  │  myapp:latest → sha256:bbb222  (tag moved!)                          │   │
│  │  myapp:v1.0   → sha256:aaa111  (unchanged)                           │   │
│  │  myapp:v1.1   → sha256:bbb222                                        │   │
│  │                                                                      │   │
│  │  BEST PRACTICE: Use digest or immutable tags (git SHA)               │   │
│  │  myapp:abc123def → sha256:bbb222                                     │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Repository Types

### Private vs Public

| Feature | Private Repository | Public (ECR Public) |
|:--------|:-------------------|:--------------------|
| **Access** | IAM authenticated | Public (anonymous) |
| **URL** | account.dkr.ecr.region.amazonaws.com | public.ecr.aws |
| **Use Case** | Internal images | Open source, sharing |
| **Pricing** | Storage + transfer | Free up to 500GB/month |

---

## Image Security

### Vulnerability Scanning

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ECR IMAGE SCANNING                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SCAN TYPES:                                                                │
│                                                                             │
│  1. BASIC SCANNING (Clair\-based)                                            │
│     * OS package vulnerabilities                                            │
│     * On\-push or manual                                                     │
│     * Free                                                                  │
│                                                                             │
│  2. ENHANCED SCANNING (Amazon Inspector)                                    │
│     * OS + application dependencies                                         │
│     * Continuous scanning                                                   │
│     * Additional cost                                                       │
│                                                                             │
│  SCAN WORKFLOW:                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │   Push Image → Auto Scan → Findings → EventBridge → Alert/Block     │   │
│  │                                                                      │   │
│  │   ┌──────┐    ┌──────┐    ┌────────────────┐    ┌──────────────┐   │   │
│  │   │Image │───▶│ ECR  │───▶│ Scan Findings  │───▶│ Notification │   │   │
│  │   └──────┘    │Scan  │    │ CRITICAL: 2    │    │ or Lambda    │   │   │
│  │               └──────┘    │ HIGH: 5        │    └──────────────┘   │   │
│  │                           │ MEDIUM: 12     │                        │   │
│  │                           └────────────────┘                        │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  SEVERITY LEVELS:                                                           │
│  * CRITICAL: Immediate fix required                                         │
│  * HIGH: Fix within days                                                    │
│  * MEDIUM: Fix in next sprint                                               │
│  * LOW: Fix when convenient                                                 │
│  * INFORMATIONAL: Awareness only                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Image Tag Immutability

```bash
# Enable tag immutability (recommended for production)
aws ecr put-image-tag-mutability \
    --repository-name myapp/api \
    --image-tag-mutability IMMUTABLE

# Result: Once a tag is pushed, it cannot be overwritten
# Forces use of unique tags like git SHAs
```

---

## Lifecycle Policies

Automatically clean up old images to save storage costs.

### Lifecycle Policy Example

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep last 10 production images",
      "selection": {
        "tagStatus": "tagged",
        "tagPrefixList": ["prod-"],
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": {
        "type": "expire"
      }
    },
    {
      "rulePriority": 2,
      "description": "Delete untagged images older than 1 day",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 1
      },
      "action": {
        "type": "expire"
      }
    },
    {
      "rulePriority": 3,
      "description": "Keep last 30 dev images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 30
      },
      "action": {
        "type": "expire"
      }
    }
  ]
}
```

### Lifecycle Policy Visual

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LIFECYCLE POLICY FLOW                                    │
└─────────────────────────────────────────────────────────────────────────────┘

    BEFORE (60 images):
    ┌─────────────────────────────────────────────────────────────────────┐
    │ prod\-v1.0 │ prod\-v1.1 │ ... │ prod\-v1.15 │ dev\-abc │ <untagged> │   │
    │ prod\-v1.0 │ prod\-v1.1 │ ... │ prod\-v1.15 │ dev\-def │ <untagged> │   │
    │                        ...                                           │
    └─────────────────────────────────────────────────────────────────────┘

    LIFECYCLE POLICY APPLIED:
    ┌─────────────────────────────────────────────────────────────────────┐
    │ Rule 1: Keep last 10 prod\-* images                                  │
    │ Rule 2: Delete untagged images older than 1 day                     │
    │ Rule 3: Keep last 30 images total                                   │
    └─────────────────────────────────────────────────────────────────────┘

    AFTER:
    ┌─────────────────────────────────────────────────────────────────────┐
    │ prod\-v1.6 │ prod\-v1.7 │ ... │ prod\-v1.15 │ dev\-xyz │ (30 total) │
    └─────────────────────────────────────────────────────────────────────┘
```

---

## Cross\-Account and Cross\-Region

### Cross\-Account Access

```json
// Repository policy to allow another account
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPull",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:root"
      },
      "Action": [
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:BatchCheckLayerAvailability"
      ]
    }
  ]
}
```

### Cross\-Region Replication

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ECR REPLICATION                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SOURCE REGION                      DESTINATION REGION                     │
│   (us\-east\-1)                        (eu\-west\-1)                           │
│                                                                             │
│   ┌─────────────────┐                ┌─────────────────┐                   │
│   │ ECR Repository  │   Replicate    │ ECR Repository  │                   │
│   │    myapp/api    │ ─────────────▶ │    myapp/api    │                   │
│   │   ┌─────────┐   │                │   ┌─────────┐   │                   │
│   │   │ v1.0    │   │                │   │ v1.0    │   │                   │
│   │   │ v1.1    │   │                │   │ v1.1    │   │                   │
│   │   └─────────┘   │                │   └─────────┘   │                   │
│   └─────────────────┘                └─────────────────┘                   │
│                                                                             │
│   USE CASES:                                                                │
│   * Disaster recovery                                                       │
│   * Multi\-region deployment                                                 │
│   * Latency reduction                                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

### Industry Standards

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ECR BEST PRACTICES                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. IMAGE TAGGING                                                           │
│     ✅ Use immutable tags (git SHA, build number)                          │
│     ✅ myapp:abc123def or myapp:build\-1234                                  │
│     ❌ Never use :latest in production                                      │
│                                                                             │
│  2. SECURITY                                                                │
│     ✅ Enable image scanning on push                                        │
│     ✅ Enable tag immutability                                              │
│     ✅ Use VPC Endpoints for private access                                 │
│     ✅ Implement lifecycle policies                                         │
│                                                                             │
│  3. ORGANIZATION                                                            │
│     ✅ Use namespaces: project/service                                      │
│     ✅ mypath\-prod/api, mypath\-dev/api                                      │
│     ✅ Separate repos for environments                                      │
│                                                                             │
│  4. PERFORMANCE                                                             │
│     ✅ Use multi\-stage builds for smaller images                            │
│     ✅ Layer caching in CI/CD                                               │
│     ✅ Use ECR in same region as ECS                                        │
│                                                                             │
│  5. COST                                                                    │
│     ✅ Lifecycle policies to delete old images                              │
│     ✅ Use VPC Endpoints to avoid NAT charges                               │
│     ✅ Clean up untagged images                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create Repository and Push Image

```bash
# Create repository
aws ecr create-repository \
    --repository-name myapp/api \
    --image-scanning-configuration scanOnPush=true \
    --image-tag-mutability IMMUTABLE

# Get login credentials
aws ecr get-login-password --region us-east-1 | \
    docker login --username AWS --password-stdin \
    123456789012.dkr.ecr.us-east-1.amazonaws.com

# Tag image
docker tag myapp:latest \
    123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp/api:v1.0

# Push image
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp/api:v1.0

# List images
aws ecr list-images --repository-name myapp/api
```

### Pull Image

```bash
# Login (if not already)
aws ecr get-login-password --region us-east-1 | \
    docker login --username AWS --password-stdin \
    123456789012.dkr.ecr.us-east-1.amazonaws.com

# Pull image
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp/api:v1.0
```

### Apply Lifecycle Policy

```bash
aws ecr put-lifecycle-policy \
    --repository-name myapp/api \
    --lifecycle-policy-text file://lifecycle-policy.json
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **Storage** | $0.10/GB/month |
| **Data Transfer (in)** | Free |
| **Data Transfer (out to internet)** | Standard AWS rates |
| **Data Transfer (to same region)** | Free |
| **Data Transfer (cross\-region)** | Standard AWS rates |

### Cost Example

```
Repository with 10 images (500 MB each):

Storage: 5 GB × $0.10 = $0.50/month

With 1000 pulls/month from ECS (same region): FREE

Total: ~$0.50/month per repository
```

---

## Official Documentation

* [ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/)
* [ECR API Reference](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/)
* [Image Scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)
* [ECR Pricing](https://aws.amazon.com/ecr/pricing/)

---

**Next**: [ECS \- Elastic Container Service](../02-ECS/README.md) →
