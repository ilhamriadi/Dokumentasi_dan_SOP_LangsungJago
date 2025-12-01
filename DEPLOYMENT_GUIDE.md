# Panduan Deployment Lengkap

## Overview

Panduan ini mencakup proses deployment lengkap untuk aplikasi E-learning-v3 dari development environment hingga production environment dengan Docker containerization.

## Deployment Architecture

### Environment Structure
```
Development → Staging → Production
     ↓            ↓           ↓
 Local Docker  Test Server  Production VPS
   (Testing)    (UAT)      (Live)
```

### Infrastructure Components
- **Application:** NestJS Backend + React Frontend
- **Database:** PostgreSQL 16
- **Cache:** Redis 7
- **Email:** Mailpit (Dev) / SMTP (Prod)
- **Reverse Proxy:** Nginx (Production)
- **SSL:** Let's Encrypt (Production)
- **Monitoring:** Docker logs + Health checks

## Pre-Deployment Checklist

### Infrastructure Requirements

#### Server Specifications (Production)
- **CPU:** Minimum 2 cores (recommended 4 cores)
- **RAM:** Minimum 4GB (recommended 8GB)
- **Storage:** Minimum 50GB SSD (recommended 100GB)
- **Network:** Stable internet connection
- **OS:** Ubuntu 20.04+ / CentOS 8+ / Debian 11+

#### Software Prerequisites
```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Install Git
sudo apt install git -y

# Install Nginx (production)
sudo apt install nginx -y

# Install Certbot (SSL)
sudo apt install certbot python3-certbot-nginx -y
```

### Security Configuration
```bash
# Create deploy user
sudo adduser deploy
sudo usermod -aG sudo deploy
sudo usermod -aG docker deploy

# SSH Configuration
sudo nano /etc/ssh/sshd_config
# Edit:
# PasswordAuthentication no
# PermitRootLogin no
# PubkeyAuthentication yes
# Port 2222 (recommended)

sudo systemctl restart ssh
```

## Deployment Steps

### Phase 1: Environment Setup

#### 1. Clone Repository
```bash
# Switch ke deploy user
su - deploy

# Clone repository
git clone https://github.com/your-username/E-learning-v3.git
cd E-learning-v3

# Verify structure
ls -la
```

#### 2. Configure Environment Variables
```bash
# Backend Configuration
cd _Backend
cp .env.example .env

# Edit dengan production values
nano .env

# Verify required variables:
# - DATABASE_URL
# - JWT_SECRET (minimum 32 chars)
# - SMTP_HOST, SMTP_USER, SMTP_PASSWORD
# - MIDTRANS_SERVER_KEY, MIDTRANS_CLIENT_KEY
# - GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET
```

#### 3. Create Docker Network
```bash
# Create external network
docker network create langsungjago-network

# Verify network
docker network ls | grep langsungjago
```

#### 4. SSL Certificate Setup (Production)
```bash
# Domain configuration
sudo nano /etc/nginx/sites-available/langsungjago.com

# Nginx configuration
server {
    listen 80;
    server_name langsungjago.com www.langsungjago.com;

    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    location / {
        return 301 https://$server_name$request_uri;
    }
}

# Enable site
sudo ln -s /etc/nginx/sites-available/langsungjago.com /etc/nginx/sites-enabled/

# Obtain SSL certificate
sudo certbot --nginx -d langsungjago.com -d www.langsungjago.com

# Test auto-renewal
sudo certbot renew --dry-run
```

### Phase 2: Database Setup

#### 1. Start Database Services
```bash
# Start PostgreSQL and Redis
docker-compose -f docker-compose.prod.yml up -d postgres redis

# Wait for services to be ready
sleep 30

# Verify database connection
docker-compose -f docker-compose.prod.yml exec postgres pg_isready -U postgres

# Verify Redis connection
docker-compose -f docker-compose.prod.yml exec redis redis-cli ping
```

#### 2. Database Migration
```bash
# Run database migrations
docker-compose -f docker-compose.prod.yml up migrator

# Verify migration completion
docker-compose -f docker-compose.prod.yml logs migrator

# Manual verification (optional)
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "\dt"
```

#### 3. Database Seeding (Development/Staging)
```bash
# Run database seeders
docker-compose -f docker-compose.prod.yml run --rm migrator npx prisma db seed

# Verify seeded data
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "SELECT COUNT(*) FROM users;"
```

### Phase 3: Application Deployment

#### 1. Build Application Images
```bash
# Pull latest code
git pull origin main

# Build production images
docker-compose -f docker-compose.prod.yml build

# Verify images
docker images | grep langsungjago
```

#### 2. Deploy Application Services
```bash
# Deploy backend application
docker-compose -f docker-compose.prod.yml up -d app

# Wait for application startup
sleep 30

# Verify application health
curl -f http://localhost:3005/health || echo "Health check failed"

# Check application logs
docker-compose -f docker-compose.prod.yml logs -f app
```

#### 3. Deploy Frontend (Separate)
```bash
# Navigate to frontend directory
cd ../_Frontend

# Configure frontend environment
cp .env.production .env
nano .env

# Build and deploy frontend
docker-compose -f docker-compose.prod.yml up -d frontend

# Verify frontend deployment
curl -f http://localhost:3000 || echo "Frontend check failed"
```

### Phase 4: Reverse Proxy Configuration

#### 1. Nginx Production Configuration
```bash
sudo nano /etc/nginx/sites-available/langsungjago-production
```

```nginx
# Production Nginx Configuration
server {
    listen 443 ssl http2;
    server_name langsungjago.com www.langsungjago.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/langsungjago.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/langsungjago.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;

    # Frontend Application
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # Backend API
    location /api/ {
        proxy_pass http://localhost:3005;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # Static Files (Uploads)
    location /uploads/ {
        proxy_pass http://localhost:3005;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Health Check
    location /health {
        proxy_pass http://localhost:3005/health;
        access_log off;
    }
}

# HTTP Redirect to HTTPS
server {
    listen 80;
    server_name langsungjago.com www.langsungjago.com;
    return 301 https://$server_name$request_uri;
}
```

#### 2. Enable Nginx Configuration
```bash
# Remove default site
sudo rm /etc/nginx/sites-enabled/default

# Enable production site
sudo ln -s /etc/nginx/sites-available/langsungjago-production /etc/nginx/sites-enabled/

# Test Nginx configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx

# Enable Nginx on boot
sudo systemctl enable nginx
```

### Phase 5: Final Verification

#### 1. Service Health Checks
```bash
# Check all services status
docker-compose -f docker-compose.prod.yml ps

# Check application logs
docker-compose -f docker-compose.prod.yml logs -f

# Database connectivity
docker-compose -f docker-compose.prod.yml exec app npm run db:test:connection

# Redis connectivity
docker-compose -f docker-compose.prod.yml exec app npm run redis:test:connection

# HTTP Health Check
curl -I https://langsungjago.com/health

# Frontend accessibility
curl -I https://langsungjago.com
```

#### 2. Functional Testing
```bash
# Test API endpoints
curl -X POST https://langsungjago.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"testpassword"}'

# Test file upload endpoint
curl -X POST https://langsungjago.com/api/upload \
  -F "file=@test-image.jpg" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Test email configuration
curl -X POST https://langsungjago.com/api/test/email
```

## Automated Deployment (CI/CD)

### GitHub Actions Workflow

#### `.github/workflows/deploy.yml`
```yaml
name: Deploy to Production

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '20'
        cache: 'npm'

    - name: Install dependencies
      run: |
        cd _Backend && npm ci
        cd ../_Frontend && npm ci

    - name: Run tests
      run: |
        cd _Backend && npm test
        cd ../_Frontend && npm test

    - name: Build applications
      run: |
        cd _Backend && npm run build
        cd ../_Frontend && npm run build

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
    - uses: actions/checkout@v3

    - name: Deploy to production server
      uses: appleboy/ssh-action@v0.1.4
      with:
        host: ${{ secrets.HOST }}
        username: ${{ secrets.USERNAME }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          cd ~/E-learning-v3
          git pull origin main
          docker-compose -f docker-compose.prod.yml pull
          docker-compose -f docker-compose.prod.yml up -d --no-deps app
          docker system prune -f
```

### Deployment Script

#### `deploy.sh`
```bash
#!/bin/bash

set -e

echo "🚀 Starting deployment..."

# Configuration
APP_DIR="/home/deploy/E-learning-v3"
BACKUP_DIR="/home/deploy/backups"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# Create backup directory
mkdir -p $BACKUP_DIR

# Navigate to app directory
cd $APP_DIR

# Database backup
echo "📦 Creating database backup..."
docker-compose -f docker-compose.prod.yml exec postgres pg_dump -U postgres hackgrowth_db > $BACKUP_DIR/db_backup_$TIMESTAMP.sql

# Pull latest code
echo "📥 Pulling latest code..."
git pull origin main

# Backup current images
echo "🏷️ Tagging current images..."
docker tag langsungjago-app-prod:latest langsungjago-app-prod:backup_$TIMESTAMP

# Build new images
echo "🔨 Building new images..."
docker-compose -f docker-compose.prod.yml build

# Deploy new version
echo "🚢 Deploying new version..."
docker-compose -f docker-compose.prod.yml up -d --no-deps app

# Health check
echo "🏥 Running health checks..."
sleep 30
if curl -f http://localhost:3005/health; then
    echo "✅ Deployment successful!"

    # Cleanup old images
    echo "🧹 Cleaning up old images..."
    docker image prune -f

    # Cleanup old backups (keep last 5)
    cd $BACKUP_DIR
    ls -t db_backup_*.sql | tail -n +6 | xargs -r rm

else
    echo "❌ Health check failed! Rolling back..."

    # Rollback
    docker-compose -f docker-compose.prod.yml up -d --no-deps app langsungjago-app-prod:backup_$TIMESTAMP

    # Restore database if needed
    if [ "$1" = "--restore-db" ]; then
        echo "💾 Restoring database..."
        docker-compose -f docker-compose.prod.yml exec -T postgres psql -U postgres hackgrowth_db < $BACKUP_DIR/db_backup_$TIMESTAMP.sql
    fi

    exit 1
fi

echo "🎉 Deployment completed successfully!"
```

## Rollback Procedures

### Quick Rollback
```bash
# List previous image tags
docker images | grep langsungjago-app-prod

# Rollback to previous version
docker-compose -f docker-compose.prod.yml up -d --no-deps app langsungjago-app-prod:backup_TIMESTAMP

# Verify rollback
curl -f http://localhost:3005/health
```

### Full Rollback with Database
```bash
# Stop current services
docker-compose -f docker-compose.prod.yml down

# Restore database
docker-compose -f docker-compose.prod.yml up -d postgres
sleep 10
docker-compose -f docker-compose.prod.yml exec -T postgres psql -U postgres hackgrowth_db < /home/deploy/backups/db_backup_TIMESTAMP.sql

# Start with previous image
docker-compose -f docker-compose.prod.yml up -d app langsungjago-app-prod:backup_TIMESTAMP

# Verify services
docker-compose -f docker-compose.prod.yml ps
```

## Monitoring & Maintenance

### Health Monitoring Script
```bash
#!/bin/bash
# monitor.sh

SERVICES=("postgres" "redis" "mailpit" "app")
WEB_URL="https://langsungjago.com"
HEALTH_ENDPOINT="https://langsungjago.com/health"

echo "🔍 System Health Check - $(date)"

# Check Docker services
for service in "${SERVICES[@]}"; do
    if docker-compose -f docker-compose.prod.yml ps $service | grep -q "Up"; then
        echo "✅ $service: Running"
    else
        echo "❌ $service: Down"
        # Send alert notification
        curl -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendMessage" \
          -d "chat_id=$TELEGRAM_CHAT_ID" \
          -d "text=🚨 Service $service is down on production!"
    fi
done

# Check web accessibility
if curl -f -s $WEB_URL > /dev/null; then
    echo "✅ Website: Accessible"
else
    echo "❌ Website: Not accessible"
fi

# Check API health
if curl -f -s $HEALTH_ENDPOINT > /dev/null; then
    echo "✅ API Health: OK"
else
    echo "❌ API Health: Failed"
fi

# Check disk space
DISK_USAGE=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -gt 80 ]; then
    echo "⚠️ Disk Usage: ${DISK_USAGE}% (High)"
else
    echo "✅ Disk Usage: ${DISK_USAGE}%"
fi
```

### Log Rotation Setup
```bash
# Configure Docker log rotation
sudo nano /etc/docker/daemon.json
```

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

```bash
# Restart Docker with new configuration
sudo systemctl restart docker

# Setup logrotate untuk application logs
sudo nano /etc/logrotate.d/langsungjago
```

```
/home/deploy/E-learning-v3/logs/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 644 deploy deploy
}
```

## Security Checklist

### Production Security
- [ ] SSL certificates configured and auto-renewing
- [ ] Firewall rules configured (ufw)
- [ ] SSH key-based authentication only
- [ ] Regular security updates
- [ ] Docker security scanning
- [ ] Environment variables secured
- [ ] Database connections encrypted
- [ ] API rate limiting configured
- [ ] File upload restrictions enforced
- [ ] Regular backup testing

### Network Security
```bash
# Configure UFW firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# Check firewall status
sudo ufw status
```

## Performance Optimization

### Production Optimizations
```yaml
# docker-compose.prod.yml optimizations
services:
  app:
    deploy:
      resources:
        limits:
          memory: 2G
          cpus: '1.0'
        reservations:
          memory: 1G
          cpus: '0.5'
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3005/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

### Caching Strategy
```bash
# Redis optimization
redis-cli CONFIG SET maxmemory 256mb
redis-cli CONFIG SET maxmemory-policy allkeys-lru

# Nginx caching
sudo nano /etc/nginx/nginx.conf
# Add:
# proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=app_cache:10m max_size=1g inactive=60m;
```

## Troubleshooting

### Common Deployment Issues

#### Application Won't Start
```bash
# Check logs
docker-compose -f docker-compose.prod.yml logs app

# Check environment variables
docker-compose -f docker-compose.prod.yml exec app env | grep -E "(DATABASE|JWT|REDIS)"

# Check port conflicts
sudo netstat -tulpn | grep :3005
```

#### Database Connection Issues
```bash
# Test database connectivity
docker-compose -f docker-compose.prod.yml exec postgres pg_isready -U postgres

# Check network connectivity
docker-compose -f docker-compose.prod.yml exec app ping postgres

# Verify database credentials
docker-compose -f docker-compose.prod.yml exec app npx prisma db pull
```

#### SSL Certificate Issues
```bash
# Check certificate status
sudo certbot certificates

# Force renewal
sudo certbot renew --force-renewal

# Test SSL configuration
openssl s_client -connect langsungjago.com:443
```

## Emergency Procedures

### Complete Service Recovery
```bash
#!/bin/bash
# emergency-recovery.sh

echo "🚨 Emergency Recovery Procedure"

# Stop all services
docker-compose -f docker-compose.prod.yml down

# Restore from latest backup
LATEST_BACKUP=$(ls -t /home/deploy/backups/db_backup_*.sql | head -1)
echo "Restoring from: $LATEST_BACKUP"

# Start database only
docker-compose -f docker-compose.prod.yml up -d postgres
sleep 20

# Restore database
docker-compose -f docker-compose.prod.yml exec -T postgres psql -U postgres hackgrowth_db < $LATEST_BACKUP

# Start all services
docker-compose -f docker-compose.prod.yml up -d

# Verify recovery
sleep 30
if curl -f http://localhost:3005/health; then
    echo "✅ Emergency recovery successful!"
else
    echo "❌ Emergency recovery failed!"
    exit 1
fi
```

## Documentation & Training

### Runbook Documentation
1. **Emergency Contacts:** DevOps team, System administrator
2. **Access Procedures:** SSH keys, credentials storage
3. **Monitoring Dashboards:** Grafana, application metrics
4. **Backup Locations:** Local backups, cloud storage
5. **Communication Channels:** Slack, email, incident response

### Team Training
- Deployment procedure walkthrough
- Rollback practice sessions
- Monitoring alert response
- Security incident handling
- Backup verification procedures

---

## Appendix: Quick Reference

### Essential Commands
```bash
# Deploy latest version
./deploy.sh

# Check service status
docker-compose -f docker-compose.prod.yml ps

# View logs
docker-compose -f docker-compose.prod.yml logs -f

# Backup database
./backup-database.sh

# Health check
./monitor.sh
```

### Important Files
- `docker-compose.prod.yml` - Production services
- `.env` - Environment configuration
- `deploy.sh` - Deployment automation
- `monitor.sh` - Health monitoring
- `/etc/nginx/sites-available/langsungjago-production` - Nginx config

### Contact Information
- **Primary DevOps:** [Contact Info]
- **Secondary DevOps:** [Contact Info]
- **System Administrator:** [Contact Info]
- **Emergency Contact:** [Contact Info]