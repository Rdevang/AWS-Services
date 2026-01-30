# AWS Cloud Map (Service Discovery)

> **Official Documentation**: https://docs.aws.amazon.com/cloud-map/

## Table of Contents

* [What is Cloud Map?](#what-is-cloud-map)
* [Why Use Cloud Map?](#why-use-cloud-map)
* [Core Concepts](#core-concepts)
* [Namespace Types](#namespace-types)
* [Integration with ECS](#integration-with-ecs)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is Cloud Map?

**AWS Cloud Map** is a cloud resource discovery service that lets you define custom names for your application resources and maintains the updated locations of these dynamically changing resources.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CLOUD MAP = DNS FOR YOUR SERVICES                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PROBLEM: How do services find each other?                                 │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  API Service needs to talk to Redis...                               │  │
│   │                                                                      │  │
│   │  WITHOUT Service Discovery:                                          │  │
│   │  ┌─────────┐                  ┌─────────┐                           │  │
│   │  │   API   │ ──────────────▶ │  Redis  │                           │  │
│   │  │         │  10.0.1.50:6379  │ 10.0.1.50                           │  │
│   │  └─────────┘                  └─────────┘                           │  │
│   │                                    │                                 │  │
│   │                                    ▼ Redis restarts...               │  │
│   │                               ┌─────────┐                           │  │
│   │                               │  Redis  │                           │  │
│   │                               │ 10.0.2.75│ ← NEW IP!                │  │
│   │                               └─────────┘                           │  │
│   │                                                                      │  │
│   │  API breaks! 😱 Hardcoded IP no longer works.                        │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  WITH Cloud Map (Service Discovery):                                 │  │
│   │                                                                      │  │
│   │  ┌─────────┐      DNS Query      ┌─────────┐                        │  │
│   │  │   API   │ ──────────────────▶│Cloud Map│                        │  │
│   │  │         │ "redis.myapp.local" │         │                        │  │
│   │  └─────────┘                     └────┬────┘                        │  │
│   │       │                               │                              │  │
│   │       │          Returns: 10.0.2.75   │                              │  │
│   │       │◀──────────────────────────────┘                              │  │
│   │       │                                                              │  │
│   │       ▼                                                              │  │
│   │  ┌─────────┐                                                         │  │
│   │  │  Redis  │  Cloud Map automatically updates when IP changes        │  │
│   │  │10.0.2.75│                                                         │  │
│   │  └─────────┘                                                         │  │
│   │                                                                      │  │
│   │  API always works! 😊 Uses DNS name, not hardcoded IP.               │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use Cloud Map?

| Benefit | Description |
|:--------|:------------|
| **Dynamic Discovery** | Services find each other automatically |
| **Health Checks** | Only route to healthy instances |
| **DNS Integration** | Standard DNS or API\-based discovery |
| **ECS Integration** | Native support for ECS services |
| **Multi\-Protocol** | TCP, UDP, HTTP endpoints |

---

## Core Concepts

### Cloud Map Hierarchy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CLOUD MAP STRUCTURE                                      │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                          NAMESPACE                                   │
    │                    myapp\-production.local                            │
    │                   (private DNS namespace)                            │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │                       SERVICE                                │   │
    │   │                        redis                                 │   │
    │   │             redis.myapp\-production.local                     │   │
    │   │                                                              │   │
    │   │   ┌─────────────────────────────────────────────────────┐   │   │
    │   │   │                  INSTANCE                            │   │   │
    │   │   │                                                      │   │   │
    │   │   │  ID: abc123                                          │   │   │
    │   │   │  IP: 10.0.1.50                                       │   │   │
    │   │   │  Port: 6379                                          │   │   │
    │   │   │  Health: HEALTHY                                     │   │   │
    │   │   │                                                      │   │   │
    │   │   └─────────────────────────────────────────────────────┘   │   │
    │   │                                                              │   │
    │   └──────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │                       SERVICE                                │   │
    │   │                        api                                   │   │
    │   │              api.myapp\-production.local                      │   │
    │   │                                                              │   │
    │   │   Instance 1: 10.0.1.100:8000 (HEALTHY)                     │   │
    │   │   Instance 2: 10.0.2.100:8000 (HEALTHY)                     │   │
    │   │   Instance 3: 10.0.3.100:8000 (UNHEALTHY) ← not returned    │   │
    │   │                                                              │   │
    │   └──────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘
```

---

## Namespace Types

| Type | DNS | Use Case |
|:-----|:----|:---------|
| **Private DNS** | Route 53 private hosted zone | Services within VPC |
| **Public DNS** | Route 53 public hosted zone | Public\-facing services |
| **HTTP** | API\-based only (no DNS) | Non\-DNS discovery |

---

## Integration with ECS

### ECS Service Discovery

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ECS + CLOUD MAP INTEGRATION                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   When ECS task starts:                                                     │
│   1. Task gets private IP (e.g., 10.0.1.100)                                │
│   2. ECS automatically registers with Cloud Map                             │
│   3. DNS record created: redis.myapp.local → 10.0.1.100                    │
│                                                                             │
│   When ECS task stops:                                                      │
│   1. ECS automatically deregisters from Cloud Map                           │
│   2. DNS record removed                                                     │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                      │  │
│   │   ECS Service Definition:                                            │  │
│   │   {                                                                  │  │
│   │     "serviceRegistries": [{                                          │  │
│   │       "registryArn": "arn:aws:servicediscovery:...:service/srv\-xxx",│  │
│   │       "containerName": "redis",                                      │  │
│   │       "containerPort": 6379                                          │  │
│   │     }]                                                               │  │
│   │   }                                                                  │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   APPLICATION CONNECTION:                                                   │
│                                                                             │
│   # Instead of hardcoded IP:                                                │
│   # REDIS_HOST=10.0.1.50                                                    │
│                                                                             │
│   # Use DNS name:                                                           │
│   REDIS_HOST=redis.myapp\-production.local                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

| Practice | Recommendation |
|:---------|:---------------|
| **Naming** | Use environment in namespace: `myapp-prod.local` |
| **Health Checks** | Enable health checks for automatic failover |
| **TTL** | Use short TTL (10\-60s) for dynamic services |
| **Private DNS** | Use for internal service\-to\-service communication |

---

## Hands\-On Examples

### Create Namespace and Service (CLI)

```bash
# Create private DNS namespace
aws servicediscovery create-private-dns-namespace \
    --name myapp-prod.local \
    --vpc vpc-12345678

# Create service
aws servicediscovery create-service \
    --name redis \
    --namespace-id ns-xxxxx \
    --dns-config "NamespaceId=ns-xxxxx,DnsRecords=[{Type=A,TTL=60}]" \
    --health-check-custom-config FailureThreshold=1
```

### Terraform Example

```hcl
# Namespace
resource "aws_service_discovery_private_dns_namespace" "main" {
  name        = "myapp-${var.environment}.local"
  vpc         = aws_vpc.main.id
  description = "Service discovery for ${var.environment}"
}

# Service
resource "aws_service_discovery_service" "redis" {
  name = "redis"

  dns_config {
    namespace_id = aws_service_discovery_private_dns_namespace.main.id
    
    dns_records {
      ttl  = 60
      type = "A"
    }
  }

  health_check_custom_config {
    failure_threshold = 1
  }
}
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **Namespace** | $0.10/month |
| **Service instance** | $0.10/1M discovered |
| **Health checks** | $0.10/1M checks |

---

## Official Documentation

* [Cloud Map Developer Guide](https://docs.aws.amazon.com/cloud-map/latest/dg/)
* [ECS Service Discovery](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-discovery.html)
* [Cloud Map Pricing](https://aws.amazon.com/cloud-map/pricing/)

---

**Next**: [Lambda \- Serverless Functions](../../09-Serverless-CICD/01-Lambda/README.md) →
