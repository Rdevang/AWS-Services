# AWS Lambda

> **Official Documentation**: https://docs.aws.amazon.com/lambda/

## Table of Contents

* [What is Lambda?](#what-is-lambda)
* [Why Use Lambda?](#why-use-lambda)
* [Core Concepts](#core-concepts)
* [Lambda Function](#lambda-function)
* [Triggers and Destinations](#triggers-and-destinations)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is Lambda?

**AWS Lambda** is a serverless compute service that lets you run code without provisioning or managing servers. You pay only for the compute time you consume.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LAMBDA = RUN CODE WITHOUT SERVERS                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   TRADITIONAL:                        LAMBDA:                               │
│                                                                             │
│   ┌─────────────────────────────┐    ┌─────────────────────────────┐       │
│   │ You manage:                 │    │ You manage:                 │       │
│   │ * Servers                   │    │ * Your code                 │       │
│   │ * Operating system          │    │                             │       │
│   │ * Runtime                   │    │ AWS manages:                │       │
│   │ * Scaling                   │    │ * Everything else           │       │
│   │ * High availability         │    │                             │       │
│   │ * Your code                 │    │                             │       │
│   └─────────────────────────────┘    └─────────────────────────────┘       │
│                                                                             │
│   HOW IT WORKS:                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                      │  │
│   │   Event ──▶ Lambda ──▶ Result                                        │  │
│   │   (trigger)   (runs)    (output)                                     │  │
│   │                                                                      │  │
│   │   Triggered by:                                                      │  │
│   │   * API Gateway (HTTP request)                                       │  │
│   │   * S3 (file upload)                                                 │  │
│   │   * EventBridge (schedule)                                           │  │
│   │   * SQS (queue message)                                              │  │
│   │   * And 200+ other sources                                           │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   BILLING: Pay only when code runs (per 1ms)                                │
│   SCALING: Automatic (0 to 1000s concurrent)                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use Lambda?

| Benefit | Description |
|:--------|:------------|
| **No Servers** | Focus on code, not infrastructure |
| **Auto\-scaling** | 0 to thousands of executions |
| **Pay Per Use** | Charged per 1ms of execution |
| **High Availability** | Built\-in fault tolerance |
| **Integrations** | 200+ AWS service triggers |

---

## Core Concepts

### Lambda Execution

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LAMBDA EXECUTION LIFECYCLE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   COLD START (First invocation):                                            │
│   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   │
│   │ Download    │──▶│ Start       │──▶│ Initialize  │──▶│ Run Handler │   │
│   │ Code        │   │ Container   │   │ Runtime     │   │ Function    │   │
│   │ (100\-500ms) │   │ (100\-500ms) │   │ (varies)    │   │             │   │
│   └─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘   │
│                                                                             │
│   WARM START (Subsequent invocations):                                      │
│   ┌─────────────┐                                                           │
│   │ Run Handler │   Container reused!                                       │
│   │ Function    │                                                           │
│   └─────────────┘                                                           │
│                                                                             │
│   CONFIGURATION LIMITS:                                                     │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ Memory:      128 MB \- 10,240 MB (10 GB)                              │  │
│   │ Timeout:     1 second \- 15 minutes                                   │  │
│   │ Storage:     512 MB \- 10 GB (/tmp)                                   │  │
│   │ Concurrency: 1,000 (default, can increase)                           │  │
│   │ Payload:     6 MB (sync), 256 KB (async)                             │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Lambda Function

### Handler Structure

```python
# Python Lambda Handler
import json

def lambda_handler(event, context):
    """
    event: Input data (from trigger)
    context: Runtime information
    """
    
    # Log input
    print(f"Event: {json.dumps(event)}")
    
    # Your business logic
    name = event.get('name', 'World')
    message = f"Hello, {name}!"
    
    # Return response
    return {
        'statusCode': 200,
        'body': json.dumps({'message': message})
    }
```

### Context Object

```python
def lambda_handler(event, context):
    # Useful context properties
    print(f"Function name: {context.function_name}")
    print(f"Memory: {context.memory_limit_in_mb} MB")
    print(f"Time remaining: {context.get_remaining_time_in_millis()} ms")
    print(f"Request ID: {context.aws_request_id}")
    
    return {'statusCode': 200}
```

---

## Triggers and Destinations

### Common Triggers

| Trigger | Use Case |
|:--------|:---------|
| **API Gateway** | REST APIs |
| **S3** | File processing |
| **EventBridge** | Scheduled jobs |
| **SQS** | Queue processing |
| **DynamoDB Streams** | Data changes |
| **SNS** | Notifications |
| **CloudWatch Logs** | Log processing |

### Architecture Patterns

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COMMON LAMBDA PATTERNS                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. API BACKEND:                                                            │
│     API Gateway ──▶ Lambda ──▶ DynamoDB                                     │
│                                                                             │
│  2. FILE PROCESSING:                                                        │
│     S3 (upload) ──▶ Lambda ──▶ S3 (processed)                               │
│                                                                             │
│  3. SCHEDULED TASK:                                                         │
│     EventBridge (cron) ──▶ Lambda ──▶ (cleanup, reports)                    │
│                                                                             │
│  4. QUEUE PROCESSING:                                                       │
│     SQS ──▶ Lambda ──▶ Database                                             │
│                                                                             │
│  5. DATA PIPELINE:                                                          │
│     Kinesis ──▶ Lambda ──▶ OpenSearch                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LAMBDA BEST PRACTICES                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. MINIMIZE COLD STARTS                                                    │
│     * Keep deployment package small                                         │
│     * Use Provisioned Concurrency for critical paths                        │
│     * Initialize outside handler (connection pooling)                       │
│                                                                             │
│  2. OPTIMIZE MEMORY                                                         │
│     * More memory = more CPU                                                │
│     * Find sweet spot (memory vs cost)                                      │
│     * Use AWS Lambda Power Tuning                                           │
│                                                                             │
│  3. ERROR HANDLING                                                          │
│     * Implement retries with DLQ                                            │
│     * Log meaningful errors                                                 │
│     * Use X\-Ray for tracing                                                 │
│                                                                             │
│  4. SECURITY                                                                │
│     * Least privilege IAM role                                              │
│     * Use VPC only when needed                                              │
│     * Store secrets in Secrets Manager                                      │
│                                                                             │
│  5. IDEMPOTENCY                                                             │
│     * Same input = same result                                              │
│     * Handle duplicate invocations                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create Lambda (CLI)

```bash
# Create deployment package
zip function.zip lambda_function.py

# Create function
aws lambda create-function \
    --function-name my-function \
    --runtime python3.11 \
    --role arn:aws:iam::123456789012:role/lambda-role \
    --handler lambda_function.lambda_handler \
    --zip-file fileb://function.zip \
    --timeout 30 \
    --memory-size 256

# Invoke function
aws lambda invoke \
    --function-name my-function \
    --payload '{"name": "World"}' \
    response.json
```

### Terraform Example

```hcl
resource "aws_lambda_function" "processor" {
  filename         = "function.zip"
  function_name    = "data-processor"
  role             = aws_iam_role.lambda.arn
  handler          = "index.handler"
  runtime          = "python3.11"
  timeout          = 60
  memory_size      = 512

  environment {
    variables = {
      ENVIRONMENT = "production"
    }
  }

  dead_letter_config {
    target_arn = aws_sqs_queue.dlq.arn
  }
}
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **Requests** | $0.20/million requests |
| **Duration** | $0.0000166667/GB\-second |
| **Provisioned** | $0.000004463/GB\-second |

### Free Tier

* 1 million requests/month
* 400,000 GB\-seconds/month

### Cost Example

```
1 million invocations, 200ms each, 512MB memory:

Requests: 1M × $0.20/M = $0.20
Duration: 1M × 0.2s × 0.5GB × $0.0000166667 = $1.67
──────────────────────────────────────────────────
Total: ~$1.87/month
```

---

## Official Documentation

* [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/)
* [Lambda Runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
* [Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
* [Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)

---

**Next**: [EventBridge \- Event Scheduling](../02-EventBridge/README.md) →
