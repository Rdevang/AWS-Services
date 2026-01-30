# Amazon RDS (Relational Database Service)

> **Official Documentation**: https://docs.aws.amazon.com/rds/

## Table of Contents

* [What is RDS?](#what-is-rds)
* [Why Use RDS?](#why-use-rds)
* [Supported Engines](#supported-engines)
* [RDS Architecture](#rds-architecture)
* [Instance Classes](#instance-classes)
* [Storage Options](#storage-options)
* [High Availability](#high-availability)
* [Security](#security)
* [Backup and Recovery](#backup-and-recovery)
* [Performance](#performance)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is RDS?

**Amazon Relational Database Service (RDS)** is a managed database service that makes it easy to set up, operate, and scale relational databases in the cloud.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SELF\-MANAGED vs RDS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SELF\-MANAGED (EC2 + Database):       RDS (Managed):                       │
│                                                                             │
│   YOU DO EVERYTHING:                   AWS HANDLES:                         │
│   ┌─────────────────────────────┐     ┌─────────────────────────────┐      │
│   │ * Provision EC2 instance    │     │ * Hardware provisioning     │      │
│   │ * Install database software │     │ * Database setup            │      │
│   │ * Configure database        │     │ * Patching                  │      │
│   │ * Manage patches            │     │ * Backups                   │      │
│   │ * Set up backups            │     │ * High availability         │      │
│   │ * Configure replication     │     │ * Monitoring                │      │
│   │ * Monitor performance       │     │ * Scaling                   │      │
│   │ * Handle failover           │     │                             │      │
│   │ * Manage storage            │     │                             │      │
│   │                             │     │                             │      │
│   │ Time: 😰 Days to weeks      │     │ Time: 😊 Minutes            │      │
│   └─────────────────────────────┘     └─────────────────────────────┘      │
│                                                                             │
│   YOU STILL HANDLE:                                                         │
│   * Schema design                                                           │
│   * Query optimization                                                      │
│   * Application code                                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use RDS?

| Benefit | Description |
|:--------|:------------|
| **Managed** | AWS handles patching, backups, scaling |
| **High Availability** | Multi\-AZ deployments with automatic failover |
| **Security** | Encryption at rest and in transit, VPC isolation |
| **Scalability** | Scale compute and storage independently |
| **Monitoring** | Built\-in CloudWatch metrics |
| **Cost Effective** | Pay only for what you use |

---

## Supported Engines

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RDS DATABASE ENGINES                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────┬─────────────────────────────────────────────────┐   │
│  │ ENGINE            │ BEST FOR                                         │   │
│  ├───────────────────┼─────────────────────────────────────────────────┤   │
│  │ PostgreSQL        │ Complex queries, JSON, GIS, extensions          │   │
│  │ MySQL             │ Web applications, WordPress, simple apps        │   │
│  │ MariaDB           │ MySQL alternative, open source preference       │   │
│  │ Oracle            │ Enterprise apps, legacy systems                 │   │
│  │ SQL Server        │ .NET applications, Microsoft ecosystem          │   │
│  │ Aurora (MySQL)    │ MySQL at 5x performance, high availability      │   │
│  │ Aurora (Postgres) │ PostgreSQL at 3x performance                    │   │
│  └───────────────────┴─────────────────────────────────────────────────┘   │
│                                                                             │
│  RECOMMENDATION FOR NEW PROJECTS:                                           │
│  * General: PostgreSQL (most features, great community)                     │
│  * High scale: Aurora (better performance, higher cost)                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## RDS Architecture

### Single\-AZ vs Multi\-AZ

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RDS DEPLOYMENT OPTIONS                                   │
└─────────────────────────────────────────────────────────────────────────────┘

SINGLE\-AZ (Development/Test):
┌─────────────────────────────────────────────────────────────────────────────┐
│                              VPC                                            │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                      Availability Zone A                               │ │
│  │                                                                        │ │
│  │      ┌─────────────┐                      ┌─────────────┐             │ │
│  │      │     RDS     │                      │   EBS       │             │ │
│  │      │  Instance   │◀────────────────────▶│  Storage    │             │ │
│  │      │  (Primary)  │                      │             │             │ │
│  │      └─────────────┘                      └─────────────┘             │ │
│  │                                                                        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
│  ⚠️  Single point of failure \- NOT for production                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

MULTI\-AZ (Production):
┌─────────────────────────────────────────────────────────────────────────────┐
│                              VPC                                            │
│                                                                             │
│  ┌────────────────────────────────┐  ┌────────────────────────────────┐   │
│  │     Availability Zone A        │  │     Availability Zone B        │   │
│  │                                │  │                                │   │
│  │  ┌─────────────┐               │  │               ┌─────────────┐  │   │
│  │  │     RDS     │               │  │               │     RDS     │  │   │
│  │  │  Instance   │──────────────────────────────────│  Instance   │  │   │
│  │  │  (Primary)  │  Synchronous  │  │               │  (Standby)  │  │   │
│  │  └──────┬──────┘  Replication  │  │               └──────┬──────┘  │   │
│  │         │                      │  │                      │         │   │
│  │  ┌──────▼──────┐               │  │               ┌──────▼──────┐  │   │
│  │  │    EBS      │               │  │               │    EBS      │  │   │
│  │  │   Storage   │               │  │               │   Storage   │  │   │
│  │  └─────────────┘               │  │               └─────────────┘  │   │
│  │                                │  │                                │   │
│  └────────────────────────────────┘  └────────────────────────────────┘   │
│                                                                             │
│  ✅ Automatic failover (60\-120 seconds)                                     │
│  ✅ Same endpoint \- no application changes                                  │
│  ✅ Synchronous replication \- zero data loss                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Read Replicas

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    READ REPLICAS                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                     ┌─────────────────┐                                     │
│                     │   Application   │                                     │
│                     └────────┬────────┘                                     │
│                              │                                              │
│              ┌───────────────┴───────────────┐                             │
│              │                               │                             │
│              ▼                               ▼                             │
│      ┌───────────────┐              ┌───────────────┐                      │
│      │    Writes     │              │    Reads      │                      │
│      └───────┬───────┘              └───────┬───────┘                      │
│              │                               │                             │
│              ▼                               ▼                             │
│      ┌───────────────┐              ┌───────────────────────────────────┐  │
│      │    Primary    │──Async───────│  Read Replica 1  │  Read Replica 2│  │
│      │   Instance    │  Replication │                  │                │  │
│      └───────────────┘              └───────────────────────────────────┘  │
│                                                                             │
│  USE CASES:                                                                 │
│  * Read\-heavy workloads                                                     │
│  * Reporting/analytics (don't impact production)                            │
│  * Disaster recovery (cross\-region replicas)                                │
│                                                                             │
│  LIMITS:                                                                    │
│  * Up to 5 read replicas per source                                         │
│  * Can be in different regions                                              │
│  * Asynchronous (slight lag possible)                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Instance Classes

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RDS INSTANCE CLASSES                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┬────────────────────────┬────────────────────────────┐    │
│  │ CLASS        │ USE CASE               │ SPECS                       │    │
│  ├──────────────┼────────────────────────┼────────────────────────────┤    │
│  │ db.t3.micro  │ Dev/test, Free Tier    │ 2 vCPU, 1 GB RAM           │    │
│  │ db.t3.small  │ Light production       │ 2 vCPU, 2 GB RAM           │    │
│  │ db.t3.medium │ Small production       │ 2 vCPU, 4 GB RAM           │    │
│  │ db.m5.large  │ General production     │ 2 vCPU, 8 GB RAM           │    │
│  │ db.m5.xlarge │ Medium production      │ 4 vCPU, 16 GB RAM          │    │
│  │ db.r5.large  │ Memory\-intensive       │ 2 vCPU, 16 GB RAM          │    │
│  │ db.r5.xlarge │ Large memory needs     │ 4 vCPU, 32 GB RAM          │    │
│  └──────────────┴────────────────────────┴────────────────────────────┘    │
│                                                                             │
│  NAMING: db.{family}.{size}                                                 │
│  * t = Burstable (good for variable workloads)                              │
│  * m = General purpose                                                      │
│  * r = Memory optimized                                                     │
│                                                                             │
│  FREE TIER: db.t3.micro (750 hours/month for 12 months)                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Storage Options

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RDS STORAGE TYPES                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌────────────────┬───────────────────────────────────────────────────────┐│
│  │ STORAGE TYPE   │ DESCRIPTION                                           ││
│  ├────────────────┼───────────────────────────────────────────────────────┤│
│  │                │                                                       ││
│  │ gp3 (General   │ * 3,000 IOPS baseline (free)                          ││
│  │ Purpose SSD)   │ * Up to 16,000 IOPS                                   ││
│  │ RECOMMENDED    │ * $0.08/GB/month                                      ││
│  │                │ * Best for most workloads                             ││
│  │                │                                                       ││
│  ├────────────────┼───────────────────────────────────────────────────────┤│
│  │ io1/io2       │ * Up to 256,000 IOPS                                  ││
│  │ (Provisioned  │ * $0.125/GB/month + IOPS charge                       ││
│  │ IOPS SSD)     │ * Mission\-critical, high performance                  ││
│  │                │                                                       ││
│  ├────────────────┼───────────────────────────────────────────────────────┤│
│  │ Magnetic      │ * Legacy, don't use                                   ││
│  │ (Standard)    │ * For backwards compatibility only                    ││
│  │                │                                                       ││
│  └────────────────┴───────────────────────────────────────────────────────┘│
│                                                                             │
│  STORAGE AUTO\-SCALING:                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Automatically increases storage when running low                  │   │
│  │  * Set maximum storage limit                                         │   │
│  │  * No downtime                                                       │   │
│  │  * Recommended: Enable with 2x initial size as max                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Security

### Security Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RDS SECURITY LAYERS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  LAYER 1: NETWORK                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Deploy in private subnet (no public access)                       │   │
│  │  * Security Groups (firewall)                                        │   │
│  │  * No public IP                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  LAYER 2: ENCRYPTION                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  At Rest:                                                            │   │
│  │  * AES\-256 encryption                                                │   │
│  │  * KMS managed keys                                                  │   │
│  │  * Must enable at creation (cannot add later)                        │   │
│  │                                                                      │   │
│  │  In Transit:                                                         │   │
│  │  * SSL/TLS connections                                               │   │
│  │  * Force SSL with parameter: rds.force_ssl = 1                       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  LAYER 3: AUTHENTICATION                                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Database username/password (stored in Secrets Manager)            │   │
│  │  * IAM Database Authentication (for MySQL, PostgreSQL)               │   │
│  │  * Kerberos (Active Directory)                                       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  LAYER 4: AUDITING                                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Database audit logs                                               │   │
│  │  * CloudWatch Logs                                                   │   │
│  │  * CloudTrail (API calls)                                            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Backup and Recovery

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RDS BACKUP OPTIONS                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. AUTOMATED BACKUPS                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Daily full backup during maintenance window                       │   │
│  │  * Transaction logs every 5 minutes                                  │   │
│  │  * Retention: 1\-35 days (default: 7)                                 │   │
│  │  * Point\-in\-time recovery (PITR)                                     │   │
│  │  * Stored in S3 (managed by AWS)                                     │   │
│  │  * Free storage equal to DB size                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  2. MANUAL SNAPSHOTS                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * User\-initiated                                                    │   │
│  │  * Retained until deleted                                            │   │
│  │  * Can share across accounts                                         │   │
│  │  * Can copy to other regions                                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  POINT\-IN\-TIME RECOVERY:                                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  Full Backup         Transaction Logs            Now                │   │
│  │      │                    │ │ │ │                  │                 │   │
│  │      ▼                    ▼ ▼ ▼ ▼                  ▼                 │   │
│  │  ════════════════════════════════════════════════════               │   │
│  │                           ▲                                          │   │
│  │                           │                                          │   │
│  │                    Restore to any point                              │   │
│  │                    within retention period                           │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Performance

### Performance Insights

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RDS PERFORMANCE INSIGHTS                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Database Load Chart                               │   │
│  │                                                                      │   │
│  │  CPU ████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░  50%            │   │
│  │  IO  ██████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  15%            │   │
│  │  Lock████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  8%             │   │
│  │                                                                      │   │
│  │  Top SQL:                                                            │   │
│  │  1. SELECT * FROM users WHERE... (45% of load)                       │   │
│  │  2. UPDATE orders SET status... (20% of load)                        │   │
│  │  3. INSERT INTO logs... (15% of load)                                │   │
│  │                                                                      │   │
│  │  ANALYZE → Add index on users.email                                  │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ENABLE: Free tier includes 7 days retention                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

### Industry Standards

| Category | Best Practice |
|:---------|:--------------|
| **Availability** | Multi\-AZ for production |
| **Security** | Private subnet, encryption, Secrets Manager |
| **Performance** | Right\-size instance, use Performance Insights |
| **Backup** | 7+ day retention, test restores regularly |
| **Monitoring** | CloudWatch alarms for CPU, storage, connections |
| **Cost** | Reserved instances for steady workloads |

---

## Hands\-On Examples

### Create RDS Instance (CLI)

```bash
# Create DB subnet group
aws rds create-db-subnet-group \
    --db-subnet-group-name my-db-subnet-group \
    --db-subnet-group-description "My DB subnet group" \
    --subnet-ids subnet-111 subnet-222

# Create RDS instance
aws rds create-db-instance \
    --db-instance-identifier mydb \
    --db-instance-class db.t3.micro \
    --engine postgres \
    --engine-version 16.6 \
    --master-username admin \
    --master-user-password $(aws secretsmanager get-random-password --password-length 20 --query RandomPassword --output text) \
    --allocated-storage 20 \
    --max-allocated-storage 100 \
    --storage-type gp3 \
    --storage-encrypted \
    --kms-key-id alias/aws/rds \
    --vpc-security-group-ids sg-12345678 \
    --db-subnet-group-name my-db-subnet-group \
    --multi-az \
    --backup-retention-period 7 \
    --enable-performance-insights \
    --no-publicly-accessible
```

### Terraform Example

```hcl
resource "aws_db_instance" "main" {
  identifier           = "mypath-${var.environment}"
  engine               = "postgres"
  engine_version       = "16.6"
  instance_class       = "db.t3.micro"
  allocated_storage    = 20
  max_allocated_storage = 100
  storage_type         = "gp3"
  storage_encrypted    = true
  kms_key_id           = aws_kms_key.rds.arn

  db_name              = "mypath"
  username             = "admin"
  password             = aws_secretsmanager_secret_version.db_password.secret_string

  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  multi_az             = var.environment == "prod"
  publicly_accessible  = false

  backup_retention_period = 7
  backup_window           = "03:00-04:00"
  maintenance_window      = "Mon:04:00-Mon:05:00"

  performance_insights_enabled = true
  
  skip_final_snapshot  = var.environment != "prod"
  deletion_protection  = var.environment == "prod"

  tags = {
    Environment = var.environment
  }
}
```

---

## Pricing

### RDS Pricing (us\-east\-1, PostgreSQL)

| Instance | On\-Demand/hour | Monthly (~730 hrs) |
|:---------|:---------------|:-------------------|
| db.t3.micro | $0.017 | ~$12.41 |
| db.t3.small | $0.034 | ~$24.82 |
| db.t3.medium | $0.068 | ~$49.64 |
| db.m5.large | $0.171 | ~$124.83 |

### Additional Costs

| Component | Cost |
|:----------|:-----|
| **Storage (gp3)** | $0.08/GB/month |
| **Backup (>DB size)** | $0.095/GB/month |
| **Multi\-AZ** | 2x instance cost |
| **Data Transfer** | Standard AWS rates |

---

## Official Documentation

* [RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/)
* [RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html)
* [RDS Best Practices](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html)
* [RDS Pricing](https://aws.amazon.com/rds/pricing/)

---

**Next**: [KMS \- Key Management Service](../../06-Security/01-KMS/README.md) →
