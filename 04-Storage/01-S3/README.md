# Amazon S3 (Simple Storage Service)

> **Official Documentation**: https://docs.aws.amazon.com/s3/

## Table of Contents

* [What is S3?](#what-is-s3)
* [Why Use S3?](#why-use-s3)
* [Core Concepts](#core-concepts)
* [Storage Classes](#storage-classes)
* [Security](#security)
* [Versioning](#versioning)
* [Lifecycle Policies](#lifecycle-policies)
* [Static Website Hosting](#static-website-hosting)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is S3?

**Amazon Simple Storage Service (S3)** is object storage built to store and retrieve any amount of data from anywhere. It's the backbone of AWS and one of the most important services to master.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    S3 = UNLIMITED FILE STORAGE IN THE CLOUD                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Traditional File Storage:              S3 Object Storage:                 │
│                                                                             │
│   ┌─────────────────────────────┐       ┌─────────────────────────────┐    │
│   │  File System (Hierarchical) │       │   Flat Structure            │    │
│   │                             │       │                             │    │
│   │  /documents/                │       │   my\-bucket/                │    │
│   │    └── reports/             │       │     documents/report.pdf    │    │
│   │         └── report.pdf      │       │     images/logo.png         │    │
│   │  /images/                   │       │     data/backup.zip         │    │
│   │    └── logo.png             │       │                             │    │
│   │                             │       │   Key = "documents/report.pdf"   │
│   │  Fixed size disk            │       │   Unlimited storage         │    │
│   │  Complex scaling            │       │   Automatic scaling         │    │
│   └─────────────────────────────┘       └─────────────────────────────┘    │
│                                                                             │
│   KEY POINT: S3 stores "objects" (files + metadata) in "buckets"            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use S3?

| Feature | Benefit |
|:--------|:--------|
| **Durability** | 99.999999999% (11 nines) \- designed to never lose data |
| **Availability** | 99.99% for Standard class |
| **Scalability** | Unlimited storage, no provisioning |
| **Cost** | Pay only for what you store |
| **Integration** | Works with almost every AWS service |
| **Versatile** | Static hosting, data lake, backup, archive |

---

## Core Concepts

### Buckets and Objects

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    S3 STRUCTURE                                             │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                         AWS ACCOUNT                                  │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │                    BUCKET: my\-app\-documents                  │   │
    │   │                    (globally unique name)                     │   │
    │   │                                                               │   │
    │   │   ┌───────────────────────────────────────────────────────┐  │   │
    │   │   │ OBJECT: uploads/2024/report.pdf                        │  │   │
    │   │   │                                                        │  │   │
    │   │   │ Key:      uploads/2024/report.pdf                      │  │   │
    │   │   │ Value:    [binary data of the file]                    │  │   │
    │   │   │ Metadata: Content\-Type: application/pdf                │  │   │
    │   │   │           x\-amz\-meta\-author: john                       │  │   │
    │   │   │ Size:     2.5 MB                                       │  │   │
    │   │   │ Version:  abc123 (if versioning enabled)               │  │   │
    │   │   └───────────────────────────────────────────────────────┘  │   │
    │   │                                                               │   │
    │   │   ┌───────────────────────────────────────────────────────┐  │   │
    │   │   │ OBJECT: images/logo.png                                │  │   │
    │   │   └───────────────────────────────────────────────────────┘  │   │
    │   │                                                               │   │
    │   └─────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘

    RULES:
    * Bucket names: 3\-63 chars, lowercase, globally unique
    * Object key: Up to 1,024 bytes (the "path")
    * Object size: 0 bytes to 5 TB
    * No limit on number of objects
```

### Object URL Structure

```
https://bucket-name.s3.region.amazonaws.com/key

Example:
https://my-app-documents.s3.us-east-1.amazonaws.com/uploads/2024/report.pdf
        └──────────────┘   └────────┘               └──────────────────────┘
            Bucket          Region                         Object Key
```

---

## Storage Classes

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    S3 STORAGE CLASSES                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  FREQUENTLY ACCESSED:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ S3 Standard                                                          │   │
│  │ * Default class                                                      │   │
│  │ * 99.99% availability                                                │   │
│  │ * $0.023/GB/month                                                    │   │
│  │ * Use for: active data, websites, mobile apps                        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  INFREQUENT ACCESS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ S3 Standard\-IA                         S3 One Zone\-IA               │   │
│  │ * Min 30 day storage                   * Single AZ only              │   │
│  │ * $0.0125/GB/month                     * $0.01/GB/month              │   │
│  │ * + $0.01/GB retrieval                 * + retrieval fee             │   │
│  │ * Use for: backups, DR                 * Use for: recreatable data   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ARCHIVE:                                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ S3 Glacier Instant    S3 Glacier Flexible    S3 Glacier Deep Archive│   │
│  │ Retrieval             Retrieval              │   │
│  │                                                                      │   │
│  │ * Milliseconds        * Minutes to hours     * 12\-48 hours           │   │
│  │ * $0.004/GB           * $0.0036/GB           * $0.00099/GB           │   │
│  │ * Compliance          * Archives             * 7+ year retention     │   │
│  │   archives            * Backup               * Regulatory            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  INTELLIGENT TIERING:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ S3 Intelligent\-Tiering                                               │   │
│  │ * Automatically moves objects between tiers                          │   │
│  │ * $0.0025/1,000 objects monitoring fee                               │   │
│  │ * Best for: unpredictable access patterns                            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Security

### S3 Security Model

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    S3 SECURITY LAYERS                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  LAYER 1: BLOCK PUBLIC ACCESS (Account/Bucket level)                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * BlockPublicAcls: Blocks new public ACLs                           │   │
│  │  * IgnorePublicAcls: Ignores existing public ACLs                    │   │
│  │  * BlockPublicPolicy: Blocks public bucket policies                  │   │
│  │  * RestrictPublicBuckets: Restricts access to authorized users       │   │
│  │                                                                      │   │
│  │  ⚠️  ENABLE ALL FOUR for most buckets!                               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  LAYER 2: BUCKET POLICY (Resource\-based)                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Controls WHO can do WHAT on the bucket                            │   │
│  │  * JSON policy attached to bucket                                    │   │
│  │  * Can grant cross\-account access                                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  LAYER 3: IAM POLICIES (Identity\-based)                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Attached to IAM users, groups, roles                              │   │
│  │  * Controls what AWS identities can do                               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  LAYER 4: ENCRYPTION                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  At Rest:                                                            │   │
│  │  * SSE\-S3: S3\-managed keys (default, free)                           │   │
│  │  * SSE\-KMS: KMS\-managed keys (audit trail, key control)              │   │
│  │  * SSE\-C: Customer\-provided keys                                     │   │
│  │                                                                      │   │
│  │  In Transit:                                                         │   │
│  │  * HTTPS endpoints                                                   │   │
│  │  * Enforce with bucket policy: aws:SecureTransport                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Bucket Policy Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceHTTPS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    },
    {
      "Sid": "AllowAppAccess",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/app-role"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

### Presigned URLs

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PRESIGNED URLs                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Problem: How to give temporary access to private objects?                  │
│                                                                             │
│  Solution: Presigned URLs                                                   │
│                                                                             │
│   ┌──────────────────────────────────────────────────────────────────────┐ │
│   │                                                                      │ │
│   │  1. User requests download                                           │ │
│   │     ┌────────┐                          ┌────────┐                   │ │
│   │     │  User  │ ──────────────────────▶  │  App   │                   │ │
│   │     └────────┘  "I want report.pdf"     └────────┘                   │ │
│   │                                              │                        │ │
│   │  2. App generates presigned URL              │                        │ │
│   │     ┌────────┐                               │                        │ │
│   │     │  App   │ ◀─────────────────────────────┘                        │ │
│   │     └────────┘                                                        │ │
│   │         │                                                             │ │
│   │         │ aws s3 presign s3://bucket/report.pdf \-\-expires\-in 3600     │ │
│   │         │                                                             │ │
│   │         ▼                                                             │ │
│   │  3. Returns signed URL to user                                        │ │
│   │     https://bucket.s3.amazonaws.com/report.pdf?                       │ │
│   │       X\-Amz\-Algorithm=AWS4\-HMAC\-SHA256&                               │ │
│   │       X\-Amz\-Credential=...&                                           │ │
│   │       X\-Amz\-Signature=abc123&                                         │ │
│   │       X\-Amz\-Expires=3600                                              │ │
│   │                                                                      │ │
│   │  4. User downloads directly from S3                                   │ │
│   │     (no app server bandwidth used!)                                   │ │
│   │                                                                      │ │
│   └──────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Versioning

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    S3 VERSIONING                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  WITHOUT Versioning:               WITH Versioning:                         │
│                                                                             │
│  Upload v1 → report.pdf            Upload v1 → report.pdf (ID: aaa)        │
│  Upload v2 → report.pdf            Upload v2 → report.pdf (ID: bbb)        │
│       (v1 is GONE!)                Upload v3 → report.pdf (ID: ccc)        │
│                                                                             │
│                                    All versions retained!                   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         Bucket (Versioned)                           │   │
│  │                                                                      │   │
│  │  Key: report.pdf                                                     │   │
│  │  ┌─────────────────────────────────────────────────────────────┐    │   │
│  │  │  Version ID: ccc (current)  │  "Final version"              │    │   │
│  │  ├─────────────────────────────────────────────────────────────┤    │   │
│  │  │  Version ID: bbb            │  "Draft 2"                    │    │   │
│  │  ├─────────────────────────────────────────────────────────────┤    │   │
│  │  │  Version ID: aaa            │  "Original draft"             │    │   │
│  │  └─────────────────────────────────────────────────────────────┘    │   │
│  │                                                                      │   │
│  │  DELETE (without version ID):                                        │   │
│  │  * Adds "delete marker" (current version)                            │   │
│  │  * Previous versions still exist                                     │   │
│  │  * Can "undelete" by removing delete marker                          │   │
│  │                                                                      │   │
│  │  DELETE (with version ID):                                           │   │
│  │  * Permanently deletes that specific version                         │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ⚠️  Versioning increases storage costs (all versions stored)               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Lifecycle Policies

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    S3 LIFECYCLE POLICIES                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Automatically transition or expire objects based on age:                   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  Day 0          Day 30         Day 90         Day 365               │   │
│  │    │              │              │              │                    │   │
│  │    ▼              ▼              ▼              ▼                    │   │
│  │  ┌────────┐    ┌────────┐    ┌────────┐    ┌────────┐              │   │
│  │  │Standard│───▶│Standard│───▶│Glacier │───▶│ DELETE │              │   │
│  │  │        │    │   IA   │    │Flexible│    │        │              │   │
│  │  └────────┘    └────────┘    └────────┘    └────────┘              │   │
│  │  $0.023/GB     $0.0125/GB    $0.0036/GB                             │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  EXAMPLE POLICY:                                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  {                                                                   │   │
│  │    "Rules": [{                                                       │   │
│  │      "ID": "ArchiveOldLogs",                                         │   │
│  │      "Prefix": "logs/",                                              │   │
│  │      "Status": "Enabled",                                            │   │
│  │      "Transitions": [                                                │   │
│  │        {"Days": 30, "StorageClass": "STANDARD_IA"},                  │   │
│  │        {"Days": 90, "StorageClass": "GLACIER"}                       │   │
│  │      ],                                                              │   │
│  │      "Expiration": {"Days": 365}                                     │   │
│  │    }]                                                                │   │
│  │  }                                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Static Website Hosting

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    S3 STATIC WEBSITE HOSTING                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SIMPLE SETUP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  1. Create bucket: my\-website\-bucket                                 │   │
│  │  2. Upload files: index.html, error.html, assets/                    │   │
│  │  3. Enable static website hosting                                    │   │
│  │  4. Set bucket policy for public read                                │   │
│  │                                                                      │   │
│  │  URL: http://my\-website\-bucket.s3\-website\-us\-east\-1.amazonaws.com    │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  PRODUCTION SETUP (with CloudFront):                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  User ──▶ CloudFront ──▶ S3 (private)                                │   │
│  │              │                                                       │   │
│  │              ├─ HTTPS                                                │   │
│  │              ├─ Custom domain                                        │   │
│  │              ├─ Caching                                              │   │
│  │              └─ Origin Access Identity (OAI)                         │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

| Category | Best Practice |
|:---------|:--------------|
| **Security** | Block public access, encrypt at rest |
| **Naming** | Use lowercase, no periods in names |
| **Cost** | Use lifecycle policies, appropriate storage class |
| **Performance** | Random prefixes for high throughput |
| **Monitoring** | Enable access logging, CloudWatch metrics |
| **Data Protection** | Enable versioning, cross\-region replication |

---

## Hands\-On Examples

### Create Bucket and Upload

```bash
# Create bucket
aws s3 mb s3://my-unique-bucket-name-12345

# Upload file
aws s3 cp myfile.txt s3://my-unique-bucket-name-12345/

# Upload directory
aws s3 sync ./my-folder s3://my-unique-bucket-name-12345/folder/

# List objects
aws s3 ls s3://my-unique-bucket-name-12345/

# Download file
aws s3 cp s3://my-unique-bucket-name-12345/myfile.txt ./

# Generate presigned URL
aws s3 presign s3://my-unique-bucket-name-12345/myfile.txt --expires-in 3600
```

### Python (boto3) Example

```python
import boto3

s3 = boto3.client('s3')

# Upload file
s3.upload_file('local_file.txt', 'my-bucket', 'remote_file.txt')

# Download file
s3.download_file('my-bucket', 'remote_file.txt', 'local_file.txt')

# Generate presigned URL
url = s3.generate_presigned_url(
    'get_object',
    Params={'Bucket': 'my-bucket', 'Key': 'remote_file.txt'},
    ExpiresIn=3600
)
```

---

## Pricing

### S3 Pricing (us\-east\-1)

| Storage Class | Storage/GB | Retrieval/GB |
|:--------------|:-----------|:-------------|
| Standard | $0.023 | Free |
| Standard\-IA | $0.0125 | $0.01 |
| One Zone\-IA | $0.01 | $0.01 |
| Glacier Instant | $0.004 | $0.03 |
| Glacier Flexible | $0.0036 | $0.01\-$0.03 |
| Glacier Deep | $0.00099 | $0.02\-$0.05 |

### Request Pricing

* PUT/COPY/POST/LIST: $0.005 per 1,000 requests
* GET/SELECT: $0.0004 per 1,000 requests

---

## Official Documentation

* [S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/)
* [S3 Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
* [S3 Pricing](https://aws.amazon.com/s3/pricing/)
* [S3 Storage Classes](https://aws.amazon.com/s3/storage-classes/)

---

**Next**: [EFS \- Elastic File System](../02-EFS/README.md) →
