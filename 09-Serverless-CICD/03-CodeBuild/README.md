# AWS CodeBuild

> **Official Documentation**: https://docs.aws.amazon.com/codebuild/

## Table of Contents

* [What is CodeBuild?](#what-is-codebuild)
* [Why Use CodeBuild?](#why-use-codebuild)
* [Build Process](#build-process)
* [Buildspec File](#buildspec-file)
* [Build Environments](#build-environments)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is CodeBuild?

**AWS CodeBuild** is a fully managed continuous integration service that compiles source code, runs tests, and produces software packages ready for deployment.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CODEBUILD = BUILD YOUR CODE IN THE CLOUD                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   TYPICAL WORKFLOW:                                                         │
│                                                                             │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐            │
│   │  Source  │───▶│CodeBuild │───▶│  Docker  │───▶│   ECR    │            │
│   │  (Git)   │    │  Build   │    │  Image   │    │  Push    │            │
│   └──────────┘    └──────────┘    └──────────┘    └──────────┘            │
│                                                                             │
│   CodeBuild:                                                                │
│   * Pulls your source code                                                  │
│   * Runs your build commands                                                │
│   * Builds Docker images                                                    │
│   * Pushes to ECR                                                           │
│   * Reports success/failure                                                 │
│                                                                             │
│   NO SERVERS TO MANAGE!                                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use CodeBuild?

| Benefit | Description |
|:--------|:------------|
| **Fully Managed** | No build servers to maintain |
| **Pay Per Use** | Charged by build minute |
| **Scalable** | Run multiple builds in parallel |
| **Docker Support** | Build and push container images |
| **AWS Integration** | Native integration with CodePipeline, ECR |

---

## Build Process

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CODEBUILD PHASES                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────┐                                                           │
│   │ SUBMITTED   │  Build request received                                   │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ QUEUED      │  Waiting for build environment                            │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ PROVISIONING│  Setting up build container                               │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ DOWNLOAD    │  Downloading source code                                  │
│   │ SOURCE      │                                                           │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ INSTALL     │  install phase (from buildspec)                           │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ PRE_BUILD   │  pre_build phase (from buildspec)                        │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ BUILD       │  build phase (from buildspec)                            │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ POST_BUILD  │  post_build phase (from buildspec)                       │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ UPLOAD      │  Uploading artifacts                                      │
│   │ ARTIFACTS   │                                                           │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ FINALIZING  │  Cleanup                                                  │
│   └──────┬──────┘                                                           │
│          ▼                                                                  │
│   ┌─────────────┐                                                           │
│   │ COMPLETED   │  Build finished                                           │
│   └─────────────┘                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Buildspec File

### buildspec.yml Example

```yaml
version: 0.2

env:
  variables:
    DOCKER_BUILDKIT: "1"
  parameter-store:
    DB_PASSWORD: "/myapp/prod/db-password"

phases:
  install:
    runtime-versions:
      python: 3.11
    commands:
      - echo "Installing dependencies..."
      - pip install -r requirements.txt

  pre_build:
    commands:
      - echo "Logging in to ECR..."
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $ECR_REPO
      - COMMIT_HASH=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - IMAGE_TAG=${COMMIT_HASH:=latest}

  build:
    commands:
      - echo "Building Docker image..."
      - docker build -t $ECR_REPO:$IMAGE_TAG .
      - docker tag $ECR_REPO:$IMAGE_TAG $ECR_REPO:latest

  post_build:
    commands:
      - echo "Pushing Docker image..."
      - docker push $ECR_REPO:$IMAGE_TAG
      - docker push $ECR_REPO:latest
      - echo "Writing image definitions file..."
      - printf '[{"name":"api","imageUri":"%s"}]' $ECR_REPO:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json

cache:
  paths:
    - '/root/.cache/pip/**/*'
```

---

## Build Environments

| Environment | Use Case | Cost |
|:------------|:---------|:-----|
| **arm1.small** | Small builds | $0.0034/min |
| **general1.small** | General purpose | $0.005/min |
| **general1.medium** | Most builds | $0.010/min |
| **general1.large** | Large projects | $0.020/min |
| **gpu1.large** | ML/GPU builds | $0.17/min |

---

## Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CODEBUILD BEST PRACTICES                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. USE CACHING                                                             │
│     * Cache dependencies (npm, pip)                                         │
│     * Cache Docker layers                                                   │
│     * Reduces build time significantly                                      │
│                                                                             │
│  2. ENVIRONMENT VARIABLES                                                   │
│     * Use Parameter Store for secrets                                       │
│     * Never hardcode credentials                                            │
│                                                                             │
│  3. BUILD LOGS                                                              │
│     * Send to CloudWatch Logs                                               │
│     * Set appropriate retention                                             │
│                                                                             │
│  4. RIGHT\-SIZE COMPUTE                                                      │
│     * Start with small, increase if slow                                    │
│     * Monitor build times                                                   │
│                                                                             │
│  5. BUILD BADGE                                                             │
│     * Enable for public visibility                                          │
│     * Add to repository README                                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Create Build Project (CLI)

```bash
aws codebuild create-project \
    --name myapp-api-build \
    --source "type=GITHUB,location=https://github.com/org/repo.git" \
    --artifacts "type=NO_ARTIFACTS" \
    --environment "type=LINUX_CONTAINER,computeType=BUILD_GENERAL1_SMALL,image=aws/codebuild/amazonlinux2-x86_64-standard:4.0,privilegedMode=true" \
    --service-role arn:aws:iam::123456789012:role/codebuild-role
```

---

## Pricing

| Compute Type | Linux Price |
|:-------------|:------------|
| general1.small | $0.005/min |
| general1.medium | $0.010/min |
| general1.large | $0.020/min |

**Free Tier**: 100 build minutes/month

---

## Official Documentation

* [CodeBuild User Guide](https://docs.aws.amazon.com/codebuild/latest/userguide/)
* [Buildspec Reference](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html)
* [CodeBuild Pricing](https://aws.amazon.com/codebuild/pricing/)

---

**Next**: [Bedrock \- AI Foundation Models](../../10-AI-ML/01-Bedrock/README.md) →
