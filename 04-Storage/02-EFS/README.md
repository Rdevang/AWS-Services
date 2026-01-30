# Amazon EFS (Elastic File System)

> **Official Documentation**: https://docs.aws.amazon.com/efs/

## Table of Contents

* [What is EFS?](#what-is-efs)
* [Why Use EFS?](#why-use-efs)
* [EFS vs EBS vs S3](#efs-vs-ebs-vs-s3)
* [EFS Architecture](#efs-architecture)
* [Storage Classes](#storage-classes)
* [Performance Modes](#performance-modes)
* [Security](#security)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is EFS?

**Amazon Elastic File System (EFS)** is a fully managed, elastic, shared file system that can be mounted by multiple EC2 instances or containers simultaneously.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EFS = SHARED NETWORK DRIVE IN THE CLOUD                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Think of your office network drive that everyone can access:              │
│                                                                             │
│   Local HDD (like EBS):          Network Drive (like EFS):                  │
│                                                                             │
│   ┌─────────────┐                ┌─────────────────────────────────┐       │
│   │  Computer 1 │                │          EFS                    │       │
│   │  ┌───────┐  │                │    ┌────────────────────┐       │       │
│   │  │ HDD   │  │                │    │   Shared Files     │       │       │
│   │  └───────┘  │                │    │  /data/            │       │       │
│   └─────────────┘                │    │  /config/          │       │       │
│   Only Computer 1                │    │  /uploads/         │       │       │
│   can access                     │    └────────────────────┘       │       │
│                                  └─────────────────────────────────┘       │
│                                          │   │   │                         │
│                                  ┌───────┘   │   └───────┐                 │
│                                  │           │           │                 │
│                              ┌───▼───┐   ┌───▼───┐   ┌───▼───┐            │
│                              │  EC2  │   │  EC2  │   │Fargate│            │
│                              │  #1   │   │  #2   │   │ Task  │            │
│                              └───────┘   └───────┘   └───────┘            │
│                                                                             │
│                              ALL instances access SAME files!               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use EFS?

| Benefit | Description |
|:--------|:------------|
| **Shared Storage** | Multiple instances access same data |
| **Elastic** | Grows and shrinks automatically |
| **Managed** | No capacity planning needed |
| **High Availability** | Multi\-AZ by default |
| **POSIX Compliant** | Works with any Linux application |
| **Container Ready** | Works with ECS, EKS, Fargate |

---

## EFS vs EBS vs S3

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    STORAGE COMPARISON                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌────────────────┬────────────────┬────────────────┬────────────────────┐ │
│  │                │      EBS       │      EFS       │        S3          │ │
│  ├────────────────┼────────────────┼────────────────┼────────────────────┤ │
│  │ Type           │ Block Storage  │ File Storage   │ Object Storage     │ │
│  │ Access         │ Single EC2     │ Many EC2/ECS   │ Any (via API)      │ │
│  │ Protocol       │ Block device   │ NFS            │ HTTP/S3 API        │ │
│  │ Latency        │ Sub\-ms         │ Low ms         │ Higher ms          │ │
│  │ Scaling        │ Manual         │ Automatic      │ Unlimited          │ │
│  │ Max Size       │ 64 TB volume   │ Petabytes      │ Unlimited          │ │
│  │ Pricing        │ Per GB         │ Per GB used    │ Per GB stored      │ │
│  └────────────────┴────────────────┴────────────────┴────────────────────┘ │
│                                                                             │
│  WHEN TO USE:                                                               │
│                                                                             │
│  EBS:  * Boot volumes                                                       │
│        * Databases                                                          │
│        * Single\-instance applications                                       │
│                                                                             │
│  EFS:  * Shared application files                                           │
│        * CMS content                                                        │
│        * Container persistent storage                                       │
│        * Machine learning training data                                     │
│                                                                             │
│  S3:   * Static assets                                                      │
│        * Backups and archives                                               │
│        * Data lake                                                          │
│        * Application data (via SDK)                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## EFS Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         EFS ARCHITECTURE                                    │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                              VPC                                     │
    │                                                                      │
    │   ┌────────────────────────────────────────────────────────────┐    │
    │   │                        EFS File System                      │    │
    │   │                                                             │    │
    │   │   Data replicated across multiple AZs automatically         │    │
    │   │                                                             │    │
    │   └────────────────────────────────────────────────────────────┘    │
    │            │                    │                    │              │
    │   ┌────────┼────────┐  ┌───────┼────────┐  ┌────────┼────────┐    │
    │   │  AZ\-a  │        │  │  AZ\-b │        │  │  AZ\-c  │        │    │
    │   │        │        │  │       │        │  │        │        │    │
    │   │  ┌─────▼─────┐  │  │ ┌─────▼─────┐  │  │  ┌─────▼─────┐  │    │
    │   │  │   Mount   │  │  │ │   Mount   │  │  │  │   Mount   │  │    │
    │   │  │   Target  │  │  │ │   Target  │  │  │  │   Target  │  │    │
    │   │  │10.0.1.100 │  │  │ │10.0.2.100 │  │  │  │10.0.3.100 │  │    │
    │   │  └─────▲─────┘  │  │ └─────▲─────┘  │  │  └─────▲─────┘  │    │
    │   │        │        │  │       │        │  │        │        │    │
    │   │  ┌─────┴─────┐  │  │ ┌─────┴─────┐  │  │  ┌─────┴─────┐  │    │
    │   │  │   EC2     │  │  │ │  Fargate  │  │  │  │   EC2     │  │    │
    │   │  │ Instance  │  │  │ │   Task    │  │  │  │ Instance  │  │    │
    │   │  └───────────┘  │  │ └───────────┘  │  │  └───────────┘  │    │
    │   │                 │  │                │  │                 │    │
    │   └─────────────────┘  └────────────────┘  └─────────────────┘    │
    │                                                                      │
    │   MOUNT TARGETS: ENIs in each AZ for NFS access                      │
    │   SECURITY GROUPS: Control access at mount target level              │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘
```

---

## Storage Classes

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EFS STORAGE CLASSES                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌────────────────────────┬────────────────────────────────────────────┐   │
│  │ STORAGE CLASS          │ DESCRIPTION                                 │   │
│  ├────────────────────────┼────────────────────────────────────────────┤   │
│  │ Standard               │ * Frequently accessed files                 │   │
│  │                        │ * Multi\-AZ durability                       │   │
│  │                        │ * Highest cost                              │   │
│  ├────────────────────────┼────────────────────────────────────────────┤   │
│  │ Standard\-IA            │ * Infrequently accessed files               │   │
│  │ (Infrequent Access)    │ * Lower storage cost                        │   │
│  │                        │ * Retrieval fee applies                     │   │
│  ├────────────────────────┼────────────────────────────────────────────┤   │
│  │ One Zone               │ * Single AZ only                            │   │
│  │                        │ * 47% cheaper than Standard                 │   │
│  │                        │ * For data that can be recreated           │   │
│  ├────────────────────────┼────────────────────────────────────────────┤   │
│  │ One Zone\-IA            │ * Single AZ + Infrequent access             │   │
│  │                        │ * Cheapest option                           │   │
│  │                        │ * Dev/test, temporary data                  │   │
│  └────────────────────────┴────────────────────────────────────────────┘   │
│                                                                             │
│  LIFECYCLE MANAGEMENT:                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  File created                                                        │   │
│  │       │                                                              │   │
│  │       ▼                                                              │   │
│  │  ┌───────────┐   30 days no access   ┌───────────┐                  │   │
│  │  │ Standard  │ ─────────────────────▶│Standard\-IA│                  │   │
│  │  └───────────┘                       └───────────┘                  │   │
│  │                                                                      │   │
│  │  Automatically moves files based on access patterns                  │   │
│  │  Saves 47%+ on infrequently accessed data                           │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Performance Modes

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EFS PERFORMANCE MODES                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PERFORMANCE MODES:                                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ General Purpose (Default)                                            │   │
│  │ * Lowest latency                                                     │   │
│  │ * 35,000 read IOPS, 7,000 write IOPS                                 │   │
│  │ * Best for: web serving, CMS, home directories                       │   │
│  │                                                                      │   │
│  │ Max I/O                                                              │   │
│  │ * Higher aggregate throughput                                        │   │
│  │ * Slightly higher latencies                                          │   │
│  │ * Best for: big data, media processing                               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  THROUGHPUT MODES:                                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Bursting (Default)                                                   │   │
│  │ * Throughput scales with file system size                            │   │
│  │ * Baseline: 50 KB/s per GB                                           │   │
│  │ * Burst: Up to 100 MB/s (with credits)                               │   │
│  │                                                                      │   │
│  │ Provisioned                                                          │   │
│  │ * Fixed throughput regardless of size                                │   │
│  │ * Up to 3 GB/s read, 1 GB/s write                                    │   │
│  │ * Pay for provisioned throughput                                     │   │
│  │                                                                      │   │
│  │ Elastic (Recommended)                                                │   │
│  │ * Automatically scales throughput                                    │   │
│  │ * Up to 3 GB/s read, 1 GB/s write                                    │   │
│  │ * Pay only for what you use                                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Security

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EFS SECURITY                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. NETWORK SECURITY                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Mount targets have Security Groups                                │   │
│  │  * Control which instances can connect                               │   │
│  │  * Use port 2049 (NFS)                                               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  2. ENCRYPTION                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  At Rest:                                                            │   │
│  │  * AES\-256 encryption                                                │   │
│  │  * KMS managed or customer keys                                      │   │
│  │  * Enable at creation                                                │   │
│  │                                                                      │   │
│  │  In Transit:                                                         │   │
│  │  * TLS encryption                                                    │   │
│  │  * Use amazon\-efs\-mount\-helper                                       │   │
│  │  * mount \-t efs \-o tls fs\-xxx:/ /mnt/efs                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  3. ACCESS CONTROL                                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * IAM policies for EFS actions                                      │   │
│  │  * File system policies (resource\-based)                             │   │
│  │  * POSIX permissions (chmod, chown)                                  │   │
│  │  * Access points for application access                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

| Category | Best Practice |
|:---------|:--------------|
| **Performance** | Use General Purpose mode for most workloads |
| **Cost** | Enable lifecycle management to IA |
| **Security** | Encrypt at rest and in transit |
| **Availability** | Use Standard storage class for critical data |
| **Access** | Use access points for application isolation |
| **Monitoring** | Set CloudWatch alarms for burst credits |

---

## Hands\-On Examples

### Create EFS with CLI

```bash
# Create file system
aws efs create-file-system \
    --creation-token my-efs \
    --encrypted \
    --kms-key-id alias/aws/elasticfilesystem \
    --performance-mode generalPurpose \
    --throughput-mode elastic \
    --tags Key=Name,Value=my-efs

# Create mount target (one per AZ)
aws efs create-mount-target \
    --file-system-id fs-12345678 \
    --subnet-id subnet-abc123 \
    --security-groups sg-12345678
```

### Mount EFS on EC2

```bash
# Install EFS mount helper
sudo yum install -y amazon-efs-utils

# Create mount directory
sudo mkdir -p /mnt/efs

# Mount with TLS encryption
sudo mount -t efs -o tls fs-12345678:/ /mnt/efs

# Add to /etc/fstab for persistence
echo "fs-12345678:/ /mnt/efs efs _netdev,tls 0 0" | sudo tee -a /etc/fstab
```

### EFS with Fargate (Task Definition)

```json
{
  "containerDefinitions": [{
    "name": "app",
    "image": "my-app:latest",
    "mountPoints": [{
      "sourceVolume": "efs-volume",
      "containerPath": "/data",
      "readOnly": false
    }]
  }],
  "volumes": [{
    "name": "efs-volume",
    "efsVolumeConfiguration": {
      "fileSystemId": "fs-12345678",
      "transitEncryption": "ENABLED",
      "authorizationConfig": {
        "accessPointId": "fsap-12345678"
      }
    }
  }]
}
```

---

## Pricing

### EFS Pricing (us\-east\-1)

| Storage Class | Price/GB/month |
|:--------------|:---------------|
| Standard | $0.30 |
| Standard\-IA | $0.016 |
| One Zone | $0.16 |
| One Zone\-IA | $0.0133 |

### Cost Example

```
100 GB file system:
* 80 GB frequently accessed (Standard): 80 × $0.30 = $24.00
* 20 GB rarely accessed (Standard-IA): 20 × $0.016 = $0.32

Total: $24.32/month

Without lifecycle policy (all Standard):
100 × $0.30 = $30.00/month

Savings with lifecycle: 19%
```

---

## Official Documentation

* [EFS User Guide](https://docs.aws.amazon.com/efs/latest/ug/)
* [EFS Performance](https://docs.aws.amazon.com/efs/latest/ug/performance.html)
* [EFS Security](https://docs.aws.amazon.com/efs/latest/ug/security-considerations.html)
* [EFS Pricing](https://aws.amazon.com/efs/pricing/)

---

**Next**: [RDS \- Relational Database Service](../../05-Database/01-RDS/README.md) →
