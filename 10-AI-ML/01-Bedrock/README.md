# Amazon Bedrock

> **Official Documentation**: https://docs.aws.amazon.com/bedrock/

## Table of Contents

* [What is Bedrock?](#what-is-bedrock)
* [Why Use Bedrock?](#why-use-bedrock)
* [Available Models](#available-models)
* [Core Features](#core-features)
* [API Usage](#api-usage)
* [Pricing](#pricing)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)

---

## What is Bedrock?

**Amazon Bedrock** is a fully managed service that provides access to foundation models (FMs) from leading AI companies through a single API. It's the easiest way to build generative AI applications on AWS.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BEDROCK = AI MODEL MARKETPLACE                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   WITHOUT Bedrock:                    WITH Bedrock:                         │
│                                                                             │
│   ┌─────────────────────────────┐    ┌─────────────────────────────┐       │
│   │ To use AI models:           │    │ Single API for all:          │       │
│   │                             │    │                              │       │
│   │ * Sign up for OpenAI        │    │  ┌────────────────────────┐ │       │
│   │ * Sign up for Anthropic     │    │  │     Your App           │ │       │
│   │ * Sign up for Cohere        │    │  └──────────┬─────────────┘ │       │
│   │ * Manage multiple API keys  │    │             │               │       │
│   │ * Different billing         │    │     AWS Bedrock API         │       │
│   │ * No data privacy           │    │             │               │       │
│   │                             │    │  ┌──────────┴─────────────┐ │       │
│   │                             │    │  │ Claude │ Llama │Titan  │ │       │
│   │                             │    │  └────────────────────────┘ │       │
│   └─────────────────────────────┘    │                              │       │
│                                      │  * One AWS bill              │       │
│                                      │  * Data stays in your VPC    │       │
│                                      │  * IAM for access control    │       │
│                                      └─────────────────────────────┘       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use Bedrock?

| Benefit | Description |
|:--------|:------------|
| **Choice** | Multiple models from different providers |
| **Security** | Data doesn't leave AWS, no model training |
| **Privacy** | Your data is NOT used to train models |
| **Scalability** | Serverless, auto\-scales |
| **Integration** | Native AWS integration (IAM, CloudWatch) |
| **Customization** | Fine\-tune models with your data |

---

## Available Models

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BEDROCK FOUNDATION MODELS                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ANTHROPIC CLAUDE (Recommended for most use cases)                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Model                        │ Best For                              │   │
│  ├──────────────────────────────┼───────────────────────────────────────┤   │
│  │ claude\-3\-5\-sonnet            │ Best balance of speed/intelligence    │   │
│  │ claude\-3\-opus                │ Complex reasoning, analysis           │   │
│  │ claude\-3\-haiku               │ Fast, simple tasks, cost\-effective    │   │
│  │ claude\-instant               │ Quick responses, basic tasks          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  AMAZON TITAN                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Titan Text Express          │ General text generation               │   │
│  │ Titan Embeddings            │ Text to vectors (search, RAG)         │   │
│  │ Titan Image Generator       │ Image generation                      │   │
│  │ Titan Multimodal Embeddings │ Image + text embeddings               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  META LLAMA                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Llama 3 70B                 │ Large, capable open model             │   │
│  │ Llama 3 8B                  │ Smaller, efficient                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  OTHER PROVIDERS                                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Cohere Command              │ Enterprise text generation            │   │
│  │ Stability AI                │ Image generation                      │   │
│  │ AI21 Labs Jurassic          │ Text generation                       │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Core Features

### Feature Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BEDROCK FEATURES                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. MODEL INFERENCE                                                         │
│     * InvokeModel: Single request\-response                                  │
│     * InvokeModelWithResponseStream: Streaming response                     │
│     * Converse API: Multi\-turn conversations                                │
│                                                                             │
│  2. KNOWLEDGE BASES (RAG)                                                   │
│     * Connect to your data sources (S3, OpenSearch)                         │
│     * Automatic chunking and embedding                                      │
│     * Retrieval\-Augmented Generation                                        │
│                                                                             │
│  3. AGENTS                                                                  │
│     * Autonomous AI agents                                                  │
│     * Action groups (call APIs, Lambda)                                     │
│     * Multi\-step reasoning                                                  │
│                                                                             │
│  4. GUARDRAILS                                                              │
│     * Content filtering                                                     │
│     * PII detection and masking                                             │
│     * Topic denial                                                          │
│                                                                             │
│  5. FINE\-TUNING                                                             │
│     * Custom model training                                                 │
│     * Domain\-specific adaptation                                            │
│     * Continued pre\-training                                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Streaming vs Non\-Streaming

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RESPONSE MODES                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  NON\-STREAMING (InvokeModel):                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Request ─────────────────────────────────────────▶ Full Response   │   │
│  │          [wait 5\-30 seconds]                                        │   │
│  │                                                                      │   │
│  │  Good for: Batch processing, simple integrations                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  STREAMING (InvokeModelWithResponseStream):                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Request ─▶ chunk1 ─▶ chunk2 ─▶ chunk3 ─▶ ... ─▶ done              │   │
│  │                                                                      │   │
│  │  User sees text appearing word by word                               │   │
│  │                                                                      │   │
│  │  Good for: Chat interfaces, real\-time UX                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## API Usage

### Request Format (Claude)

```json
{
  "anthropic_version": "bedrock-2023-05-31",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": "What is cloud computing?"
    }
  ],
  "temperature": 0.7,
  "top_p": 0.9
}
```

### Response Format

```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Cloud computing is..."
    }
  ],
  "model": "claude-3-sonnet-20240229",
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 10,
    "output_tokens": 150
  }
}
```

---

## Pricing

### Claude Models (per 1,000 tokens)

| Model | Input | Output |
|:------|:------|:-------|
| Claude 3.5 Sonnet | $0.003 | $0.015 |
| Claude 3 Opus | $0.015 | $0.075 |
| Claude 3 Haiku | $0.00025 | $0.00125 |

### Titan Models

| Model | Input | Output |
|:------|:------|:-------|
| Titan Text Express | $0.0002 | $0.0006 |
| Titan Embeddings | $0.0001 | N/A |

### Cost Example

```
1,000 API calls with Claude 3.5 Sonnet:
* Average 500 input tokens per call
* Average 1000 output tokens per call

Input:  1,000 × 500 × $0.003/1000 = $1.50
Output: 1,000 × 1000 × $0.015/1000 = $15.00
──────────────────────────────────────────
Total: $16.50

Claude 3 Haiku would be: ~$0.75 (90% cheaper!)
```

---

## Best Practices

### Industry Standards

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BEDROCK BEST PRACTICES                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. MODEL SELECTION                                                         │
│     * Start with Claude 3 Haiku (fast, cheap)                               │
│     * Upgrade to Sonnet if quality insufficient                             │
│     * Use Opus only for complex reasoning                                   │
│                                                                             │
│  2. PROMPT ENGINEERING                                                      │
│     * Be specific and clear                                                 │
│     * Provide examples (few\-shot)                                           │
│     * Use system prompts for consistent behavior                            │
│                                                                             │
│  3. COST OPTIMIZATION                                                       │
│     * Cache responses when possible                                         │
│     * Use shorter prompts                                                   │
│     * Set appropriate max_tokens                                            │
│     * Use smaller models for simple tasks                                   │
│                                                                             │
│  4. SECURITY                                                                │
│     * Enable Guardrails for user\-facing apps                                │
│     * Don't expose raw model access to users                                │
│     * Log and monitor usage                                                 │
│                                                                             │
│  5. ERROR HANDLING                                                          │
│     * Implement retries with backoff                                        │
│     * Handle throttling (429 errors)                                        │
│     * Have fallback models                                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Python Example (boto3)

```python
import boto3
import json

# Initialize client
bedrock = boto3.client('bedrock-runtime', region_name='us-east-1')

def invoke_claude(prompt, model_id="anthropic.claude-3-sonnet-20240229-v1:0"):
    body = json.dumps({
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "messages": [
            {"role": "user", "content": prompt}
        ]
    })
    
    response = bedrock.invoke_model(
        modelId=model_id,
        body=body,
        contentType="application/json",
        accept="application/json"
    )
    
    result = json.loads(response['body'].read())
    return result['content'][0]['text']

# Usage
response = invoke_claude("Explain AWS Bedrock in one sentence.")
print(response)
```

### Streaming Example

```python
import boto3
import json

bedrock = boto3.client('bedrock-runtime')

def stream_claude(prompt):
    body = json.dumps({
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "messages": [{"role": "user", "content": prompt}]
    })
    
    response = bedrock.invoke_model_with_response_stream(
        modelId="anthropic.claude-3-sonnet-20240229-v1:0",
        body=body
    )
    
    for event in response['body']:
        chunk = json.loads(event['chunk']['bytes'])
        if chunk['type'] == 'content_block_delta':
            print(chunk['delta']['text'], end='', flush=True)

# Usage
stream_claude("Write a haiku about cloud computing.")
```

### Embeddings Example

```python
import boto3
import json

bedrock = boto3.client('bedrock-runtime')

def get_embedding(text):
    body = json.dumps({
        "inputText": text
    })
    
    response = bedrock.invoke_model(
        modelId="amazon.titan-embed-text-v2:0",
        body=body
    )
    
    result = json.loads(response['body'].read())
    return result['embedding']

# Usage
embedding = get_embedding("Cloud computing is amazing")
print(f"Vector dimension: {len(embedding)}")
```

---

## IAM Policy for Bedrock

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3*",
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.titan*"
      ]
    }
  ]
}
```

---

## Official Documentation

* [Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/)
* [Bedrock API Reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/)
* [Model Parameters](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters.html)
* [Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)

---

**Next**: [SES \- Simple Email Service](../../11-Messaging/01-SES/README.md) →
