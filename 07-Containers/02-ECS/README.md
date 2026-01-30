# Amazon ECS (Elastic Container Service)

> **Official Documentation**: https://docs.aws.amazon.com/ecs/

## Table of Contents

* [What is ECS?](#what-is-ecs)
* [Why Use ECS?](#why-use-ecs)
* [Core Concepts](#core-concepts)
* [ECS Architecture](#ecs-architecture)
* [Task Definitions](#task-definitions)
* [Services](#services)
* [Launch Types](#launch-types)
* [Networking](#networking)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is ECS?

**Amazon Elastic Container Service (ECS)** is a fully managed container orchestration service that helps you deploy, manage, and scale containerized applications.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CONTAINERS: THE PROBLEM ECS SOLVES                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   WITHOUT ECS (Manual Container Management):                                │
│                                                                             │
│   "I need to run 10 containers of my app..."                                │
│                                                                             │
│   ┌─────────┐  ┌─────────┐  ┌─────────┐                                    │
│   │ Server1 │  │ Server2 │  │ Server3 │                                    │
│   │ ┌─────┐ │  │ ┌─────┐ │  │ ┌─────┐ │                                    │
│   │ │ C1  │ │  │ │ C4  │ │  │ │ C8  │ │                                    │
│   │ ├─────┤ │  │ ├─────┤ │  │ ├─────┤ │                                    │
│   │ │ C2  │ │  │ │ C5  │ │  │ │ C9  │ │                                    │
│   │ ├─────┤ │  │ ├─────┤ │  │ ├─────┤ │                                    │
│   │ │ C3  │ │  │ │ C6  │ │  │ │ C10 │ │                                    │
│   │ └─────┘ │  │ ├─────┤ │  │ └─────┘ │                                    │
│   └─────────┘  │ │ C7  │ │  └─────────┘                                    │
│                │ └─────┘ │                                                  │
│   YOU decide:  └─────────┘                                                  │
│   * Which server has capacity?                                              │
│   * What if Server2 dies?                                                   │
│   * How to balance load?                                                    │
│   * How to update containers?                                               │
│                                                                             │
│   ─────────────────────────────────────────────────────────────────────    │
│                                                                             │
│   WITH ECS:                                                                 │
│                                                                             │
│   "Run 10 containers of my app"  →  ECS handles everything!                 │
│                                                                             │
│   ┌────────────────────────────────────────────────────────────────────┐   │
│   │                          ECS CLUSTER                               │   │
│   │  ┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐  │   │
│   │  │ C1  ││ C2  ││ C3  ││ C4  ││ C5  ││ C6  ││ C7  ││ C8  ││ C9  │  │   │
│   │  └─────┘└─────┘└─────┘└─────┘└─────┘└─────┘└─────┘└─────┘└─────┘  │   │
│   │                                                            ┌─────┐│   │
│   │  ECS automatically:                                        │ C10 ││   │
│   │  * Places containers optimally                             └─────┘│   │
│   │  * Replaces failed containers                                     │   │
│   │  * Scales based on demand                                         │   │
│   │  * Integrates with load balancers                                 │   │
│   └────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use ECS?

| Benefit | Description |
|:--------|:------------|
| **Fully Managed** | No control plane to manage |
| **AWS Integration** | Native integration with IAM, CloudWatch, ALB |
| **Flexible** | EC2 or Fargate (serverless) |
| **Cost Effective** | Pay only for resources used |
| **Secure** | Task IAM roles, Secrets Manager integration |
| **Scalable** | Auto\-scaling built\-in |

### ECS vs Kubernetes (EKS)

| Feature | ECS | EKS (Kubernetes) |
|:--------|:----|:-----------------|
| **Learning curve** | Lower | Higher |
| **AWS integration** | Native | Good |
| **Portability** | AWS only | Multi\-cloud |
| **Control plane cost** | Free | $0.10/hour (~$73/month) |
| **Complexity** | Simpler | More flexible |
| **Best for** | AWS\-focused teams | K8s expertise, multi\-cloud |

---

## Core Concepts

### ECS Hierarchy

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ECS HIERARCHY                                       │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                        CLUSTER                                       │
    │   (Logical grouping of tasks/services)                               │
    │                                                                      │
    │   ┌───────────────────────────────────────────────────────────────┐ │
    │   │                      SERVICE                                   │ │
    │   │   (Manages desired count of tasks)                             │ │
    │   │                                                                │ │
    │   │   ┌─────────────────────────────────────────────────────────┐ │ │
    │   │   │                    TASK                                  │ │ │
    │   │   │   (Running instance of Task Definition)                  │ │ │
    │   │   │                                                          │ │ │
    │   │   │   ┌─────────────┐   ┌─────────────┐                     │ │ │
    │   │   │   │ CONTAINER 1 │   │ CONTAINER 2 │                     │ │ │
    │   │   │   │   (app)     │   │  (sidecar)  │                     │ │ │
    │   │   │   └─────────────┘   └─────────────┘                     │ │ │
    │   │   └─────────────────────────────────────────────────────────┘ │ │
    │   └───────────────────────────────────────────────────────────────┘ │
    └─────────────────────────────────────────────────────────────────────┘

    DEFINITIONS:

    * CLUSTER: Logical boundary for your containers
    * SERVICE: Ensures N copies of your task are always running
    * TASK: One or more containers that run together
    * TASK DEFINITION: Blueprint for your task (like Dockerfile for containers)
    * CONTAINER: Individual Docker container
```

### Visual Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ECS WORKFLOW                                        │
└─────────────────────────────────────────────────────────────────────────────┘

    1. CREATE                2. DEFINE              3. RUN
    ┌──────────┐            ┌──────────┐          ┌──────────┐
    │ Docker   │   build    │   ECR    │  define  │   ECS    │
    │ Image    │ ─────────▶ │  (store) │ ───────▶ │ Task Def │
    └──────────┘   push     └──────────┘          └────┬─────┘
                                                       │
                                                       │ create service
                                                       ▼
    ┌─────────────────────────────────────────────────────────────────────┐
    │                         ECS CLUSTER                                  │
    │                                                                      │
    │   ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐              │
    │   │  Task   │  │  Task   │  │  Task   │  │  Task   │              │
    │   │   #1    │  │   #2    │  │   #3    │  │   #4    │              │
    │   └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘              │
    │        │            │            │            │                    │
    │        └────────────┴────────────┴────────────┘                    │
    │                           │                                         │
    │                           ▼                                         │
    │                   ┌───────────────┐                                 │
    │                   │ Load Balancer │                                 │
    │                   └───────────────┘                                 │
    │                           │                                         │
    └───────────────────────────┼─────────────────────────────────────────┘
                                │
                                ▼
                            Users
```

---

## Task Definitions

A task definition is a JSON document that describes your containers.

### Task Definition Structure

```json
{
  "family": "my-api-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/ecsTaskRole",
  "containerDefinitions": [
    {
      "name": "api",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-api:latest",
      "portMappings": [
        {
          "containerPort": 8000,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "ENVIRONMENT",
          "value": "production"
        }
      ],
      "secrets": [
        {
          "name": "DATABASE_URL",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:db-url"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/my-api",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "api"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:8000/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3
      },
      "essential": true
    }
  ]
}
```

### Key Task Definition Components

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TASK DEFINITION BREAKDOWN                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  TASK LEVEL SETTINGS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ cpu: "512"           │ 0.5 vCPU for entire task                     │   │
│  │ memory: "1024"       │ 1 GB RAM for entire task                     │   │
│  │ networkMode: awsvpc  │ Each task gets its own ENI                   │   │
│  │ executionRoleArn     │ Role for pulling images, logging             │   │
│  │ taskRoleArn          │ Role for application to call AWS APIs        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  CONTAINER LEVEL SETTINGS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ image                │ Docker image URI                              │   │
│  │ portMappings         │ Exposed ports                                 │   │
│  │ environment          │ Plain text env vars                           │   │
│  │ secrets              │ From Secrets Manager/Parameter Store          │   │
│  │ logConfiguration     │ Where to send logs                            │   │
│  │ healthCheck          │ Container health check                        │   │
│  │ essential            │ If true, task stops if container fails       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Services

An ECS Service ensures a specified number of tasks are running.

### Service Features

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ECS SERVICE FEATURES                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. DESIRED COUNT                                                           │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  Desired: 4 tasks                                                │    │
│     │                                                                  │    │
│     │  ┌────┐ ┌────┐ ┌────┐ ┌────┐                                    │    │
│     │  │Task│ │Task│ │Task│ │Task│  ← ECS maintains this count        │    │
│     │  └────┘ └────┘ └────┘ └────┘                                    │    │
│     │                                                                  │    │
│     │  If one fails → ECS automatically starts replacement            │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  2. LOAD BALANCER INTEGRATION                                               │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │           ┌─────────────────────┐                                │    │
│     │           │        ALB          │                                │    │
│     │           └──────────┬──────────┘                                │    │
│     │                      │                                           │    │
│     │      ┌───────────────┼───────────────┐                          │    │
│     │      ▼               ▼               ▼                          │    │
│     │   ┌────┐          ┌────┐          ┌────┐                        │    │
│     │   │Task│          │Task│          │Task│                        │    │
│     │   └────┘          └────┘          └────┘                        │    │
│     │   Automatic registration/deregistration                          │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│  3. DEPLOYMENT STRATEGIES                                                   │
│     ┌─────────────────────────────────────────────────────────────────┐    │
│     │  Rolling Update (default):                                       │    │
│     │  ┌────┐┌────┐┌────┐┌────┐  →  ┌────┐┌────┐┌────┐┌─v2─┐        │    │
│     │  │ v1 ││ v1 ││ v1 ││ v1 │     │ v1 ││ v1 ││ v1 ││ v2 │        │    │
│     │                                                                  │    │
│     │  Blue/Green (with CodeDeploy):                                   │    │
│     │  100% v1 → Shift traffic → 100% v2                               │    │
│     └─────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Service Configuration

| Setting | Description | Typical Value |
|:--------|:------------|:--------------|
| **desiredCount** | Number of tasks to run | 2\-10 |
| **minimumHealthyPercent** | Min tasks during deployment | 100 |
| **maximumPercent** | Max tasks during deployment | 200 |
| **healthCheckGracePeriod** | Time before health checks | 60s |
| **deploymentCircuitBreaker** | Auto\-rollback on failure | enabled |

---

## Launch Types

### EC2 vs Fargate

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ECS LAUNCH TYPES                                         │
├──────────────────────────────────┬──────────────────────────────────────────┤
│          EC2 LAUNCH TYPE         │          FARGATE LAUNCH TYPE             │
├──────────────────────────────────┼──────────────────────────────────────────┤
│                                  │                                          │
│  You manage EC2 instances        │  AWS manages infrastructure              │
│                                  │                                          │
│  ┌────────────────────────────┐  │  ┌────────────────────────────┐         │
│  │      ECS Cluster           │  │  │      ECS Cluster           │         │
│  │  ┌──────────────────────┐  │  │  │                            │         │
│  │  │     EC2 Instance     │  │  │  │  ┌────┐ ┌────┐ ┌────┐     │         │
│  │  │  ┌────┐ ┌────┐      │  │  │  │  │Task│ │Task│ │Task│     │         │
│  │  │  │Task│ │Task│      │  │  │  │  └────┘ └────┘ └────┘     │         │
│  │  │  └────┘ └────┘      │  │  │  │                            │         │
│  │  └──────────────────────┘  │  │  │  No instances to manage    │         │
│  │  ┌──────────────────────┐  │  │  │                            │         │
│  │  │     EC2 Instance     │  │  │  └────────────────────────────┘         │
│  │  │  ┌────┐ ┌────┐      │  │  │                                          │
│  │  │  │Task│ │Task│      │  │  │                                          │
│  │  │  └────┘ └────┘      │  │  │                                          │
│  │  └──────────────────────┘  │  │                                          │
│  └────────────────────────────┘  │                                          │
│                                  │                                          │
│  YOU HANDLE:                     │  AWS HANDLES:                            │
│  * Instance provisioning         │  * All infrastructure                    │
│  * AMI updates                   │  * Patching                              │
│  * Scaling EC2 instances         │  * Scaling                               │
│  * Capacity planning             │  * Security                              │
│                                  │                                          │
│  BEST FOR:                       │  BEST FOR:                               │
│  * GPU workloads                 │  * Most workloads                        │
│  * Windows containers            │  * Variable/unpredictable loads          │
│  * Large sustained loads         │  * Microservices                         │
│  * Cost optimization (Reserved)  │  * Simplicity                            │
│                                  │                                          │
│  PRICING:                        │  PRICING:                                │
│  EC2 instance cost               │  vCPU + memory per second                │
│  (can use Reserved/Spot)         │  (no Reserved pricing)                   │
│                                  │                                          │
└──────────────────────────────────┴──────────────────────────────────────────┘
```

---

## Networking

### awsvpc Network Mode (Recommended)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AWSVPC NETWORK MODE                                      │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────────────┐
    │                              VPC                                     │
    │                                                                      │
    │   ┌─────────────────────────────────────────────────────────────┐   │
    │   │                      Private Subnet                          │   │
    │   │                                                              │   │
    │   │   ┌─────────────────────┐    ┌─────────────────────┐        │   │
    │   │   │      Task 1         │    │      Task 2         │        │   │
    │   │   │  ┌───────────────┐  │    │  ┌───────────────┐  │        │   │
    │   │   │  │   Container   │  │    │  │   Container   │  │        │   │
    │   │   │  └───────────────┘  │    │  └───────────────┘  │        │   │
    │   │   │         │           │    │         │           │        │   │
    │   │   │  ┌──────┴──────┐    │    │  ┌──────┴──────┐    │        │   │
    │   │   │  │     ENI     │    │    │  │     ENI     │    │        │   │
    │   │   │  │ 10.0.1.100  │    │    │  │ 10.0.1.101  │    │        │   │
    │   │   │  └─────────────┘    │    │  └─────────────┘    │        │   │
    │   │   └─────────────────────┘    └─────────────────────┘        │   │
    │   │                                                              │   │
    │   └──────────────────────────────────────────────────────────────┘   │
    │                                                                      │
    │   EACH TASK GETS:                                                    │
    │   * Its own ENI (network interface)                                  │
    │   * Its own private IP                                               │
    │   * Can have its own Security Group                                  │
    │   * Full VPC networking features                                     │
    │                                                                      │
    └─────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

### Industry Standards

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ECS BEST PRACTICES                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. TASK SIZING                                                             │
│     * Start small, scale up based on metrics                                │
│     * Use CloudWatch Container Insights                                     │
│     * Right\-size CPU and memory                                             │
│                                                                             │
│  2. SECURITY                                                                │
│     * Use task IAM roles (not instance roles)                               │
│     * Store secrets in Secrets Manager                                      │
│     * Use private subnets for tasks                                         │
│     * Enable Container Insights                                             │
│                                                                             │
│  3. RELIABILITY                                                             │
│     * Deploy across multiple AZs                                            │
│     * Enable deployment circuit breaker                                     │
│     * Configure health checks properly                                      │
│     * Use Application Auto Scaling                                          │
│                                                                             │
│  4. DEPLOYMENT                                                              │
│     * Use rolling updates with minimum 100% healthy                         │
│     * Tag images with git SHA, not "latest"                                 │
│     * Enable ECS Exec for debugging                                         │
│                                                                             │
│  5. LOGGING                                                                 │
│     * Use awslogs driver to CloudWatch                                      │
│     * Include request IDs for tracing                                       │
│     * Set appropriate log retention                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create ECS Cluster

```bash
# Create cluster
aws ecs create-cluster \
    --cluster-name my-cluster \
    --capacity-providers FARGATE FARGATE_SPOT \
    --default-capacity-provider-strategy \
        capacityProvider=FARGATE,weight=1 \
        capacityProvider=FARGATE_SPOT,weight=1 \
    --settings name=containerInsights,value=enabled
```

### Register Task Definition

```bash
# Register task definition
aws ecs register-task-definition \
    --cli-input-json file://task-definition.json
```

### Create Service

```bash
# Create service
aws ecs create-service \
    --cluster my-cluster \
    --service-name my-service \
    --task-definition my-api-task:1 \
    --desired-count 2 \
    --launch-type FARGATE \
    --network-configuration "awsvpcConfiguration={subnets=[subnet-123,subnet-456],securityGroups=[sg-789],assignPublicIp=DISABLED}" \
    --load-balancers "targetGroupArn=arn:aws:elasticloadbalancing:...,containerName=api,containerPort=8000"
```

---

## Pricing

### Fargate Pricing

| Resource | Price (us\-east\-1) |
|:---------|:-------------------|
| **vCPU per hour** | $0.04048 |
| **GB memory per hour** | $0.004445 |

### Cost Example

```
Task: 0.5 vCPU, 1 GB memory
Running: 24/7 for a month (730 hours)

vCPU:   0.5 × $0.04048 × 730 = $14.78
Memory: 1 × $0.004445 × 730 = $3.24
─────────────────────────────────────
Total per task: ~$18/month

4 tasks: ~$72/month
```

---

## Official Documentation

* [ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/)
* [ECS Best Practices](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/)
* [Task Definition Parameters](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html)
* [ECS Pricing](https://aws.amazon.com/ecs/pricing/)

---

**Next**: [Fargate \- Serverless Containers](../03-Fargate/README.md) →
