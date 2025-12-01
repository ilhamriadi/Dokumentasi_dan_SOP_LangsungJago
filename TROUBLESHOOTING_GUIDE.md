# Troubleshooting Guide

## Overview

Dokumen ini berisi panduan lengkap untuk troubleshooting masalah umum yang mungkin terjadi pada aplikasi E-learning-v3, mulai dari masalah sederhana hingga masalah kompleks yang memerlukan eskalasi.

## Quick Diagnosis Flowchart

```
Masalah Terdeteksi
         ↓
   Apa Application Online?
         ↓ NO ┌─────────────────┐
         YES │ Network Issues   │
         ↓    └─────────────────┘
  Apa Database Connected? ┌─────────────────┐
         ↓ NO                  │ DNS/SSL Issues  │
         YES                  └─────────────────┘
  Apa Services Running? ┌─────────────────┐
         ↓ NO                  │ Resource Issues │
         YES                  └─────────────────┘
  Apa Application Responding?
         ↓ NO ┌─────────────────┐
         YES │ Application     │
              │ Errors          │
              └─────────────────┘
```

## Common Error Scenarios

### Category 1: Service Startup Issues

#### 1.1 Docker Container Won't Start

**Error Message:**
```
docker: Error response from daemon: Container langsungjago-app-prod is restarting.
```

**Diagnosis Steps:**
```bash
# 1. Check container status
docker-compose -f docker-compose.prod.yml ps

# 2. Check container logs for errors
docker-compose -f docker-compose.prod.yml logs app
docker logs langsungjago-app-prod

# 3. Check exit code and status
docker inspect langsungjago-app-prod | jq '.[0].State'

# 4. Check resource constraints
docker stats --no-stream
```

**Common Causes & Solutions:**

**Cause 1: Port Already in Use**
```bash
# Diagnose
sudo netstat -tulpn | grep :3005
sudo lsof -i :3005

# Solutions:
# Option A: Kill conflicting process
sudo kill -9 $(sudo lsof -t -i:3005)

# Option B: Change port mapping
# Edit docker-compose.prod.yml
ports:
  - "3006:3005"  # Use different host port
```

**Cause 2: Environment Variables Missing**
```bash
# Diagnose
docker-compose -f docker-compose.prod.yml config
docker-compose -f docker-compose.prod.yml exec app env | grep -E "(DATABASE|REDIS|JWT)"

# Solutions:
# Check .env file exists and has correct permissions
ls -la _Backend/.env
chmod 600 _Backend/.env

# Verify required variables are set
docker-compose -f docker-compose.prod.yml run --rm app env | grep DATABASE_URL
```

**Cause 3: Memory/CPU Resources Insufficient**
```bash
# Diagnose
free -h
df -h
docker system df

# Solutions:
# Add resource limits to docker-compose.yml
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

# Clean up unused Docker resources
docker system prune -a
docker volume prune -f
```

**Cause 4: Database Connection Issues**
```bash
# Diagnose
docker-compose -f docker-compose.prod.yml exec app ping postgres
docker-compose -f docker-compose.prod.yml exec postgres pg_isready -U postgres

# Solutions:
# Restart database service
docker-compose -f docker-compose.prod.yml restart postgres

# Check database credentials
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "\l"

# Recreate network if needed
docker network rm langsungjago-network
docker network create langsungjago-network
```

#### 1.2 Database Service Won't Start

**Error Message:**
```
FATAL: database files are incompatible with server
```

**Diagnosis Steps:**
```bash
# Check database logs
docker-compose -f docker-compose.prod.yml logs postgres

# Check database files
docker-compose -f docker-compose.prod.yml exec postgres ls -la /var/lib/postgresql/data/

# Check PostgreSQL version
docker-compose -f docker-compose.prod.yml exec postgres postgres --version
```

**Solutions:**

**Solution 1: Reset Database (Development Only)**
```bash
# WARNING: This will delete all data!
docker-compose -f docker-compose.prod.yml down
docker volume rm elearning-v3_postgres_data_prod
docker-compose -f docker-compose.prod.yml up -d postgres
```

**Solution 2: Database Migration Issues**
```bash
# Run migrations manually
docker-compose -f docker-compose.prod.yml run --rm migrator npx prisma migrate deploy

# Reset and re-run migrations
docker-compose -f docker-compose.prod.yml run --rm migrator npx prisma migrate reset --force
```

**Solution 3: PostgreSQL Version Mismatch**
```bash
# Check current and required PostgreSQL versions
docker-compose -f docker-compose.prod.yml exec postgres postgres --version

# Update docker-compose.yml with correct PostgreSQL version
services:
  postgres:
    image: postgres:16-alpine  # Update to match requirements
```

### Category 2: Network Connectivity Issues

#### 2.1 Service Cannot Connect to Database

**Error Message:**
```
Connection refused: connect ECONNREFUSED 127.0.0.1:5432
```

**Diagnosis Steps:**
```bash
# 1. Check if database is running
docker-compose -f docker-compose.prod.yml ps postgres

# 2. Check database health
docker-compose -f docker-compose.prod.yml logs postgres
docker-compose -f docker-compose.prod.yml exec postgres pg_isready -U postgres

# 3. Check network connectivity
docker-compose -f docker-compose.prod.yml exec app ping postgres
docker network inspect langsungjago-network

# 4. Check port accessibility
docker-compose -f docker-compose.prod.yml exec app nc -zv postgres 5432
```

**Common Causes & Solutions:**

**Cause 1: Network Configuration Issues**
```bash
# Diagnose
docker network ls | grep langsungjago
docker network inspect langsungjago-network

# Solutions:
# Create external network
docker network create langsungjago-network

# Reconnect containers
docker network connect langsungjago-network langsungjago-app-prod
docker network connect langsungjago-network langsungjago_postgres_prod
```

**Cause 2: Database URL Configuration**
```bash
# Diagnose
docker-compose -f docker-compose.prod.yml exec app env | grep DATABASE_URL

# Solutions:
# Ensure DATABASE_URL uses container name, not localhost
# Correct: postgresql://postgres:postgres123@postgres:5432/hackgrowth_db
# Wrong: postgresql://postgres:postgres123@localhost:5432/hackgrowth_db

# Update .env file
DATABASE_URL="postgresql://postgres:postgres123@postgres:5432/hackgrowth_db?schema=public"
```

**Cause 3: Firewall Issues**
```bash
# Diagnose
sudo ufw status
sudo iptables -L -n | grep 5432

# Solutions:
# Allow internal Docker traffic
sudo ufw allow from 172.0.0.0/8 to any port 5432
# Or disable firewall for Docker networks
sudo ufw allow in on docker0
```

#### 2.2 External API Calls Failing

**Error Message:**
```
Error: connect ETIMEDOUT <external-api-domain>
```

**Diagnosis Steps:**
```bash
# 1. Test external connectivity
docker-compose -f docker-compose.prod.yml exec app ping 8.8.8.8
docker-compose -f docker-compose.prod.yml exec app curl -I https://google.com

# 2. Test DNS resolution
docker-compose -f docker-compose.prod.yml exec app nslookup external-api-domain

# 3. Check Docker DNS settings
docker info | grep -i dns

# 4. Check proxy settings
docker-compose -f docker-compose.prod.yml exec app env | grep -i proxy
```

**Solutions:**

**Solution 1: DNS Configuration**
```bash
# Update Docker daemon DNS
sudo nano /etc/docker/daemon.json

{
  "dns": ["8.8.8.8", "8.8.4.4", "1.1.1.1"],
  "dns-search": ["."]
}

# Restart Docker daemon
sudo systemctl restart docker
```

**Solution 2: Proxy Configuration**
```bash
# Add proxy to docker-compose.yml
services:
  app:
    environment:
      - HTTP_PROXY=http://proxy.company.com:8080
      - HTTPS_PROXY=http://proxy.company.com:8080
      - NO_PROXY=localhost,127.0.0.1,postgres,redis
```

#### 2.3 SSL Certificate Issues

**Error Message:**
```
SSL: error:0B084074:x509 certificate routines:X509_check_private_key:key values mismatch
```

**Diagnosis Steps:**
```bash
# 1. Check certificate files
sudo ls -la /etc/letsencrypt/live/langsungjago.com/
sudo openssl x509 -in /etc/letsencrypt/live/langsungjago.com/fullchain.pem -text -noout

# 2. Check private key
sudo openssl rsa -in /etc/letsencrypt/live/langsungjago.com/privkey.pem -check

# 3. Check certificate expiration
sudo openssl x509 -in /etc/letsencrypt/live/langsungjago.com/fullchain.pem -noout -dates

# 4. Test certificate chain
sudo openssl s_client -connect langsungjago.com:443 -servername langsungjago.com
```

**Solutions:**

**Solution 1: Renew SSL Certificate**
```bash
# Force certificate renewal
sudo certbot renew --force-renewal -d langsungjago.com -d www.langsungjago.com

# Restart Nginx
sudo systemctl reload nginx

# Verify new certificate
curl -I https://langsungjago.com
```

**Solution 2: Fix Certificate Permissions**
```bash
# Set correct permissions
sudo chown root:root /etc/letsencrypt/live/langsungjago.com/privkey.pem
sudo chmod 600 /etc/letsencrypt/live/langsungjago.com/privkey.pem
sudo chown root:root /etc/letsencrypt/live/langsungjago.com/fullchain.pem
sudo chmod 644 /etc/letsencrypt/live/langsungjago.com/fullchain.pem
```

### Category 3: Application Performance Issues

#### 3.1 Slow Database Queries

**Symptoms:**
- API responses taking > 5 seconds
- High CPU usage on database container
- Database connection timeouts

**Diagnosis Steps:**
```bash
# 1. Check slow queries log
docker-compose -f docker-compose.prod.yml exec postgres tail -f /var/log/postgresql/postgresql-*.log

# 2. Check active connections
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "SELECT * FROM pg_stat_activity WHERE state = 'active';"

# 3. Check database locks
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "SELECT * FROM pg_locks WHERE granted = false;"

# 4. Monitor query performance
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "SELECT query, mean_time, calls FROM pg_stat_statements ORDER BY mean_time DESC LIMIT 10;"
```

**Solutions:**

**Solution 1: Database Indexing**
```sql
-- Find slow queries
SELECT query, mean_time, calls, total_time
FROM pg_stat_statements
WHERE mean_time > 1000  -- queries taking > 1 second
ORDER BY mean_time DESC;

-- Add missing indexes
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_email ON users(email);
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_courses_status ON courses(status);
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_enrollments_user_id ON enrollments(user_id);
```

**Solution 2: Connection Pool Configuration**
```typescript
// Prisma configuration in prisma/schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")

  // Add connection pooling
  directUrl = env("DIRECT_URL")  // For migrations
}

// Or in application configuration
const prisma = new PrismaClient({
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
    },
  },
  log: ['query', 'info', 'warn', 'error'],
});
```

**Solution 3: Database Configuration Optimization**
```bash
# Optimize PostgreSQL configuration
docker-compose -f docker-compose.prod.yml exec postgres bash -c "
cat > /etc/postgresql/postgresql.conf << 'EOF'
# Memory settings
shared_buffers = 256MB
effective_cache_size = 1GB
work_mem = 4MB
maintenance_work_mem = 64MB

# Connection settings
max_connections = 100
listen_addresses = '*'

# Logging
log_min_duration_statement = 1000
log_checkpoints = on
log_connections = on
log_disconnections = on
EOF
"

# Restart PostgreSQL
docker-compose -f docker-compose.prod.yml restart postgres
```

#### 3.2 High Memory Usage

**Symptoms:**
- Container OOMKilled events
- Slow application response times
- High swap usage

**Diagnosis Steps:**
```bash
# 1. Check container memory usage
docker stats --no-stream --format "table {{.Container}}\t{{.MemUsage}}\t{{.MemPerc}}"

# 2. Check system memory
free -h
cat /proc/meminfo | grep -E "(MemTotal|MemFree|MemAvailable|SwapTotal|SwapFree)"

# 3. Check OOM events
sudo dmesg | grep -i "oom-killer"
sudo journalctl -u docker | grep -i "oom"

# 4. Monitor memory leaks in application
docker-compose -f docker-compose.prod.yml exec app node --inspect=0.0.0.0:9229 dist/src/main.js
```

**Solutions:**

**Solution 1: Optimize Application Memory Usage**
```typescript
// Implement memory monitoring
import * as fs from 'fs';
import * as v8 from 'v8';

class MemoryMonitor {
  private readonly maxHeapSize = 512 * 1024 * 1024; // 512MB

  checkMemory() {
    const usage = process.memoryUsage();
    const heapUsedMB = usage.heapUsed / 1024 / 1024;

    if (heapUsedMB > 400) { // Warning at 400MB
      console.warn(`High memory usage: ${heapUsedMB.toFixed(2)}MB`);

      // Force garbage collection
      if (global.gc) {
        global.gc();
      }
    }

    if (heapUsedMB > 500) { // Alert at 500MB
      console.error(`Critical memory usage: ${heapUsedMB.toFixed(2)}MB`);
      // Implement graceful restart or alerting
    }
  }

  // Get detailed heap statistics
  getHeapStats() {
    const stats = v8.getHeapStatistics();
    return {
      heap_size_limit: stats.heap_size_limit,
      total_heap_size: stats.total_heap_size,
      used_heap_size: stats.used_heap_size,
      heap_size_limit_percentage: (stats.used_heap_size / stats.heap_size_limit) * 100
    };
  }
}

// Use in main application
const memoryMonitor = new MemoryMonitor();
setInterval(() => memoryMonitor.checkMemory(), 30000); // Check every 30 seconds
```

**Solution 2: Docker Resource Limits**
```yaml
# Add to docker-compose.prod.yml
services:
  app:
    deploy:
      resources:
        limits:
          memory: 1G
          cpus: '1.0'
        reservations:
          memory: 512M
          cpus: '0.5'
    memswap_limit: 1G  # Prevent swap usage
    mem_limit: 1G
    oom_kill_disable: false  # Allow OOM killing to prevent system instability
```

**Solution 3: Enable Swap for System Stability**
```bash
# Check if swap is enabled
swapon --show
free -h

# Create swap file if needed
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make swap permanent
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

#### 3.3 High CPU Usage

**Symptoms:**
- High CPU utilization (> 80%)
- Slow API response times
- System becoming unresponsive

**Diagnosis Steps:**
```bash
# 1. Check CPU usage by container
docker stats --no-stream --format "table {{.Container}}\t{{.CPUPerc}}"

# 2. Check system CPU usage
top -p $(pgrep -d',' -f 'docker-containerd')
htop

# 3. Check processes inside container
docker-compose -f docker-compose.prod.yml exec app top -H -p 1

# 4. Profile Node.js application
docker-compose -f docker-compose.prod.yml exec app node --inspect=0.0.0.0:9229 dist/src/main.js
# Then use Chrome DevTools to profile
```

**Solutions:**

**Solution 1: Implement Request Rate Limiting**
```typescript
// NestJS rate limiting configuration
import { ThrottlerModule } from '@nestjs/throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot([{
      ttl: 60000, // 1 minute
      limit: 100, // 100 requests per minute
    }]),
  ],
})
export class AppModule {}

// Apply to specific routes
@Controller('api')
@UseGuards(
  ThrottlerGuard,
  new ThrottlerGuard({
    ttl: 60000,
    limit: 30,
  })
)
export class ApiController {}
```

**Solution 2: Optimize Database Queries**
```typescript
// Implement query optimization
@Injectable()
export class OptimizedUserService {
  constructor(private prisma: PrismaService) {}

  async findManyOptimized(params: {
    skip?: number;
    take?: number;
    where?: any;
  }) {
    const { skip, take, where } = params;

    // Use select to limit returned fields
    return this.prisma.user.findMany({
      skip,
      take: Math.min(take || 10, 100), // Limit max results
      where,
      select: {
        id: true,
        email: true,
        name: true,
        createdAt: true,
        // Exclude large fields unless needed
      },
      // Add proper ordering to avoid full table scans
      orderBy: {
        createdAt: 'desc',
      },
    });
  }

  // Use database functions for complex operations
  async getUserStats(userId: string) {
    return this.prisma.$queryRaw`
      SELECT
        COUNT(*) as total_enrollments,
        COUNT(CASE WHEN status = 'completed' THEN 1 END) as completed_courses
      FROM enrollments
      WHERE user_id = ${userId}
    `;
  }
}
```

**Solution 3: Implement Caching**
```typescript
// Redis caching implementation
import { Injectable } from '@nestjs/common';
import { Redis } from 'ioredis';

@Injectable()
export class CacheService {
  constructor(private redis: Redis) {}

  async get<T>(key: string): Promise<T | null> {
    const value = await this.redis.get(key);
    return value ? JSON.parse(value) : null;
  }

  async set(key: string, value: any, ttl: number = 3600): Promise<void> {
    await this.redis.setex(key, ttl, JSON.stringify(value));
  }

  async invalidate(pattern: string): Promise<void> {
    const keys = await this.redis.keys(pattern);
    if (keys.length > 0) {
      await this.redis.del(...keys);
    }
  }

  // Cache database queries
  async getCachedUser(userId: string): Promise<User | null> {
    const cacheKey = `user:${userId}`;
    let user = await this.get<User>(cacheKey);

    if (!user) {
      user = await this.prisma.user.findUnique({
        where: { id: userId },
      });

      if (user) {
        await this.set(cacheKey, user, 3600); // Cache for 1 hour
      }
    }

    return user;
  }
}
```

### Category 4: File Upload & Storage Issues

#### 4.1 File Upload Failures

**Error Message:**
```
Error: ENOSPC: no space left on device
```

**Diagnosis Steps:**
```bash
# 1. Check disk space
df -h
du -sh /home/deploy/E-learning-v3/_Backend/uploads/

# 2. Check Docker volume usage
docker system df
docker volume ls

# 3. Check upload directory permissions
ls -la /home/deploy/E-learning-v3/_Backend/uploads/

# 4. Check file size limits
docker-compose -f docker-compose.prod.yml exec app env | grep MAX_FILE_SIZE
```

**Solutions:**

**Solution 1: Clean Up Disk Space**
```bash
# Clean up Docker
docker system prune -a -f
docker volume prune -f

# Clean up old logs
find /var/log -name "*.log" -mtime +30 -delete
find /home/deploy/E-learning-v3/_Backend/logs -name "*.log" -mtime +7 -delete

# Clean up large files in uploads
find /home/deploy/E-learning-v3/_Backend/uploads -type f -size +100M -exec ls -lh {} \;
```

**Solution 2: Implement File Size Limits**
```typescript
// NestJS file upload configuration
import { diskStorage } from 'multer';
import { join } from 'path';

const storage = diskStorage({
  destination: (req, file, cb) => {
    const uploadPath = join(process.cwd(), 'uploads', 'courses');
    if (!fs.existsSync(uploadPath)) {
      fs.mkdirSync(uploadPath, { recursive: true });
    }
    cb(null, uploadPath);
  },
  filename: (req, file, cb) => {
    const uniqueSuffix = Date.now() + '-' + Math.round(Math.random() * 1E9);
    cb(null, `${uniqueSuffix}-${file.originalname}`);
  },
});

const fileFilter = (req: any, file: Express.Multer.File, cb: any) => {
  // Check file size (10MB limit)
  if (file.size > 10 * 1024 * 1024) {
    return cb(new Error('File size exceeds 10MB limit'), false);
  }

  // Check file type
  const allowedTypes = ['image/jpeg', 'image/png', 'image/gif', 'application/pdf'];
  if (!allowedTypes.includes(file.mimetype)) {
    return cb(new Error('File type not allowed'), false);
  }

  cb(null, true);
};

export const multerConfig = {
  storage,
  fileFilter,
  limits: {
    fileSize: 10 * 1024 * 1024, // 10MB
    files: 5, // Max 5 files
  },
};
```

#### 4.2 File Permission Issues

**Error Message:**
```
Error: EACCES: permission denied, open '/app/uploads/avatar.jpg'
```

**Diagnosis Steps:**
```bash
# 1. Check directory permissions
ls -la /home/deploy/E-learning-v3/_Backend/uploads/

# 2. Check Docker user
docker-compose -f docker-compose.prod.yml exec app whoami
docker-compose -f docker-compose.prod.yml exec app id

# 3. Check volume mount permissions
docker inspect langsungjago-app-prod | grep Mounts -A 10
```

**Solutions:**

**Solution 1: Fix Directory Permissions**
```bash
# Set correct ownership
sudo chown -R deploy:deploy /home/deploy/E-learning-v3/_Backend/uploads/

# Set correct permissions
sudo chmod -R 755 /home/deploy/E-learning-v3/_Backend/uploads/
sudo find /home/deploy/E-learning-v3/_Backend/uploads/ -type d -exec chmod 755 {} \;
sudo find /home/deploy/E-learning-v3/_Backend/uploads/ -type f -exec chmod 644 {} \;

# Fix Docker container user permissions
docker-compose -f docker-compose.prod.yml exec app chown -R node:node /app/uploads/
```

**Solution 2: Create User with Proper Permissions in Dockerfile**
```dockerfile
# Add to Backend Dockerfile (production stage)
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Create uploads directory with correct permissions
RUN mkdir -p uploads/avatars uploads/courses/resources uploads/subjects uploads/withdrawals uploads/topics && \
    chown -R nodejs:nodejs uploads && \
    chmod -R 755 uploads

# Switch to non-root user
USER nodejs
```

### Category 5: Authentication & Authorization Issues

#### 5.1 Login Failures

**Symptoms:**
- Users unable to login with correct credentials
- JWT token validation errors
- Session management issues

**Diagnosis Steps:**
```bash
# 1. Check authentication logs
docker-compose -f docker-compose.prod.yml logs app | grep -i "auth\|login\|jwt"

# 2. Check database user records
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "SELECT id, email, status FROM users WHERE email = 'user@example.com';"

# 3. Check JWT configuration
docker-compose -f docker-compose.prod.yml exec app env | grep JWT

# 4. Test password hashing
docker-compose -f docker-compose.prod.yml exec app node -e "
const bcrypt = require('bcrypt');
console.log(bcrypt.hashSync('testpassword', 10));
"
```

**Solutions:**

**Solution 1: Fix JWT Configuration**
```typescript
// JWT configuration check
@Injectable()
export class JwtService {
  private readonly jwtSecret: string;
  private readonly jwtExpiresIn: string;

  constructor() {
    this.jwtSecret = process.env.JWT_SECRET;
    this.jwtExpiresIn = process.env.JWT_EXPIRES_IN || '7d';

    if (!this.jwtSecret || this.jwtSecret.length < 32) {
      throw new Error('JWT_SECRET must be at least 32 characters long');
    }
  }

  validateToken(token: string): any {
    try {
      return jwt.verify(token, this.jwtSecret);
    } catch (error) {
      throw new UnauthorizedException('Invalid token');
    }
  }

  generateToken(payload: any): string {
    return jwt.sign(payload, this.jwtSecret, {
      expiresIn: this.jwtExpiresIn,
    });
  }
}
```

**Solution 2: Fix Password Hashing**
```typescript
// Password hashing service
import * as bcrypt from 'bcrypt';

@Injectable()
export class PasswordService {
  private readonly saltRounds = 10;

  async hashPassword(password: string): Promise<string> {
    const salt = await bcrypt.genSalt(this.saltRounds);
    return bcrypt.hash(password, salt);
  }

  async comparePassword(password: string, hash: string): Promise<boolean> {
    return bcrypt.compare(password, hash);
  }

  // For development/testing - migrate old passwords
  async migratePasswordIfNeeded(email: string, plainPassword: string): Promise<boolean> {
    const user = await this.prisma.user.findUnique({
      where: { email },
    });

    if (!user) return false;

    // Check if password is properly hashed
    if (user.password.startsWith('$2') && user.password.length === 60) {
      // Modern bcrypt hash
      return this.comparePassword(plainPassword, user.password);
    } else {
      // Old or invalid hash - update it
      const hashedPassword = await this.hashPassword(plainPassword);
      await this.prisma.user.update({
        where: { id: user.id },
        data: { password: hashedPassword },
      });
      return true;
    }
  }
}
```

#### 5.2 Role-Based Access Control Issues

**Error Message:**
```
ForbiddenException: User does not have required permissions
```

**Diagnosis Steps:**
```bash
# 1. Check user roles and permissions
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "
SELECT u.id, u.email, r.name as role FROM users u
JOIN user_roles ur ON u.id = ur.user_id
JOIN roles r ON ur.role_id = r.id
WHERE u.email = 'user@example.com';
"

# 2. Check permission definitions
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "SELECT * FROM permissions;"

# 3. Check role-permission mappings
docker-compose -f docker-compose.prod.yml exec postgres psql -U postgres -d hackgrowth_db -c "
SELECT r.name as role, p.name as permission FROM roles r
JOIN role_permissions rp ON r.id = rp.role_id
JOIN permissions p ON rp.permission_id = p.id;
"
```

**Solutions:**

**Solution 1: Implement Proper RBAC**
```typescript
// Role-based access control guard
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(
    private reflector: Reflector,
    private userService: UserService,
  ) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const requiredRoles = this.reflector.get<string[]>('roles', context.getHandler());

    if (!requiredRoles) {
      return true;
    }

    const request = context.switchToHttp().getRequest();
    const user = await this.userService.findById(request.user.id);

    if (!user) {
      throw new UnauthorizedException();
    }

    return requiredRoles.some((role) => user.roles?.includes(role));
  }
}

// Usage in controller
@Controller('dashboard/mentor')
@UseGuards(JwtAuthGuard, RolesGuard)
export class MentorDashboardController {
  @Get()
  @Roles('mentor', 'admin')
  async getMentorDashboard(@Req() req: Request) {
    // Controller logic
  }
}
```

### Category 6: Email & Notification Issues

#### 6.1 Email Not Sending

**Error Message:**
```
Error: connect ECONNREFUSED 127.0.0.1:1025
```

**Diagnosis Steps:**
```bash
# 1. Check Mailpit service
docker-compose -f docker-compose.prod.yml ps mailpit
docker-compose -f docker-compose.prod.yml logs mailpit

# 2. Test Mailpit web interface
curl -I http://localhost:8025

# 3. Test SMTP connection
telnet localhost 1025

# 4. Check email configuration
docker-compose -f docker-compose.prod.yml exec app env | grep SMTP
```

**Solutions:**

**Solution 1: Fix Mailpit Configuration**
```bash
# Restart Mailpit service
docker-compose -f docker-compose.prod.yml restart mailpit

# Check Mailpit health
curl -f http://localhost:8025/api/v1/info

# Test email sending
curl -X POST http://localhost:1025/api/v1/send \
  -H "Content-Type: application/json" \
  -d '{
    "From": "test@langsungjago.com",
    "To": "recipient@example.com",
    "Subject": "Test Email",
    "Text": "This is a test email"
  }'
```

**Solution 2: Configure Production SMTP**
```typescript
// Email service configuration
import { Transporter } from 'nodemailer';

@Injectable()
export class EmailService {
  private transporter: Transporter;

  constructor() {
    const config = {
      host: process.env.SMTP_HOST,
      port: parseInt(process.env.SMTP_PORT, 10),
      secure: process.env.SMTP_SECURE === 'true',
      auth: {
        user: process.env.SMTP_USER,
        pass: process.env.SMTP_PASSWORD,
      },
      tls: {
        rejectUnauthorized: false, // Only for development
      },
    };

    this.transporter = nodemailer.createTransporter(config);
  }

  async sendEmail(options: {
    to: string;
    subject: string;
    text?: string;
    html?: string;
  }) {
    try {
      const info = await this.transporter.sendMail({
        from: process.env.SMTP_EMAIL_SENDER,
        ...options,
      });

      console.log('Email sent:', info.messageId);
      return info;
    } catch (error) {
      console.error('Email sending failed:', error);
      throw error;
    }
  }

  // Test email configuration
  async testConfiguration() {
    try {
      await this.transporter.verify();
      console.log('SMTP configuration is valid');
      return true;
    } catch (error) {
      console.error('SMTP configuration is invalid:', error);
      return false;
    }
  }
}
```

### Category 7: Payment Gateway Issues

#### 7.1 Midtrans Integration Errors

**Error Message:**
```
Error: API request failed: 401 Unauthorized
```

**Diagnosis Steps:**
```bash
# 1. Check Midtrans configuration
docker-compose -f docker-compose.prod.yml exec app env | grep MIDTRANS

# 2. Test Midtrans API connectivity
curl -H "Authorization: Basic $(echo -n 'server-key:password' | base64)" \
  https://api.sandbox.midtrans.com/v2/status/b5e9c511-f15e-40b8-af5b-1234567890

# 3. Check webhook endpoint
curl -X POST http://localhost:3005/api/midtrans/webhook \
  -H "Content-Type: application/json" \
  -d '{"transaction_status":"capture"}'
```

**Solutions:**

**Solution 1: Fix Midtrans Configuration**
```typescript
// Midtrans service configuration
@Injectable()
export class MidtransService {
  private readonly serverKey: string;
  private readonly clientKey: string;
  private readonly isProduction: boolean;

  constructor() {
    this.serverKey = process.env.MIDTRANS_SERVER_KEY;
    this.clientKey = process.env.MIDTRANS_CLIENT_KEY;
    this.isProduction = process.env.MIDTRANS_ENVIRONMENT === 'production';

    if (!this.serverKey || !this.clientKey) {
      throw new Error('Midtrans keys not configured');
    }
  }

  private getApiUrl(path: string): string {
    const baseUrl = this.isProduction
      ? 'https://api.midtrans.com'
      : 'https://api.sandbox.midtrans.com';
    return `${baseUrl}${path}`;
  }

  async createTransaction(order: {
    orderId: string;
    amount: number;
    customerDetails: any;
    itemDetails: any[];
  }) {
    try {
      const response = await axios.post(
        this.getApiUrl('/v2/charge'),
        {
          transaction_details: {
            order_id: order.orderId,
            gross_amount: order.amount,
          },
          customer_details: order.customerDetails,
          item_details: order.itemDetails,
        },
        {
          auth: {
            username: this.serverKey,
            password: '',
          },
        },
      );

      return response.data;
    } catch (error) {
      console.error('Midtrans API error:', error.response?.data);
      throw new Error('Payment processing failed');
    }
  }

  async verifyNotification(notificationData: any): Promise<boolean> {
    const orderId = notificationData.order_id;
    const statusCode = notificationData.status_code;
    const grossAmount = notificationData.gross_amount;

    try {
      // Get transaction status from Midtrans
      const response = await axios.get(
        this.getApiUrl(`/v2/${orderId}/status`),
        {
          auth: {
            username: this.serverKey,
            password: '',
          },
        },
      );

      const transaction = response.data;

      // Verify notification data
      return (
        transaction.order_id === orderId &&
        transaction.status_code === statusCode &&
        transaction.gross_amount === grossAmount
      );
    } catch (error) {
      console.error('Midtrans verification error:', error);
      return false;
    }
  }
}
```

## Emergency Procedures

### Critical System Down

#### Immediate Response
```bash
#!/bin/bash
# emergency-response.sh

echo "🚨 EMERGENCY RESPONSE PROCEDURE"
echo "=============================="

# 1. Check system status
echo "🔍 Checking system status..."
if ! docker-compose -f docker-compose.prod.yml ps | grep -q "Up"; then
    echo "❌ Services are down - initiating recovery"

    # 2. Try graceful restart
    echo "🔄 Attempting graceful restart..."
    docker-compose -f docker-compose.prod.yml restart

    sleep 30

    # 3. Check if recovery successful
    if docker-compose -f docker-compose.prod.yml ps | grep -q "Up"; then
        echo "✅ Services recovered successfully"
        exit 0
    fi

    # 4. Force restart if graceful failed
    echo "🔄 Graceful restart failed - forcing restart..."
    docker-compose -f docker-compose.prod.yml down
    sleep 10
    docker-compose -f docker-compose.prod.yml up -d

    sleep 60

    # 5. Verify system is back online
    if curl -f http://localhost:3005/health; then
        echo "✅ System recovered with force restart"
    else
        echo "❌ Emergency recovery failed - immediate escalation required"
        send_emergency_alert("System recovery failed - manual intervention required")
        exit 1
    fi
else
    echo "✅ Services are running - checking health"

    # 6. Health check
    if curl -f http://localhost:3005/health; then
        echo "✅ System is healthy"
    else
        echo "⚠️ Services running but health check failed"
        send_emergency_alert("Services unhealthy but running")
    fi
fi

send_emergency_alert() {
    local message="$1"
    echo "🚨 SENDING EMERGENCY ALERT: $message"

    # Send to all alert channels
    curl -X POST "$SLACK_EMERGENCY_WEBHOOK" -d "{\"text\":\"🚨 EMERGENCY: $message\"}"
    curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendMessage" \
        -d "chat_id=$TELEGRAM_EMERGENCY_CHAT_ID" \
        -d "text=🚨 EMERGENCY: $message"

    # Email alert
    echo "$message" | mail -s "🚨 E-learning Emergency" "$EMERGENCY_EMAIL"
}
```

### Database Corruption Recovery

#### Database Recovery Procedure
```bash
#!/bin/bash
# database-recovery.sh

set -e

echo "🔧 DATABASE RECOVERY PROCEDURE"
echo "=============================="

# Configuration
BACKUP_DIR="/home/deploy/backups/database"
RECOVERY_BACKUP="$BACKUP_DIR/emergency/recovery_before_$(date +%Y%m%d_%H%M%S).sql"
DB_CONTAINER="langsungjago_postgres_prod"

# 1. Create emergency backup
echo "📋 Creating emergency backup..."
docker exec $DB_CONTAINER pg_dump -U postgres hackgrowth_db > $RECOVERY_BACKUP

# 2. Stop application to prevent further corruption
echo "⏹️ Stopping application..."
docker-compose -f docker-compose.prod.yml stop app

# 3. Check database integrity
echo "🔍 Checking database integrity..."
docker exec $DB_CONTAINER psql -U postgres -d hackgrowth_db -c "
SELECT
    schemaname,
    tablename,
    attname,
    n_distinct,
    correlation
FROM pg_stats
WHERE schemaname = 'public';
"

# 4. Reindex corrupted tables (if needed)
docker exec $DB_CONTAINER psql -U postgres -d hackgrowth_db -c "
REINDEX DATABASE hackgrowth_db;
"

# 5. Optimize database
docker exec $DB_CONTAINER psql -U postgres -d hackgrowth_db -c "
VACUUM ANALYZE;
"

# 6. Start application
echo "▶️ Starting application..."
docker-compose -f docker-compose.prod.yml start app

# 7. Verify recovery
sleep 30
if curl -f http://localhost:3005/health; then
    echo "✅ Database recovery completed successfully"
    echo "📋 Emergency backup saved at: $RECOVERY_BACKUP"
else
    echo "❌ Database recovery failed - manual intervention required"
    echo "🔄 Attempting to restore from latest backup..."

    LATEST_BACKUP=$(find $BACKUP_DIR -name "db_backup_*.sql.gz" -type f -printf '%T@ %p\n' | sort -n | tail -1 | cut -d' ' -f2-)

    if [ -n "$LATEST_BACKUP" ]; then
        echo "📦 Restoring from: $LATEST_BACKUP"
        gunzip -c "$LATEST_BACKUP" | docker exec -i $DB_CONTAINER psql -U postgres -d hackgrowth_db

        # Restart application
        docker-compose -f docker-compose.prod.yml restart app

        sleep 30
        if curl -f http://localhost:3005/health; then
            echo "✅ Database restored from backup successfully"
        else
            echo "❌ Backup restore also failed - escalating to emergency response team"
            send_emergency_alert("Complete database failure - immediate manual intervention required")
        fi
    fi
fi

echo "🔧 Database recovery procedure completed"
```

## Monitoring & Alert Integration

### Automated Troubleshooting

#### Self-Healing Scripts
```bash
#!/bin/bash
# self-healing.sh

# Configuration
APP_CONTAINER="langsungjago-app-prod"
DB_CONTAINER="langsungjago_postgres_prod"
REDIS_CONTAINER="langsungjago_redis_prod"
HEALTH_URL="http://localhost:3005/health"

# Function to restart service
restart_service() {
    local service="$1"
    local container="$2"

    echo "🔄 Restarting $service..."
    docker restart "$container"
    sleep 30

    if docker ps --filter "name=$container" --filter "status=running" | grep -q "$container"; then
        echo "✅ $service restarted successfully"
        return 0
    else
        echo "❌ $service restart failed"
        return 1
    fi
}

# Function to check and heal application
heal_application() {
    echo "🏥 Checking application health..."

    if ! curl -f --max-time 10 "$HEALTH_URL"; then
        echo "❌ Application unhealthy - attempting self-healing"

        # Try application restart first
        if restart_service "application" "$APP_CONTAINER"; then
            if curl -f --max-time 10 "$HEALTH_URL"; then
                echo "✅ Application self-healed successfully"
                return 0
            fi
        fi

        # Check database dependency
        if ! docker exec "$DB_CONTAINER" pg_isready -U postgres; then
            echo "🔧 Database dependency issue - restarting database"
            restart_service "database" "$DB_CONTAINER"
        fi

        # Check Redis dependency
        if ! docker exec "$REDIS_CONTAINER" redis-cli ping; then
            echo "🔧 Redis dependency issue - restarting Redis"
            restart_service "redis" "$REDIS_CONTAINER"
        fi

        # Final application restart after fixing dependencies
        restart_service "application" "$APP_CONTAINER"

        if curl -f --max-time 10 "$HEALTH_URL"; then
            echo "✅ Application healed after fixing dependencies"
        else
            echo "❌ Self-healing failed - escalating to emergency procedures"
            return 1
        fi
    else
        echo "✅ Application is healthy"
        return 0
    fi
}

# Main execution
heal_application
```

### Troubleshooting Checklist

#### Initial Assessment
- [ ] Identify affected services
- [ ] Check system resource usage
- [ ] Review recent changes
- [ ] Check error logs
- [ ] Verify network connectivity
- [ ] Test database connections

#### Common Issues Checklist
- [ ] Docker container status
- [ ] Port availability
- [ ] SSL certificate validity
- [ ] DNS resolution
- [ ] Firewall rules
- [ ] Environment variables
- [ ] Database connectivity
- [ ] Disk space availability

#### Recovery Steps
- [ ] Stop affected services
- [ ] Clear temporary files
- [ ] Restart dependencies
- [ ] Restart main application
- [ ] Verify health checks
- [ ] Monitor for stability

#### Escalation Criteria
- [ ] Multiple services down
- [ ] Data corruption suspected
- [ ] Security breach detected
- [ ] Recovery procedures failed
- [ ] High impact on users

---

## Quick Reference

### Essential Commands
```bash
# Service Status
docker-compose -f docker-compose.prod.yml ps
docker-compose -f docker-compose.prod.yml logs [service]
docker stats --no-stream

# Health Checks
curl -f http://localhost:3005/health
docker-compose -f docker-compose.prod.yml exec postgres pg_isready -U postgres
docker-compose -f docker-compose.prod.yml exec redis redis-cli ping

# Network Diagnostics
docker network inspect langsungjago-network
docker-compose -f docker-compose.prod.yml exec app ping postgres
netstat -tulpn | grep -E "(80|443|3005|3000)"

# Resource Monitoring
htop
iostat -x 1
df -h
free -h

# Log Analysis
docker-compose -f docker-compose.prod.yml logs --tail=100 app
tail -f /var/log/nginx/error.log
journalctl -u docker -f
```

### Critical Error Messages
- `Container is restarting` - Service startup failure
- `Connection refused` - Network or service unavailable
- `Permission denied` - File system or user permission issue
- `No space left on device` - Disk space exhausted
- `Database connection failed` - Database service issue

### Emergency Contacts
- **Primary DevOps:** [Name] - [Phone] - [Email]
- **Secondary DevOps:** [Name] - [Phone] - [Email]
- **System Administrator:** [Name] - [Phone] - [Email]
- **Development Lead:** [Name] - [Phone] - [Email]

### Recovery Scripts Location
- `/home/deploy/scripts/emergency-response.sh`
- `/home/deploy/scripts/database-recovery.sh`
- `/home/deploy/scripts/self-healing.sh`
- `/home/deploy/scripts/health-monitor.sh`