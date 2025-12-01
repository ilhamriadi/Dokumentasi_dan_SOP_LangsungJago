# Dockerfile Documentation

## Overview

Proyek E-learning-v3 menggunakan multi-stage Dockerfiles untuk optimasi build dan deployment di environment development dan production.

## Backend Dockerfile Structure

### Multi-Stage Build Architecture

#### 1. Builder Stage
```dockerfile
FROM node:20-alpine3.19 AS builder
```

**Purpose:**
- Build dan compilation aplikasi
- Install semua dependencies (termasuk dev dependencies)
- Generate Prisma client
- Build production assets

**Key Dependencies:**
- Chromium & Puppeteer dependencies untuk PDF generation
- Node.js 20 Alpine untuk optimasi size
- Font libraries untuk rendering dokumen

**Environment Variables:**
```dockerfile
ENV PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true \
    PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-browser
```

#### 2. Development Stage
```dockerfile
FROM node:20-alpine3.19 AS development
```

**Purpose:**
- Development environment dengan hot reload
- Debugging capabilities (port 9229)
- Volume mounting untuk live code changes

**Features:**
- Exposed ports: 3000 (app), 9229 (debug)
- Upload directories dengan permissions
- Prisma client generation
- Development dependencies

#### 3. Production Stage
```dockerfile
FROM node:20-alpine3.19 AS production
```

**Purpose:**
- Production-optimized image
- Minimal dependencies
- Security best practices

**Optimizations:**
- `dumb-init` untuk proper signal handling
- Production-only dependencies
- Health checks
- Minimal attack surface

## Frontend Dockerfile Structure

### 4-Stage Build Process

#### 1. Development Dependencies Environment
```dockerfile
FROM node:20-alpine AS development-dependencies-env
```
Install semua dependencies untuk development.

#### 2. Production Dependencies Environment
```dockerfile
FROM node:20-alpine AS production-dependencies-env
```
Install hanya production dependencies (`--omit=dev`).

#### 3. Build Environment
```dockerfile
FROM node:20-alpine AS build-env
```
Build aplikasi untuk production dengan `npm run build`.

#### 4. Production Environment
```dockerfile
FROM node:20-alpine AS production
```
Final image dengan:
- Production dependencies
- Build artifacts
- Optimized untuk runtime

## Build Instructions

### Development Build
```bash
# Backend
docker build --target development -t elearning-backend:dev .

# Frontend
docker build --target development-dependencies-env -t elearning-frontend:dev .
```

### Production Build
```bash
# Backend
docker build --target production -t elearning-backend:prod .

# Frontend
docker build --target production -t elearning-frontend:prod .
```

### Multi-Architecture Build
```bash
# Build untuk AMD64 dan ARM64
docker buildx build --platform linux/amd64,linux/arm64 -t elearning-backend:latest .
```

## Security Considerations

### Backend Security
- **Non-root user:** Implementasi dengan proper user permissions
- **Minimal layers:** Multi-stage build mengurangi attack surface
- **Health checks:** Monitoring aplikasi status
- **Dumb-init:** Mencegah zombie processes

### Frontend Security
- **No secrets:** Build-time environment variables only
- **Static files:** Production build tidak memerlukan runtime dependencies
- **CSP ready:** Support untuk Content Security Policy

## Performance Optimizations

### Backend Optimizations
- **Alpine Linux:** Image size kecil (~150MB base)
- **Dependency caching:** Layer caching untuk faster rebuilds
- **Production dependencies:** Hanya runtime dependencies di production

### Frontend Optimizations
- **Build optimization:** Separate build dan runtime stages
- **Layer caching:** Dependency install terpisah dari source code
- **Static serving:** Optimized untuk static file serving

## File Structure Impact

```
_Backend/
├── Dockerfile           # Multi-stage build configuration
├── uploads/            # Volume mounted uploads
│   ├── avatars/
│   ├── courses/
│   ├── subjects/
│   ├── withdrawals/
│   └── topics/
└── dist/               # Build output (production)

_Frontend/
├── Dockerfile          # Multi-stage build configuration
└── build/              # Build output (production)
```

## Troubleshooting

### Build Issues
1. **Puppeteer/Chromium errors:**
   - Pastikan semua dependencies terinstall
   - Check environment variables

2. **Permission errors:**
   - Upload directories memerlukan proper permissions
   - User configuration di production

3. **Build cache:**
   - Gunakan `--no-cache` untuk clean build
   - Clear Docker cache jika perlu

### Runtime Issues
1. **Health checks:**
   - Verify port accessibility
   - Check application startup

2. **File uploads:**
   - Volume permissions
   - Directory structure

## Best Practices

1. **Always use specific tags** (`node:20-alpine3.19`, bukan `node:latest`)
2. **Implement health checks** untuk reliability
3. **Use multi-stage builds** untuk size optimization
4. **Cache dependencies** untuk faster builds
5. **Security scanning** dengan tools seperti Trivy atau Snyk
6. **Regular base image updates** untuk security patches

## Monitoring & Maintenance

### Image Size Monitoring
```bash
# Check image sizes
docker images | grep elearning

# Layer analysis
docker history elearning-backend:prod
```

### Security Scanning
```bash
# Scan dengan Trivy
trivy image elearning-backend:prod

# Scan dengan Snyk
snyk container monitor elearning-backend:prod
```

### Update Strategy
1. Monthly base image updates
2. Security patch updates immediate
3. Node.js version updates quarterly
4. Dependency updates weekly via npm audit