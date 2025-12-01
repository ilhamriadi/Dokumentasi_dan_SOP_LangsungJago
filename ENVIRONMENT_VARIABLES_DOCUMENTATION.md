# Environment Variables Documentation

## Overview

Proyek E-learning-v3 menggunakan environment variables untuk konfigurasi aplikasi di berbagai environment (development, staging, production). Setiap environment memiliki konfigurasi khusus untuk memastikan isolasi dan security.

## File Structure

```
Environment Files:
├── _Backend/
│   ├── .env.example              # Template untuk semua environment
│   ├── .env.development          # Development configuration
│   ├── .env.production           # Production configuration
│   └── .env                      # Active environment (git ignored)
└── _Frontend/
    ├── .env.example              # Template untuk semua environment
    ├── .env.development          # Development configuration
    ├── .env.production           # Production configuration
    └── .env                      # Active environment (git ignored)
```

## Security Guidelines

### ✅ Safe to Commit
- `.env.example` - Template tanpa sensitive data
- `.env.development.example` - Development template
- Documentation files dengan variable examples

### ❌ Never Commit
- `.env` - Production/Development active configuration
- Files dengan secrets, API keys, atau passwords
- Database connection strings dengan credentials
- JWT secrets atau encryption keys

### 🔒 Best Practices
1. **Use strong secrets** - Minimum 32 characters untuk JWT
2. **Rotate secrets regularly** - Setiap 90 hari untuk production
3. **Different secrets per environment** - Never reuse secrets
4. **Use secret management** - HashiCorp Vault, AWS Secrets Manager untuk production
5. **Environment isolation** - Development tidak boleh akses production data

## Backend Environment Variables

### Core Application Configuration

#### Development Environment
```bash
# Node.js Configuration
NODE_ENV=development
PORT=3005
HOST=0.0.0.0
TZ=Asia/Jakarta

# Application Metadata
APP_NAME=Hackgrowth
APP_VERSION=1.0.0
API_PREFIX=api
```

#### Production Environment
```bash
# Node.js Configuration
NODE_ENV=production
PORT=3005
HOST=0.0.0.0
TZ=Asia/Jakarta

# Application Metadata
APP_NAME=Hackgrowth
APP_VERSION=1.0.0
API_PREFIX=api
```

### Database Configuration

#### Development Environment
```bash
# PostgreSQL Connection
DATABASE_URL="postgresql://postgres:postgres123@postgres:5432/hackgrowth_db?schema=public"

# Redis Connection
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_URL="redis://redis:6379"
```

#### Production Environment
```bash
# PostgreSQL Connection
DATABASE_URL="postgresql://postgres:postgres123@localhost:5432/hackgrowth_db?schema=public"

# Redis Connection
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your-redis-password
REDIS_URL="redis://localhost:6379"
```

**Security Notes:**
- Development menggunakan Docker network names (`postgres`, `redis`)
- Production menggunakan `localhost` atau external database hosts
- Production Redis seharusnya menggunakan password
- Consider SSL connections untuk production database

### Security & Authentication

#### JWT Configuration
```bash
# Development (WEAK - HANYA UNTUK DEVELOPMENT)
JWT_SECRET=development-secret-key-change-to-min-32-chars-for-security
JWT_EXPIRES_IN=7d

# Production (STRONG - UNTUK PRODUCTION)
JWT_SECRET=CHANGE_THIS_TO_STRONG_PRODUCTION_SECRET_MINIMUM_32_CHARACTERS
JWT_EXPIRES_IN=7d
```

**JWT Security Requirements:**
- Minimum 32 characters
- Combination of letters, numbers, and symbols
- Unique per environment
- Rotate every 90 days

#### CORS Configuration
```bash
# Development Origins
CORS_ORIGIN=http://localhost:5173,http://localhost:3000,http://localhost:3001

# Production Origins
CORS_ORIGIN=https://langsungjago.com,https://www.langsungjago.com,https://bjago.kombasi.com,https://fjago.kombasi.com
```

### File Upload Configuration

```bash
# Upload Directory & Size Limits
UPLOAD_DIR=./uploads
MAX_FILE_SIZE=10485760  # 10MB dalam bytes
```

**Upload Structure:**
```
uploads/
├── avatars/         # User profile pictures
├── courses/
│   └── resources/   # Course materials
├── subjects/        # Subject images
├── topics/         # Topic thumbnails
└── withdrawals/    # Withdrawal proof documents
```

### Email Configuration

#### Development (Mailpit)
```bash
# Development Email (Mailpit)
SMTP_HOST=mailpit
SMTP_PORT=1025
SMTP_EMAIL_SENDER=LangsungJago <no-reply@langsungjago.com>
SMTP_USER=mailpit
SMTP_PASSWORD=
```

#### Production (SMTP Server)
```bash
# Production Email (Real SMTP)
SMTP_HOST=your-production-smtp-server.com
SMTP_PORT=587
SMTP_EMAIL_SENDER=LangsungJago <no-reply@langsungjago.com>
SMTP_USER=your-smtp-username
SMTP_PASSWORD=your-smtp-password
```

**Email Providers:**
- **Gmail:** smtp.gmail.com:587
- **SendGrid:** smtp.sendgrid.net:587
- **AWS SES:** email-smtp.region.amazonaws.com:587
- **Mailgun:** smtp.mailgun.org:587

### Payment Gateway (Midtrans)

#### Development Environment
```bash
# Midtrans Sandbox
MIDTRANS_SERVER_KEY=YOUR_SANDBOX_MIDTRANS_SERVER_KEY
MIDTRANS_CLIENT_KEY=YOUR_SANDBOX_MIDTRANS_CLIENT_KEY
MIDTRANS_ENVIRONMENT=sandbox
```

#### Production Environment
```bash
# Midtrans Production
MIDTRANS_SERVER_KEY=YOUR_PRODUCTION_MIDTRANS_SERVER_KEY
MIDTRANS_CLIENT_KEY=YOUR_PRODUCTION_MIDTRANS_CLIENT_KEY
MIDTRANS_ENVIRONMENT=production
```

**Midtrans Security:**
- Keep server keys secret (never expose to frontend)
- Client keys safe for frontend use
- Different credentials untuk sandbox dan production
- Monitor transaction notifications

### OAuth Configuration

#### Google OAuth
```bash
# Development
GOOGLE_CLIENT_ID=YOUR_DEVELOPMENT_GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET=YOUR_DEVELOPMENT_GOOGLE_CLIENT_SECRET
GOOGLE_CALLBACK_URL=http://localhost:3005/api/auth/google/callback

# Production
GOOGLE_CLIENT_ID=YOUR_PRODUCTION_GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET=YOUR_PRODUCTION_GOOGLE_CLIENT_SECRET
GOOGLE_CALLBACK_URL=https://langsungjago.com/api/auth/google/callback
```

#### Facebook OAuth
```bash
# Development (Example)
FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=
FACEBOOK_CALLBACK_URL=https://bjago.kombasi.com/api/auth/facebook/callback

# Production
FACEBOOK_APP_ID=YOUR_PRODUCTION_FACEBOOK_APP_ID
FACEBOOK_APP_SECRET=YOUR_PRODUCTION_FACEBOOK_APP_SECRET
FACEBOOK_CALLBACK_URL=https://langsungjago.com/api/auth/facebook/callback
```

### Frontend URL Configuration

```bash
# Development
FRONTEND_URL=http://localhost:5173

# Production
FRONTEND_URL=https://langsungjago.com
```

## Frontend Environment Variables

### Development Environment Configuration

```bash
# Node.js Environment
NODE_ENV=development

# API Configuration (Docker Network)
VITE_API_URL=http://localhost:3005/api
VITE_BASE_URL=http://localhost:5173
```

### Production Environment Configuration

```bash
# Node.js Environment
NODE_ENV=production

# Server Configuration
PORT=3000
HOST=0.0.0.0

# Production URL Configuration
VITE_API_URL=https://api.langsungjago.com/api
VITE_BASE_URL=https://langsungjago.com

# Asset Configuration
VITE_BASE_API_URL=https://api.langsungjago.com
VITE_UPLOAD_URL=https://langsungjago.com/uploads

# Build Configuration
VITE_BUILD_TARGET=production
VITE_MINIFY=true

# Security Configuration
VITE_ENABLE_CSP=true
VITE_CSP_NONCE=true
```

### Frontend Variable Prefix Rule

**React/Vite Rule:** Semua environment variables yang aksesible di browser harus memiliki prefix `VITE_`.

```bash
# ✅ Accessible di browser
VITE_API_URL=https://api.example.com
VITE_APP_NAME=MyApp
VITE_FEATURE_FLAG=true

# ❌ Tidak accessible di browser (server-side only)
API_SECRET_KEY=secret
DATABASE_URL=postgresql://...
```

## Environment Setup Procedures

### Initial Development Setup
```bash
# 1. Copy template
cd _Backend
cp .env.example .env

# 2. Edit configuration
nano .env

# 3. Verify database connection
docker-compose up postgres
docker-compose exec app npm run db:migrate:run

# 4. Test configuration
docker-compose up app
```

### Production Setup
```bash
# 1. Copy production template
cd _Backend
cp .env.production .env

# 2. Edit dengan production values
nano .env

# 3. Generate secure secrets
openssl rand -base64 32  # For JWT secret

# 4. Configure external services
# - Database connection strings
# - Redis configuration
# - SMTP settings
# - OAuth credentials

# 5. Test configuration
docker-compose -f docker-compose.prod.yml up -d
```

### Environment Validation

#### Backend Validation Script
```bash
#!/bin/bash
# validate-env.sh

echo "Validating environment variables..."

# Required variables
required_vars=(
  "DATABASE_URL"
  "JWT_SECRET"
  "SMTP_HOST"
  "SMTP_PORT"
)

for var in "${required_vars[@]}"; do
  if [ -z "${!var}" ]; then
    echo "ERROR: $var is not set"
    exit 1
  fi
done

# Security validations
if [ ${#JWT_SECRET} -lt 32 ]; then
  echo "ERROR: JWT_SECRET must be at least 32 characters"
  exit 1
fi

echo "Environment validation passed"
```

#### Frontend Validation
```javascript
// validate-env.js
const requiredEnvVars = [
  'VITE_API_URL',
  'VITE_BASE_URL'
];

const missingVars = requiredEnvVars.filter(varName => !import.meta.env[varName]);

if (missingVars.length > 0) {
  console.error('Missing environment variables:', missingVars);
  process.exit(1);
}

console.log('Frontend environment validation passed');
```

## Environment-Specific Considerations

### Development Environment
- **Logging:** Verbose logging dengan debug information
- **Hot Reload:** Enabled untuk development efficiency
- **Mock Services:** Mailpit untuk email testing
- **Database:** Local Docker containers dengan weak credentials
- **Security:** Relaxed CORS, development JWT secrets

### Production Environment
- **Logging:** Production-ready logging dengan error tracking
- **Performance:** Optimized build, compression enabled
- **Security:** Strict CORS, strong secrets, HTTPS enforced
- **Database:** External database dengan SSL connections
- **Monitoring:** Health checks, metrics collection

### Staging Environment
- **Purpose:** Production-like environment untuk testing
- **Configuration:** Mirip production tapi dengan isolasi
- **Data:** Staging data, tidak production data
- **Access:** Limited access untuk testing team

## Secret Management

### Development Secrets
```bash
# Generate development JWT secret
JWT_SECRET=$(openssl rand -base64 32)

# Generate database password
DB_PASSWORD=$(openssl rand -base64 16)
```

### Production Secrets Management

#### HashiCorp Vault Integration
```bash
# Enable secrets engine
vault secrets enable kv-v2

# Store application secrets
vault kv put secret/elearning-app \
  jwt_secret=$(openssl rand -base64 32) \
  database_password=$(openssl rand -base64 16) \
  redis_password=$(openssl rand -base64 16)
```

#### Docker Secrets (Swarm Mode)
```yaml
version: '3.8'
secrets:
  jwt_secret:
    external: true
  db_password:
    external: true

services:
  app:
    secrets:
      - jwt_secret
      - db_password
    environment:
      - JWT_SECRET_FILE=/run/secrets/jwt_secret
```

#### AWS Secrets Manager
```bash
# AWS CLI untuk store secrets
aws secretsmanager create-secret \
  --name elearning/jwt-secret \
  --secret-string "$(openssl rand -base64 32)"
```

## Environment Rotation Procedures

### JWT Secret Rotation
```bash
# 1. Generate new secret
NEW_JWT_SECRET=$(openssl rand -base64 32)

# 2. Update environment
export JWT_SECRET=$NEW_JWT_SECRET

# 3. Restart services
docker-compose restart app

# 4. Invalidate old tokens
# (Implementasi blacklist logic)
```

### Database Credential Rotation
```bash
# 1. Create new database user
psql -c "CREATE USER new_user WITH PASSWORD 'new_password';"

# 2. Grant permissions
psql -c "GRANT ALL PRIVILEGES ON DATABASE hackgrowth_db TO new_user;"

# 3. Update application config
# Update DATABASE_URL dengan credentials baru

# 4. Test new connection
docker-compose run --rm app npm run db:migrate:run

# 5. Remove old user
psql -c "DROP USER old_user;"
```

## Monitoring & Auditing

### Environment Variable Monitoring
```bash
# Track environment changes
git log --oneline -- .env*

# Audit production environment
docker-compose -f docker-compose.prod.yml config
```

### Security Scanning
```bash
# Scan untuk exposed secrets
git-secrets --scan

# Environment variable validation
npm audit --audit-level moderate
```

## Troubleshooting

### Common Issues

#### Missing Environment Variables
```bash
# Error: DATABASE_URL not found
# Solution: Periksa .env file configuration
docker-compose config
```

#### Invalid Database Connection
```bash
# Test database connection
docker-compose run --rm app npm run db:test:connection

# Check network connectivity
docker-compose exec app ping postgres
```

#### JWT Secret Issues
```bash
# Verify JWT secret length
echo ${#JWT_SECRET}

# Generate new secret if needed
JWT_SECRET=$(openssl rand -base64 32)
```

#### CORS Errors
```bash
# Verify CORS origins
echo $CORS_ORIGIN

# Check frontend URL configuration
echo $FRONTEND_URL
```

## Best Practices Summary

### Development
1. **Use .env.example** sebagai template
2. **Never commit .env files** ke version control
3. **Different credentials** per developer
4. **Document all variables** dengan jelas
5. **Use default values** untuk non-sensitive variables

### Production
1. **Strong secrets** minimum 32 characters
2. **Regular rotation** setiap 90 hari
3. **Secret management** dengan proper tools
4. **Environment isolation** antar staging/production
5. **Access control** untuk secret management
6. **Audit logging** untuk environment changes
7. **Backup strategies** untuk configuration recovery

### Security
1. **Principle of least privilege** untuk credential access
2. **Encrypted communication** untuk external services
3. **Regular security audits** untuk exposed secrets
4. **Secret scanning** di CI/CD pipeline
5. **Incident response** untuk compromised credentials