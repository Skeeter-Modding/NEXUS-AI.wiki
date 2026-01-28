# Troubleshooting Guide

This guide covers common issues and their solutions when running NEXUS-AI.

## Installation Issues

### Node.js Version Errors

**Problem**: Build fails with syntax errors or missing features.

**Solution**: Ensure you're using Node.js 18 or higher:
```bash
node --version  # Should be v18.0.0 or higher

# Using nvm to install correct version
nvm install 18
nvm use 18
```

### npm Install Failures

**Problem**: `npm install` fails with permission errors or network issues.

**Solutions**:

1. **Permission errors**:
   ```bash
   # Fix npm permissions (Linux/Mac)
   sudo chown -R $(whoami) ~/.npm

   # Or use npm with sudo (not recommended)
   sudo npm install
   ```

2. **Network issues**:
   ```bash
   # Check npm registry
   npm config get registry

   # Reset to default registry
   npm config set registry https://registry.npmjs.org/

   # Clear npm cache
   npm cache clean --force
   ```

3. **Package lock conflicts**:
   ```bash
   # Remove lock file and node_modules
   rm -rf node_modules package-lock.json
   npm install
   ```

### Prisma Generate Errors

**Problem**: `prisma generate` fails or types are missing.

**Solution**:
```bash
# Regenerate Prisma client
npx prisma generate

# If schema changed, run migration first
npx prisma migrate dev --name init
npx prisma generate
```

## Database Issues

### Connection Refused

**Problem**: `Error: connect ECONNREFUSED 127.0.0.1:5432`

**Solutions**:

1. **Check if PostgreSQL is running**:
   ```bash
   # Linux
   sudo systemctl status postgresql
   sudo systemctl start postgresql

   # Docker
   docker ps | grep postgres
   docker-compose up -d postgres
   ```

2. **Verify DATABASE_URL**:
   ```bash
   # Check your .env file
   DATABASE_URL="postgresql://user:password@localhost:5432/nexus_ai"

   # For Docker, use container name
   DATABASE_URL="postgresql://user:password@postgres:5432/nexus_ai"
   ```

### Authentication Failed

**Problem**: `error: password authentication failed for user`

**Solutions**:

1. **Verify credentials**:
   ```bash
   # Test connection with psql
   psql -U nexus_user -d nexus_ai -h localhost
   ```

2. **Check pg_hba.conf** (PostgreSQL auth config):
   ```
   # /etc/postgresql/14/main/pg_hba.conf
   local   all   all   md5
   host    all   all   127.0.0.1/32   md5
   ```

3. **Reset password**:
   ```sql
   -- As postgres superuser
   ALTER USER nexus_user WITH PASSWORD 'new_password';
   ```

### Migration Failures

**Problem**: `prisma migrate dev` fails with errors.

**Solutions**:

1. **Reset database** (development only):
   ```bash
   npx prisma migrate reset
   ```

2. **Manual fix**:
   ```bash
   # Check migration status
   npx prisma migrate status

   # Mark migration as applied (if already applied manually)
   npx prisma migrate resolve --applied "migration_name"
   ```

3. **Schema conflicts**:
   ```bash
   # Create a new migration to fix the schema
   npx prisma migrate dev --name fix_schema
   ```

## Redis Issues

### Connection Refused

**Problem**: `Error: connect ECONNREFUSED 127.0.0.1:6379`

**Solutions**:

1. **Check if Redis is running**:
   ```bash
   # Linux
   sudo systemctl status redis
   sudo systemctl start redis

   # Docker
   docker-compose up -d redis
   ```

2. **Verify REDIS_URL**:
   ```bash
   REDIS_URL="redis://localhost:6379"

   # With password
   REDIS_URL="redis://:password@localhost:6379"

   # Docker container
   REDIS_URL="redis://redis:6379"
   ```

### Authentication Required

**Problem**: `NOAUTH Authentication required`

**Solution**: Add password to REDIS_URL:
```bash
REDIS_URL="redis://:your_redis_password@localhost:6379"
```

### Memory Issues

**Problem**: `OOM command not allowed when used memory > 'maxmemory'`

**Solution**: Configure Redis memory policy:
```bash
# redis.conf
maxmemory 256mb
maxmemory-policy allkeys-lru
```

## API Issues

### 401 Unauthorized

**Problem**: All API requests return 401.

**Solutions**:

1. **Check token expiration**:
   - Access tokens expire after 15 minutes
   - Refresh the token using `/api/v1/auth/refresh`

2. **Verify token format**:
   ```bash
   # Authorization header should be:
   Authorization: Bearer <your_jwt_token>
   ```

3. **Check JWT_SECRET**:
   - Ensure JWT_SECRET is the same across restarts
   - Tokens signed with different secrets will fail

### 403 Forbidden

**Problem**: Authenticated but getting 403 errors.

**Solutions**:

1. **Check user role**:
   - Some endpoints require ADMIN or OWNER role
   - Check your role in the response from `/api/v1/auth/me`

2. **Check organization membership**:
   - Ensure you're accessing resources in your organization

3. **Check API key scopes**:
   - If using API key, verify it has required scopes

### 429 Too Many Requests

**Problem**: Getting rate limited.

**Solutions**:

1. **Wait and retry**:
   - Check `Retry-After` header for wait time
   - Implement exponential backoff

2. **Upgrade plan**:
   - Higher plans have higher rate limits
   - Contact support for custom limits

3. **Check for loops**:
   - Ensure your code isn't making excessive requests
   - Cache responses where appropriate

### 500 Internal Server Error

**Problem**: Server returning 500 errors.

**Solutions**:

1. **Check logs**:
   ```bash
   # Docker logs
   docker-compose logs -f api

   # Local development
   # Check console output or logs directory
   ```

2. **Verify environment variables**:
   - Ensure all required variables are set
   - Check for typos in values

3. **Check database connectivity**:
   ```bash
   npx prisma db pull  # Should succeed if connected
   ```

## AI Provider Issues

### OpenAI API Errors

**Problem**: `OpenAI API error: 401 Invalid API key`

**Solution**:
1. Verify your OpenAI API key is valid
2. Check OPENAI_API_KEY in .env file
3. Ensure key starts with `sk-`

**Problem**: `OpenAI API error: 429 Rate limit exceeded`

**Solution**:
1. Implement retry with exponential backoff
2. Check your OpenAI usage limits
3. Consider upgrading your OpenAI plan

### Anthropic API Errors

**Problem**: `Anthropic API error: 401 Invalid API key`

**Solution**:
1. Verify your Anthropic API key
2. Check ANTHROPIC_API_KEY in .env file
3. Ensure key starts with `sk-ant-`

### Model Not Found

**Problem**: `Model 'gpt-4' not found`

**Solution**:
1. Verify you have access to the model
2. Some models require waitlist approval
3. Check available models in your provider dashboard

## Docker Issues

### Container Won't Start

**Problem**: Container exits immediately after starting.

**Solutions**:

1. **Check logs**:
   ```bash
   docker-compose logs api
   ```

2. **Verify environment file**:
   ```bash
   # Ensure .env file exists and is readable
   cat .env

   # Docker Compose should reference it
   docker-compose config
   ```

3. **Check port conflicts**:
   ```bash
   # See what's using port 3000
   lsof -i :3000

   # Kill conflicting process or change port
   ```

### Database Connection from Container

**Problem**: Container can't connect to database on host.

**Solutions**:

1. **Use correct hostname**:
   ```bash
   # Instead of localhost, use:
   # - host.docker.internal (Mac/Windows)
   # - 172.17.0.1 (Linux default bridge)
   # - Container name if in same network
   ```

2. **Check Docker network**:
   ```bash
   # List networks
   docker network ls

   # Inspect network
   docker network inspect nexus-ai_default
   ```

### Volume Permission Issues

**Problem**: `Permission denied` when writing to volumes.

**Solutions**:

1. **Fix ownership**:
   ```bash
   # Change ownership of volume directory
   sudo chown -R 1000:1000 ./data
   ```

2. **Use named volumes**:
   ```yaml
   volumes:
     postgres_data:
     redis_data:
   ```

### Out of Disk Space

**Problem**: Docker operations fail with no space errors.

**Solution**:
```bash
# Clean up Docker resources
docker system prune -a --volumes

# Check disk space
df -h
```

## Frontend Issues

### Build Failures

**Problem**: `npm run build` fails in frontend.

**Solutions**:

1. **TypeScript errors**:
   ```bash
   # Check for type errors
   cd frontend
   npx tsc --noEmit
   ```

2. **Missing dependencies**:
   ```bash
   cd frontend
   rm -rf node_modules
   npm install
   ```

### API Connection Issues

**Problem**: Frontend can't connect to API.

**Solutions**:

1. **Check VITE_API_URL**:
   ```bash
   # frontend/.env
   VITE_API_URL=http://localhost:3000/api/v1
   ```

2. **CORS issues**:
   - Check browser console for CORS errors
   - Verify CORS_ORIGINS in backend .env

3. **Proxy configuration**:
   ```typescript
   // vite.config.ts
   export default defineConfig({
     server: {
       proxy: {
         '/api': 'http://localhost:3000'
       }
     }
   });
   ```

### Blank Page / White Screen

**Problem**: Frontend shows blank page.

**Solutions**:

1. **Check browser console**:
   - Open DevTools (F12)
   - Look for JavaScript errors

2. **Clear cache**:
   ```bash
   # Hard refresh
   Ctrl+Shift+R (Windows/Linux)
   Cmd+Shift+R (Mac)
   ```

3. **Check build output**:
   ```bash
   cd frontend
   npm run build
   # Check for errors in output
   ```

## Performance Issues

### Slow API Responses

**Solutions**:

1. **Check database queries**:
   ```bash
   # Enable Prisma query logging
   # In schema.prisma
   generator client {
     provider = "prisma-client-js"
     previewFeatures = ["metrics"]
   }
   ```

2. **Add database indexes**:
   - Check slow queries and add indexes
   - Use `EXPLAIN ANALYZE` in PostgreSQL

3. **Enable caching**:
   - Verify Redis is connected
   - Check cache hit rates

### High Memory Usage

**Solutions**:

1. **Check for memory leaks**:
   ```bash
   # Monitor Node.js memory
   node --inspect src/index.ts
   ```

2. **Limit connections**:

   Connection pooling in Prisma is configured via the `DATABASE_URL` query parameters, not in the schema file. Add pool configuration to your connection string:

   ```bash
   # In .env - add connection pool parameters to DATABASE_URL
   DATABASE_URL="postgresql://user:password@localhost:5432/nexus_ai?connection_limit=10&pool_timeout=10"
   ```

   For high-traffic deployments, consider using an external connection pooler like PgBouncer:

   ```bash
   # Connect through PgBouncer instead of directly to PostgreSQL
   DATABASE_URL="postgresql://user:password@pgbouncer:6432/nexus_ai?pgbouncer=true"
   ```

3. **Docker memory limits**:
   ```yaml
   services:
     api:
       deploy:
         resources:
           limits:
             memory: 512M
   ```

## Getting Help

If you can't resolve an issue:

1. **Check existing issues**: Search GitHub Issues for similar problems
2. **Gather information**:
   - Error messages and stack traces
   - Environment details (OS, Node version, Docker version)
   - Steps to reproduce
3. **Open an issue**: Create a detailed GitHub issue with gathered information
4. **Community support**: Join our Discord/Slack for community help discord.gg/triplethreat

## Diagnostic Commands

Quick commands to gather diagnostic information:

```bash
# System info
uname -a
node --version
npm --version
docker --version
docker-compose --version

# Check services
docker-compose ps
docker-compose logs --tail=50

# Database connectivity
npx prisma db pull

# Redis connectivity
redis-cli ping

# API health
curl http://localhost:3000/api/v1/health

# View environment (be careful with secrets)
cat .env | grep -v PASSWORD | grep -v SECRET | grep -v KEY
```