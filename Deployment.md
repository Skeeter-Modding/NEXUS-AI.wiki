# Deployment Guide

This guide covers deploying NEXUS-AI to production environments.

## Deployment Options

| Method | Complexity | Best For |
|--------|------------|----------|
| Docker Compose | Low | Small-medium deployments |
| Kubernetes | High | Large-scale, enterprise |
| Manual | Medium | Custom environments |

---

## Docker Compose Deployment

### Prerequisites

- Docker Engine 20.10+
- Docker Compose 2.0+
- Domain name (optional but recommended)
- SSL certificate (for production)

### Step 1: Prepare the Server

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

### Step 2: Clone and Configure

```bash
# Clone repository
git clone https://github.com/Skeeter-Modding/NEXUS-AI.git
cd NEXUS-AI

# Create production environment file
cp .env.example .env.production
```

Edit `.env.production`:

```env
NODE_ENV=production
PORT=3000
APP_URL=https://api.yourdomain.com
FRONTEND_URL=https://yourdomain.com

DATABASE_URL=postgresql://nexus:STRONG_PASSWORD@db:5432/nexus_ai
REDIS_URL=redis://redis:6379

JWT_SECRET=generate-a-very-long-random-string-here
JWT_REFRESH_SECRET=another-very-long-random-string-here
ENCRYPTION_KEY=32-character-encryption-key!!!!

OPENAI_API_KEY=sk-your-key
ANTHROPIC_API_KEY=sk-ant-your-key

STRIPE_ENABLED=true
STRIPE_SECRET_KEY=sk_live_your-key
STRIPE_WEBHOOK_SECRET=whsec_your-secret
```

### Step 3: Configure Docker Compose

Update `docker-compose.yml` for production:

```yaml
version: '3.8'

services:
  api:
    build: .
    restart: always
    environment:
      - NODE_ENV=production
    env_file:
      - .env.production
    depends_on:
      - db
      - redis
    healthcheck:
      test: ["CMD", "node", "-e", "require('http').get('http://localhost:3000/health', (r) => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: postgres:15-alpine
    restart: always
    environment:
      POSTGRES_USER: nexus
      POSTGRES_PASSWORD: STRONG_PASSWORD
      POSTGRES_DB: nexus_ai
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    restart: always
    volumes:
      - redis_data:/data

  nginx:
    image: nginx:alpine
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/ssl:/etc/nginx/ssl
    depends_on:
      - api

volumes:
  postgres_data:
  redis_data:
```

### Step 4: SSL Certificates

Using Let's Encrypt with Certbot:

```bash
# Install certbot
sudo apt install certbot

# Generate certificate
sudo certbot certonly --standalone -d api.yourdomain.com

# Copy certificates
cp /etc/letsencrypt/live/api.yourdomain.com/fullchain.pem nginx/ssl/
cp /etc/letsencrypt/live/api.yourdomain.com/privkey.pem nginx/ssl/
```

### Step 5: Deploy

```bash
# Build and start
docker-compose -f docker-compose.yml up -d --build

# Run migrations
docker-compose exec api npm run db:migrate

# Check logs
docker-compose logs -f api
```

### Step 6: Set Up Auto-Renewal

```bash
# Add to crontab
0 0 1 * * certbot renew && docker-compose restart nginx
```

---

## Manual Deployment

### Step 1: Install Dependencies

```bash
# Node.js 18+
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Redis
sudo apt install -y redis-server

# Nginx
sudo apt install -y nginx
```

### Step 2: Configure PostgreSQL

```bash
sudo -u postgres psql

CREATE USER nexus WITH PASSWORD 'your_password';
CREATE DATABASE nexus_ai OWNER nexus;
GRANT ALL PRIVILEGES ON DATABASE nexus_ai TO nexus;
\q
```

### Step 3: Configure Redis

```bash
# Edit redis.conf
sudo nano /etc/redis/redis.conf

# Set password (optional)
requirepass your_redis_password

# Restart
sudo systemctl restart redis
```

### Step 4: Deploy Application

```bash
# Clone and install
git clone https://github.com/Skeeter-Modding/NEXUS-AI.git
cd NEXUS-AI
npm install

# Build
npm run build

# Configure environment
cp .env.example .env
nano .env

# Migrate database
npm run db:migrate
```

### Step 5: Set Up Process Manager

Using PM2:

```bash
# Install PM2
npm install -g pm2

# Start application
pm2 start dist/index.js --name nexus-api

# Save process list
pm2 save

# Enable startup on reboot
pm2 startup
```

### Step 6: Configure Nginx

```nginx
# /etc/nginx/sites-available/nexus
server {
    listen 80;
    server_name api.yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/api.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/nexus /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## Environment Variables for Production

| Variable | Production Value |
|----------|-----------------|
| NODE_ENV | production |
| LOG_LEVEL | info |
| LOG_FORMAT | json |

---

## Health Checks

### API Health

```bash
curl https://api.yourdomain.com/health
```

### Database

```bash
docker-compose exec db pg_isready -U nexus
```

### Redis

```bash
docker-compose exec redis redis-cli ping
```

---

## Backup Strategy

### Database Backup

```bash
# Create backup
docker-compose exec db pg_dump -U nexus nexus_ai > backup_$(date +%Y%m%d).sql

# Restore backup
docker-compose exec -T db psql -U nexus nexus_ai < backup_20260126.sql
```

### Automated Backups

```bash
# Add to crontab
0 2 * * * /path/to/backup-script.sh
```

---

## Monitoring

### Recommended Tools

- **Logs**: Grafana Loki, ELK Stack
- **Metrics**: Prometheus + Grafana
- **Uptime**: UptimeRobot, Pingdom

### Log Aggregation

```bash
# View logs
docker-compose logs -f --tail=100 api
```

---

## Scaling

### Horizontal Scaling with Docker

```yaml
services:
  api:
    deploy:
      replicas: 3
```

### Load Balancer Configuration

```nginx
upstream nexus_api {
    least_conn;
    server api_1:3000;
    server api_2:3000;
    server api_3:3000;
}
```

---

## Troubleshooting Deployment

### Container Won't Start

```bash
# Check logs
docker-compose logs api

# Check container status
docker-compose ps
```

### Database Connection Issues

```bash
# Test connection
docker-compose exec api node -e "const { PrismaClient } = require('@prisma/client'); const p = new PrismaClient(); p.\$connect().then(() => console.log('OK')).catch(console.error)"
```

### Permission Issues

```bash
# Fix file permissions
sudo chown -R $USER:$USER .
chmod -R 755 .
```