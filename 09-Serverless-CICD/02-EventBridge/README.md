# Amazon EventBridge

> **Official Documentation**: https://docs.aws.amazon.com/eventbridge/

## Table of Contents

* [What is EventBridge?](#what-is-eventbridge)
* [Why Use EventBridge?](#why-use-eventbridge)
* [Core Concepts](#core-concepts)
* [EventBridge Scheduler](#eventbridge-scheduler)
* [Event Patterns](#event-patterns)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is EventBridge?

**Amazon EventBridge** is a serverless event bus that makes it easy to connect applications using data from your own apps, SaaS applications, and AWS services.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EVENTBRIDGE = EVENT ROUTER                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   EVENT SOURCES                 EVENTBRIDGE                   TARGETS       │
│                                                                             │
│   ┌──────────────┐             ┌───────────┐              ┌──────────────┐ │
│   │ AWS Services │────────────▶│           │─────────────▶│   Lambda     │ │
│   │ (EC2, S3...) │             │           │              └──────────────┘ │
│   └──────────────┘             │           │                               │
│                                │   Event   │              ┌──────────────┐ │
│   ┌──────────────┐             │    Bus    │─────────────▶│    SQS       │ │
│   │ Custom Apps  │────────────▶│           │              └──────────────┘ │
│   │              │             │  (Rules)  │                               │
│   └──────────────┘             │           │              ┌──────────────┐ │
│                                │           │─────────────▶│   Step Fn    │ │
│   ┌──────────────┐             │           │              └──────────────┘ │
│   │ Schedulers   │────────────▶│           │                               │
│   │ (cron/rate)  │             └───────────┘              ┌──────────────┐ │
│   └──────────────┘                                   ────▶│   SNS        │ │
│                                                           └──────────────┘ │
│                                                                             │
│   USE CASES:                                                                │
│   * Schedule cron jobs                                                      │
│   * React to AWS events                                                     │
│   * Build event\-driven architectures                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use EventBridge?

| Benefit | Description |
|:--------|:------------|
| **Serverless** | No infrastructure to manage |
| **Scalable** | Handles any event volume |
| **Decoupled** | Loose coupling between services |
| **Scheduling** | Cron and rate\-based schedules |
| **Filtering** | Route events based on content |

---

## Core Concepts

### EventBridge Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EVENTBRIDGE CONCEPTS                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  EVENT BUS: Channel for events (default or custom)                          │
│                                                                             │
│  RULE: Matches events and routes to targets                                 │
│                                                                             │
│  TARGET: Where matched events are sent (Lambda, SQS, etc.)                  │
│                                                                             │
│  SCHEDULE: Cron or rate expression for time\-based events                    │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │   EVENT STRUCTURE:                                                   │   │
│  │   {                                                                  │   │
│  │     "version": "0",                                                  │   │
│  │     "id": "abc123",                                                  │   │
│  │     "detail\-type": "EC2 Instance State\-change",                      │   │
│  │     "source": "aws.ec2",                                             │   │
│  │     "account": "123456789012",                                       │   │
│  │     "time": "2024\-01\-15T10:00:00Z",                                  │   │
│  │     "region": "us\-east\-1",                                           │   │
│  │     "detail": {                                                      │   │
│  │       "instance\-id": "i\-1234567890",                                 │   │
│  │       "state": "running"                                             │   │
│  │     }                                                                │   │
│  │   }                                                                  │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## EventBridge Scheduler

### Schedule Types

| Type | Syntax | Example |
|:-----|:-------|:--------|
| **Rate** | rate(value unit) | `rate(5 minutes)` |
| **Cron** | cron(min hr day mon dow yr) | `cron(0 8 * * ? *)` |
| **One\-time** | at(yyyy\-mm\-ddThh:mm:ss) | `at(2024-01-15T10:00:00)` |

### Common Cron Expressions

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CRON EXPRESSIONS                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  cron(minutes hours day-of-month month day-of-week year)                    │
│                                                                             │
│  EXAMPLES:                                                                  │
│  * Every hour:        cron(0 * * * ? *)                                     │
│  * Daily at 8am:      cron(0 8 * * ? *)                                     │
│  * Mon\-Fri at 9am:    cron(0 9 ? * MON\-FRI *)                               │
│  * First of month:    cron(0 0 1 * ? *)                                     │
│  * Every 15 minutes:  cron(0/15 * * * ? *)                                  │
│                                                                             │
│  ⚠️  All times are in UTC by default                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Event Patterns

### Pattern Matching

```json
// Match specific EC2 state changes
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["stopped", "terminated"]
  }
}
```

```json
// Match S3 events for specific bucket and prefix
{
  "source": ["aws.s3"],
  "detail-type": ["Object Created"],
  "detail": {
    "bucket": {
      "name": ["my-bucket"]
    },
    "object": {
      "key": [{"prefix": "uploads/"}]
    }
  }
}
```

---

## Best Practices

| Practice | Recommendation |
|:---------|:---------------|
| **Dead Letter Queue** | Configure DLQ for failed deliveries |
| **Retry Policy** | Set appropriate retry settings |
| **Idempotency** | Make targets idempotent |
| **Monitoring** | Set up CloudWatch alarms |
| **Naming** | Use descriptive rule names |

---

## Hands\-On Examples

### Create Scheduled Rule (CLI)

```bash
# Create rule to run Lambda every hour
aws events put-rule \
    --name hourly-job \
    --schedule-expression "rate(1 hour)" \
    --state ENABLED

# Add Lambda target
aws events put-targets \
    --rule hourly-job \
    --targets "Id"="1","Arn"="arn:aws:lambda:us-east-1:123456789012:function:myFunction"
```

### Terraform Example

```hcl
resource "aws_cloudwatch_event_rule" "daily_cleanup" {
  name                = "daily-cleanup"
  description         = "Runs cleanup job daily at midnight"
  schedule_expression = "cron(0 0 * * ? *)"
}

resource "aws_cloudwatch_event_target" "cleanup_lambda" {
  rule      = aws_cloudwatch_event_rule.daily_cleanup.name
  target_id = "cleanup"
  arn       = aws_lambda_function.cleanup.arn
}
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **Events published** | $1.00/million events |
| **Scheduler invocations** | $1.00/million invocations |
| **Archive & Replay** | $0.10/GB stored |

**Free Tier**: First 14 million events/month

---

## Official Documentation

* [EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/)
* [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/)
* [EventBridge Pricing](https://aws.amazon.com/eventbridge/pricing/)

---

**Next**: [CodeBuild](../03-CodeBuild/README.md) →
