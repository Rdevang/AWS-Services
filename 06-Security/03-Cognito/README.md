# Amazon Cognito

> **Official Documentation**: https://docs.aws.amazon.com/cognito/

## Table of Contents

* [What is Cognito?](#what-is-cognito)
* [Why Use Cognito?](#why-use-cognito)
* [User Pools vs Identity Pools](#user-pools-vs-identity-pools)
* [User Pool Features](#user-pool-features)
* [Authentication Flows](#authentication-flows)
* [Security Features](#security-features)
* [Integration Patterns](#integration-patterns)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is Cognito?

**Amazon Cognito** provides authentication, authorization, and user management for web and mobile apps. It handles user sign\-up, sign\-in, and access control.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COGNITO = USER LOGIN FOR YOUR APP                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   WITHOUT Cognito:                     WITH Cognito:                        │
│                                                                             │
│   You build EVERYTHING:                Cognito provides:                    │
│   ┌─────────────────────────────┐     ┌─────────────────────────────┐      │
│   │ * User registration         │     │ * User sign\-up/sign\-in      │      │
│   │ * Password storage          │     │ * Secure password handling  │      │
│   │ * Email verification        │     │ * Email/phone verification  │      │
│   │ * Password reset            │     │ * Forgot password flow      │      │
│   │ * Session management        │     │ * JWT token management      │      │
│   │ * MFA implementation        │     │ * MFA (TOTP, SMS)           │      │
│   │ * Social login              │     │ * Google, Facebook, etc.    │      │
│   │ * Token generation          │     │ * OAuth 2.0 / OIDC          │      │
│   │ * Security audit            │     │ * Compliance (HIPAA, SOC)   │      │
│   │                             │     │                             │      │
│   │ 😰 Months of work           │     │ 😊 Hours of setup           │      │
│   └─────────────────────────────┘     └─────────────────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use Cognito?

| Benefit | Description |
|:--------|:------------|
| **Fully Managed** | No servers to manage |
| **Secure** | Industry\-standard security practices |
| **Scalable** | Handles millions of users |
| **Compliant** | HIPAA, SOC, PCI eligible |
| **Flexible** | Customize with Lambda triggers |
| **Cost Effective** | Pay per MAU (monthly active user) |

---

## User Pools vs Identity Pools

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COGNITO COMPONENTS                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  USER POOL (Authentication):                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  "WHO are you?"                                                      │   │
│  │                                                                      │   │
│  │  * User directory with profiles                                      │   │
│  │  * Sign\-up and sign\-in                                               │   │
│  │  * Social and enterprise identity federation                         │   │
│  │  * Returns: ID Token, Access Token, Refresh Token (JWT)              │   │
│  │                                                                      │   │
│  │  ┌────────────────────────────────────────────────────────────────┐ │   │
│  │  │ User → Cognito → JWT Tokens → Your API                         │ │   │
│  │  └────────────────────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  IDENTITY POOL (Authorization):                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  "WHAT can you do?"                                                  │   │
│  │                                                                      │   │
│  │  * Provides temporary AWS credentials                                │   │
│  │  * Allows direct access to AWS services (S3, DynamoDB, etc.)         │   │
│  │  * Supports authenticated and unauthenticated (guest) access         │   │
│  │  * Returns: AWS Access Key, Secret Key, Session Token                │   │
│  │                                                                      │   │
│  │  ┌────────────────────────────────────────────────────────────────┐ │   │
│  │  │ JWT Token → Identity Pool → AWS Credentials → S3/DynamoDB      │ │   │
│  │  └────────────────────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  TYPICAL ARCHITECTURE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                      │   │
│  │   User ───▶ User Pool ───▶ JWT Token ───▶ API Gateway/ALB           │   │
│  │                │                               │                     │   │
│  │                │ (optional)                    ▼                     │   │
│  │                ▼                           Your App                  │   │
│  │         Identity Pool ───▶ AWS Creds ───▶ S3/DynamoDB              │   │
│  │                                                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## User Pool Features

### Token Types

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COGNITO JWT TOKENS                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  After successful login, Cognito returns THREE tokens:                      │
│                                                                             │
│  1. ID TOKEN                                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Contains user identity claims (name, email, etc.)                 │   │
│  │  * Use for: Personalization, displaying user info                    │   │
│  │  * Expires: 1 hour (default)                                         │   │
│  │                                                                      │   │
│  │  Payload example:                                                    │   │
│  │  {                                                                   │   │
│  │    "sub": "a1b2c3d4\-5678\-90ab\-cdef\-EXAMPLE",                         │   │
│  │    "email": "user@example.com",                                      │   │
│  │    "email_verified": true,                                           │   │
│  │    "custom:role": "admin"                                            │   │
│  │  }                                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  2. ACCESS TOKEN                                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Contains user authorization (groups, scopes)                      │   │
│  │  * Use for: API authorization                                        │   │
│  │  * Expires: 1 hour (default)                                         │   │
│  │  * Send in Authorization header to APIs                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  3. REFRESH TOKEN                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Used to get new ID and Access tokens                              │   │
│  │  * Expires: 30 days (configurable 1 day \- 10 years)                  │   │
│  │  * Store securely (HttpOnly cookie or secure storage)                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### User Attributes

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    USER ATTRIBUTES                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  STANDARD ATTRIBUTES (OIDC):                                                │
│  * email, phone_number                                                      │
│  * name, given_name, family_name                                            │
│  * address, birthdate                                                       │
│  * locale, timezone                                                         │
│                                                                             │
│  CUSTOM ATTRIBUTES:                                                         │
│  * custom:organization_id                                                   │
│  * custom:role                                                              │
│  * custom:plan_type                                                         │
│                                                                             │
│  ⚠️  Custom attributes CANNOT be changed after creation                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Authentication Flows

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COGNITO AUTHENTICATION FLOWS                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. HOSTED UI (Simplest):                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Your App ──▶ Cognito Hosted UI ──▶ Callback URL with tokens        │   │
│  │                                                                      │   │
│  │  * Pre\-built login pages                                             │   │
│  │  * Customizable CSS                                                  │   │
│  │  * Supports all auth flows                                           │   │
│  │  * Best for: Quick setup, standard flows                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  2. AWS AMPLIFY (Frontend SDK):                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Your App ──▶ Amplify SDK ──▶ Cognito API ──▶ Tokens                 │   │
│  │                                                                      │   │
│  │  * Custom UI components                                              │   │
│  │  * React, Vue, Angular support                                       │   │
│  │  * Handles token management                                          │   │
│  │  * Best for: Custom UI, SPA applications                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  3. BACKEND INTEGRATION (Server\-side):                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Client ──▶ Your Backend ──▶ Cognito API ──▶ Tokens                  │   │
│  │                                                                      │   │
│  │  * Full control over flow                                            │   │
│  │  * Admin\-initiated actions                                           │   │
│  │  * Best for: Server\-rendered apps, admin tools                       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### OAuth 2.0 Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AUTHORIZATION CODE FLOW (Recommended)                    │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌────────┐                                          ┌────────────┐
    │  User  │                                          │  Cognito   │
    │Browser │                                          │  User Pool │
    └───┬────┘                                          └─────┬──────┘
        │                                                     │
        │  1. Click "Login"                                   │
        │ ────────────────────────────────────────────────────▶
        │                                                     │
        │  2. Redirect to Cognito Hosted UI                   │
        │ ◀────────────────────────────────────────────────────
        │                                                     │
        │  3. User enters credentials                         │
        │ ────────────────────────────────────────────────────▶
        │                                                     │
        │  4. Redirect with authorization code                │
        │     /callback?code=AUTH_CODE                        │
        │ ◀────────────────────────────────────────────────────
        │                                                     │
    ┌───┴────┐                                          ┌─────┴──────┐
    │  Your  │                                          │  Cognito   │
    │  App   │                                          │  Token     │
    └───┬────┘                                          │  Endpoint  │
        │                                               └─────┬──────┘
        │  5. Exchange code for tokens                        │
        │     POST /oauth2/token                              │
        │ ────────────────────────────────────────────────────▶
        │                                                     │
        │  6. Return ID, Access, Refresh tokens               │
        │ ◀────────────────────────────────────────────────────
        │                                                     │
```

---

## Security Features

### Multi\-Factor Authentication (MFA)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MFA OPTIONS                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. TOTP (Time\-based One\-Time Password)                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Works with authenticator apps (Google, Microsoft, Authy)          │   │
│  │  * No additional cost                                                │   │
│  │  * Recommended for most use cases                                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  2. SMS                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Codes sent via SNS                                                │   │
│  │  * Additional SMS cost (~$0.07/message in US)                        │   │
│  │  * Less secure than TOTP                                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  MFA SETTINGS:                                                              │
│  * OFF: No MFA                                                              │
│  * OPTIONAL: Users can enable                                               │
│  * REQUIRED: All users must have MFA                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Advanced Security Features

| Feature | Description |
|:--------|:------------|
| **Compromised Credentials** | Detect leaked password usage |
| **Adaptive Authentication** | Risk\-based authentication |
| **Account Takeover Protection** | Detect suspicious logins |
| **IP Blocking** | Block requests from suspicious IPs |

---

## Integration Patterns

### With API Gateway

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COGNITO + API GATEWAY                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Client                API Gateway              Lambda                     │
│     │                       │                       │                       │
│     │  Authorization:       │                       │                       │
│     │  Bearer <JWT>         │                       │                       │
│     │ ─────────────────────▶│                       │                       │
│     │                       │                       │                       │
│     │                       │  Validate token       │                       │
│     │                       │  against User Pool    │                       │
│     │                       │                       │                       │
│     │                       │  If valid:            │                       │
│     │                       │ ─────────────────────▶│                       │
│     │                       │                       │                       │
│     │                       │  Context includes:    │                       │
│     │                       │  * user sub           │                       │
│     │                       │  * email              │                       │
│     │                       │  * custom attributes  │                       │
│     │                       │                       │                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### With ALB

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COGNITO + ALB                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ALB can authenticate users before requests reach your application:        │
│                                                                             │
│   Client ──▶ ALB (Cognito Auth Action) ──▶ ECS/EC2                         │
│                      │                                                      │
│                      │ 1. Redirect to Cognito login                         │
│                      │ 2. Validate token                                    │
│                      │ 3. Forward request with user info in headers         │
│                                                                             │
│   Headers added by ALB:                                                     │
│   * x\-amzn\-oidc\-accesstoken                                                │
│   * x\-amzn\-oidc\-identity                                                   │
│   * x\-amzn\-oidc\-data (user claims)                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

| Category | Best Practice |
|:---------|:--------------|
| **Security** | Require MFA for sensitive apps |
| **Tokens** | Short access token lifetime (1 hour) |
| **Password** | Strong password policy |
| **Verification** | Always verify email/phone |
| **Monitoring** | Enable CloudWatch logging |
| **Customization** | Use Lambda triggers for business logic |

---

## Hands\-On Examples

### Create User Pool (CLI)

```bash
# Create user pool
aws cognito-idp create-user-pool \
    --pool-name my-user-pool \
    --policies '{
        "PasswordPolicy": {
            "MinimumLength": 8,
            "RequireUppercase": true,
            "RequireLowercase": true,
            "RequireNumbers": true,
            "RequireSymbols": true
        }
    }' \
    --auto-verified-attributes email \
    --mfa-configuration OPTIONAL \
    --username-attributes email

# Create app client
aws cognito-idp create-user-pool-client \
    --user-pool-id us-east-1_XXXXXXXXX \
    --client-name my-app \
    --generate-secret \
    --explicit-auth-flows ALLOW_USER_SRP_AUTH ALLOW_REFRESH_TOKEN_AUTH \
    --supported-identity-providers COGNITO
```

### Python Authentication Example

```python
import boto3
import hmac
import hashlib
import base64

def get_secret_hash(username, client_id, client_secret):
    message = username + client_id
    dig = hmac.new(
        client_secret.encode('utf-8'),
        message.encode('utf-8'),
        hashlib.sha256
    ).digest()
    return base64.b64encode(dig).decode()

def authenticate(username, password):
    client = boto3.client('cognito-idp')
    
    response = client.initiate_auth(
        ClientId='your-client-id',
        AuthFlow='USER_PASSWORD_AUTH',
        AuthParameters={
            'USERNAME': username,
            'PASSWORD': password,
            'SECRET_HASH': get_secret_hash(
                username,
                'your-client-id',
                'your-client-secret'
            )
        }
    )
    
    return response['AuthenticationResult']
```

---

## Pricing

### Cognito User Pools

| MAU (Monthly Active Users) | Price per MAU |
|:---------------------------|:--------------|
| First 50,000 | Free |
| 50,001 \- 100,000 | $0.0055 |
| 100,001 \- 1,000,000 | $0.0046 |
| 1,000,001 \- 10,000,000 | $0.00325 |

### Cost Example

```
10,000 MAU: FREE
100,000 MAU: 50,000 free + 50,000 × $0.0055 = $275/month
```

---

## Official Documentation

* [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/)
* [User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html)
* [Identity Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-identity.html)
* [Cognito Pricing](https://aws.amazon.com/cognito/pricing/)

---

**Next**: [ECR \- Elastic Container Registry](../../07-Containers/01-ECR/README.md) →
