# Architecture Overview

NEXUS-AI is built with a modern, scalable architecture designed for enterprise deployments.

## System Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                         Load Balancer                            │
│                          (nginx)                                 │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                      NEXUS-AI API                                │
│                   (Express + TypeScript)                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │   Auth   │  │    AI    │  │ Projects │  │ Billing  │        │
│  │ Service  │  │ Service  │  │ Service  │  │ Service  │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
└────────┬──────────────┬───────────────┬──────────────┬──────────┘
         │              │               │              │
         ▼              ▼               ▼              ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│  PostgreSQL  │ │    Redis     │ │   OpenAI     │ │   Stripe     │
│   Database   │ │    Cache     │ │   Anthropic  │ │   Billing    │
└──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘
```

## Component Overview

### API Layer (Express.js)

The main application server handling all HTTP requests.

```text
src/
├── index.ts           # Application entry point
├── app.ts             # Express app configuration
├── config/            # Configuration management
├── routes/            # API route handlers
├── middleware/        # Express middleware
├── services/          # Business logic
├── security/          # Security utilities
├── database/          # Database client
└── types/             # TypeScript types
```

### Frontend (React)

Single-page application built with React and TypeScript.

```text
frontend/
├── src/
│   ├── App.tsx        # Root component
│   ├── components/    # Reusable components
│   ├── pages/         # Page components
│   ├── lib/           # API client, utilities
│   └── store/         # State management (Zustand)
└── public/            # Static assets
```

## Data Flow

### Authentication Flow

```text
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client  │────▶│   API    │────▶│  Auth    │────▶│ Database │
│          │     │  Server  │     │ Service  │     │          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
     │                │                │                │
     │   1. Login     │                │                │
     │───────────────▶│                │                │
     │                │  2. Validate   │                │
     │                │───────────────▶│                │
     │                │                │  3. Query User │
     │                │                │───────────────▶│
     │                │                │◀───────────────│
     │                │◀───────────────│                │
     │  4. JWT Tokens │                │                │
     │◀───────────────│                │                │
```

### AI Request Flow

```text
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client  │────▶│   API    │────▶│    AI    │────▶│ Provider │
│          │     │  Server  │     │Orchestrator    │(OpenAI)  │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
     │                │                │                │
     │  1. Chat Req   │                │                │
     │───────────────▶│                │                │
     │                │  2. Rate Limit │                │
     │                │    + Moderate  │                │
     │                │───────────────▶│                │
     │                │                │  3. API Call   │
     │                │                │───────────────▶│
     │                │                │◀───────────────│
     │                │  4. Log Usage  │                │
     │                │◀───────────────│                │
     │  5. Response   │                │                │
     │◀───────────────│                │                │
```

## Database Schema

### Core Entities

```text
┌─────────────────┐       ┌─────────────────┐
│  Organization   │       │      User       │
├─────────────────┤       ├─────────────────┤
│ id              │◀──────│ organizationId  │
│ name            │       │ email           │
│ slug            │       │ passwordHash    │
│ planTier        │       │ role            │
│ settings        │       │ status          │
└─────────────────┘       └─────────────────┘
        │                        │
        │                        │
        ▼                        ▼
┌─────────────────┐       ┌─────────────────┐
│    Project      │       │   Conversation  │
├─────────────────┤       ├─────────────────┤
│ organizationId  │       │ userId          │
│ name            │       │ projectId       │
│ defaultModel    │       │ model           │
│ systemPrompt    │       │ messages[]      │
└─────────────────┘       └─────────────────┘
```

### Multi-Tenancy

Each organization has isolated data:

- Users belong to one organization
- Projects are scoped to organizations
- API keys are organization-specific
- Usage is tracked per organization

## Security Architecture

### Authentication Layers

```text
Request
   │
   ▼
┌──────────────────┐
│  Rate Limiter    │  ← Redis-backed, distributed
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Input Sanitizer  │  ← XSS, SQL injection prevention
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   JWT Verify     │  ← Token validation
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Authorization   │  ← Role-based access control
└────────┬─────────┘
         │
         ▼
   Route Handler
```

### Data Protection

- **At Rest**: AES-256-GCM encryption for sensitive data
- **In Transit**: TLS 1.2+ for all connections
- **Passwords**: bcrypt with configurable rounds
- **API Keys**: SHA-256 hashed, only prefix stored

## Scalability

### Horizontal Scaling

```text
                    ┌─────────────┐
                    │   nginx     │
                    │ Load Balancer│
                    └──────┬──────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │  API 1   │    │  API 2   │    │  API 3   │
    └──────────┘    └──────────┘    └──────────┘
          │                │                │
          └────────────────┼────────────────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │PostgreSQL│    │  Redis   │    │ Redis    │
    │ Primary  │    │ Cluster  │    │ Sentinel │
    └──────────┘    └──────────┘    └──────────┘
```

### Caching Strategy

| Layer       | Cache  | TTL      | Purpose           |
|-------------|--------|----------|-------------------|
| API Keys    | Redis  | 5 min    | Reduce DB lookups |
| Rate Limits | Redis  | Variable | Request counting  |
| Sessions    | Redis  | 7 days   | Refresh tokens    |
| AI Models   | Memory | 1 hour   | Model list        |

## AI Provider Integration

### Provider Abstraction

```typescript
interface AIProvider {
  name: string;
  chat(messages: Message[], options: ChatOptions): Promise<ChatResponse>;
  estimateTokens(text: string): number;
}

// Implementations
class OpenAIProvider implements AIProvider { ... }
class AnthropicProvider implements AIProvider { ... }
```

### Failover Strategy

1. Try primary provider (configured default)
2. On failure, retry with exponential backoff
3. If retries exhausted, try fallback provider
4. Log all failures for monitoring

## Deployment Models

### Single Server

Good for development and small deployments.

```text
┌─────────────────────────────────────┐
│            Single Server            │
│  ┌───────┐  ┌───────┐  ┌───────┐   │
│  │  API  │  │  DB   │  │ Redis │   │
│  └───────┘  └───────┘  └───────┘   │
└─────────────────────────────────────┘
```

### Production (Docker Compose)

Recommended for most production deployments.

```text
┌─────────────────────────────────────────────┐
│              Docker Network                  │
│  ┌───────┐  ┌───────┐  ┌───────┐  ┌─────┐  │
│  │ nginx │  │  API  │  │  DB   │  │Redis│  │
│  │  :80  │──│ :3000 │──│ :5432 │  │:6379│  │
│  └───────┘  └───────┘  └───────┘  └─────┘  │
└─────────────────────────────────────────────┘
```

### Kubernetes

For enterprise-scale deployments.

- Horizontal pod autoscaling
- Rolling deployments
- Health checks and self-healing
- Secrets management

## Monitoring Points

| Metric             | Source     | Alert Threshold    |
|--------------------|------------|--------------------|
| API Latency        | Express    | p99 > 500ms        |
| Error Rate         | Logs       | > 1%               |
| DB Connections     | PostgreSQL | > 80% pool         |
| Memory Usage       | Container  | > 85%              |
| AI Provider Errors | Logs       | > 5 failures/min   |