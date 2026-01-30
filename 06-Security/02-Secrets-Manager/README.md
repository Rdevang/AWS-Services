# AWS Secrets Manager

> **Official Documentation**: https://docs.aws.amazon.com/secretsmanager/

## Table of Contents

* [What is Secrets Manager?](#what-is-secrets-manager)
* [Why Use Secrets Manager?](#why-use-secrets-manager)
* [Core Concepts](#core-concepts)
* [Secret Types](#secret-types)
* [Automatic Rotation](#automatic-rotation)
* [Access Control](#access-control)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is Secrets Manager?

**AWS Secrets Manager** helps you protect access to your applications, services, and IT resources by enabling you to easily rotate, manage, and retrieve database credentials, API keys, and other secrets throughout their lifecycle.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SECRETS MANAGER = SECURE VAULT FOR SECRETS               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   WITHOUT Secrets Manager:          WITH Secrets Manager:                   │
│                                                                             │
│   ┌─────────────────────────────┐  ┌─────────────────────────────┐         │
│   │ Code Repository             │  │ Secrets Manager Vault       │         │
│   │                             │  │                             │         │
│   │ # config.py 😱              │  │  ┌───────────────────────┐  │         │
│   │ DB_PASSWORD = "super123"    │  │  │ db/password           │  │         │
│   │ API_KEY = "sk\-abc123..."    │  │  │ (encrypted)           │  │         │
│   │                             │  │  └───────────────────────┘  │         │
│   │ # .env (committed!) 😱      │  │  ┌───────────────────────┐  │         │
│   │ AWS_SECRET = "ABCD..."      │  │  │ api/stripe\-key         │  │         │
│   │                             │  │  │ (encrypted)           │  │         │
│   │                             │  │  └───────────────────────┘  │         │
│   └─────────────────────────────┘  │                             │         │
│                                    │  * Encrypted at rest        │         │
│   RISKS:                           │  * Access controlled        │         │
│   * Secrets in version control     │  * Audit trail              │         │
│   * No encryption                  │  * Auto\-rotation            │         │
│   * No audit trail                 │                             │         │
│   * Manual rotation                └─────────────────────────────┘         │
│   * Shared credentials                                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use Secrets Manager?

| Benefit | Description |
|:--------|:------------|
| **Security** | Secrets encrypted with KMS |
| **Rotation** | Automatic credential rotation |
| **Access Control** | Fine\-grained IAM policies |
| **Audit** | CloudTrail logging of all access |
| **Integration** | Native integration with RDS, Redshift, DocumentDB |
| **Cross\-Account** | Share secrets across accounts |

---

## Core Concepts

### Secret Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SECRET ANATOMY                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SECRET NAME: myapp/production/database                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                      │  │
│   │  ARN: arn:aws:secretsmanager:us\-east\-1:123456789012:secret:         │  │
│   │       myapp/production/database\-AbCdEf                               │  │
│   │                                                                      │  │
│   │  SECRET VALUE (JSON):                                                │  │
│   │  {                                                                   │  │
│   │    "username": "admin",                                              │  │
│   │    "password": "super\-secret\-password",                              │  │
│   │    "host": "mydb.cluster.us\-east\-1.rds.amazonaws.com",               │  │
│   │    "port": 5432,                                                     │  │
│   │    "dbname": "myapp"                                                 │  │
│   │  }                                                                   │  │
│   │                                                                      │  │
│   │  METADATA:                                                           │  │
│   │  * Version ID: AWSCURRENT (current active version)                   │  │
│   │  * Version Stages: AWSCURRENT, AWSPREVIOUS, AWSPENDING               │  │
│   │  * KMS Key: alias/aws/secretsmanager                                 │  │
│   │  * Rotation: Enabled (30 days)                                       │  │
│   │  * Last Rotated: 2024\-01\-15                                          │  │
│   │  * Tags: Environment=production, Application=myapp                   │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Version Stages

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SECRET VERSIONING                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  During rotation, a secret has multiple versions:                           │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  Version v3                    ← AWSCURRENT (active, used by apps)  │   │
│  │  Version v2                    ← AWSPREVIOUS (previous version)     │   │
│  │  Version v1                    (no stage, available for rollback)   │   │
│  │                                                                      │   │
│  │  During rotation:                                                    │   │
│  │  Version v4                    ← AWSPENDING (being tested)          │   │
│  │  Version v3                    ← AWSCURRENT                         │   │
│  │  Version v2                    ← AWSPREVIOUS                        │   │
│  │                                                                      │   │
│  │  After successful rotation:                                          │   │
│  │  Version v4                    ← AWSCURRENT (now active)            │   │
│  │  Version v3                    ← AWSPREVIOUS                        │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Secret Types

### Common Secret Types

| Type | Example | Rotation |
|:-----|:--------|:---------|
| **Database Credentials** | RDS, Aurora, Redshift | Built\-in |
| **API Keys** | Stripe, Twilio, etc. | Custom Lambda |
| **SSH Keys** | Private keys | Custom Lambda |
| **OAuth Tokens** | Client secrets | Custom Lambda |
| **Certificates** | TLS certs | Custom Lambda |
| **Generic** | Any key\-value | Manual or custom |

---

## Automatic Rotation

### Built\-in Rotation (RDS)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RDS CREDENTIAL ROTATION                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SETUP:                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  1. Create secret with RDS credentials                               │   │
│  │  2. Enable rotation (Secrets Manager creates Lambda)                 │   │
│  │  3. Set rotation schedule (e.g., every 30 days)                      │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ROTATION PROCESS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │  ┌───────────────┐     ┌───────────────┐     ┌───────────────┐      │   │
│  │  │    Secrets    │────▶│    Lambda     │────▶│     RDS       │      │   │
│  │  │    Manager    │     │   (Rotation)  │     │   Database    │      │   │
│  │  └───────────────┘     └───────────────┘     └───────────────┘      │   │
│  │                                                                      │   │
│  │  Step 1: createSecret   \- Generate new password                     │   │
│  │  Step 2: setSecret      \- Update RDS with new password              │   │
│  │  Step 3: testSecret     \- Verify new password works                 │   │
│  │  Step 4: finishSecret   \- Move AWSCURRENT to new version            │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ⚠️  Your app must fetch credentials each time, NOT cache them!             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Rotation Strategies

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ROTATION STRATEGIES                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SINGLE USER (Simpler, brief downtime possible):                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * One database user                                                 │   │
│  │  * Password changed directly                                         │   │
│  │  * Brief moment where old password invalid                           │   │
│  │  * Use for: Non\-critical apps, simple setups                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ALTERNATING USERS (Zero downtime):                                         │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Two database users                                                │   │
│  │  * Alternates between them                                           │   │
│  │  * Old credentials valid until next rotation                         │   │
│  │  * Use for: Production, high\-availability                            │   │
│  │                                                                      │   │
│  │  Rotation cycle:                                                     │   │
│  │  Cycle 1: user1 (active) → user2 (new password)                      │   │
│  │  Cycle 2: user2 (active) → user1 (new password)                      │   │
│  │  Cycle 3: user1 (active) → user2 (new password)                      │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Access Control

### IAM Policy Examples

```json
// Allow reading specific secret
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": [
        "arn:aws:secretsmanager:us-east-1:123456789012:secret:myapp/production/*"
      ]
    }
  ]
}
```

```json
// Allow reading secrets by tag
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "secretsmanager:ResourceTag/Environment": "production"
        }
      }
    }
  ]
}
```

### Resource\-Based Policy

```json
// Secret policy for cross-account access
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/app-role"
      },
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "*"
    }
  ]
}
```

---

## Best Practices

### Industry Standards

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SECRETS MANAGER BEST PRACTICES                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. NAMING CONVENTION                                                       │
│     /{environment}/{application}/{secret-type}                              │
│     Example: /prod/myapp/database                                           │
│                                                                             │
│  2. NEVER CACHE SECRETS                                                     │
│     * Fetch at runtime                                                      │
│     * Use AWS SDK caching (5 min default)                                   │
│     * Supports rotation without restart                                     │
│                                                                             │
│  3. USE TAGS                                                                │
│     * Environment: production/staging/dev                                   │
│     * Application: app\-name                                                 │
│     * Owner: team\-name                                                      │
│     * Enables tag\-based IAM policies                                        │
│                                                                             │
│  4. ENABLE ROTATION                                                         │
│     * 30\-90 days for production                                             │
│     * Use alternating user strategy                                         │
│     * Test rotation in non\-prod first                                       │
│                                                                             │
│  5. AUDIT ACCESS                                                            │
│     * Enable CloudTrail                                                     │
│     * Monitor GetSecretValue calls                                          │
│     * Alert on suspicious access                                            │
│                                                                             │
│  6. ENCRYPTION                                                              │
│     * Use customer\-managed KMS key for sensitive secrets                    │
│     * Audit key usage                                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create Secret (CLI)

```bash
# Create secret with JSON value
aws secretsmanager create-secret \
    --name myapp/production/database \
    --description "Production database credentials" \
    --secret-string '{
        "username": "admin",
        "password": "super-secret-password",
        "host": "mydb.cluster.us-east-1.rds.amazonaws.com",
        "port": 5432,
        "dbname": "myapp"
    }' \
    --tags Key=Environment,Value=production Key=Application,Value=myapp

# Get secret value
aws secretsmanager get-secret-value \
    --secret-id myapp/production/database \
    --query 'SecretString' \
    --output text

# Enable rotation
aws secretsmanager rotate-secret \
    --secret-id myapp/production/database \
    --rotation-lambda-arn arn:aws:lambda:us-east-1:123456789012:function:rotation \
    --rotation-rules AutomaticallyAfterDays=30
```

### Python Example

```python
import boto3
import json

def get_secret(secret_name):
    client = boto3.client('secretsmanager')
    
    response = client.get_secret_value(SecretId=secret_name)
    
    return json.loads(response['SecretString'])

# Usage
secret = get_secret('myapp/production/database')
db_password = secret['password']
```

### ECS Task Definition Integration

```json
{
  "containerDefinitions": [{
    "name": "app",
    "secrets": [
      {
        "name": "DATABASE_PASSWORD",
        "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:myapp/production/database:password::"
      },
      {
        "name": "DATABASE_URL",
        "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:myapp/production/database::"
      }
    ]
  }]
}
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **Per secret/month** | $0.40 |
| **Per 10,000 API calls** | $0.05 |

### Cost Example

```
10 secrets, 100,000 API calls/month:

Secrets: 10 × $0.40 = $4.00
API calls: 10 × $0.05 = $0.50
───────────────────────────────
Total: $4.50/month
```

---

## Official Documentation

* [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/)
* [Rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
* [Best Practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)
* [Pricing](https://aws.amazon.com/secrets-manager/pricing/)

---

**Next**: [Cognito \- User Authentication](../03-Cognito/README.md) →
