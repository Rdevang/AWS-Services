# Amazon SES (Simple Email Service)

> **Official Documentation**: https://docs.aws.amazon.com/ses/

## Table of Contents

* [What is SES?](#what-is-ses)
* [Why Use SES?](#why-use-ses)
* [Setup Process](#setup-process)
* [Sending Emails](#sending-emails)
* [Email Templates](#email-templates)
* [Deliverability](#deliverability)
* [Best Practices](#best-practices)
* [Hands\-On Examples](#hands-on-examples)
* [Pricing](#pricing)

---

## What is SES?

**Amazon Simple Email Service (SES)** is a cloud\-based email sending service designed to help digital marketers and application developers send marketing, notification, and transactional emails.

### The Simple Explanation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SES = EMAIL SENDING SERVICE                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Your App ──▶ SES ──▶ Email delivered to users                             │
│                                                                             │
│   USE CASES:                                                                │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                      │  │
│   │  📧 Transactional emails                                             │  │
│   │     * Password resets                                                │  │
│   │     * Order confirmations                                            │  │
│   │     * Account verifications                                          │  │
│   │                                                                      │  │
│   │  📬 Marketing emails                                                 │  │
│   │     * Newsletters                                                    │  │
│   │     * Promotions                                                     │  │
│   │     * Announcements                                                  │  │
│   │                                                                      │  │
│   │  🔔 Notification emails                                              │  │
│   │     * System alerts                                                  │  │
│   │     * Status updates                                                 │  │
│   │     * Reminders                                                      │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why Use SES?

| Benefit | Description |
|:--------|:------------|
| **Cost Effective** | $0.10 per 1,000 emails |
| **Scalable** | Send millions of emails |
| **Deliverability** | Built\-in reputation management |
| **AWS Integration** | Works with Lambda, SNS, S3 |
| **Compliance** | HIPAA eligible |
| **Analytics** | Bounce, complaint, delivery tracking |

---

## Setup Process

### Moving Out of Sandbox

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SES SANDBOX vs PRODUCTION                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  SANDBOX MODE (Default):                                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Can only send to verified email addresses                         │   │
│  │  * Max 200 emails/day                                                │   │
│  │  * Max 1 email/second                                                │   │
│  │  * Good for testing                                                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  PRODUCTION MODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  * Send to any email address                                         │   │
│  │  * Higher sending limits                                             │   │
│  │  * Requires: Request production access                               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  TO EXIT SANDBOX:                                                           │
│  1. Verify a domain (not just email)                                        │
│  2. Request production access in AWS Console                                │
│  3. Explain use case, sending volume, opt\-in process                        │
│  4. Wait for approval (usually 24\-48 hours)                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Domain Verification

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DOMAIN VERIFICATION                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Add these DNS records to your domain:                                      │
│                                                                             │
│  1. DKIM (DomainKeys Identified Mail):                                      │
│     Type: CNAME                                                             │
│     Name: xxxxxxxxxx._domainkey.example.com                                │
│     Value: xxxxxxxxxx.dkim.amazonses.com                                   │
│     (AWS provides 3 CNAME records)                                          │
│                                                                             │
│  2. SPF (Sender Policy Framework):                                          │
│     Type: TXT                                                               │
│     Name: example.com                                                       │
│     Value: "v=spf1 include:amazonses.com ~all"                             │
│                                                                             │
│  3. DMARC (Optional but recommended):                                       │
│     Type: TXT                                                               │
│     Name: _dmarc.example.com                                               │
│     Value: "v=DMARC1; p=quarantine; rua=mailto:admin@example.com"          │
│                                                                             │
│  4. Custom MAIL FROM (Optional):                                            │
│     Type: MX                                                                │
│     Name: mail.example.com                                                  │
│     Value: feedback\-smtp.us\-east\-1.amazonses.com                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Sending Emails

### Sending Methods

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SES SENDING METHODS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. SES API (AWS SDK)                                                       │
│     * SendEmail: Simple text/HTML                                           │
│     * SendRawEmail: Full control (attachments)                              │
│     * SendTemplatedEmail: Using templates                                   │
│     * SendBulkTemplatedEmail: Bulk sending                                  │
│                                                                             │
│  2. SMTP Interface                                                          │
│     * Standard SMTP protocol                                                │
│     * Works with existing email libraries                                   │
│     * Requires SMTP credentials (not IAM keys)                              │
│     * Endpoint: email\-smtp.us\-east\-1.amazonaws.com                         │
│                                                                             │
│  COMPARISON:                                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Feature          │ API              │ SMTP                          │   │
│  ├──────────────────┼──────────────────┼───────────────────────────────┤   │
│  │ Attachments      │ SendRawEmail     │ Standard MIME                 │   │
│  │ Templates        │ Native support   │ Pre\-render required           │   │
│  │ Bulk sending     │ Native support   │ Loop required                 │   │
│  │ Legacy systems   │ Requires changes │ Drop\-in replacement           │   │
│  │ Authentication   │ IAM              │ SMTP credentials              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Email Templates

### Template Structure

```json
{
  "TemplateName": "WelcomeEmail",
  "SubjectPart": "Welcome to {{company_name}}, {{name}}!",
  "HtmlPart": "<!DOCTYPE html><html><body><h1>Hello {{name}}</h1><p>Welcome to {{company_name}}!</p><a href='{{verification_link}}'>Verify your email</a></body></html>",
  "TextPart": "Hello {{name}},\n\nWelcome to {{company_name}}!\n\nVerify your email: {{verification_link}}"
}
```

### Using Templates

```python
ses.send_templated_email(
    Source='noreply@example.com',
    Destination={
        'ToAddresses': ['user@example.com']
    },
    Template='WelcomeEmail',
    TemplateData='{"name": "John", "company_name": "MyApp", "verification_link": "https://..."}'
)
```

---

## Deliverability

### Reputation Dashboard

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SES DELIVERABILITY METRICS                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  BOUNCE RATE (Target: < 5%)                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Hard Bounce: Invalid email address (remove immediately)              │   │
│  │ Soft Bounce: Temporary issue (retry later)                           │   │
│  │                                                                      │   │
│  │ Current: ██░░░░░░░░ 2%  ✅ Good                                      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  COMPLAINT RATE (Target: < 0.1%)                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ When recipients mark email as spam                                   │   │
│  │                                                                      │   │
│  │ Current: ██░░░░░░░░ 0.05%  ✅ Good                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ⚠️  High rates = AWS may suspend your account!                            │
│                                                                             │
│  DELIVERY RATE                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ Emails successfully delivered to recipient server                    │   │
│  │                                                                      │   │
│  │ Current: █████████░ 98%  ✅ Good                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Handling Bounces and Complaints

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BOUNCE/COMPLAINT HANDLING                                │
└─────────────────────────────────────────────────────────────────────────────┘

    Email Sent
         │
         ▼
    ┌─────────────────┐
    │  Delivery       │
    │  Attempted      │
    └────────┬────────┘
             │
    ┌────────┴────────┬────────────────────┐
    │                 │                    │
    ▼                 ▼                    ▼
┌───────────┐   ┌───────────┐      ┌───────────┐
│ Delivered │   │  Bounce   │      │ Complaint │
└───────────┘   └─────┬─────┘      └─────┬─────┘
                      │                  │
                      ▼                  ▼
               SNS Notification    SNS Notification
                      │                  │
                      ▼                  ▼
               Remove from         Remove from
               mailing list        mailing list


    SETUP:
    1. Create SNS topic for bounces
    2. Create SNS topic for complaints
    3. Subscribe Lambda to process notifications
    4. Update your database to suppress future emails
```

---

## Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SES BEST PRACTICES                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. AUTHENTICATION                                                          │
│     * Always use DKIM, SPF, DMARC                                           │
│     * Verify your domain, not just email                                    │
│     * Use custom MAIL FROM for better deliverability                        │
│                                                                             │
│  2. LIST MANAGEMENT                                                         │
│     * Only send to opt\-in recipients                                        │
│     * Process bounces immediately                                           │
│     * Honor unsubscribe requests                                            │
│     * Clean your list regularly                                             │
│                                                                             │
│  3. CONTENT                                                                 │
│     * Always include unsubscribe link                                       │
│     * Include physical address (CAN\-SPAM)                                   │
│     * Balance text and images                                               │
│     * Avoid spam trigger words                                              │
│                                                                             │
│  4. SENDING                                                                 │
│     * Warm up new sending domains                                           │
│     * Start slow, increase gradually                                        │
│     * Use dedicated IPs for high volume                                     │
│     * Monitor reputation dashboard                                          │
│                                                                             │
│  5. MONITORING                                                              │
│     * Set up CloudWatch alarms                                              │
│     * Monitor bounce/complaint rates                                        │
│     * Track delivery metrics                                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hands\-On Examples

### Send Email (Python)

```python
import boto3

ses = boto3.client('ses', region_name='us-east-1')

def send_email(to_email, subject, body_html, body_text):
    response = ses.send_email(
        Source='noreply@example.com',
        Destination={
            'ToAddresses': [to_email]
        },
        Message={
            'Subject': {
                'Data': subject,
                'Charset': 'UTF-8'
            },
            'Body': {
                'Html': {
                    'Data': body_html,
                    'Charset': 'UTF-8'
                },
                'Text': {
                    'Data': body_text,
                    'Charset': 'UTF-8'
                }
            }
        }
    )
    return response['MessageId']

# Usage
message_id = send_email(
    'user@example.com',
    'Welcome!',
    '<h1>Hello!</h1><p>Welcome to our service.</p>',
    'Hello! Welcome to our service.'
)
```

### CLI Commands

```bash
# Verify email address
aws ses verify-email-identity --email-address user@example.com

# Verify domain
aws ses verify-domain-identity --domain example.com

# Send test email
aws ses send-email \
    --from noreply@example.com \
    --to user@example.com \
    --subject "Test Email" \
    --text "This is a test."

# Check sending quota
aws ses get-send-quota
```

---

## Pricing

| Component | Cost |
|:----------|:-----|
| **Outgoing email** | $0.10 per 1,000 emails |
| **Attachments** | $0.12 per GB |
| **Dedicated IPs** | $24.95/month per IP |
| **From EC2** | First 62,000 emails/month FREE |

### Cost Example

```
100,000 emails/month:

Emails: 100 × $0.10 = $10.00
──────────────────────────────
Total: $10/month

Compare to other services:
* SendGrid: ~$15-20/month
* Mailgun: ~$35/month
```

---

## Official Documentation

* [SES Developer Guide](https://docs.aws.amazon.com/ses/latest/dg/)
* [SES API Reference](https://docs.aws.amazon.com/ses/latest/APIReference/)
* [SES Best Practices](https://docs.aws.amazon.com/ses/latest/dg/best-practices.html)
* [SES Pricing](https://aws.amazon.com/ses/pricing/)

---

## Congratulations! 🎉

You've completed the AWS Services learning guide. Return to the [Main README](../../README.md) to review all services or start hands\-on practice.
