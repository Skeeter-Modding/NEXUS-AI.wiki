# Configuration Guide

NEXUS-AI uses environment variables for configuration. This guide covers all available options.

## Environment File

Copy `.env.example` to `.env` and configure the values:

```bash
cp .env.example .env
```

## Required Variables

### Application Settings

```env
# Application
NODE_ENV=development          # development, production, test
PORT=3000                     # API server port
APP_URL=http://localhost:3000 # Public URL of the API
FRONTEND_URL=http://localhost:5173  # Frontend URL (for CORS)

# API Version
API_VERSION=v1
```

### Database Configuration

```env
# PostgreSQL
DATABASE_URL=postgresql://user:password@localhost:5432/nexus_ai

# Connection pool settings (optional)
DATABASE_POOL_MIN=2
DATABASE_POOL_MAX=10
```

### Redis Configuration

```env
# Redis
REDIS_URL=redis://localhost:6379

# Optional: Redis password
REDIS_PASSWORD=

# Optional: Enable TLS
REDIS_TLS=false
```

### Security Settings

```env
# JWT Secrets (generate strong random strings)
JWT_SECRET=your-super-secret-jwt-key-minimum-32-characters
JWT_REFRESH_SECRET=your-super-secret-refresh-key-minimum-32-characters

# Token expiration
JWT_EXPIRES_IN=15m           # Access token expiry
JWT_REFRESH_EXPIRES_IN=7d    # Refresh token expiry

# Encryption key (32 bytes for AES-256)
ENCRYPTION_KEY=your-32-character-encryption-key!

# CORS origins (comma-separated)
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
```

### Rate Limiting

```env
# Rate limiting
RATE_LIMIT_WINDOW_MS=60000   # Window in milliseconds (1 minute)
RATE_LIMIT_MAX_REQUESTS=100  # Max requests per window
```

## AI Provider Configuration

### OpenAI

```env
# OpenAI
OPENAI_API_KEY=sk-your-openai-api-key
OPENAI_ORG_ID=org-your-org-id  # Optional
```

### Anthropic

```env
# Anthropic
ANTHROPIC_API_KEY=sk-ant-your-anthropic-api-key
```

### Default Provider Settings

```env
# Default AI settings
DEFAULT_AI_PROVIDER=openai
DEFAULT_AI_MODEL=gpt-4
DEFAULT_TEMPERATURE=0.7
DEFAULT_MAX_TOKENS=2048
```

## Billing Configuration (Stripe)

```env
# Stripe
STRIPE_ENABLED=true
STRIPE_SECRET_KEY=sk_test_your-stripe-secret-key
STRIPE_WEBHOOK_SECRET=whsec_your-webhook-secret

# Stripe Price IDs (create in Stripe Dashboard)
STRIPE_STARTER_PRICE_ID=price_starter_monthly
STRIPE_PRO_PRICE_ID=price_professional_monthly
STRIPE_ENTERPRISE_PRICE_ID=price_enterprise_monthly
```

## Email Configuration (Optional)

```env
# SMTP Settings
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-smtp-user
SMTP_PASSWORD=your-smtp-password
SMTP_FROM=noreply@example.com
```

## Logging Configuration

```env
# Logging
LOG_LEVEL=info               # debug, info, warn, error
LOG_FORMAT=json              # json, pretty
```

## Example Complete Configuration

```env
# ===========================================
# NEXUS-AI Configuration
# ===========================================

# Application
NODE_ENV=production
PORT=3000
APP_URL=https://api.yourdomain.com
FRONTEND_URL=https://yourdomain.com
API_VERSION=v1

# Database
DATABASE_URL=postgresql://nexus:secure_password@db:5432/nexus_ai

# Redis
REDIS_URL=redis://redis:6379

# Security
JWT_SECRET=super-secure-jwt-secret-key-at-least-32-chars
JWT_REFRESH_SECRET=super-secure-refresh-secret-at-least-32
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
ENCRYPTION_KEY=32-character-encryption-key-here
CORS_ORIGINS=https://yourdomain.com

# Rate Limiting
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=100

# AI Providers
OPENAI_API_KEY=sk-your-openai-key
ANTHROPIC_API_KEY=sk-ant-your-anthropic-key
DEFAULT_AI_PROVIDER=openai
DEFAULT_AI_MODEL=gpt-4

# Stripe Billing
STRIPE_ENABLED=true
STRIPE_SECRET_KEY=sk_live_your-stripe-key
STRIPE_WEBHOOK_SECRET=whsec_your-webhook-secret
STRIPE_STARTER_PRICE_ID=price_xxxxx
STRIPE_PRO_PRICE_ID=price_xxxxx
STRIPE_ENTERPRISE_PRICE_ID=price_xxxxx

# Logging
LOG_LEVEL=info
LOG_FORMAT=json
```

## Generating Secrets

### JWT Secrets

```bash
# Generate a secure random string
openssl rand -base64 32
```

### Encryption Key

```bash
# Generate exactly 32 characters
openssl rand -hex 16
```

## Environment-Specific Settings

### Development

```env
NODE_ENV=development
LOG_LEVEL=debug
LOG_FORMAT=pretty
```

### Production

```env
NODE_ENV=production
LOG_LEVEL=info
LOG_FORMAT=json
```

## Docker Environment

When using Docker Compose, environment variables can be set in `docker-compose.yml` or in a `.env` file at the project root.

```yaml
# docker-compose.yml
services:
  api:
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/nexus_ai
      - REDIS_URL=redis://redis:6379
```

## Validating Configuration

The application validates configuration on startup. Missing required variables will cause the application to fail with a descriptive error message.

```bash
# Test configuration
npm run dev
```

Check the console for any configuration errors.

## Next Steps

- [API Reference](API-Reference) - Learn the API endpoints
- [Deployment](Deployment) - Deploy to production
- [Security](Security) - Security best practices