# VPC Endpoints

> **Official Documentation**: https://docs.aws.amazon.com/vpc/latest/privatelink/

## Table of Contents

* [What are VPC Endpoints?](#what-are-vpc-endpoints)
* [Why Use VPC Endpoints?](#why-use-vpc-endpoints)
* [Endpoint Types](#endpoint-types)
* [Gateway Endpoints](#gateway-endpoints)
* [Interface Endpoints](#interface-endpoints)
* [Endpoint Policies](#endpoint-policies)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What are VPC Endpoints?

**VPC Endpoints** allow you to privately connect your VPC to supported AWS services without requiring an internet gateway, NAT device, VPN connection, or AWS Direct Connect.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    WITHOUT vs WITH VPC ENDPOINTS                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   WITHOUT VPC Endpoint (Traffic goes over Internet):                        │
│                                                                             │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌───────────┐  │
│   │   EC2       │───▶│    NAT      │───▶│  Internet   │───▶│    S3     │  │
│   │ (Private)   │    │   Gateway   │    │   Gateway   │    │           │  │
│   └─────────────┘    └─────────────┘    └─────────────┘    └───────────┘  │
│                                                                             │
│   * Traffic leaves VPC                                                      │
│   * NAT Gateway costs (~$0.045/GB)                                          │
│   * Internet exposure (even with AWS)                                       │
│   * Higher latency                                                          │
│                                                                             │
│   ─────────────────────────────────────────────────────────────────────    │
│                                                                             │
│   WITH VPC Endpoint (Traffic stays in AWS network):                         │
│                                                                             │
│   ┌─────────────┐    ┌─────────────────────┐    ┌───────────┐             │
│   │   EC2       │───▶│   VPC Endpoint      │───▶│    S3     │             │
│   │ (Private)   │    │   (Private Link)    │    │           │             │
│   └─────────────┘    └─────────────────────┘    └───────────┘             │
│                                                                             │
│   * Traffic stays within AWS                                                │
│   * No NAT Gateway needed (save $$$)                                        │
│   * More secure (private connection)                                        │
│   * Lower latency                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use VPC Endpoints?

| Benefit | Description |
|:--------|:------------|
| **Security** | Traffic never traverses the public internet |
| **Cost Savings** | Avoid NAT Gateway data processing charges |
| **Compliance** | Data stays within AWS network |
| **Performance** | Lower latency, higher throughput |
| **Simplicity** | No NAT or IGW required for AWS services |

---

## Endpoint Types

### Comparison

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    VPC ENDPOINT TYPES                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────────────┬────────────────────────────────────────────┐│
│  │     Gateway Endpoint      │         Interface Endpoint                 ││
│  ├───────────────────────────┼────────────────────────────────────────────┤│
│  │                           │                                            ││
│  │  Services: S3, DynamoDB   │  Services: 100+ AWS services               ││
│  │                           │  (ECR, CloudWatch, Secrets Manager, etc.)  ││
│  │                           │                                            ││
│  │  Implementation:          │  Implementation:                           ││
│  │  Route table entry        │  ENI in your subnet                        ││
│  │                           │                                            ││
│  │  Cost: FREE!              │  Cost: ~$0.01/hr + $0.01/GB                ││
│  │                           │                                            ││
│  │  Availability:            │  Availability:                             ││
│  │  Regional (highly avail.) │  Per AZ (deploy in multiple AZs)          ││
│  │                           │                                            ││
│  │  DNS:                     │  DNS:                                      ││
│  │  No change needed         │  Optional private DNS                      ││
│  │                           │                                            ││
│  └───────────────────────────┴────────────────────────────────────────────┘│
│                                                                             │
│  Third Type: Gateway Load Balancer Endpoints (for network appliances)       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Gateway Endpoints

### How Gateway Endpoints Work

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GATEWAY ENDPOINT ARCHITECTURE                            │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌──────────────────────────────────────────────────────────────────────┐
    │                              VPC                                      │
    │                                                                       │
    │   ┌─────────────────────────────────────────────────────────────┐    │
    │   │                    Private Subnet                            │    │
    │   │                                                              │    │
    │   │   ┌────────────┐                                             │    │
    │   │   │    EC2     │                                             │    │
    │   │   │            │                                             │    │
    │   │   └──────┬─────┘                                             │    │
    │   │          │                                                   │    │
    │   │          │ aws s3 ls                                         │    │
    │   │          │                                                   │    │
    │   └──────────┼───────────────────────────────────────────────────┘    │
    │              │                                                        │
    │              ▼                                                        │
    │   ┌─────────────────────────────────────────────────────────────┐    │
    │   │  Route Table                                                 │    │
    │   │  ┌─────────────────────────────────────────────────────────┐│    │
    │   │  │ Destination        │ Target                             ││    │
    │   │  ├────────────────────┼────────────────────────────────────┤│    │
    │   │  │ 10.0.0.0/16        │ local                              ││    │
    │   │  │ pl\-xxxxxx (S3)     │ vpce\-xxxxxxxx (S3 Endpoint)        ││    │
    │   │  └─────────────────────────────────────────────────────────┘│    │
    │   └─────────────────────────────────────────────────────────────┘    │
    │              │                                                        │
    │              │ Traffic routed to Gateway Endpoint                     │
    │              ▼                                                        │
    │   ┌─────────────────────────────────────────────────────────────┐    │
    │   │             Gateway Endpoint (S3)                            │    │
    │   │                      │                                       │    │
    │   └──────────────────────┼───────────────────────────────────────┘    │
    │                          │                                            │
    └──────────────────────────┼────────────────────────────────────────────┘
                               │
                               │  Private AWS Backbone
                               ▼
                        ┌────────────┐
                        │     S3     │
                        │   Service  │
                        └────────────┘
```

### Supported Services (Gateway Endpoints)

| Service | Use Case |
|:--------|:---------|
| **Amazon S3** | Object storage access |
| **Amazon DynamoDB** | NoSQL database access |

---

## Interface Endpoints

### How Interface Endpoints Work

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    INTERFACE ENDPOINT ARCHITECTURE                          │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌──────────────────────────────────────────────────────────────────────┐
    │                              VPC                                      │
    │                                                                       │
    │   ┌─────────────────────────────┐  ┌─────────────────────────────┐   │
    │   │     Private Subnet (AZ\-a)   │  │     Private Subnet (AZ\-b)   │   │
    │   │                             │  │                             │   │
    │   │   ┌──────────┐              │  │              ┌──────────┐   │   │
    │   │   │   EC2    │              │  │              │   EC2    │   │   │
    │   │   └────┬─────┘              │  │              └────┬─────┘   │   │
    │   │        │                    │  │                   │         │   │
    │   │        │                    │  │                   │         │   │
    │   │   ┌────▼─────────────────┐  │  │  ┌────────────────▼────┐   │   │
    │   │   │  Interface Endpoint  │  │  │  │  Interface Endpoint │   │   │
    │   │   │  ENI: 10.0.1.100     │  │  │  │  ENI: 10.0.2.100    │   │   │
    │   │   │  (Secrets Manager)   │  │  │  │  (Secrets Manager)  │   │   │
    │   │   └────┬─────────────────┘  │  │  └────────────┬────────┘   │   │
    │   │        │                    │  │               │            │   │
    │   └────────┼────────────────────┘  └───────────────┼────────────┘   │
    │            │                                       │                 │
    │            └───────────────────┬───────────────────┘                 │
    │                                │                                     │
    │                          AWS PrivateLink                             │
    │                                │                                     │
    └────────────────────────────────┼─────────────────────────────────────┘
                                     │
                                     ▼
                            ┌────────────────┐
                            │    Secrets     │
                            │    Manager     │
                            └────────────────┘

    PRIVATE DNS:
    * With private DNS enabled:
      secretsmanager.us\-east\-1.amazonaws.com → 10.0.1.100 (private)
    * No code changes needed!
```

### Common Interface Endpoint Services

| Service | Why You Need It |
|:--------|:----------------|
| **ECR (dkr, api)** | Pull container images without internet |
| **CloudWatch Logs** | Send logs without internet |
| **Secrets Manager** | Retrieve secrets without internet |
| **SSM** | Systems Manager for instance management |
| **STS** | Assume roles without internet |
| **KMS** | Encryption operations without internet |

---

## Endpoint Policies

Control what actions can be performed through the endpoint.

### S3 Gateway Endpoint Policy Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccessToSpecificBucket",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-app-bucket",
        "arn:aws:s3:::my-app-bucket/*"
      ]
    },
    {
      "Sid": "DenyAccessToOtherBuckets",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:ResourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

### Restrict to Specific VPC

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RestrictToVPC",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:SourceVpc": "vpc-12345678"
        }
      }
    }
  ]
}
```

---

## Best Practices

### Design Recommendations

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    VPC ENDPOINT BEST PRACTICES                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. ALWAYS use Gateway Endpoints for S3/DynamoDB                            │
│     * They're FREE                                                          │
│     * No performance impact                                                 │
│                                                                             │
│  2. Interface Endpoints: Deploy in multiple AZs                             │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │   AZ\-a          AZ\-b          AZ\-c                             │    │
│     │   ┌────┐        ┌────┐        ┌────┐                            │    │
│     │   │ENI │        │ENI │        │ENI │   ← High Availability      │    │
│     │   └────┘        └────┘        └────┘                            │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  3. Enable Private DNS for seamless integration                             │
│     * No code changes needed                                                │
│     * SDK/CLI automatically use private endpoint                            │
│                                                                             │
│  4. Use endpoint policies to restrict access                                │
│     * Principle of least privilege                                          │
│     * Limit to specific resources                                           │
│                                                                             │
│  5. Security Groups for Interface Endpoints                                 │
│     * Control which resources can access the endpoint                       │
│     * Allow only necessary ports (usually HTTPS/443)                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Common Endpoints for Container Workloads

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ENDPOINTS FOR ECS/FARGATE                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Required for private container deployment:                                 │
│                                                                             │
│  ┌─────────────────────┬────────────────────────────────────────────────┐  │
│  │ Endpoint            │ Purpose                                         │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ s3 (Gateway)        │ Pull images stored in S3\-backed ECR             │  │
│  │ ecr.dkr             │ Docker pull/push operations                     │  │
│  │ ecr.api             │ ECR API calls (describe images, etc.)          │  │
│  │ logs                │ Send container logs to CloudWatch              │  │
│  │ secretsmanager      │ Retrieve secrets at runtime                    │  │
│  │ ssm                 │ SSM parameter store, session manager           │  │
│  └─────────────────────┴────────────────────────────────────────────────┘  │
│                                                                             │
│  Additional recommended:                                                    │
│  │ kms                 │ Decrypt secrets/parameters                      │  │
│  │ sts                 │ Assume IAM roles                                │  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create S3 Gateway Endpoint

```bash
# Create S3 Gateway Endpoint
aws ec2 create-vpc-endpoint \
    --vpc-id vpc-12345678 \
    --service-name com.amazonaws.us-east-1.s3 \
    --route-table-ids rtb-12345678 \
    --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=s3-endpoint}]'
```

### Create Interface Endpoint

```bash
# Create Secrets Manager Interface Endpoint
aws ec2 create-vpc-endpoint \
    --vpc-id vpc-12345678 \
    --vpc-endpoint-type Interface \
    --service-name com.amazonaws.us-east-1.secretsmanager \
    --subnet-ids subnet-11111111 subnet-22222222 \
    --security-group-ids sg-12345678 \
    --private-dns-enabled \
    --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=secretsmanager-endpoint}]'
```

### Terraform Example

```hcl
# S3 Gateway Endpoint (FREE)
resource "aws_vpc_endpoint" "s3" {
  vpc_id       = aws_vpc.main.id
  service_name = "com.amazonaws.${var.region}.s3"
  vpc_endpoint_type = "Gateway"
  
  route_table_ids = [
    aws_route_table.private.id
  ]

  tags = {
    Name = "s3-endpoint"
  }
}

# Secrets Manager Interface Endpoint
resource "aws_vpc_endpoint" "secretsmanager" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.${var.region}.secretsmanager"
  vpc_endpoint_type   = "Interface"
  
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.vpc_endpoints.id]
  private_dns_enabled = true

  tags = {
    Name = "secretsmanager-endpoint"
  }
}

# Security Group for Interface Endpoints
resource "aws_security_group" "vpc_endpoints" {
  name        = "vpc-endpoints-sg"
  description = "Security group for VPC endpoints"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.main.cidr_block]
  }

  tags = {
    Name = "vpc-endpoints-sg"
  }
}
```

---

## Pricing

| Type | Cost |
|:-----|:-----|
| **Gateway Endpoints** | FREE |
| **Interface Endpoints** | ~$0.01/hour per AZ + $0.01/GB processed |

### Cost Example

```
Interface Endpoint in 2 AZs, processing 100GB/month:

Hourly: $0.01 × 2 AZs × 730 hours = $14.60
Data:   $0.01 × 100 GB = $1.00
───────────────────────────────────
Total:  ~$15.60/month per endpoint

Compare to NAT Gateway processing 100GB:
$0.045 × 100 GB = $4.50 (data only, plus $32.85 hourly)
Total: ~$37.35/month

SAVINGS: Use Gateway Endpoint for S3 = FREE!
```

---

## Official Documentation

* [VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
* [AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/)
* [Endpoint Services](https://docs.aws.amazon.com/vpc/latest/privatelink/aws-services-privatelink-support.html)
* [Pricing](https://aws.amazon.com/privatelink/pricing/)

---

**Next**: [VPC Flow Logs](../03-VPC-Flow-Logs/README.md) →
