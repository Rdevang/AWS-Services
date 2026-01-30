# Amazon CloudWatch Logs

> **Official Documentation**: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/

## Table of Contents

* [What is CloudWatch Logs?](#what-is-cloudwatch-logs)
* [Why Use CloudWatch Logs?](#why-use-cloudwatch-logs)
* [Core Concepts](#core-concepts)
* [Log Sources](#log-sources)
* [Log Insights](#log-insights)
* [Retention and Storage](#retention-and-storage)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is CloudWatch Logs?

**Amazon CloudWatch Logs** enables you to centralize logs from all your systems, applications, and AWS services for monitoring, analysis, and storage.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CLOUDWATCH LOGS = CENTRAL LOG STORAGE                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   WITHOUT CloudWatch Logs:             WITH CloudWatch Logs:                │
│                                                                             │
│   ┌───────────┐                       ┌───────────────────────────────────┐│
│   │   EC2     │──▶ logs in /var/log   │        CloudWatch Logs           ││
│   └───────────┘                       │                                   ││
│   ┌───────────┐                       │  ┌───────┐  ┌───────┐  ┌───────┐ ││
│   │  Lambda   │──▶ logs... somewhere? │  │  EC2  │  │Lambda │  │  ECS  │ ││
│   └───────────┘                       │  │ logs  │  │ logs  │  │ logs  │ ││
│   ┌───────────┐                       │  └───────┘  └───────┘  └───────┘ ││
│   │   ECS     │──▶ container logs     │                                   ││
│   └───────────┘                       │     Query all logs in one place   ││
│                                       │     Set alerts on patterns         ││
│   * Logs scattered everywhere         │     Export to S3 for archive      ││
│   * Hard to search                    │                                   ││
│   * Lost when instance dies           └───────────────────────────────────┘│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use CloudWatch Logs?

| Benefit | Description |
|:--------|:------------|
| **Centralized** | All logs in one place |
| **Searchable** | Query with Log Insights |
| **Scalable** | Handles any log volume |
| **Integrated** | Native AWS service integration |
| **Alertable** | Trigger alarms on patterns |
| **Durable** | Configurable retention |

---

## Core Concepts

### Log Hierarchy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CLOUDWATCH LOGS STRUCTURE                                │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                         LOG GROUP                                    │
    │                 /aws/ecs/myapp\-production/api                        │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │                    LOG STREAM                                │   │
    │   │          ecs/api/abc123\-task\-id                              │   │
    │   │                                                              │   │
    │   │   ┌─────────────────────────────────────────────────────┐   │   │
    │   │   │                  LOG EVENT                           │   │   │
    │   │   │                                                      │   │   │
    │   │   │  Timestamp: 2024\-01\-15T10:30:00Z                      │   │   │
    │   │   │  Message: INFO: Request received from 10.0.1.50       │   │   │
    │   │   │                                                      │   │   │
    │   │   └─────────────────────────────────────────────────────┘   │   │
    │   │   ┌─────────────────────────────────────────────────────┐   │   │
    │   │   │  Timestamp: 2024\-01\-15T10:30:01Z                      │   │   │
    │   │   │  Message: INFO: Request processed in 45ms             │   │   │
    │   │   └─────────────────────────────────────────────────────┘   │   │
    │   │                                                              │   │
    │   └──────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │  LOG STREAM: ecs/api/def456\-task\-id                         │   │
    │   └─────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘

    NAMING CONVENTION:
    Log Group:  /aws/{service}/{application}/{environment}
    Log Stream: {service}/{container}/{task-id}
```

---

## Log Sources

### Common Log Sources

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LOG SOURCES                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  AUTOMATIC (No setup required):                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ * Lambda function logs                                               │   │
│  │ * API Gateway access logs                                            │   │
│  │ * CloudTrail logs                                                    │   │
│  │ * VPC Flow Logs                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  REQUIRES CONFIGURATION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ * ECS/Fargate (awslogs driver)                                       │   │
│  │ * EC2 (CloudWatch Agent)                                             │   │
│  │ * RDS (parameter group setting)                                      │   │
│  │ * Custom applications                                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ECS LOG CONFIGURATION:                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  "logConfiguration": {                                               │   │
│  │    "logDriver": "awslogs",                                           │   │
│  │    "options": {                                                      │   │
│  │      "awslogs\-group": "/ecs/myapp",                                  │   │
│  │      "awslogs\-region": "us\-east\-1",                                  │   │
│  │      "awslogs\-stream\-prefix": "api"                                  │   │
│  │    }                                                                 │   │
│  │  }                                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Log Insights

### Query Language

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CLOUDWATCH LOGS INSIGHTS                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  BASIC QUERIES:                                                             │
│                                                                             │
│  # Find all errors                                                          │
│  fields @timestamp, @message                                                │
│  | filter @message like /ERROR/                                             │
│  | sort @timestamp desc                                                     │
│  | limit 100                                                                │
│                                                                             │
│  # Count errors by hour                                                     │
│  fields @timestamp                                                          │
│  | filter @message like /ERROR/                                             │
│  | stats count(*) as errors by bin(1h)                                      │
│                                                                             │
│  # Find slow requests (>1s)                                                 │
│  fields @timestamp, @message                                                │
│  | parse @message "processed in *ms" as duration                           │
│  | filter duration > 1000                                                   │
│  | sort duration desc                                                       │
│                                                                             │
│  # Top 10 error messages                                                    │
│  fields @message                                                            │
│  | filter @message like /ERROR/                                             │
│  | stats count(*) as count by @message                                      │
│  | sort count desc                                                          │
│  | limit 10                                                                 │
│                                                                             │
│  PARSE EXAMPLES:                                                            │
│  # Parse JSON logs                                                          │
│  | parse @message '{"level":"*","msg":"*"}' as level, msg                   │
│                                                                             │
│  # Parse structured logs                                                    │
│  | parse @message '[*] * \- *' as level, timestamp, message                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Retention and Storage

### Retention Policies

| Retention | Use Case |
|:----------|:---------|
| 1 day | Development, debugging |
| 7 days | Short\-term troubleshooting |
| 30 days | Production applications |
| 90 days | Compliance requirements |
| 1 year | Audit logs |
| Never expire | Regulatory (use S3 export) |

### Export to S3

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LOG ARCHIVAL PATTERN                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   CloudWatch Logs ──▶ Subscription Filter ──▶ Kinesis Firehose ──▶ S3      │
│                                                                             │
│   OR                                                                        │
│                                                                             │
│   CloudWatch Logs ──▶ Export Task ──▶ S3 (manual/scheduled)                │
│                                                                             │
│   BENEFITS:                                                                 │
│   * Lower cost ($0.023/GB in S3 vs $0.03/GB in CW)                          │
│   * Query with Athena                                                       │
│   * Long\-term retention                                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CLOUDWATCH LOGS BEST PRACTICES                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. STRUCTURED LOGGING                                                      │
│     * Use JSON format                                                       │
│     * Include: timestamp, level, message, request_id                        │
│     * Example: {"level":"INFO","msg":"Request","duration_ms":45}           │
│                                                                             │
│  2. NAMING CONVENTION                                                       │
│     * Log Group: /aws/{service}/{app}/{env}                                 │
│     * Example: /aws/ecs/myapp\-prod/api                                      │
│                                                                             │
│  3. RETENTION                                                               │
│     * Set appropriate retention (don't use "never expire")                  │
│     * Export old logs to S3 for long\-term storage                          │
│                                                                             │
│  4. ENCRYPTION                                                              │
│     * Use KMS encryption for sensitive logs                                 │
│     * Set at log group level                                                │
│                                                                             │
│  5. METRIC FILTERS                                                          │
│     * Create metrics from log patterns                                      │
│     * Set alarms on error counts                                            │
│                                                                             │
│  6. LOG LEVELS                                                              │
│     * DEBUG: Development only                                               │
│     * INFO: Normal operations                                               │
│     * WARN: Potential issues                                                │
│     * ERROR: Failures requiring attention                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create Log Group (CLI)

```bash
# Create log group
aws logs create-log-group \
    --log-group-name /aws/ecs/myapp-prod/api

# Set retention
aws logs put-retention-policy \
    --log-group-name /aws/ecs/myapp-prod/api \
    --retention-in-days 30

# Query logs
aws logs start-query \
    --log-group-name /aws/ecs/myapp-prod/api \
    --start-time $(date -d '1 hour ago' +%s) \
    --end-time $(date +%s) \
    --query-string 'filter @message like /ERROR/ | limit 10'
```

### Python Logging

```python
import logging
import json

class JsonFormatter(logging.Formatter):
    def format(self, record):
        return json.dumps({
            'timestamp': self.formatTime(record),
            'level': record.levelname,
            'message': record.getMessage(),
            'module': record.module
        })

# Setup
logger = logging.getLogger()
handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())
logger.addHandler(handler)
logger.setLevel(logging.INFO)

# Usage
logger.info("Request processed", extra={'duration_ms': 45})
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **Ingestion** | $0.50/GB |
| **Storage** | $0.03/GB/month |
| **Insights queries** | $0.005/GB scanned |
| **Vended logs** | $0.00 (from Lambda, VPC, etc.) |

### Cost Example

```
100 GB/month logs:

Ingestion: 100 GB × $0.50 = $50.00
Storage (30 days): 100 GB × $0.03 = $3.00
Queries (50 GB scanned): 50 GB × $0.005 = $0.25
──────────────────────────────────────────────
Total: ~$53.25/month
```

---

## Official Documentation

* [CloudWatch Logs User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/)
* [Log Insights Query Syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
* [CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)

---

**Next**: [CloudWatch Metrics & Alarms](../02\-CloudWatch\-Metrics\-Alarms/README.md) →
