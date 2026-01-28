# API Reference

Complete reference for the NEXUS-AI REST API.

## Base URL

```text
https://your-domain.com/api/v1
```

## Authentication

NEXUS-AI uses JWT (JSON Web Tokens) for authentication.

### Headers

```text
Authorization: Bearer <access_token>
```

Or use API keys:

```text
X-API-Key: nex_your_api_key
```

---

## Authentication Endpoints

### Register

Create a new account and organization.

```http
POST /auth/register
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "firstName": "John",
  "lastName": "Doe",
  "organizationName": "Acme Inc"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "clxxx...",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": "OWNER",
      "organization": {
        "id": "clxxx...",
        "name": "Acme Inc"
      }
    },
    "tokens": {
      "accessToken": "eyJhbG...",
      "refreshToken": "eyJhbG...",
      "expiresIn": 900
    }
  }
}
```

### Login

```http
POST /auth/login
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

### Refresh Token

```http
POST /auth/refresh
```

**Request Body:**
```json
{
  "refreshToken": "eyJhbG..."
}
```

### Logout

```http
POST /auth/logout
Authorization: Bearer <token>
```

### Get Current User

```http
GET /auth/me
Authorization: Bearer <token>
```

---

## AI Endpoints

### Chat Completion

Send messages to AI and receive responses.

```http
POST /ai/chat
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Hello, how are you?"}
  ],
  "model": "gpt-4",
  "provider": "openai",
  "temperature": 0.7,
  "maxTokens": 1000,
  "stream": false
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "chat_xxx",
    "content": "Hello! I'm doing well, thank you for asking...",
    "model": "gpt-4",
    "provider": "openai",
    "usage": {
      "promptTokens": 25,
      "completionTokens": 50,
      "totalTokens": 75
    },
    "finishReason": "stop"
  }
}
```

### List Available Models

```http
GET /ai/models
Authorization: Bearer <token>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "models": [
      {
        "id": "gpt-4",
        "name": "GPT-4",
        "provider": "openai",
        "contextWindow": 128000,
        "maxOutput": 4096
      },
      {
        "id": "claude-3-sonnet",
        "name": "Claude 3 Sonnet",
        "provider": "anthropic",
        "contextWindow": 200000,
        "maxOutput": 4096
      }
    ]
  }
}
```

### Estimate Tokens

```http
POST /ai/estimate
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "messages": [
    {"role": "user", "content": "Hello"}
  ],
  "model": "gpt-4"
}
```

---

## Projects

### List Projects

```http
GET /projects
Authorization: Bearer <token>
```

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | number | 1 | Page number |
| limit | number | 20 | Items per page |
| sortBy | string | createdAt | Sort field |
| sortOrder | string | desc | asc or desc |

### Create Project

```http
POST /projects
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "name": "Customer Support Bot",
  "description": "AI assistant for customer inquiries",
  "defaultModel": "gpt-4",
  "defaultProvider": "openai",
  "systemPrompt": "You are a helpful customer support agent."
}
```

### Get Project

```http
GET /projects/:id
Authorization: Bearer <token>
```

### Update Project

```http
PATCH /projects/:id
Authorization: Bearer <token>
```

### Delete Project

```http
DELETE /projects/:id
Authorization: Bearer <token>
```

---

## API Keys

### List API Keys

```http
GET /api-keys
Authorization: Bearer <token>
```

### Create API Key

```http
POST /api-keys
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "name": "Production Key",
  "permissions": ["ai:chat", "projects:read"],
  "expiresInDays": 365
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "clxxx...",
    "name": "Production Key",
    "key": "nex_xxxxxxxxxxxxxxxxxxxxxxxx",
    "keyPrefix": "nex_xxxx",
    "permissions": ["ai:chat", "projects:read"]
  }
}
```

> **Important:** The full API key is only shown once. Store it securely.

### Revoke API Key

```http
POST /api-keys/:id/revoke
Authorization: Bearer <token>
```

---

## Organizations

### Get Current Organization

```http
GET /organizations/current
Authorization: Bearer <token>
```

### Update Organization

```http
PATCH /organizations/current
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "name": "New Organization Name"
}
```

### List Users

```http
GET /organizations/current/users
Authorization: Bearer <token>
```

### Invite User

```http
POST /organizations/current/users/invite
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "email": "newuser@example.com",
  "role": "MEMBER"
}
```

---

## Webhooks

### List Webhooks

```http
GET /webhooks
Authorization: Bearer <token>
```

### Create Webhook

```http
POST /webhooks
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "name": "AI Completion Webhook",
  "url": "https://your-server.com/webhook",
  "events": ["ai.completion", "usage.limit_reached"]
}
```

### Webhook Events

| Event | Description |
|-------|-------------|
| `ai.completion` | AI chat completion finished |
| `project.created` | New project created |
| `project.deleted` | Project deleted |
| `user.invited` | User invited to organization |
| `usage.limit_reached` | Usage limit exceeded |

---

## Billing

### Get Subscription

```http
GET /billing/subscription
Authorization: Bearer <token>
```

### Get Usage

```http
GET /billing/usage
Authorization: Bearer <token>
```

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| period | string | month | day, week, or month |

### Create Checkout Session

```http
POST /billing/checkout
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "planId": "professional"
}
```

---

## Wiki (In-App)

### List Pages

```http
GET /wiki/pages
Authorization: Bearer <token>
```

### Create Page

```http
POST /wiki/pages
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "title": "Getting Started",
  "content": "# Welcome\n\nThis is your first wiki page.",
  "status": "PUBLISHED",
  "visibility": "INTERNAL"
}
```

### Get Page by Slug

```http
GET /wiki/pages/by-slug/:slug
Authorization: Bearer <token>
```

---

## Error Responses

All errors follow this format:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": {
      "errors": [
        {
          "field": "email",
          "message": "Invalid email address"
        }
      ]
    }
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| VALIDATION_ERROR | 400 | Invalid request data |
| UNAUTHORIZED | 401 | Missing or invalid authentication |
| FORBIDDEN | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource not found |
| RATE_LIMITED | 429 | Too many requests |
| INTERNAL_ERROR | 500 | Server error |

---

## Rate Limits

Default rate limits per endpoint:

| Tier | Requests/Minute |
|------|-----------------|
| Free | 10 |
| Starter | 60 |
| Professional | 300 |
| Enterprise | 1000 |

Rate limit headers are included in responses:

```text
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1706288400
```