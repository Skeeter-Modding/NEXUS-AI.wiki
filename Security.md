# Security Guide

NEXUS-AI is built with security as a core principle. This guide covers the security features and best practices.

## Security Features

### Authentication

#### JWT Tokens

- **Access Tokens**: Short-lived (15 minutes default)
- **Refresh Tokens**: Long-lived (7 days default)
- **Secure Storage**: Refresh tokens hashed in database
- **Rotation**: New refresh token issued on each use

#### Password Security

- **Hashing**: bcrypt with configurable rounds (default: 12)
- **Requirements**: Minimum 8 characters
- **Lockout**: Account locked after 5 failed attempts
  - **Duration**: 15 minutes (configurable via `LOCKOUT_DURATION_MINUTES`)
  - **Graduated Policy**: Lockout duration doubles after successive lockouts (15min → 30min → 60min)
  - **Counter Reset**: Failed attempt counter resets after a successful login
  - **Recovery Options**:
    - Automatic expiry after lockout duration
    - Admin unlock via admin console
    - Email verification link (if `UNLOCK_VIA_EMAIL=true`)
  - **Configuration**: Set `MAX_LOGIN_ATTEMPTS`, `LOCKOUT_DURATION_MINUTES`, `UNLOCK_VIA_EMAIL` in environment

#### API Key Security

- **Hashing**: SHA-256, only prefix stored for display
- **Scopes**: Granular permission system
- **Expiration**: Configurable expiry dates
- **IP Restrictions**: Optional IP allowlist

### Data Protection

#### Encryption at Rest

- **Algorithm**: AES-256-GCM
- **Protected Data**: API keys, sensitive settings
- **Key Management**: Environment-based key storage

#### Encryption in Transit

- **TLS 1.2+**: All connections encrypted
- **HSTS**: Strict transport security enabled
- **Certificate Pinning**: Recommended for mobile clients

### Input Validation

#### XSS Prevention

```typescript
// All user input is sanitized
sanitizationService.sanitizeString(input);
sanitizationService.sanitizeJSON(body);
```

#### SQL Injection Prevention

- **ORM**: Prisma with parameterized queries
- **Validation**: Zod schema validation on all inputs
- **Safe OrderBy**: Whitelisted sort fields only

#### Content Moderation

- **Harmful Content Detection**: Pattern-based detection
- **PII Masking**: Automatic detection and masking
- **Configurable Policies**: Per-organization settings

### Rate Limiting

#### Distributed Rate Limiting

- **Backend**: Redis-based sliding window
- **Failover**: Falls back to local limiting (fail-closed)
- **Per-Tier Limits**: Different limits per plan

| Tier | Requests/Minute |
|------|-----------------|
| Free | 10 |
| Starter | 60 |
| Professional | 300 |
| Enterprise | 1000 |

### Audit Logging

All security-relevant events are logged:

- Authentication attempts
- Permission changes
- API key operations
- Data modifications
- Admin actions

## Security Headers

NEXUS-AI sets the following security headers:

```
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self'
Referrer-Policy: strict-origin-when-cross-origin
```

## Best Practices

### Environment Variables

```bash
# NEVER commit secrets to git
# Use environment variables for all sensitive data

# Generate strong secrets
openssl rand -base64 32  # For JWT secrets
openssl rand -hex 32     # For AES-256 encryption key (32 bytes = 256 bits)
```

### API Key Management

1. **Rotate regularly**: Create new keys periodically
2. **Least privilege**: Grant minimum required permissions
3. **Monitor usage**: Review API key activity
4. **Immediate revocation**: Revoke compromised keys immediately

### Database Security

1. **Strong passwords**: Use generated passwords
2. **Network isolation**: Database not exposed publicly
3. **Regular backups**: Encrypted backup storage
4. **Connection limits**: Configure pool limits

### Docker Security

```yaml
# docker-compose.yml security settings
services:
  api:
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
```

## Vulnerability Management

### Dependency Updates

```bash
# Check for vulnerabilities
npm audit

# Fix vulnerabilities
npm audit fix
```

### Security Scanning

Recommended tools:
- **SAST**: SonarQube, CodeQL
- **DAST**: OWASP ZAP
- **Dependency Scanning**: Snyk, Dependabot

## Incident Response

### If You Suspect a Breach

1. **Rotate all secrets immediately**
   ```bash
   # Generate new JWT secrets
   # Generate new encryption key
   # Revoke all API keys
   ```

2. **Review audit logs**
   ```sql
   SELECT * FROM "AuditLog"
   WHERE "createdAt" > NOW() - INTERVAL '24 hours'
   ORDER BY "createdAt" DESC;
   ```

3. **Invalidate all sessions**
   ```sql
   DELETE FROM "Session";
   ```

4. **Notify affected users**

### Security Contact

Report security vulnerabilities to: **[To be configured - update this placeholder with your security contact email]**

## Compliance Considerations

### GDPR

- **Data Minimization**: Only collect necessary data
- **Right to Erasure**: Delete user data on request
- **Data Export**: Provide data export functionality
- **Audit Logs**: Track data access

### SOC 2

- **Access Controls**: Role-based permissions
- **Encryption**: Data encrypted at rest and in transit
- **Monitoring**: Activity logging and alerting
- **Incident Response**: Documented procedures

## Security Checklist

### Deployment

- [ ] TLS certificates configured
- [ ] Strong passwords for all services
- [ ] Environment variables secured
- [ ] Database not publicly accessible
- [ ] Redis password configured
- [ ] Firewall rules configured
- [ ] Rate limiting enabled
- [ ] Audit logging enabled

### Ongoing

- [ ] Dependencies updated regularly
- [ ] Security patches applied promptly
- [ ] API keys rotated quarterly
- [ ] Access reviews conducted
- [ ] Backup integrity verified
- [ ] Logs monitored for anomalies

## Security Configuration Reference

### JWT Configuration

```env
JWT_SECRET=<min 32 chars>
JWT_REFRESH_SECRET=<min 32 chars>
JWT_EXPIRES_IN=15m          # Short-lived
JWT_REFRESH_EXPIRES_IN=7d   # Longer, but reasonable
```

### Rate Limiting

```env
RATE_LIMIT_WINDOW_MS=60000  # 1 minute
RATE_LIMIT_MAX_REQUESTS=100 # Per window
```

### CORS

```env
CORS_ORIGINS=https://yourdomain.com  # Be specific
```

## Reporting Security Issues

If you discover a security vulnerability, please report it responsibly:

1. **Do not** open a public GitHub issue
2. Email security details to the maintainers
3. Allow reasonable time for a fix before disclosure

We appreciate responsible disclosure and will acknowledge security r