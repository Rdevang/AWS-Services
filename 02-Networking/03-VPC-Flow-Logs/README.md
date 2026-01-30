# VPC Flow Logs

> **Official Documentation**: https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html

## Table of Contents

* [What are VPC Flow Logs?](#what-are-vpc-flow-logs)
* [Why Use Flow Logs?](#why-use-flow-logs)
* [Flow Log Records](#flow-log-records)
* [Destinations](#destinations)
* [Log Format](#log-format)
* [Analyzing Flow Logs](#analyzing-flow-logs)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What are VPC Flow Logs?

**VPC Flow Logs** capture information about IP traffic going to and from network interfaces in your VPC. Think of it as a network security camera that records all traffic metadata.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    VPC FLOW LOGS = NETWORK TRAFFIC DIARY                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Every network packet's metadata is recorded:                              │
│                                                                             │
│   ┌─────────────┐                    ┌─────────────┐                       │
│   │   Source    │ ──────────────────▶│ Destination │                       │
│   │ 10.0.1.50   │                    │ 10.0.2.100  │                       │
│   │ Port: 45678 │                    │ Port: 443   │                       │
│   └─────────────┘                    └─────────────┘                       │
│                                                                             │
│   Flow Log Record:                                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ timestamp: 2024\-01\-15 10:30:00                                       │  │
│   │ source_ip: 10.0.1.50                                                 │  │
│   │ dest_ip: 10.0.2.100                                                  │  │
│   │ source_port: 45678                                                   │  │
│   │ dest_port: 443                                                       │  │
│   │ protocol: TCP (6)                                                    │  │
│   │ packets: 15                                                          │  │
│   │ bytes: 12000                                                         │  │
│   │ action: ACCEPT                                                       │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   NOTE: Flow logs capture METADATA, not packet CONTENT                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use Flow Logs?

| Use Case | Description |
|:---------|:------------|
| **Security Monitoring** | Detect suspicious traffic patterns |
| **Troubleshooting** | Diagnose connectivity issues |
| **Compliance** | Meet audit and regulatory requirements |
| **Forensics** | Investigate security incidents |
| **Network Optimization** | Understand traffic patterns |

---

## Flow Log Records

### Capture Levels

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FLOW LOG CAPTURE LEVELS                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   VPC Level (captures all traffic in VPC):                                  │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                              VPC                                     │  │
│   │  ┌───────────┐  ┌───────────┐  ┌───────────┐                        │  │
│   │  │  Subnet   │  │  Subnet   │  │  Subnet   │  ← All logged          │  │
│   │  └───────────┘  └───────────┘  └───────────┘                        │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Subnet Level (captures traffic for specific subnet):                      │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                              VPC                                     │  │
│   │  ┌───────────┐  ┌───────────┐  ┌───────────┐                        │  │
│   │  │  Subnet   │  │  Subnet   │  │  Subnet   │                        │  │
│   │  │ (logged)  │  │           │  │           │  ← Only 1 logged       │  │
│   │  └───────────┘  └───────────┘  └───────────┘                        │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ENI Level (captures traffic for specific network interface):              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                              VPC                                     │  │
│   │  ┌───────────────────────────────────────────────────────────────┐  │  │
│   │  │  ┌─────────┐  ┌─────────┐  ┌─────────┐                        │  │  │
│   │  │  │   ENI   │  │   ENI   │  │   ENI   │                        │  │  │
│   │  │  │(logged) │  │         │  │         │  ← Only 1 ENI logged   │  │  │
│   │  │  └─────────┘  └─────────┘  └─────────┘                        │  │  │
│   │  └───────────────────────────────────────────────────────────────┘  │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Traffic Filter Options

| Filter | Captures |
|:-------|:---------|
| **ALL** | All traffic (accepted and rejected) |
| **ACCEPT** | Only accepted traffic |
| **REJECT** | Only rejected traffic |

---

## Destinations

### Destination Options

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FLOW LOG DESTINATIONS                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                        VPC Flow Logs                                        │
│                              │                                              │
│           ┌──────────────────┼──────────────────┐                          │
│           │                  │                  │                          │
│           ▼                  ▼                  ▼                          │
│   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐                 │
│   │  CloudWatch   │  │      S3       │  │    Kinesis    │                 │
│   │    Logs       │  │    Bucket     │  │   Firehose    │                 │
│   └───────┬───────┘  └───────┬───────┘  └───────┬───────┘                 │
│           │                  │                  │                          │
│   Use for:            Use for:           Use for:                          │
│   * Real\-time         * Long\-term        * Real\-time                       │
│     monitoring         archival           streaming                        │
│   * Quick queries     * Athena queries   * Third\-party                    │
│   * Alerts            * Cost\-effective     integration                     │
│   * Short retention   * Large volumes    * OpenSearch                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Destination Comparison

| Destination | Cost | Query Method | Best For |
|:------------|:-----|:-------------|:---------|
| **CloudWatch Logs** | Higher | Logs Insights | Real\-time, alerts |
| **S3** | Lower | Athena | Long\-term, analysis |
| **Kinesis Firehose** | Medium | Streaming | Third\-party SIEM |

---

## Log Format

### Default Format (v2)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DEFAULT FLOW LOG FORMAT                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Example record:                                                            │
│  2 123456789012 eni\-abc123 10.0.1.50 10.0.2.100 45678 443 6 15 12000 ...   │
│  │ │            │          │         │          │     │   │ │  │            │
│  │ │            │          │         │          │     │   │ │  └─ bytes     │
│  │ │            │          │         │          │     │   │ └─ packets      │
│  │ │            │          │         │          │     │   └─ protocol (TCP) │
│  │ │            │          │         │          │     └─ dest port          │
│  │ │            │          │         │          └─ source port              │
│  │ │            │          │         └─ destination IP                      │
│  │ │            │          └─ source IP                                     │
│  │ │            └─ network interface ID                                     │
│  │ └─ account ID                                                            │
│  └─ version                                                                 │
│                                                                             │
│  Full default fields:                                                       │
│  ${version} ${account-id} ${interface-id} ${srcaddr} ${dstaddr}            │
│  ${srcport} ${dstport} ${protocol} ${packets} ${bytes}                     │
│  ${start} ${end} ${action} ${log-status}                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Custom Format Fields

| Field | Description | Example |
|:------|:------------|:--------|
| **srcaddr** | Source IP | 10.0.1.50 |
| **dstaddr** | Destination IP | 10.0.2.100 |
| **srcport** | Source port | 45678 |
| **dstport** | Destination port | 443 |
| **protocol** | IANA protocol number | 6 (TCP), 17 (UDP) |
| **packets** | Number of packets | 15 |
| **bytes** | Number of bytes | 12000 |
| **action** | ACCEPT or REJECT | ACCEPT |
| **vpc\-id** | VPC ID | vpc\-12345 |
| **subnet\-id** | Subnet ID | subnet\-abc |
| **tcp\-flags** | TCP flags | 2 (SYN) |
| **traffic\-path** | Path through network | 1\-8 |

---

## Analyzing Flow Logs

### CloudWatch Logs Insights Queries

```sql
-- Find rejected traffic
fields @timestamp, srcAddr, dstAddr, dstPort, action
| filter action = "REJECT"
| sort @timestamp desc
| limit 100

-- Top talkers (most bytes transferred)
fields srcAddr, dstAddr, bytes
| stats sum(bytes) as totalBytes by srcAddr, dstAddr
| sort totalBytes desc
| limit 20

-- Traffic to specific port (SSH)
fields @timestamp, srcAddr, dstAddr, action
| filter dstPort = 22
| sort @timestamp desc

-- Failed connection attempts from external IPs
fields @timestamp, srcAddr, dstAddr, dstPort, action
| filter action = "REJECT" 
    and not isPrivateIPv4(srcAddr)
| sort @timestamp desc
| limit 50
```

### Athena Queries (S3 Destination)

```sql
-- Create table for flow logs
CREATE EXTERNAL TABLE IF NOT EXISTS vpc_flow_logs (
  version int,
  account string,
  interfaceid string,
  sourceaddress string,
  destinationaddress string,
  sourceport int,
  destinationport int,
  protocol int,
  numpackets int,
  numbytes bigint,
  starttime int,
  endtime int,
  action string,
  logstatus string
)
PARTITIONED BY (dt string)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ' '
LOCATION 's3://my-flow-logs-bucket/AWSLogs/123456789012/vpcflowlogs/us-east-1/'
TBLPROPERTIES ("skip.header.line.count"="1");

-- Query rejected traffic
SELECT sourceaddress, destinationaddress, destinationport, 
       SUM(numpackets) as packets, SUM(numbytes) as bytes
FROM vpc_flow_logs
WHERE action = 'REJECT'
  AND dt = '2024/01/15'
GROUP BY sourceaddress, destinationaddress, destinationport
ORDER BY packets DESC
LIMIT 100;
```

### Traffic Analysis Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FLOW LOG ANALYSIS WORKFLOW                               │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌────────────┐     ┌────────────┐     ┌────────────┐     ┌────────────┐
    │   VPC      │────▶│  Flow Log  │────▶│  Storage   │────▶│  Analysis  │
    │  Traffic   │     │  Service   │     │ (CW/S3/KF) │     │   Tools    │
    └────────────┘     └────────────┘     └────────────┘     └────────────┘
                                                                    │
                              ┌──────────────────────────────────────┤
                              │                                      │
                              ▼                                      ▼
                       ┌────────────┐                         ┌────────────┐
                       │  Security  │                         │  Network   │
                       │   Alerts   │                         │ Dashboards │
                       └────────────┘                         └────────────┘
                              │                                      │
                              ▼                                      ▼
                       ┌────────────┐                         ┌────────────┐
                       │  Incident  │                         │  Capacity  │
                       │  Response  │                         │  Planning  │
                       └────────────┘                         └────────────┘
```

---

## Best Practices

### Industry Standards

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FLOW LOG BEST PRACTICES                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. RETENTION STRATEGY                                                      │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  CloudWatch Logs: 30 days (real\-time analysis)                   │    │
│     │  S3: 1 year (compliance, long\-term)                              │    │
│     │  Glacier: 7 years (regulatory requirements)                      │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  2. ENABLE AT VPC LEVEL                                                     │
│     * Ensures no traffic is missed                                          │
│     * Easier management                                                     │
│     * Can filter at analysis time                                           │
│                                                                             │
│  3. USE CUSTOM FORMAT                                                       │
│     * Include vpc\-id, subnet\-id for context                                │
│     * Add tcp\-flags for connection analysis                                │
│     * Include traffic\-path for troubleshooting                             │
│                                                                             │
│  4. CAPTURE "ALL" TRAFFIC                                                   │
│     * REJECT\-only misses attack reconnaissance                             │
│     * ACCEPT\-only misses blocked threats                                   │
│     * Filter during analysis, not capture                                   │
│                                                                             │
│  5. SET UP ALERTS                                                           │
│     * High volume of REJECT traffic                                         │
│     * Traffic to unexpected ports                                           │
│     * Traffic from/to suspicious IPs                                        │
│                                                                             │
│  6. ENCRYPT LOGS                                                            │
│     * Use KMS encryption for S3                                             │
│     * Contains sensitive network information                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create Flow Log to CloudWatch

```bash
# Create CloudWatch Log Group
aws logs create-log-group \
    --log-group-name /aws/vpc/flow-logs

# Create IAM role for Flow Logs
aws iam create-role \
    --role-name FlowLogsRole \
    --assume-role-policy-document '{
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Principal": {"Service": "vpc-flow-logs.amazonaws.com"},
            "Action": "sts:AssumeRole"
        }]
    }'

# Attach policy
aws iam put-role-policy \
    --role-name FlowLogsRole \
    --policy-name FlowLogsPolicy \
    --policy-document '{
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "logs:DescribeLogGroups",
                "logs:DescribeLogStreams"
            ],
            "Resource": "*"
        }]
    }'

# Create Flow Log
aws ec2 create-flow-logs \
    --resource-type VPC \
    --resource-ids vpc-12345678 \
    --traffic-type ALL \
    --log-group-name /aws/vpc/flow-logs \
    --deliver-logs-permission-arn arn:aws:iam::123456789012:role/FlowLogsRole
```

### Create Flow Log to S3

```bash
# Create S3 bucket
aws s3 mb s3://my-vpc-flow-logs-bucket

# Create Flow Log to S3
aws ec2 create-flow-logs \
    --resource-type VPC \
    --resource-ids vpc-12345678 \
    --traffic-type ALL \
    --log-destination-type s3 \
    --log-destination arn:aws:s3:::my-vpc-flow-logs-bucket \
    --log-format '${version} ${account-id} ${interface-id} ${srcaddr} ${dstaddr} ${srcport} ${dstport} ${protocol} ${packets} ${bytes} ${start} ${end} ${action} ${log-status} ${vpc-id} ${subnet-id} ${tcp-flags}'
```

### Terraform Example

```hcl
# CloudWatch Log Group
resource "aws_cloudwatch_log_group" "flow_logs" {
  name              = "/aws/vpc/mypath-${var.environment}/flowlogs"
  retention_in_days = 365
  kms_key_id        = aws_kms_key.main.arn

  tags = {
    Environment = var.environment
  }
}

# IAM Role
resource "aws_iam_role" "flow_logs" {
  name = "vpc-flow-logs-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "vpc-flow-logs.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy" "flow_logs" {
  name = "vpc-flow-logs-policy"
  role = aws_iam_role.flow_logs.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = [
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams"
      ]
      Effect   = "Allow"
      Resource = "*"
    }]
  })
}

# VPC Flow Logs
resource "aws_flow_log" "main" {
  vpc_id                   = aws_vpc.main.id
  traffic_type             = "ALL"
  log_destination_type     = "cloud-watch-logs"
  log_destination          = aws_cloudwatch_log_group.flow_logs.arn
  iam_role_arn             = aws_iam_role.flow_logs.arn

  tags = {
    Name        = "mypath-${var.environment}-flow-logs"
    Environment = var.environment
  }
}
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **Flow Logs feature** | Free |
| **CloudWatch Logs ingestion** | $0.50/GB |
| **CloudWatch Logs storage** | $0.03/GB/month |
| **S3 storage** | ~$0.023/GB/month |
| **Athena queries** | $5/TB scanned |

### Cost Optimization

* Use S3 for long\-term storage (cheaper than CloudWatch)
* Enable S3 Lifecycle policies to move to Glacier
* Partition S3 data by date for efficient Athena queries
* Sample traffic for dev/test environments

---

## Official Documentation

* [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
* [Flow Log Records](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html#flow-log-records)
* [CloudWatch Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)
* [Athena for Flow Logs](https://docs.aws.amazon.com/athena/latest/ug/vpc-flow-logs.html)

---

**Next**: [Cloud Map \- Service Discovery](../04-Cloud-Map/README.md) →
