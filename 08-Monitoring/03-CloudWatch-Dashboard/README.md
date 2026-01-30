# CloudWatch Dashboard

> **Official Documentation**: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html

## Table of Contents

* [What is CloudWatch Dashboard?](#what-is-cloudwatch-dashboard)
* [Dashboard Components](#dashboard-components)
* [Widget Types](#widget-types)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)

---

## What is CloudWatch Dashboard?

**CloudWatch Dashboards** are customizable home pages in the CloudWatch console that you can use to monitor your resources in a single view.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CLOUDWATCH DASHBOARD                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      MyApp Production Dashboard                      │   │
│  ├─────────────────────────────────────────────────────────────────────┤   │
│  │                                                                      │   │
│  │  ┌─────────────────────┐  ┌─────────────────────┐                   │   │
│  │  │   API CPU Usage     │  │   Request Count     │                   │   │
│  │  │   ▁▃▅▇█▆▄▂▁▃▅▇     │  │   ▂▄▆█▇▅▃▁▂▄▆█     │                   │   │
│  │  │   Current: 45%      │  │   Current: 1.2K/min │                   │   │
│  │  └─────────────────────┘  └─────────────────────┘                   │   │
│  │                                                                      │   │
│  │  ┌─────────────────────┐  ┌─────────────────────┐                   │   │
│  │  │   Error Rate        │  │   Response Time     │                   │   │
│  │  │      0.5%           │  │      125ms          │                   │   │
│  │  │   ✅ Normal         │  │   ✅ Normal         │                   │   │
│  │  └─────────────────────┘  └─────────────────────┘                   │   │
│  │                                                                      │   │
│  │  ┌───────────────────────────────────────────────────────────────┐  │   │
│  │  │   Database Connections                                         │  │   │
│  │  │   ████████████████████░░░░░░░░░░░░ 65/100                     │  │   │
│  │  └───────────────────────────────────────────────────────────────┘  │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Widget Types

| Widget | Use Case |
|:-------|:---------|
| **Line** | Trends over time (CPU, requests) |
| **Stacked Area** | Component breakdown |
| **Number** | Current value (large display) |
| **Gauge** | Percentage/threshold display |
| **Text** | Markdown documentation |
| **Logs** | Log Insights queries |
| **Alarm Status** | Multiple alarm states |

---

## Dashboard JSON Example

```json
{
  "widgets": [
    {
      "type": "metric",
      "x": 0,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "title": "API CPU Utilization",
        "metrics": [
          ["AWS/ECS", "CPUUtilization", "ClusterName", "myapp-prod", "ServiceName", "api"]
        ],
        "period": 60,
        "stat": "Average",
        "region": "us-east-1"
      }
    },
    {
      "type": "text",
      "x": 0,
      "y": 6,
      "width": 24,
      "height": 2,
      "properties": {
        "markdown": "## Quick Links\n[Logs](/cloudwatch/home#logsV2:log-groups) | [Alarms](/cloudwatch/home#alarmsV2:)"
      }
    }
  ]
}
```

---

## Best Practices

* **Organize by environment** \- Separate dashboards for prod/staging
* **Use consistent layout** \- Similar metrics in same positions
* **Include context** \- Add text widgets with runbooks
* **Set auto\-refresh** \- 1\-5 minute intervals
* **Use cross\-account** \- Aggregate multiple accounts

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **First 3 dashboards** | Free |
| **Additional dashboards** | $3/dashboard/month |

---

## Official Documentation

* [CloudWatch Dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html)
* [Dashboard Body Structure](https://docs.aws.amazon.com/AmazonCloudWatch/latest/APIReference/CloudWatch-Dashboard-Body-Structure.html)

---

**Next**: [VPC Endpoints](../../02-Networking/02-VPC-Endpoints/README.md) →
