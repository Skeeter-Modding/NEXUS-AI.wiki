# Installation Guide

This guide will help you get NEXUS-AI up and running on your local machine or server.

## Prerequisites

Before installing NEXUS-AI, ensure you have the following installed:

- **Node.js** >= 18.0.0
- **PostgreSQL** >= 14.0
- **Redis** >= 6.0
- **npm** or **yarn**
- **Git**

## Quick Start with Docker (Recommended)

The fastest way to get started is using Docker Compose:

```bash
# Clone the repository
git clone https://github.com/Skeeter-Modding/NEXUS-AI.git
cd NEXUS-AI

# Copy environment file
cp .env.example .env

# Edit .env with your configuration (see Configuration guide)
nano .env

# Start all services
docker-compose up -d

# Run database migrations
docker-compose exec api npm run db:migrate

# Seed initial data (optional)
docker-compose exec api npm run db:seed
```

The application will be available at:
- **API**: [http://localhost:3000](http://localhost:3000)
- **Frontend**: [http://localhost:5173](http://localhost:5173) (development) or served from API in production

## Manual Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Skeeter-Modding/NEXUS-AI.git
cd NEXUS-AI
```

### 2. Install Backend Dependencies

```bash
npm install
```

### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
cd ..
```

### 4. Configure Environment

Copy the example environment file and configure it:

```bash
cp .env.example .env
```

Edit `.env` with your settings. See [Configuration](Configuration) for details.

### 5. Set Up the Database

Ensure PostgreSQL is running, then:

```bash
# Generate Prisma client
npm run db:generate

# Run migrations
npm run db:migrate

# Seed initial data (optional)
npm run db:seed
```

### 6. Start Redis

Ensure Redis is running on your system:

```bash
# On Ubuntu/Debian
sudo systemctl start redis

# On macOS with Homebrew
brew services start redis

# Or use Docker
docker run -d -p 6379:6379 redis:alpine
```

### 7. Start the Development Server

```bash
# Start backend (runs on port 3000)
npm run dev

# In another terminal, start frontend (runs on port 5173)
cd frontend
npm run dev
```

## Verifying Installation

### Health Check

```bash
curl http://localhost:3000/health
```

Expected response:
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "timestamp": "2026-01-26T12:00:00.000Z",
    "version": "1.0.0",
    "environment": "development"
  }
}
```

### API Info

```bash
curl http://localhost:3000/
```

Expected response:
```json
{
  "success": true,
  "data": {
    "name": "Nexus AI Platform",
    "version": "1.0.0",
    "documentation": "http://localhost:3000/docs",
    "endpoints": {
      "auth": "/api/v1/auth",
      "ai": "/api/v1/ai",
      "organizations": "/api/v1/organizations",
      "projects": "/api/v1/projects",
      "apiKeys": "/api/v1/api-keys",
      "webhooks": "/api/v1/webhooks"
    }
  }
}
```

## Creating Your First Account

1. Open the frontend at [http://localhost:5173](http://localhost:5173)
2. Click "Register"
3. Fill in your details and organization name
4. You'll be logged in and redirected to the dashboard

## Next Steps

- [Configuration](Configuration) - Detailed configuration options
- [API Reference](API-Reference) - Learn the API endpoints
- [Deployment](Deployment) - Deploy to production

## Troubleshooting

### Port Already in Use

```bash
# Find process using port 3000
lsof -i :3000

# Kill the process
kill -9 <PID>
```

### Database Connection Failed

1. Ensure PostgreSQL is running
2. Check DATABASE_URL in .env
3. Verify database exists: `psql -l`

### Redis Connection Failed

1. Ensure Redis is running
2. Check REDIS_URL in .env
3. Test connection: `redis-cli ping`

See [Troubleshooting](Troubleshooting) for more soluti