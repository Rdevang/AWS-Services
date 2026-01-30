# AWS IAM (Identity and Access Management)

> **Official Documentation**: https://docs.aws.amazon.com/iam/

## Table of Contents

* [What is IAM?](#what-is-iam)
* [Why is IAM Critical?](#why-is-iam-critical)
* [Core Concepts](#core-concepts)
* [IAM Policies](#iam-policies)
* [IAM Roles](#iam-roles)
* [Security Best Practices](#security-best-practices)
* [Policy Evaluation Logic](#policy-evaluation-logic)
* [Hands\-On Examples](#hands-on-examples)
* [Common Patterns](#common-patterns)

---

## What is IAM?

**AWS Identity and Access Management (IAM)** enables you to securely control access to AWS services and resources. It's the foundation of AWS security.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    IAM = SECURITY GUARD FOR AWS                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Think of IAM as the security system for a building:                       │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                      │  │
│   │   USER         = Employee with ID badge                              │  │
│   │   GROUP        = Department (Engineering, HR)                        │  │
│   │   ROLE         = Temporary contractor badge                          │  │
│   │   POLICY       = List of rooms they can enter                        │  │
│   │   PERMISSION   = Specific action (enter, read, modify)               │  │
│   │                                                                      │  │
│   │   Example:                                                           │  │
│   │   John (USER) in Engineering (GROUP) can:                            │  │
│   │   * Enter server room (ec2:*)                                        │  │
│   │   * Read documents (s3:GetObject)                                    │  │
│   │   * NOT access HR files (Denied)                                     │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why is IAM Critical?

| Reason | Description |
|:-------|:------------|
| **Security** | Controls who can do what in your AWS account |
| **Compliance** | Required for SOC2, HIPAA, PCI, etc. |
| **Audit** | CloudTrail logs all API calls |
| **Cost Control** | Prevent unauthorized resource creation |
| **Blast Radius** | Limit damage from compromised credentials |

---

## Core Concepts

### IAM Hierarchy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    IAM COMPONENTS                                           │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                         AWS ACCOUNT                                  │
    │                      (Root User \- NEVER USE)                         │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │                        IAM USERS                             │   │
    │   │          (Long\-term credentials for humans)                  │   │
    │   │                                                              │   │
    │   │   ┌──────────┐   ┌──────────┐   ┌──────────┐               │   │
    │   │   │   John   │   │   Jane   │   │   Bob    │               │   │
    │   │   │(Engineer)│   │  (Admin) │   │(DevOps) │               │   │
    │   │   └──────────┘   └──────────┘   └──────────┘               │   │
    │   │                                                              │   │
    │   └──────────────────────────────────────────────────────────────┘   │
    │                          │                                           │
    │   ┌──────────────────────┼───────────────────────────────────────┐   │
    │   │                GROUPS │ (Collections of users)                │   │
    │   │                      │                                        │   │
    │   │   ┌──────────────────┼──────────────────┐                    │   │
    │   │   │    Developers    │     Admins       │                    │   │
    │   │   │    [John]        │     [Jane]       │                    │   │
    │   │   │                  │                  │                    │   │
    │   │   │  Attached:       │  Attached:       │                    │   │
    │   │   │  DevPolicy       │  AdminPolicy     │                    │   │
    │   │   └──────────────────┴──────────────────┘                    │   │
    │   │                                                               │   │
    │   └───────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    │   ┌───────────────────────────────────────────────────────────────┐   │
    │   │                         IAM ROLES                              │   │
    │   │          (Temporary credentials for services/apps)             │   │
    │   │                                                                │   │
    │   │   ┌────────────────┐   ┌────────────────┐                     │   │
    │   │   │ EC2\-S3\-Role    │   │ Lambda\-Role    │                     │   │
    │   │   │ (EC2 can       │   │ (Lambda can    │                     │   │
    │   │   │  access S3)    │   │  access DynamoDB)│                    │   │
    │   │   └────────────────┘   └────────────────┘                     │   │
    │   │                                                                │   │
    │   └───────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘
```

### Users vs Roles

| Aspect | IAM User | IAM Role |
|:-------|:---------|:---------|
| **Credentials** | Long\-term (password, access keys) | Temporary (STS tokens) |
| **Best for** | Human users | Services, applications |
| **Can assume** | N/A | Yes, by users/services |
| **MFA** | Supported | Not applicable |
| **Example** | Developer logging into console | EC2 accessing S3 |

---

## IAM Policies

### Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescriptiveName",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    }
  ]
}
```

### Policy Types

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    IAM POLICY TYPES                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. IDENTITY\-BASED POLICIES (attached to users, groups, roles)              │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │ * AWS Managed: Predefined by AWS (AmazonS3ReadOnlyAccess)       │    │
│     │ * Customer Managed: Created by you                              │    │
│     │ * Inline: Embedded directly in identity                         │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  2. RESOURCE\-BASED POLICIES (attached to resources)                         │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │ * S3 Bucket Policies                                            │    │
│     │ * SQS Queue Policies                                            │    │
│     │ * KMS Key Policies                                              │    │
│     │ * Have a "Principal" element                                    │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  3. PERMISSION BOUNDARIES (maximum permissions)                             │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │ * Limits maximum permissions an identity CAN have               │    │
│     │ * Used for delegation                                           │    │
│     │ * Effective = Identity Policy ∩ Boundary                        │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  4. SERVICE CONTROL POLICIES (SCPs \- AWS Organizations)                     │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │ * Account\-level boundaries                                      │    │
│     │ * Applied to entire account                                     │    │
│     │ * Cannot grant permissions, only restrict                       │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Common Policy Examples

```json
// Read-only S3 access to specific bucket
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
```

```json
// EC2 instance management in specific region
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances",
        "ec2:DescribeInstances"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    }
  ]
}
```

---

## IAM Roles

### Role Trust Policy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    IAM ROLE COMPONENTS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   IAM ROLE = Trust Policy + Permission Policy                               │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                         IAM Role                                     │  │
│   │                                                                      │  │
│   │   ┌───────────────────────────────────────────────────────────────┐ │  │
│   │   │ TRUST POLICY (Who can assume this role?)                       │ │  │
│   │   │                                                                │ │  │
│   │   │ {                                                              │ │  │
│   │   │   "Version": "2012\-10\-17",                                     │ │  │
│   │   │   "Statement": [{                                              │ │  │
│   │   │     "Effect": "Allow",                                         │ │  │
│   │   │     "Principal": {                                             │ │  │
│   │   │       "Service": "ec2.amazonaws.com"                           │ │  │
│   │   │     },                                                         │ │  │
│   │   │     "Action": "sts:AssumeRole"                                 │ │  │
│   │   │   }]                                                           │ │  │
│   │   │ }                                                              │ │  │
│   │   └───────────────────────────────────────────────────────────────┘ │  │
│   │                                                                      │  │
│   │   ┌───────────────────────────────────────────────────────────────┐ │  │
│   │   │ PERMISSION POLICY (What can this role do?)                     │ │  │
│   │   │                                                                │ │  │
│   │   │ {                                                              │ │  │
│   │   │   "Version": "2012\-10\-17",                                     │ │  │
│   │   │   "Statement": [{                                              │ │  │
│   │   │     "Effect": "Allow",                                         │ │  │
│   │   │     "Action": "s3:GetObject",                                  │ │  │
│   │   │     "Resource": "arn:aws:s3:::my\-bucket/*"                     │ │  │
│   │   │   }]                                                           │ │  │
│   │   │ }                                                              │ │  │
│   │   └───────────────────────────────────────────────────────────────┘ │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Common Role Principals

| Principal | Trust Policy | Use Case |
|:----------|:-------------|:---------|
| **EC2** | `"Service": "ec2.amazonaws.com"` | EC2 accessing AWS |
| **Lambda** | `"Service": "lambda.amazonaws.com"` | Lambda functions |
| **ECS Tasks** | `"Service": "ecs-tasks.amazonaws.com"` | Container apps |
| **Cross\-Account** | `"AWS": "arn:aws:iam::123456:root"` | Other AWS accounts |
| **Cognito** | `"Federated": "cognito-identity.amazonaws.com"` | User federation |

---

## Security Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    IAM SECURITY BEST PRACTICES                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. NEVER USE ROOT ACCOUNT                                                  │
│     * Enable MFA immediately                                                │
│     * Use only for account\-level tasks                                      │
│     * Create admin IAM user for daily work                                  │
│                                                                             │
│  2. PRINCIPLE OF LEAST PRIVILEGE                                            │
│     * Grant only needed permissions                                         │
│     * Start with none, add as needed                                        │
│     * Use IAM Access Analyzer                                               │
│                                                                             │
│  3. USE ROLES, NOT USERS FOR APPLICATIONS                                   │
│     * EC2: Instance profiles                                                │
│     * Lambda: Execution roles                                               │
│     * ECS: Task roles                                                       │
│     * No long\-term credentials!                                             │
│                                                                             │
│  4. ENABLE MFA                                                              │
│     * All human users                                                       │
│     * Especially for privileged actions                                     │
│     * MFA delete for S3                                                     │
│                                                                             │
│  5. ROTATE CREDENTIALS                                                      │
│     * Rotate access keys every 90 days                                      │
│     * Use temporary credentials when possible                               │
│     * Audit unused credentials                                              │
│                                                                             │
│  6. USE GROUPS                                                              │
│     * Assign permissions to groups                                          │
│     * Add users to groups                                                   │
│     * Easier management and audit                                           │
│                                                                             │
│  7. AUDIT REGULARLY                                                         │
│     * IAM Credential Report                                                 │
│     * IAM Access Analyzer                                                   │
│     * CloudTrail logs                                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Policy Evaluation Logic

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    IAM POLICY EVALUATION                                    │
└─────────────────────────────────────────────────────────────────────────────┘

    API Request
         │
         ▼
    ┌─────────────────────┐
    │  Explicit DENY?     │──── Yes ────▶ DENIED
    └─────────┬───────────┘
              │ No
              ▼
    ┌─────────────────────┐
    │  SCP Allows?        │──── No ─────▶ DENIED
    │  (Organizations)    │
    └─────────┬───────────┘
              │ Yes
              ▼
    ┌─────────────────────┐
    │  Resource Policy    │──── Yes ────▶ ALLOWED
    │  Allows?            │              (if same account)
    └─────────┬───────────┘
              │ No/N/A
              ▼
    ┌─────────────────────┐
    │  Permission         │──── No ─────▶ DENIED
    │  Boundary Allows?   │
    └─────────┬───────────┘
              │ Yes
              ▼
    ┌─────────────────────┐
    │  Identity Policy    │──── No ─────▶ DENIED
    │  Allows?            │
    └─────────┬───────────┘
              │ Yes
              ▼
          ALLOWED


    KEY RULE: Explicit DENY always wins!
```

---

## Hands\-On Examples

### Create User and Group

```bash
# Create group
aws iam create-group --group-name Developers

# Attach policy to group
aws iam attach-group-policy \
    --group-name Developers \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create user
aws iam create-user --user-name john

# Add user to group
aws iam add-user-to-group \
    --user-name john \
    --group-name Developers

# Create access keys (for programmatic access)
aws iam create-access-key --user-name john
```

### Create Role for EC2

```bash
# Create trust policy file
cat > trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "ec2.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
EOF

# Create role
aws iam create-role \
    --role-name EC2-S3-Access \
    --assume-role-policy-document file://trust-policy.json

# Attach permission policy
aws iam attach-role-policy \
    --role-name EC2-S3-Access \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create instance profile
aws iam create-instance-profile \
    --instance-profile-name EC2-S3-Profile

# Add role to instance profile
aws iam add-role-to-instance-profile \
    --instance-profile-name EC2-S3-Profile \
    --role-name EC2-S3-Access
```

---

## Common Patterns

### ECS Task Role

```json
// Trust policy
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Service": "ecs-tasks.amazonaws.com"
    },
    "Action": "sts:AssumeRole"
  }]
}
```

```json
// Permission policy
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-app-bucket/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:*:*:secret:myapp/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:*:*:key/*"
    }
  ]
}
```

---

## Official Documentation

* [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/)
* [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
* [Policy Reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies.html)
* [IAM Identifiers](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html)

---

**Next**: [VPC \- Virtual Private Cloud](../../02-Networking/01-VPC/README.md) →
