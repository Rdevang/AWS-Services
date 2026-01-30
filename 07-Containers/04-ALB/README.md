# Application Load Balancer (ALB)

> **Official Documentation**: https://docs.aws.amazon.com/elasticloadbalancing/

## Table of Contents

* [What is ALB?](#what-is-alb)
* [Why Use ALB?](#why-use-alb)
* [ALB vs Other Load Balancers](#alb-vs-other-load-balancers)
* [Core Components](#core-components)
* [Routing](#routing)
* [Health Checks](#health-checks)
* [SSL/TLS Termination](#ssltls-termination)
* [Security](#security)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is ALB?

**Application Load Balancer (ALB)** operates at Layer 7 (HTTP/HTTPS) and intelligently distributes incoming traffic across multiple targets (EC2, ECS, Lambda) based on the content of the request.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ALB = SMART TRAFFIC DIRECTOR                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   WITHOUT Load Balancer:                WITH ALB:                           │
│                                                                             │
│   Users know specific server           Users hit ONE endpoint               │
│                                                                             │
│   User 1 → Server 1                    User 1 ─┐                           │
│   User 2 → Server 2                    User 2 ─┼─→ ALB ─→ Server 1         │
│   User 3 → Server 1 (overloaded!)      User 3 ─┤        ─→ Server 2         │
│                                        User 4 ─┘        ─→ Server 3         │
│                                                                             │
│   Problems:                            Benefits:                            │
│   * Single point of failure            * High availability                  │
│   * Manual scaling                     * Auto distributes load              │
│   * Uneven distribution                * Health checks                      │
│   * No SSL termination                 * SSL termination                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use ALB?

| Feature | Benefit |
|:--------|:--------|
| **Content\-based routing** | Route /api to API servers, /web to web servers |
| **WebSocket support** | Real\-time applications |
| **HTTP/2 support** | Better performance |
| **SSL termination** | Offload SSL from servers |
| **Health checks** | Only route to healthy targets |
| **Sticky sessions** | User stays on same server |
| **AWS WAF integration** | Built\-in security |

---

## ALB vs Other Load Balancers

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AWS LOAD BALANCER COMPARISON                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────┬───────────────┬───────────────┬───────────────────────┐ │
│  │               │     ALB       │     NLB       │     Gateway LB        │ │
│  │               │ (Application) │  (Network)    │  (Gateway)            │ │
│  ├───────────────┼───────────────┼───────────────┼───────────────────────┤ │
│  │ Layer         │ Layer 7       │ Layer 4       │ Layer 3               │ │
│  │               │ (HTTP/HTTPS)  │ (TCP/UDP)     │ (IP)                  │ │
│  ├───────────────┼───────────────┼───────────────┼───────────────────────┤ │
│  │ Routing       │ Path, host,   │ Port only     │ IP protocol           │ │
│  │               │ headers       │               │                       │ │
│  ├───────────────┼───────────────┼───────────────┼───────────────────────┤ │
│  │ Performance   │ Good          │ Extreme       │ Network appliances    │ │
│  │               │               │ (millions/sec)│                       │ │
│  ├───────────────┼───────────────┼───────────────┼───────────────────────┤ │
│  │ Static IP     │ No (use DNS)  │ Yes           │ Yes                   │ │
│  ├───────────────┼───────────────┼───────────────┼───────────────────────┤ │
│  │ SSL           │ Termination   │ Passthrough   │ N/A                   │ │
│  ├───────────────┼───────────────┼───────────────┼───────────────────────┤ │
│  │ Use Case      │ Web apps,     │ Gaming, IoT,  │ Firewalls,            │ │
│  │               │ APIs          │ extreme perf  │ appliances            │ │
│  └───────────────┴───────────────┴───────────────┴───────────────────────┘ │
│                                                                             │
│  RECOMMENDATION: Use ALB for most web applications                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Core Components

### ALB Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ALB ARCHITECTURE                                    │
└─────────────────────────────────────────────────────────────────────────────┘

                              Internet
                                  │
                                  ▼
    ┌─────────────────────────────────────────────────────────────────────┐
    │                    APPLICATION LOAD BALANCER                         │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │                      LISTENER (Port 443)                     │   │
    │   │                                                              │   │
    │   │   Rules:                                                     │   │
    │   │   1. IF path = /api/*  → Forward to API Target Group        │   │
    │   │   2. IF path = /admin* → Forward to Admin Target Group      │   │
    │   │   3. Default          → Forward to Web Target Group         │   │
    │   │                                                              │   │
    │   └─────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘
                    │                   │                   │
                    ▼                   ▼                   ▼
    ┌───────────────────┐ ┌───────────────────┐ ┌───────────────────┐
    │ API Target Group  │ │Admin Target Group │ │ Web Target Group  │
    │                   │ │                   │ │                   │
    │ ┌─────┐ ┌─────┐   │ │     ┌─────┐       │ │ ┌─────┐ ┌─────┐   │
    │ │ECS  │ │ECS  │   │ │     │ECS  │       │ │ │ECS  │ │ECS  │   │
    │ │Task │ │Task │   │ │     │Task │       │ │ │Task │ │Task │   │
    │ └─────┘ └─────┘   │ │     └─────┘       │ │ └─────┘ └─────┘   │
    └───────────────────┘ └───────────────────┘ └───────────────────┘

    COMPONENTS:
    * LISTENER: Entry point (port + protocol)
    * RULES: Route based on conditions
    * TARGET GROUP: Collection of targets
    * TARGETS: EC2, ECS, Lambda, IP addresses
```

### Component Details

| Component | Description |
|:----------|:------------|
| **Listener** | Process that checks for connection requests (port 80, 443) |
| **Rule** | Conditions and actions for routing |
| **Target Group** | Logical grouping of targets |
| **Target** | Destination for traffic (ECS task, EC2, Lambda) |

---

## Routing

### Rule Conditions

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ALB ROUTING CONDITIONS                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PATH\-BASED ROUTING:                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  /api/*      → API Service                                          │   │
│  │  /images/*   → Static Content                                       │   │
│  │  /auth/*     → Auth Service                                         │   │
│  │  /*          → Web Service (default)                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  HOST\-BASED ROUTING:                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  api.example.com     → API Service                                  │   │
│  │  admin.example.com   → Admin Service                                │   │
│  │  www.example.com     → Web Service                                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  HEADER\-BASED ROUTING:                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  X\-Custom\-Header: mobile  → Mobile Service                          │   │
│  │  X\-API\-Version: v2        → API v2 Service                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  QUERY STRING ROUTING:                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  ?platform=ios     → iOS Service                                    │   │
│  │  ?version=beta     → Beta Service                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Rule Actions

| Action | Description |
|:-------|:------------|
| **Forward** | Send to target group |
| **Redirect** | HTTP redirect (301/302) |
| **Fixed Response** | Return static response |
| **Authenticate** | OIDC or Cognito auth |

---

## Health Checks

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ALB HEALTH CHECKS                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  HEALTH CHECK FLOW:                                                         │
│                                                                             │
│  ALB → GET /health → Target                                                 │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Target Group: api\-tg                                                │   │
│  │                                                                      │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                  │   │
│  │  │  Target 1   │  │  Target 2   │  │  Target 3   │                  │   │
│  │  │   HEALTHY   │  │   HEALTHY   │  │  UNHEALTHY  │                  │   │
│  │  │  (receives  │  │  (receives  │  │    (no      │                  │   │
│  │  │  traffic)   │  │  traffic)   │  │  traffic)   │                  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                  │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  HEALTH CHECK SETTINGS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Protocol: HTTP                                                       │   │
│  │ Path: /health                                                        │   │
│  │ Port: traffic\-port (same as application)                             │   │
│  │ Healthy threshold: 2 consecutive successes                           │   │
│  │ Unhealthy threshold: 3 consecutive failures                          │   │
│  │ Timeout: 5 seconds                                                   │   │
│  │ Interval: 30 seconds                                                 │   │
│  │ Success codes: 200                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  RECOMMENDED HEALTH CHECK ENDPOINT:                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  GET /health                                                         │   │
│  │  {                                                                   │   │
│  │    "status": "healthy",                                              │   │
│  │    "database": "connected",                                          │   │
│  │    "version": "1.2.3"                                                │   │
│  │  }                                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## SSL/TLS Termination

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SSL/TLS TERMINATION                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  OPTION 1: SSL Termination at ALB (Recommended)                             │
│                                                                             │
│   User                ALB                    Targets                        │
│    │                   │                        │                           │
│    │   HTTPS (443)     │    HTTP (80)           │                           │
│    │ ─────────────────▶│ ──────────────────────▶│                           │
│    │   (encrypted)     │    (unencrypted)       │                           │
│    │                   │                        │                           │
│                                                                             │
│   Benefits:                                                                 │
│   * Offload CPU from targets                                                │
│   * Centralized certificate management                                      │
│   * Easier certificate rotation                                             │
│                                                                             │
│  ─────────────────────────────────────────────────────────────────────     │
│                                                                             │
│  OPTION 2: End\-to\-End Encryption                                            │
│                                                                             │
│   User                ALB                    Targets                        │
│    │                   │                        │                           │
│    │   HTTPS (443)     │    HTTPS (443)         │                           │
│    │ ─────────────────▶│ ──────────────────────▶│                           │
│    │   (encrypted)     │    (encrypted)         │                           │
│    │                   │                        │                           │
│                                                                             │
│   Use for: Strict compliance requirements                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### ACM Certificate Integration

```bash
# Request certificate (ACM)
aws acm request-certificate \
    --domain-name example.com \
    --validation-method DNS \
    --subject-alternative-names "*.example.com"

# Attach to ALB listener
aws elbv2 create-listener \
    --load-balancer-arn arn:aws:elasticloadbalancing:... \
    --protocol HTTPS \
    --port 443 \
    --certificates CertificateArn=arn:aws:acm:us-east-1:123456789012:certificate/xxx \
    --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:...
```

---

## Security

### Security Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ALB SECURITY                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. SECURITY GROUPS                                                         │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  ALB Security Group:                                             │    │
│     │  Inbound:  0.0.0.0/0 → Port 443 (HTTPS)                         │    │
│     │            0.0.0.0/0 → Port 80 (redirect to HTTPS)               │    │
│     │  Outbound: Target SG → All ports                                 │    │
│     │                                                                  │    │
│     │  Target Security Group:                                          │    │
│     │  Inbound:  ALB SG → Application Port ONLY                        │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  2. SSL POLICIES                                                            │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  Use: ELBSecurityPolicy\-TLS13\-1\-2\-2021\-06 (or newer)            │    │
│     │  * TLS 1.2 and 1.3 only                                          │    │
│     │  * Strong ciphers                                                │    │
│     │  * Disables vulnerable protocols                                 │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  3. WAF INTEGRATION                                                         │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  Attach AWS WAF to ALB:                                          │    │
│     │  * SQL injection protection                                      │    │
│     │  * XSS protection                                                │    │
│     │  * Rate limiting                                                 │    │
│     │  * IP blocking                                                   │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  4. ACCESS LOGS                                                             │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  Enable access logs to S3:                                       │    │
│     │  * Request details                                               │    │
│     │  * Source IPs                                                    │    │
│     │  * Response codes                                                │    │
│     │  * Latency metrics                                               │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

| Category | Best Practice |
|:---------|:--------------|
| **Availability** | Deploy ALB across multiple AZs |
| **Security** | HTTPS only, strong TLS policy, WAF |
| **Health Checks** | Dedicated /health endpoint, appropriate timeouts |
| **Monitoring** | Enable access logs, CloudWatch metrics |
| **Cost** | Delete unused ALBs, optimize target groups |
| **Performance** | Use HTTP/2, connection draining |

---

## Hands\-On Examples

### Create ALB with Terraform

```hcl
# Application Load Balancer
resource "aws_lb" "main" {
  name               = "my-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id

  enable_deletion_protection = true

  tags = {
    Environment = "production"
  }
}

# Target Group
resource "aws_lb_target_group" "api" {
  name        = "api-tg"
  port        = 8000
  protocol    = "HTTP"
  vpc_id      = aws_vpc.main.id
  target_type = "ip"

  health_check {
    enabled             = true
    healthy_threshold   = 2
    unhealthy_threshold = 3
    timeout             = 5
    interval            = 30
    path                = "/health"
    matcher             = "200"
  }

  lifecycle {
    create_before_destroy = true
  }
}

# HTTPS Listener
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = aws_acm_certificate.main.arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.api.arn
  }
}

# HTTP to HTTPS Redirect
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.main.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "redirect"
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}
```

---

## Pricing

| Component | Cost (us\-east\-1) |
|:----------|:------------------|
| **ALB hour** | $0.0225/hour (~$16.43/month) |
| **LCU hour** | $0.008/LCU\-hour |

### What is an LCU?

Load Balancer Capacity Unit measures:
* New connections: 25/second
* Active connections: 3,000
* Processed bytes: 1 GB/hour
* Rule evaluations: 1,000/second

Most small\-medium applications: 1\-5 LCUs

### Cost Example

```
Small API:
ALB hours: $0.0225 × 730 = $16.43
LCU (2 avg): $0.008 × 730 × 2 = $11.68
──────────────────────────────────
Total: ~$28/month
```

---

## Official Documentation

* [ALB User Guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/)
* [ALB Listeners](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html)
* [Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)
* [ALB Pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)

---

**Next**: [CloudWatch Logs](../../08-Monitoring/01-CloudWatch-Logs/README.md) →
