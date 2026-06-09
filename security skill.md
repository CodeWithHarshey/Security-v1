---
name: security-v1
description: Build production-grade secure chat applications using Supabase, Next.js, TypeScript, Anthropic, WebRTC, and end-to-end encryption. Covers Supabase RLS, secrets management, rate limiting, authentication, authorization, prompt injection protection, AI security, database security, file upload protection, deployment hardening, and production security best practices. Use whenever creating, modifying, deploying, or reviewing any part of the chat application.
---

# Build Secure Production-Grade Chat Applications

This skill defines the mandatory security standards for this project.

Security is not a feature.

Security is a requirement.

Every piece of generated code, database schema, API route, AI integration, file upload system, authentication flow, deployment configuration, and infrastructure decision must follow these rules.

If a generated implementation violates any rule in this document, the implementation is incomplete.

---

# Mental Model

Assume:

- Every user input is malicious.
- Every uploaded file is dangerous.
- Every API endpoint will be attacked.
- Every secret will leak if mishandled.
- Every AI prompt will experience prompt injection attempts.
- Every public endpoint will be abused without rate limits.

Build accordingly.

The goal is not to make attacks impossible.

The goal is to make successful attacks extremely difficult and expensive.

---

# Core Stack

| Layer | Technology |
|---------|---------|
| Database | Supabase Postgres |
| Auth | Supabase Auth |
| Storage | Supabase Storage |
| Frontend | Next.js |
| Backend | Next.js API Routes |
| Validation | Zod |
| Rate Limiting | Upstash Redis |
| AI | Anthropic API |
| Logging | Sentry |
| Encryption | End-to-End Encryption |
| Realtime | Supabase Realtime |
| Calls | WebRTC |

---

# Supabase Security

## Mandatory Rule

Enable Row Level Security on EVERY table.

Never deploy a table without RLS.

Immediately after creating a table:

```sql
ALTER TABLE table_name ENABLE ROW LEVEL SECURITY;
```

### Required Policy Philosophy

Users should only access:

- their own records
- resources they own
- resources they explicitly have permission to access

Never depend on frontend checks.

Authorization must always occur in the database.

### Examples

Messages:

```sql
auth.uid() = sender_id
OR
auth.uid() = recipient_id
```

Profiles:

```sql
auth.uid() = id
```

Groups:

```sql
auth.uid() IN (
  SELECT member_id
  FROM group_members
)
```

---

# Secrets & Environment Variables

## Rule

Secrets never belong in source code.

Allowed:

```env
.env
.env.local
```

Required .gitignore:

```gitignore
.env
.env.local
.env.*.local
```

Generate:

```env
.env.example
```

with empty values only.

### Never Do This

```ts
const apiKey = "sk-ant-...";
```

### Always Do This

```ts
process.env.ANTHROPIC_API_KEY
```

### Frontend Rule

Only:

```env
NEXT_PUBLIC_*
```

may reach frontend code.

Even then:

Never expose secrets.

---

# AI / LLM Security

Anthropic API calls must always go through the backend.

Required architecture:

```text
Client
 ↓
Backend
 ↓
Anthropic
```

Forbidden architecture:

```text
Client
 ↓
Anthropic
```

---

## Prompt Injection Protection

User input must never reach system prompt position.

Required format:

```text
SYSTEM:
Application Instructions

USER:
<<<USER_INPUT_START>>>
user content
<<<USER_INPUT_END>>>
```

Always isolate user content.

Never concatenate user input directly into system instructions.

---

## Token Budget Protection

Every request must define:

```ts
max_tokens
```

Track:

- input tokens
- output tokens
- total tokens
- user id

Maintain per-user token budgets.

Prevent cost attacks.

---

# Rate Limiting

Every public endpoint requires rate limiting.

## Authentication

```text
5 requests / 15 minutes / IP
```

Applies to:

- login
- signup
- password reset
- email verification

## General API

```text
60 requests/minute/IP
```

## AI Endpoints

```text
10 requests/minute/user
```

## Upload Endpoints

```text
5 requests/minute/IP
```

Return:

```http
429 Too Many Requests
```

Include:

```http
Retry-After
```

header.

---

# Input Validation

Never trust user input.

Validation happens server-side.

Client validation is UX only.

Use:

```text
Zod
```

for all API routes.

Every field must validate:

- type
- length
- format
- enum values
- required status

Reject invalid requests with:

```http
400 Bad Request
```

---

# Authentication

Use Supabase Auth.

Never build custom authentication.

Passwords:

- bcrypt >= 12
- argon2

Never plaintext.

Refresh tokens:

```text
httpOnly cookies
```

Never:

```text
localStorage
```

---

# Authorization

Authentication does not imply authorization.

Every request must verify:

1. User identity
2. Resource ownership
3. Permissions

Example:

```ts
if (message.userId !== user.id)
  return forbidden()
```

---

# Database Security

Preferred:

- Prisma
- Supabase SDK

Never:

```ts
SELECT * FROM users WHERE email='${email}'
```

Always:

- parameterized queries
- ORM methods

No string concatenation.

---

# CORS

Production must never use:

```text
*
```

Always whitelist domains.

Restrict methods.

Restrict credentials.

---

# Security Headers

Required:

```http
Content-Security-Policy
```

```http
Strict-Transport-Security
```

```http
X-Frame-Options: DENY
```

```http
X-Content-Type-Options: nosniff
```

```http
Referrer-Policy: strict-origin-when-cross-origin
```

Remove:

```http
X-Powered-By
```

---

# File Upload Security

Validate:

- MIME type
- extension
- size

Server-side only.

Limits:

Images:

```text
5 MB
```

Documents:

```text
25 MB
```

Rename files using UUIDs.

Never trust original filenames.

Store outside public web root.

---

# Error Handling

Clients receive generic errors.

Allowed:

```json
{
  "error": "Something went wrong"
}
```

Forbidden:

- stack traces
- SQL errors
- internal file paths
- secrets

Use structured logging.

Required fields:

- timestamp
- route
- request id
- user id

---

# End-to-End Encryption

Messages must be encrypted before leaving the client.

Required architecture:

```text
Client Encrypt
 ↓
Server Stores Ciphertext
 ↓
Recipient Decrypt
```

Server should never access plaintext.

---

# Group Chat Security

Before every operation verify:

- membership
- permissions
- role

Applies to:

- messages
- uploads
- reactions
- edits
- deletes

---

# WebRTC Security

Use:

- DTLS
- SRTP

Never transmit media unencrypted.

TURN credentials must be short-lived.

---

# Bluetooth Messaging

Bluetooth payloads must:

- be encrypted
- be signed
- include replay protection

Never transmit plaintext messages.

---

# Deployment Checklist

Before every production deployment:

- [ ] RLS enabled on every table
- [ ] Policies tested
- [ ] No hardcoded secrets
- [ ] .env excluded from git
- [ ] .env.example updated
- [ ] Anthropic keys server-side only
- [ ] HTTPS enforced
- [ ] Rate limiting enabled
- [ ] Security headers enabled
- [ ] CORS restricted
- [ ] npm audit completed
- [ ] AI endpoints protected
- [ ] Prompt injection protections active
- [ ] Token budgets enforced
- [ ] File uploads validated
- [ ] End-to-end encryption verified
- [ ] Production build tested

---

# Common Security Failures

1. Missing RLS policy
2. Hardcoded API keys
3. No rate limiting on AI endpoints
4. Prompt injection vulnerability
5. Wildcard CORS
6. Raw SQL queries
7. localStorage refresh tokens
8. Unvalidated uploads
9. Exposed stack traces
10. Missing ownership checks

Check these first when auditing code.

---

# Final Rule

When generating code for this project:

Security > Speed

Security > Convenience

Security > Developer Experience

If a feature requires breaking one of these rules, the feature must be redesigned.