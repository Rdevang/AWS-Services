# CloudWatch Metrics & Alarms

> **Official Documentation**: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/

## Table of Contents

* [What are CloudWatch Metrics?](#what-are-cloudwatch-metrics)
* [Metric Types](#metric-types)
* [CloudWatch Alarms](#cloudwatch-alarms)
* [Common Metrics by Service](#common-metrics-by-service)
* [Custom Metrics](#custom-metrics)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What are CloudWatch Metrics?

**CloudWatch Metrics** are time\-series data points representing the behavior of your AWS resources and applications.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    METRICS = MEASUREMENTS OVER TIME                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   EXAMPLE: EC2 CPU Utilization                                              │
│                                                                             │
│   100% │                              *                                     │
│    80% │           *        *    *   * *                                    │
│    60% │      *   * *      * *  *       *                                   │
│    40% │  *  * *     *    *   *          *  *                               │
│    20% │ *          *  *                    *                               │
│     0% └──────────────────────────────────────────────▶                    │
│         10:00    10:30    11:00    11:30    12:00   Time                    │
│                                                                             │
│   Each point is a METRIC DATA POINT                                         │
│   Collected at regular intervals (1 min or 5 min)                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Metric Types

### AWS Service Metrics vs Custom Metrics

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    METRIC TYPES                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  AWS SERVICE METRICS (Automatic):                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ * EC2: CPUUtilization, NetworkIn, NetworkOut                         │   │
│  │ * RDS: CPUUtilization, FreeableMemory, DatabaseConnections          │   │
│  │ * ECS: CPUUtilization, MemoryUtilization                            │   │
│  │ * ALB: RequestCount, TargetResponseTime, HTTPCode_*                 │   │
│  │ * Lambda: Invocations, Duration, Errors                             │   │
│  │                                                                      │   │
│  │ Resolution: 5 minutes (free) or 1 minute (detailed)                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  CUSTOM METRICS (You publish):                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ * Application\-specific metrics                                       │   │
│  │ * Business metrics (orders/min, user signups)                        │   │
│  │ * Custom health checks                                               │   │
│  │                                                                      │   │
│  │ Resolution: 1 second to 1 minute                                     │   │
│  │ Cost: $0.30 per custom metric per month                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Metric Dimensions

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    METRIC DIMENSIONS                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Dimensions identify specific resources:                                    │
│                                                                             │
│  Namespace: AWS/EC2                                                         │
│  Metric: CPUUtilization                                                     │
│  Dimensions:                                                                │
│    * InstanceId: i\-1234567890abcdef0                                        │
│    * OR InstanceType: m5.large (aggregate)                                  │
│    * OR AutoScalingGroupName: my\-asg                                        │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  Same metric, different dimensions:                                  │   │
│  │                                                                      │   │
│  │  CPUUtilization                                                      │   │
│  │    └── InstanceId=i\-abc123 ── 45%                                    │   │
│  │    └── InstanceId=i\-def456 ── 78%                                    │   │
│  │    └── InstanceType=m5.large ── 62% (average)                       │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## CloudWatch Alarms

### Alarm States

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ALARM STATES                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌───────────────┐                                                         │
│   │      OK       │  Metric within threshold                                │
│   │   (Green)     │                                                         │
│   └───────┬───────┘                                                         │
│           │ Threshold breached                                              │
│           ▼                                                                 │
│   ┌───────────────┐                                                         │
│   │    ALARM      │  Metric outside threshold                               │
│   │    (Red)      │  → Actions triggered                                    │
│   └───────┬───────┘                                                         │
│           │                                                                 │
│           ▼                                                                 │
│   ┌───────────────┐                                                         │
│   │ INSUFFICIENT  │  Not enough data points                                 │
│   │    DATA       │                                                         │
│   │   (Gray)      │                                                         │
│   └───────────────┘                                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Alarm Configuration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ALARM ANATOMY                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ALARM: HighCPUAlarm                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                      │  │
│   │  Metric:       AWS/EC2 CPUUtilization                                │  │
│   │  Dimension:    InstanceId = i\-1234567890abcdef0                      │  │
│   │  Statistic:    Average                                               │  │
│   │  Period:       5 minutes (300 seconds)                               │  │
│   │  Threshold:    > 80%                                                 │  │
│   │  Datapoints:   3 out of 5 (breached 3 times in 25 min)              │  │
│   │                                                                      │  │
│   │  Actions:                                                            │  │
│   │    ALARM:      Notify SNS topic "alerts"                             │  │
│   │    OK:         Notify SNS topic "alerts" (resolved)                  │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   VISUALIZATION:                                                            │
│   100% ─────────────────────────────────── Threshold (80%)                 │
│    80% │                    *  *  *                                        │
│    60% │           *  *  *                                                 │
│    40% │  *  *  *                                                          │
│    20% │                                                                   │
│     0% └──────────────────────────────────▶                               │
│              │           │                                                  │
│              OK        ALARM triggered                                      │
│                       (3 datapoints > 80%)                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Alarm Actions

| Action Type | Description |
|:------------|:------------|
| **SNS Notification** | Send email, SMS, or trigger Lambda |
| **Auto Scaling** | Scale EC2 instances up/down |
| **EC2 Action** | Stop, terminate, reboot, recover |
| **Systems Manager** | Run automation documents |

---

## Common Metrics by Service

### EC2

| Metric | Description | Typical Alarm |
|:-------|:------------|:--------------|
| CPUUtilization | CPU usage % | > 80% |
| StatusCheckFailed | Health check | > 0 |
| NetworkIn/Out | Bytes transferred | Anomaly |

### RDS

| Metric | Description | Typical Alarm |
|:-------|:------------|:--------------|
| CPUUtilization | CPU usage % | > 80% |
| FreeableMemory | Available RAM | < 1GB |
| DatabaseConnections | Active connections | > 80% of max |
| FreeStorageSpace | Available disk | < 20% |

### ECS/Fargate

| Metric | Description | Typical Alarm |
|:-------|:------------|:--------------|
| CPUUtilization | Task CPU % | > 80% |
| MemoryUtilization | Task memory % | > 80% |

### ALB

| Metric | Description | Typical Alarm |
|:-------|:------------|:--------------|
| TargetResponseTime | Latency | > 2 seconds |
| HTTPCode_ELB_5XX | Server errors | > 10/min |
| UnHealthyHostCount | Bad targets | > 0 |

---

## Custom Metrics

### Publishing Custom Metrics

```python
import boto3

cloudwatch = boto3.client('cloudwatch')

# Publish custom metric
cloudwatch.put_metric_data(
    Namespace='MyApp',
    MetricData=[
        {
            'MetricName': 'OrdersProcessed',
            'Dimensions': [
                {'Name': 'Environment', 'Value': 'production'},
                {'Name': 'Service', 'Value': 'order-processor'}
            ],
            'Value': 150,
            'Unit': 'Count'
        },
        {
            'MetricName': 'ProcessingTime',
            'Dimensions': [
                {'Name': 'Environment', 'Value': 'production'}
            ],
            'Value': 45.5,
            'Unit': 'Milliseconds'
        }
    ]
)
```

---

## Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    METRICS & ALARMS BEST PRACTICES                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. ESSENTIAL ALARMS                                                        │
│     * CPU/Memory utilization (> 80%)                                        │
│     * Error rates (> 1%)                                                    │
│     * Storage space (< 20%)                                                 │
│     * Health checks (any failure)                                           │
│                                                                             │
│  2. AVOID ALARM FATIGUE                                                     │
│     * Use "M out of N" datapoints                                           │
│     * Set realistic thresholds                                              │
│     * Group related alarms                                                  │
│     * Route to appropriate teams                                            │
│                                                                             │
│  3. COST OPTIMIZATION                                                       │
│     * Use basic (5\-min) monitoring when possible                            │
│     * Limit custom metrics                                                  │
│     * Use metric math instead of multiple metrics                           │
│                                                                             │
│  4. NAMING CONVENTION                                                       │
│     * Alarm: {Environment}\-{Service}\-{Metric}\-{Condition}                  │
│     * Example: prod\-api\-cpu\-high                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create Alarm (CLI)

```bash
# Create CPU alarm
aws cloudwatch put-metric-alarm \
    --alarm-name prod-api-cpu-high \
    --alarm-description "API server CPU above 80%" \
    --metric-name CPUUtilization \
    --namespace AWS/EC2 \
    --statistic Average \
    --period 300 \
    --threshold 80 \
    --comparison-operator GreaterThanThreshold \
    --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
    --evaluation-periods 3 \
    --alarm-actions arn:aws:sns:us-east-1:123456789012:alerts
```

### Terraform Example

```hcl
resource "aws_cloudwatch_metric_alarm" "cpu_high" {
  alarm_name          = "prod-api-cpu-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 3
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  alarm_description   = "API CPU utilization above 80%"
  
  dimensions = {
    InstanceId = aws_instance.api.id
  }

  alarm_actions = [aws_sns_topic.alerts.arn]
  ok_actions    = [aws_sns_topic.alerts.arn]
}
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **Basic monitoring** | Free (5\-min resolution) |
| **Detailed monitoring** | $2.10/instance/month (1\-min) |
| **Custom metrics** | $0.30/metric/month |
| **Alarms** | $0.10/alarm/month |
| **Dashboard** | $3/dashboard/month |

---

## Official Documentation

* [CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)
* [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
* [Pricing](https://aws.amazon.com/cloudwatch/pricing/)

---

**Next**: [CloudWatch Dashboard](../03\-CloudWatch\-Dashboard/README.md) →
