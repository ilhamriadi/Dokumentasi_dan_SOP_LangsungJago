# Docker Compose Documentation

## Overview

Proyek E-learning-v3 menggunakan Docker Compose untuk orchestration multi-service application dengan environment terpisah untuk development dan production.

## File Structure

```
Docker Compose Files:
├── _Backend/
│   ├── docker-compose.yml           # Development environment
│   └── docker-compose.prod.yml      # Production environment
└── _Frontend/
    └── docker-compose.yml          # Frontend services
```

## Services Architecture

### Core Services

#### 1. PostgreSQL Database
```yaml
postgres:
  image: postgres:16-alpine
  container_name: langsungjago_postgres{,_prod}
  restart: unless-stopped
```

**Configuration:**
- **Image:** `postgres:16-alpine`
- **Database:** `hackgrowth_db`
- **Port:** `35432:5432` (host:container)
- **Timezone:** `Asia/Jakarta`
- **Health Check:** PostgreSQL readiness check

**Volumes:**
- `postgres_data{,_prod}:/var/lib/postgresql/data` - Persistent data storage

**Environment Variables:**
```yaml
POSTGRES_DB: hackgrowth_db
POSTGRES_USER: postgres
POSTGRES_PASSWORD: postgres123
TZ: Asia/Jakarta
PGTZ: Asia/Jakarta
```

**Health Check:**
```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U postgres"]
  interval: 10s
  timeout: 5s
  retries: 5
```

#### 2. Redis Cache
```yaml
redis:
  image: redis:7-alpine
  container_name: langsungjago_redis{,_prod}
  restart: unless-stopped
```

**Configuration:**
- **Image:** `redis:7-alpine`
- **Port:** `36379:6379` (host:container)
- **Persistence:** Enabled

**Volumes:**
- `redis_data{,_prod}:/data` - Redis data persistence

#### 3. Mailpit (Email Testing)
```yaml
mailpit:
  image: axllent/mailpit:latest
  container_name: langsungjago_mailpit{,_prod}
  restart: unless-stopped
```

**Configuration:**
- **Image:** `axllent/mailpit:latest`
- **Web UI Port:** `8025:8025`
- **SMTP Port:** `1025:1025`
- **Purpose:** Email testing untuk development

**Environment Variables:**
```yaml
MP_SMTP_AUTH_ACCEPT_ANY: "true"
MP_SMTP_AUTH_ALLOW_INSECURE: "true"
MP_MAX_MESSAGES: "1000"
```

#### 4. Backend Application
```yaml
app:
  build:
    context: .
    dockerfile: Dockerfile
    target: development|production
  container_name: langsungjago-app{-dev,-prod}
```

**Configuration:**
- **Build Target:** `development` atau `production`
- **Port:** `3005:3005`
- **Debug Port:** `9229:9229` (development only)
- **Environment:** Berdasarkan target build

**Environment Files:**
- Development: `.env.development`
- Production: `.env.production`

**Volumes (Development):**
```yaml
volumes:
  - ./uploads:/app/uploads        # File uploads
  - .:/app                        # Live code mounting
  - /app/node_modules             # Prevent node_modules override
```

**Dependencies:**
```yaml
depends_on:
  postgres:
    condition: service_healthy
  redis:
    condition: service_started
  mailpit:
    condition: service_started
```

#### 5. Database Migrator
```yaml
migrator:
  build:
    context: .
    dockerfile: Dockerfile
    target: builder
  container_name: langsungjago-migrator{-prod}
```

**Purpose:**
- Run database migrations
- Execute database seeders
- One-time execution (`restart: "no"`)

**Command:**
```yaml
command: >
  sh -c "
    npx prisma migrate deploy &&
    npx prisma db seed
  "
```

#### 6. Frontend Application
```yaml
frontend:
  build:
    context: .
    dockerfile: Dockerfile
    target: development-dependencies-env
  container_name: langsungjago-frontend-dev
```

**Configuration:**
- **Port:** `${FRONTEND_PORT:-5173}:5173`
- **Environment:** Development mode
- **Hot Reload:** Enabled dengan volume mounting

**Environment Variables:**
```yaml
NODE_ENV: development
VITE_API_URL: ${VITE_API_URL:-http://langsungjago-app-dev:3000/api}
VITE_BASE_URL: ${VITE_BASE_URL:-http://langsungjago-app-dev:3000}
```

## Network Configuration

### External Network
```yaml
networks:
  langsungjago-network:
    external: true
```

**Purpose:**
- Inter-service communication
- Isolation dari host network
- Consistent naming across services

**Create Network:**
```bash
docker network create langsungjago-network
```

**Verify Network:**
```bash
docker network ls | grep langsungjago
docker network inspect langsungjago-network
```

## Volume Management

### Named Volumes
```yaml
volumes:
  postgres_data:        # Development database
  postgres_data_prod:   # Production database
  redis_data:          # Development Redis
  redis_data_prod:     # Production Redis
```

**Volume Properties:**
- **Persistent:** Data survive container restart
- **Isolated:** Separate untuk development & production
- **Location:** Managed oleh Docker daemon

## Environment Configuration

### Development Environment
```bash
# Backend Development
docker-compose up -d

# Frontend Development
cd _Frontend && docker-compose up -d
```

### Production Environment
```bash
# Production Deployment
docker-compose -f docker-compose.prod.yml up -d
```

## Service Dependencies

### Startup Order
1. **postgres** (dengan health check)
2. **redis**
3. **mailpit**
4. **app** (setelah dependencies ready)
5. **migrator** (one-time setelah postgres ready)
6. **frontend** (independent)

### Health Check Dependencies
```yaml
depends_on:
  postgres:
    condition: service_healthy  # Tunggu postgres ready
  redis:
    condition: service_started   # Tunggu redis start
  mailpit:
    condition: service_started   # Tunggu mailpit start
```

## Port Mapping

### Development Ports
| Service | Host Port | Container Port | Purpose |
|---------|-----------|----------------|---------|
| postgres | 35432 | 5432 | Database access |
| redis | 36379 | 6379 | Redis access |
| mailpit | 8025 | 8025 | Email web UI |
| mailpit | 1025 | 1025 | SMTP server |
| backend | 3005 | 3005 | API server |
| backend | 9229 | 9229 | Debug port |
| frontend | 5173 | 5173 | Dev server |

### Production Ports
| Service | Host Port | Container Port | Purpose |
|---------|-----------|----------------|---------|
| postgres | 35432 | 5432 | Database access |
| redis | 36379 | 6379 | Redis access |
| mailpit | 8025 | 8025 | Email testing |
| backend | 3005 | 3005 | API server |

## Management Commands

### Start Services
```bash
# Development
docker-compose up -d

# Production
docker-compose -f docker-compose.prod.yml up -d

# Specific services
docker-compose up -d postgres redis
```

### Stop Services
```bash
# Stop semua services
docker-compose down

# Stop dengan volume removal
docker-compose down -v

# Production
docker-compose -f docker-compose.prod.yml down
```

### View Logs
```bash
# Semua services
docker-compose logs -f

# Specific service
docker-compose logs -f app
docker-compose logs -f postgres

# Production logs
docker-compose -f docker-compose.prod.yml logs -f
```

### Scale Services
```bash
# Scale backend (jika diperlukan)
docker-compose up -d --scale app=2

# Frontend development hot reload
docker-compose up -d --force-recreate frontend
```

### Service Status
```bash
# Check semua services
docker-compose ps

# Detailed status
docker-compose ps --format table

# Production status
docker-compose -f docker-compose.prod.yml ps
```

## Environment Variables

### Backend Environment
```yaml
env_file:
  - .env.development    # Development
  - .env.production     # Production
```

### Frontend Environment
```yaml
environment:
  - NODE_ENV=development
  - VITE_API_URL=${VITE_API_URL:-http://langsungjago-app-dev:3000/api}
  - VITE_BASE_URL=${VITE_BASE_URL:-http://langsungjago-app-dev:3000}
```

## Development Workflow

### Initial Setup
```bash
# 1. Create network
docker network create langsungjago-network

# 2. Start backend services
cd _Backend
docker-compose up -d

# 3. Run migrations
docker-compose up migrator

# 4. Start frontend
cd ../_Frontend
docker-compose up -d
```

### Development Cycle
```bash
# Backend development dengan hot reload
cd _Backend
docker-compose up -d app

# Frontend development dengan hot reload
cd _Frontend
docker-compose up -d frontend

# Rebuild dengan code changes
docker-compose up -d --build app
docker-compose up -d --build frontend
```

### Database Operations
```bash
# Run migrations
docker-compose run --rm migrator

# Access database
docker exec -it langsungjago_postgres psql -U postgres -d hackgrowth_db

# Backup database
docker exec langsungjago_postgres pg_dump -U postgres hackgrowth_db > backup.sql

# Restore database
docker exec -i langsungjago_postgres psql -U postgres hackgrowth_db < backup.sql
```

## Production Deployment

### Pre-deployment Checklist
- [ ] Environment variables configured
- [ ] External network created
- [ ] SSL certificates installed
- [ ] Backup strategy in place
- [ ] Monitoring configured
- [ ] Security scanning completed

### Production Deployment Steps
```bash
# 1. Create production network
docker network create langsungjago-network

# 2. Deploy backend services
cd _Backend
docker-compose -f docker-compose.prod.yml up -d

# 3. Verify deployment
docker-compose -f docker-compose.prod.yml ps
docker-compose -f docker-compose.prod.yml logs

# 4. Deploy frontend (jika separate)
cd ../_Frontend
docker-compose -f docker-compose.prod.yml up -d
```

### Rolling Updates
```bash
# Update backend
docker-compose -f docker-compose.prod.yml pull
docker-compose -f docker-compose.prod.yml up -d --no-deps app

# Update database
docker-compose -f docker-compose.prod.yml up -d --no-deps migrator
```

## Troubleshooting

### Common Issues

#### Network Connection Errors
```bash
# Cek network
docker network ls
docker network inspect langsungjago-network

# Recreate network
docker network rm langsungjago-network
docker network create langsungjago-network
```

#### Database Connection Issues
```bash
# Cek postgres status
docker-compose logs postgres

# Manual restart
docker-compose restart postgres

# Verifikasi connectivity
docker-compose exec app ping postgres
```

#### Service Start Order Issues
```bash
# Force restart dengan proper dependencies
docker-compose down
docker-compose up -d postgres redis mailpit
# Tunggu health checks selesai
docker-compose up -d app
```

#### Port Conflicts
```bash
# Cek port usage
netstat -tulpn | grep :35432

# Change ports di docker-compose.yml
ports:
  - "35433:5432"  # Gunakan port berbeda
```

## Best Practices

### Development
1. **Use volumes** untuk persistent data
2. **Environment files** untuk configuration
3. **Health checks** untuk service reliability
4. **Proper service dependencies** untuk startup order
5. **Named volumes** untuk data isolation

### Production
1. **Separate compose files** untuk production
2. **Resource limits** untuk container stability
3. **Logging configuration** untuk monitoring
4. **Backup strategies** untuk data protection
5. **Security scanning** untuk vulnerability detection

### Security
1. **Non-root containers** dimana possible
2. **Read-only filesystems** untuk static content
3. **Network isolation** dengan proper firewall rules
4. **Secret management** dengan Docker secrets atau external vault
5. **Regular updates** untuk base images

### Performance
1. **Resource limits** untuk prevent resource exhaustion
2. **Proper health checks** untuk automatic recovery
3. **Efficient volume mounts** untuk I/O performance
4. **Connection pooling** untuk database efficiency
5. **Caching strategies** dengan Redis

## Monitoring Integration

### Health Check Endpoints
```yaml
# Application health check
curl http://localhost:3005/health

# Database health check
docker exec langsungjago_postgres pg_isready -U postgres

# Redis health check
docker exec langsungjago_redis redis-cli ping
```

### Log Management
```bash
# Forward logs ke centralized logging
docker-compose logs -f --tail=100

# Log rotation configuration
logging:
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"
```