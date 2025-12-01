# SOP Monitoring & Logging

## Overview

Dokumen ini berisi Standard Operating Procedure (SOP) untuk monitoring dan logging sistem aplikasi E-learning-v3, mencakup health checks, alerting, log management, dan performance monitoring.

## Monitoring Architecture

### Monitoring Stack
```
Application Layer (NestJS + React)
    ↓
Container Layer (Docker)
    ↓
Host Layer (Linux Server)
    ↓
Infrastructure Layer (VPS)
```

### Monitoring Components

#### 1. Application Monitoring
- **Health Checks:** Custom health endpoints
- **Performance Metrics:** Response time, throughput
- **Error Tracking:** Exception rates, error patterns
- **Business Metrics:** User activity, course enrollments

#### 2. Infrastructure Monitoring
- **System Metrics:** CPU, Memory, Disk, Network
- **Container Metrics:** Resource usage, status
- **Database Metrics:** Connections, query performance
- **Cache Metrics:** Hit rates, memory usage

#### 3. Network Monitoring
- **Service Availability:** Uptime, response time
- **SSL Certificates:** Expiry dates, validity
- **Firewall/Security:** Rate limiting, blocked requests
- **Load Balancing:** Traffic distribution

#### 4. Security Monitoring
- **Access Logs:** Failed login attempts
- **Security Events:** Suspicious activities
- **Vulnerability Scanning:** Container images, dependencies
- **Compliance Monitoring:** Data protection requirements

## Health Check Implementation

### Application Health Checks

#### Backend Health Endpoint
```typescript
// src/health/health.controller.ts
import { Controller, Get } from '@nestjs/common';
import { ApiTags, ApiOperation, ApiResponse } from '@nestjs/swagger';
import { HealthCheckService, TypeOrmHealthIndicator, DiskHealthIndicator, MemoryHealthIndicator } from '@nestjs/terminus';
import { RedisHealthIndicator } from './redis.health-indicator';

@ApiTags('health')
@Controller('health')
export class HealthController {
  constructor(
    private health: HealthCheckService,
    private db: TypeOrmHealthIndicator,
    private redis: RedisHealthIndicator,
    private disk: DiskHealthIndicator,
    private memory: MemoryHealthIndicator,
  ) {}

  @Get()
  @ApiOperation({ summary: 'Basic health check' })
  @ApiResponse({ status: 200, description: 'Service is healthy' })
  @ApiResponse({ status: 503, description: 'Service is unhealthy' })
  async check() {
    return this.health.check([
      () => this.db.pingCheck('database'),
      () => this.redis.pingCheck('redis'),
      () => this.disk.checkStorage('storage', { thresholdPercent: 90, path: '/' }),
      () => this.memory.checkHeap('memory_heap', 300 * 1024 * 1024), // 300MB
      () => this.memory.checkRSS('memory_rss', 300 * 1024 * 1024), // 300MB
    ]);
  }

  @Get('liveness')
  @ApiOperation({ summary: 'Liveness probe' })
  async liveness() {
    return {
      status: 'ok',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
    };
  }

  @Get('readiness')
  @ApiOperation({ summary: 'Readiness probe' })
  async readiness() {
    const isDatabaseReady = await this.db.pingCheck('database')
      .then(() => true)
      .catch(() => false);

    const isRedisReady = await this.redis.pingCheck('redis')
      .then(() => true)
      .catch(() => false);

    if (isDatabaseReady && isRedisReady) {
      return {
        status: 'ready',
        timestamp: new Date().toISOString(),
      };
    } else {
      throw new Error('Service not ready');
    }
  }

  @Get('detailed')
  @ApiOperation({ summary: 'Detailed health information' })
  async detailed() {
    return this.health.check([
      () => this.db.pingCheck('database', { timeout: 3000 }),
      () => this.redis.pingCheck('redis', { timeout: 3000 }),
      () => this.disk.checkStorage('storage', { thresholdPercent: 90, path: '/' }),
      () => this.memory.checkHeap('memory_heap', 300 * 1024 * 1024),
      () => this.memory.checkRSS('memory_rss', 300 * 1024 * 1024),
      {
        type: 'custom',
        name: 'api-endpoints',
        status: 'up',
        details: {
          uptime: process.uptime(),
          memoryUsage: process.memoryUsage(),
          cpuUsage: process.cpuUsage(),
          nodeVersion: process.version,
          environment: process.env.NODE_ENV,
        },
      },
    ]);
  }
}
```

#### Custom Redis Health Indicator
```typescript
// src/health/redis.health-indicator.ts
import { Injectable } from '@nestjs/common';
import { HealthCheckError, HealthIndicator, HealthIndicatorResult } from '@nestjs/terminus';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class RedisHealthIndicator extends HealthIndicator {
  constructor(private configService: ConfigService) {
    super();
  }

  async pingCheck(key: string): Promise<HealthIndicatorResult> {
    const isHealthy = await this.checkRedis();
    const result = this.getStatus(key, isHealthy);

    if (isHealthy) {
      return result;
    }

    throw new HealthCheckError('Redis connection failed', result);
  }

  private async checkRedis(): Promise<boolean> {
    try {
      const redis = require('redis');
      const client = redis.createClient({
        url: this.configService.get<string>('REDIS_URL'),
      });

      await client.connect();
      await client.ping();
      await client.disconnect();

      return true;
    } catch (error) {
      return false;
    }
  }
}
```

#### Docker Health Checks
```yaml
# docker-compose.prod.yml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    container_name: langsungjago-app-prod
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3005/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
      mailpit:
        condition: service_started

  postgres:
    image: postgres:16-alpine
    container_name: langsungjago_postgres_prod
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d hackgrowth_db"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: langsungjago_redis_prod
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3

  mailpit:
    image: axllent/mailpit:latest
    container_name: langsungjago_mailpit_prod
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8025/"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### Kubernetes Health Checks (Future)
```yaml
# k8s/deployment.yaml (for future use)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elearning-backend
spec:
  template:
    spec:
      containers:
      - name: backend
        image: elearning/backend:latest
        livenessProbe:
          httpGet:
            path: /health/liveness
            port: 3005
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /health/readiness
            port: 3005
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
        startupProbe:
          httpGet:
            path: /health
            port: 3005
          initialDelaySeconds: 10
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 30
```

## Logging Configuration

### Application Logging

#### NestJS Logging Setup
```typescript
// src/config/logger.config.ts
import { LoggerModule } from 'nestjs-pino';
import { ConfigModule, ConfigService } from '@nestjs/config';

export const LoggerConfig = LoggerModule.forRootAsync({
  imports: [ConfigModule],
  useFactory: (configService: ConfigService) => ({
    pinoHttp: {
      level: configService.get<string>('LOG_LEVEL', 'info'),
      formatters: {
        level: (label) => ({ level: label }),
        log: (object) => ({
          ...object,
          hostname: require('os').hostname(),
          pid: process.pid,
          service: 'elearning-backend',
          version: process.env.APP_VERSION || '1.0.0',
          environment: process.env.NODE_ENV || 'development',
        }),
      },
      timestamp: pino.stdTimeFunctions.isoTime,
      // Custom serialization for request/response
      serializers: {
        req: pino.stdSerializers.req,
        res: pino.stdSerializers.res,
        err: pino.stdSerializers.err,
      },
      // Redact sensitive data
      redact: [
        'req.headers.authorization',
        'req.headers.cookie',
        'req.body.password',
        'req.body.token',
        'req.body.secret',
      ],
      // Development/Production settings
      ...(configService.get<string>('NODE_ENV') === 'development'
        ? {
            transport: {
              target: 'pino-pretty',
              options: {
                colorize: true,
                translateTime: 'HH:MM:ss Z',
                ignore: 'pid,hostname',
              },
            },
          }
        : {}),
    },
  }),
  inject: [ConfigService],
});
```

#### Custom Logger Service
```typescript
// src/common/services/logger.service.ts
import { Injectable, LoggerService } from '@nestjs/common';
import { Logger } from 'nestjs-pino';

@Injectable()
export class CustomLoggerService implements LoggerService {
  constructor(private readonly logger: Logger) {}

  log(message: any, context?: string) {
    this.logger.info({ msg: message, context });
  }

  error(message: any, trace?: string, context?: string) {
    this.logger.error({ msg: message, trace, context });
  }

  warn(message: any, context?: string) {
    this.logger.warn({ msg: message, context });
  }

  debug(message: any, context?: string) {
    this.logger.debug({ msg: message, context });
  }

  verbose(message: any, context?: string) {
    this.logger.trace({ msg: message, context });
  }

  // Custom logging methods
  logApiRequest(req: any, res: any, responseTime: number) {
    this.logger.info({
      event: 'api_request',
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      responseTime: `${responseTime}ms`,
      userAgent: req.headers['user-agent'],
      ip: req.ip,
      userId: req.user?.id,
    });
  }

  logError(error: Error, context?: string, req?: any) {
    this.logger.error({
      event: 'application_error',
      error: {
        name: error.name,
        message: error.message,
        stack: error.stack,
      },
      context,
      request: req ? {
        method: req.method,
        url: req.url,
        headers: req.headers,
        body: req.body,
      } : undefined,
      timestamp: new Date().toISOString(),
    });
  }

  logDatabaseQuery(query: string, duration: number, error?: Error) {
    if (error) {
      this.logger.error({
        event: 'database_error',
        query: this.sanitizeQuery(query),
        duration: `${duration}ms`,
        error: error.message,
      });
    } else if (duration > 1000) {
      this.logger.warn({
        event: 'slow_query',
        query: this.sanitizeQuery(query),
        duration: `${duration}ms`,
      });
    } else {
      this.logger.debug({
        event: 'database_query',
        query: this.sanitizeQuery(query),
        duration: `${duration}ms`,
      });
    }
  }

  logBusinessEvent(event: string, data: any, userId?: string) {
    this.logger.info({
      event: 'business_event',
      businessEvent: event,
      data,
      userId,
      timestamp: new Date().toISOString(),
    });
  }

  private sanitizeQuery(query: string): string {
    // Remove sensitive data from SQL queries
    return query.replace(/('.*?'|".*?")/g, '[REDACTED]');
  }
}
```

#### Database Query Logging
```typescript
// src/common/interceptors/database-logging.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';
import { CustomLoggerService } from '../services/logger.service';

@Injectable()
export class DatabaseLoggingInterceptor implements NestInterceptor {
  constructor(private readonly logger: CustomLoggerService) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const startTime = Date.now();
    const request = context.switchToHttp().getRequest();

    return next.handle().pipe(
      tap({
        next: (response) => {
          const duration = Date.now() - startTime;
          this.logger.logApiRequest(request, response, duration);
        },
        error: (error) => {
          const duration = Date.now() - startTime;
          this.logger.logError(error, 'API_REQUEST', request);
        },
      }),
    );
  }
}
```

### Docker Logging Configuration

#### Docker Compose Logging
```yaml
# docker-compose.prod.yml
version: '3.8'

x-logging: &default-logging
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"
    labels: "service=elearning"

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "5"
        labels: "service=app"
    environment:
      - LOG_LEVEL=info
      - LOG_FORMAT=json

  postgres:
    image: postgres:16-alpine
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
        labels: "service=postgres"

  redis:
    image: redis:7-alpine
    logging:
      driver: "json-file"
      options:
        max-size: "5m"
        max-file: "3"
        labels: "service=redis"

  nginx:
    image: nginx:alpine
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "5"
        labels: "service=nginx"
```

#### Docker Daemon Logging Configuration
```json
// /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "10"
  },
  "storage-driver": "overlay2",
  "labels": ["environment=production", "application=elearning"]
}
```

### Nginx Logging

#### Custom Log Format
```nginx
# /etc/nginx/nginx.conf
http {
    # JSON log format for structured logging
    log_format json_combined escape=json
        '{'
        '"time_local":"$time_local",'
        '"remote_addr":"$remote_addr",'
        '"remote_user":"$remote_user",'
        '"request":"$request",'
        '"status": "$status",'
        '"body_bytes_sent":"$body_bytes_sent",'
        '"request_time":"$request_time",'
        '"http_referrer":"$http_referer",'
        '"http_user_agent":"$http_user_agent",'
        '"request_id":"$request_id",'
        '"upstream_addr":"$upstream_addr",'
        '"upstream_status":"$upstream_status",'
        '"upstream_response_time":"$upstream_response_time"'
        '}';

    # Application access log
    access_log /var/log/nginx/elearning_access.log json_combined;

    # Error log with JSON format
    error_log /var/log/nginx/elearning_error.log warn;

    # Separate log for API requests
    log_format api_json escape=json
        '{'
        '"timestamp":"$time_iso8601",'
        '"method":"$request_method",'
        '"uri":"$uri",'
        '"status":"$status",'
        '"response_time":"$request_time",'
        '"upstream_time":"$upstream_response_time",'
        '"remote_addr":"$remote_addr",'
        '"user_agent":"$http_user_agent",'
        '"request_id":"$request_id",'
        '"user_id":"$cookie_user_id"'
        '}';

    # Rate limiting log
    log_format ratelimit escape=json
        '{'
        '"timestamp":"$time_iso8601",'
        '"event":"rate_limit_exceeded",'
        '"remote_addr":"$remote_addr",'
        '"request":"$request",'
        '"zone":"$limit_req_status",'
        '"request_id":"$request_id"'
        '}';

    server {
        # Generate unique request ID
        set $request_id $request_id;

        # API specific logging
        location /api/ {
            access_log /var/log/nginx/api_access.log api_json;

            # Rate limiting
            limit_req_status 429;
            limit_req_log_level warn;
        }

        # Rate limiting logging
        error_log /var/log/nginx/rate_limit.log ratelimit;
    }
}
```

## Log Collection & Analysis

### Log Aggregation with ELK Stack

#### Elasticsearch Configuration
```yaml
# docker-compose.elk.yml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms1g -Xmx1g
      - xpack.security.enabled=false
      - xpack.security.enrollment.enabled=false
    ports:
      - "9200:9200"
      - "9300:9300"
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data
      - ./elasticsearch/config:/usr/share/elasticsearch/config
    networks:
      - elk

  logstash:
    image: docker.elastic.co/logstash/logstash:8.11.0
    container_name: logstash
    ports:
      - "5044:5044"
      - "5000:5000/tcp"
      - "5000:5000/udp"
      - "9600:9600"
    environment:
      LS_JAVA_OPTS: "-Xmx1g -Xms1g"
    volumes:
      - ./logstash/config:/usr/share/logstash/pipeline
      - ./logstash/logstash.yml:/usr/share/logstash/config/logstash.yml
    networks:
      - elk
    depends_on:
      - elasticsearch

  kibana:
    image: docker.elastic.co/kibana/kibana:8.11.0
    container_name: kibana
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
      - SERVER_NAME=kibana.local
    networks:
      - elk
    depends_on:
      - elasticsearch

  filebeat:
    image: docker.elastic.co/beats/filebeat:8.11.0
    container_name: filebeat
    user: root
    volumes:
      - ./filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /var/log:/var/log:ro
    environment:
      - ELASTICSEARCH_HOST=elasticsearch:9200
      - KIBANA_HOST=kibana:5601
    networks:
      - elk
    depends_on:
      - elasticsearch

volumes:
  elasticsearch_data:

networks:
  elk:
    driver: bridge
```

#### Logstash Pipeline Configuration
```ruby
# logstash/config/01-inputs.conf
input {
  beats {
    port => 5044
  }

  # Direct Docker logs
  tcp {
    port => 5000
    codec => json_lines
  }
}

# logstash/config/20-filters.conf
filter {
  # Parse JSON logs
  if [message] {
    json {
      source => "message"
      target => "parsed"
    }
  }

  # Docker container logs
  if [container] {
    mutate {
      add_field => {
        "service" => "%{container.name}"
        "container_id" => "%{container.id}"
        "environment" => "production"
      }
    }
  }

  # Nginx access logs
  if [fields][service] == "nginx" and [log][file][path] =~ "access" {
    json {
      source => "message"
    }

    date {
      match => [ "time_local", "dd/MMM/yyyy:HH:mm:ss Z" ]
    }

    mutate {
      convert => {
        "status" => "integer"
        "body_bytes_sent" => "integer"
        "request_time" => "float"
        "upstream_response_time" => "float"
      }
      add_field => {
        "log_type" => "nginx_access"
        "service" => "nginx"
      }
    }
  }

  # Application logs
  if [service] == "langsungjago-app-prod" {
    json {
      source => "message"
    }

    date {
      match => [ "timestamp", "ISO8601" ]
    }

    mutate {
      add_field => {
        "log_type" => "application"
        "service" => "backend"
      }
    }
  }

  # Database logs
  if [service] == "langsungjago_postgres_prod" {
    grok {
      match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} \[%{DATA:pid}\] %{LOGLEVEL:level}: %{GREEDYDATA:message}" }
    }

    mutate {
      add_field => {
        "log_type" => "database"
        "service" => "postgres"
      }
    }
  }

  # Remove temporary fields
  mutate {
    remove_field => ["host", "agent", "ecs", "input", "log"]
  }
}

# logstash/config/30-outputs.conf
output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "elearning-logs-%{+YYYY.MM.dd}"
    template_name => "elearning"
    template_pattern => "elearning-*"
    template => {
      "index_patterns" => ["elearning-*"],
      "settings" => {
        "number_of_shards" => 1,
        "number_of_replicas" => 0
      },
      "mappings" => {
        "properties" => {
          "@timestamp" => { "type" => "date" },
          "timestamp" => { "type" => "date" },
          "level" => { "type" => "keyword" },
          "service" => { "type" => "keyword" },
          "environment" => { "type" => "keyword" },
          "log_type" => { "type" => "keyword" },
          "status" => { "type" => "integer" },
          "response_time" => { "type" => "float" }
        }
      }
    }
  }

  # Debug output (remove in production)
  stdout {
    codec => rubydebug
  }
}
```

#### Filebeat Configuration
```yaml
# filebeat/filebeat.yml
filebeat.inputs:
- type: container
  paths:
    - '/var/lib/docker/containers/*/*.log'
  processors:
    - add_docker_metadata:
        host: "unix:///var/run/docker.sock"
    - decode_json_fields:
        fields: ["message"]
        target: ""
        overwrite_keys: true
    - timestamp:
        field: time
        layouts:
          - '2006-01-02T15:04:05.000Z'
        test:
          - '2023-12-01T10:15:30.000Z'

- type: log
  enabled: true
  paths:
    - /var/log/nginx/*.log
  fields:
    service: nginx
    environment: production
  fields_under_root: true

- type: log
  enabled: true
  paths:
    - /home/deploy/E-learning-v3/_Backend/logs/*.log
  fields:
    service: backend
    environment: production
  fields_under_root: true

output.logstash:
  hosts: ["logstash:5044"]

processors:
  - add_host_metadata:
      when.not.contains.tags: forwarded
  - add_cloud_metadata: ~
  - add_docker_metadata: ~

logging.level: info
logging.to_files: true
logging.files:
  path: /var/log/filebeat
  name: filebeat
  keepfiles: 7
  permissions: 0644
```

## Monitoring Scripts

### System Health Monitor
```bash
#!/bin/bash
# scripts/health-monitor.sh

set -e

# Configuration
APP_DIR="/home/deploy/E-learning-v3"
LOG_FILE="/var/log/elearning-monitor.log"
SLACK_WEBHOOK="$SLACK_MONITORING_WEBHOOK"
TELEGRAM_BOT_TOKEN="$TELEGRAM_BOT_TOKEN"
TELEGRAM_CHAT_ID="$TELEGRAM_CHAT_ID"

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

# Logging function
log_message() {
    local level="$1"
    local message="$2"
    local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo -e "[$timestamp] [$level] $message" | tee -a "$LOG_FILE"
}

# Send alert function
send_alert() {
    local severity="$1"
    local message="$2"

    log_message "ALERT" "$severity: $message"

    # Send to Slack
    if [ -n "$SLACK_WEBHOOK" ]; then
        curl -X POST -H 'Content-type: application/json' \
            --data "{\"text\":\"🚨 E-learning Alert [$severity]: $message\"}" \
            "$SLACK_WEBHOOK" 2>/dev/null
    fi

    # Send to Telegram
    if [ -n "$TELEGRAM_BOT_TOKEN" ] && [ -n "$TELEGRAM_CHAT_ID" ]; then
        curl -s "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendMessage" \
            -d "chat_id=$TELEGRAM_CHAT_ID" \
            -d "text=🚨 E-learning Alert [$severity]: $message" \
            2>/dev/null
    fi
}

# Check Docker services
check_docker_services() {
    echo -e "${YELLOW}Checking Docker services...${NC}"

    local services=("langsungjago-app-prod" "langsungjago_postgres_prod" "langsungjago_redis_prod" "langsungjago_mailpit_prod")
    local failed_services=()

    for service in "${services[@]}"; do
        if docker ps --filter "name=$service" --filter "status=running" | grep -q "$service"; then
            local status=$(docker inspect --format='{{.State.Health.Status}}' "$service" 2>/dev/null || echo "unknown")
            if [ "$status" = "healthy" ] || [ "$status" = "unknown" ]; then
                echo -e "  ${GREEN}✅ $service: Running${NC}"
                log_message "INFO" "$service is running and healthy"
            else
                echo -e "  ${RED}❌ $service: Unhealthy ($status)${NC}"
                failed_services+=("$service (unhealthy)")
            fi
        else
            echo -e "  ${RED}❌ $service: Not running${NC}"
            failed_services+=("$service (not running)")
        fi
    done

    if [ ${#failed_services[@]} -gt 0 ]; then
        send_alert "CRITICAL" "Docker services failed: ${failed_services[*]}"
        return 1
    fi

    return 0
}

# Check application health endpoints
check_application_health() {
    echo -e "${YELLOW}Checking application health...${NC}"

    local endpoints=(
        "http://localhost:3005/health"
        "http://localhost:3005/health/liveness"
        "http://localhost:3005/health/readiness"
    )

    for endpoint in "${endpoints[@]}"; do
        if curl -f -s --max-time 10 "$endpoint" > /dev/null; then
            echo -e "  ${GREEN}✅ $endpoint: Healthy${NC}"
            log_message "INFO" "$endpoint is responding correctly"
        else
            echo -e "  ${RED}❌ $endpoint: Failed${NC}"
            send_alert "CRITICAL" "Application health check failed for $endpoint"
            return 1
        fi
    done

    return 0
}

# Check resource usage
check_resource_usage() {
    echo -e "${YELLOW}Checking resource usage...${NC}"

    # CPU usage
    local cpu_usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
    if (( $(echo "$cpu_usage > 80" | bc -l) )); then
        echo -e "  ${YELLOW}⚠️ CPU usage: ${cpu_usage}% (High)${NC}"
        send_alert "WARNING" "High CPU usage: ${cpu_usage}%"
    else
        echo -e "  ${GREEN}✅ CPU usage: ${cpu_usage}%${NC}"
    fi

    # Memory usage
    local memory_usage=$(free | grep Mem | awk '{printf "%.1f", $3/$2 * 100.0}')
    if (( $(echo "$memory_usage > 80" | bc -l) )); then
        echo -e "  ${YELLOW}⚠️ Memory usage: ${memory_usage}% (High)${NC}"
        send_alert "WARNING" "High memory usage: ${memory_usage}%"
    else
        echo -e "  ${GREEN}✅ Memory usage: ${memory_usage}%${NC}"
    fi

    # Disk usage
    local disk_usage=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
    if [ "$disk_usage" -gt 85 ]; then
        echo -e "  ${RED}❌ Disk usage: ${disk_usage}% (Critical)${NC}"
        send_alert "CRITICAL" "Low disk space: ${disk_usage}%"
    elif [ "$disk_usage" -gt 80 ]; then
        echo -e "  ${YELLOW}⚠️ Disk usage: ${disk_usage}% (High)${NC}"
        send_alert "WARNING" "High disk usage: ${disk_usage}%"
    else
        echo -e "  ${GREEN}✅ Disk usage: ${disk_usage}%${NC}"
    fi

    # Docker container resources
    echo -e "${YELLOW}Container resource usage:${NC}"
    docker stats --no-stream --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}\t{{.BlockIO}}"
}

# Check SSL certificates
check_ssl_certificates() {
    echo -e "${YELLOW}Checking SSL certificates...${NC}"

    local domains=("langsungjago.com" "www.langsungjago.com" "api.langsungjago.com")
    local failed_certs=()

    for domain in "${domains[@]}"; do
        local expiry_date=$(echo | openssl s_client -servername "$domain" -connect "$domain:443" 2>/dev/null | openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2)

        if [ -n "$expiry_date" ]; then
            local expiry_epoch=$(date -d "$expiry_date" +%s)
            local current_epoch=$(date +%s)
            local days_until_expiry=$(( (expiry_epoch - current_epoch) / 86400 ))

            if [ "$days_until_expiry" -lt 7 ]; then
                echo -e "  ${RED}❌ $domain: Expires in $days_until_expiry days (Critical)${NC}"
                failed_certs+=("$domain expires in $days_until_expiry days")
            elif [ "$days_until_expiry" -lt 30 ]; then
                echo -e "  ${YELLOW}⚠️ $domain: Expires in $days_until_expiry days (Warning)${NC}"
                send_alert "WARNING" "SSL certificate for $domain expires in $days_until_expiry days"
            else
                echo -e "  ${GREEN}✅ $domain: Expires in $days_until_expiry days${NC}"
            fi
        else
            echo -e "  ${RED}❌ $domain: Certificate check failed${NC}"
            failed_certs+=("$domain certificate check failed")
        fi
    done

    if [ ${#failed_certs[@]} -gt 0 ]; then
        send_alert "CRITICAL" "SSL certificate issues: ${failed_certs[*]}"
        return 1
    fi

    return 0
}

# Check network connectivity
check_network_connectivity() {
    echo -e "${YELLOW}Checking network connectivity...${NC}"

    # Check internet connectivity
    if ping -c 1 8.8.8.8 > /dev/null 2>&1; then
        echo -e "  ${GREEN}✅ Internet: Connected${NC}"
    else
        echo -e "  ${RED}❌ Internet: Disconnected${NC}"
        send_alert "CRITICAL" "No internet connectivity"
        return 1
    fi

    # Check DNS resolution
    if nslookup langsungjago.com > /dev/null 2>&1; then
        echo -e "  ${GREEN}✅ DNS: Working${NC}"
    else
        echo -e "  ${RED}❌ DNS: Failed${NC}"
        send_alert "CRITICAL" "DNS resolution failed"
        return 1
    fi

    # Check port accessibility
    local ports=("80" "443" "3005" "3000")
    for port in "${ports[@]}"; do
        if nc -z localhost "$port" 2>/dev/null; then
            echo -e "  ${GREEN}✅ Port $port: Open${NC}"
        else
            echo -e "  ${RED}❌ Port $port: Closed${NC}"
            send_alert "WARNING" "Port $port is not accessible"
        fi
    done

    return 0
}

# Check database connectivity
check_database_connectivity() {
    echo -e "${YELLOW}Checking database connectivity...${NC}"

    # Check PostgreSQL
    if docker exec langsungjago_postgres_prod pg_isready -U postgres > /dev/null 2>&1; then
        echo -e "  ${GREEN}✅ PostgreSQL: Connected${NC}"

        # Check database size
        local db_size=$(docker exec langsungjago_postgres_prod psql -U postgres -d hackgrowth_db -t -c "SELECT pg_size_pretty(pg_database_size('hackgrowth_db'));" | xargs)
        echo -e "    Database size: $db_size"
    else
        echo -e "  ${RED}❌ PostgreSQL: Disconnected${NC}"
        send_alert "CRITICAL" "PostgreSQL database is not accessible"
        return 1
    fi

    # Check Redis
    if docker exec langsungjago_redis_prod redis-cli ping > /dev/null 2>&1; then
        echo -e "  ${GREEN}✅ Redis: Connected${NC}"

        # Check Redis memory usage
        local redis_memory=$(docker exec langsungjago_redis_prod redis-cli info memory | grep used_memory_human | cut -d: -f2 | tr -d '\r')
        echo -e "    Redis memory usage: $redis_memory"
    else
        echo -e "  ${RED}❌ Redis: Disconnected${NC}"
        send_alert "CRITICAL" "Redis cache is not accessible"
        return 1
    fi

    return 0
}

# Main monitoring function
main() {
    echo -e "${YELLOW}=== E-learning System Health Monitor ===${NC}"
    echo "Time: $(date '+%Y-%m-%d %H:%M:%S')"
    echo ""

    local exit_code=0

    # Run all checks
    check_docker_services || exit_code=1
    echo ""

    check_application_health || exit_code=1
    echo ""

    check_resource_usage
    echo ""

    check_ssl_certificates || exit_code=1
    echo ""

    check_network_connectivity || exit_code=1
    echo ""

    check_database_connectivity || exit_code=1
    echo ""

    # Summary
    if [ $exit_code -eq 0 ]; then
        echo -e "${GREEN}✅ All health checks passed${NC}"
        log_message "INFO" "All health checks passed successfully"
    else
        echo -e "${RED}❌ Some health checks failed${NC}"
        log_message "ERROR" "Some health checks failed"
    fi

    echo "Health check completed at $(date '+%Y-%m-%d %H:%M:%S')"
    return $exit_code
}

# Run main function
main "$@"
```

### Log Rotation Script
```bash
#!/bin/bash
# scripts/log-rotation.sh

set -e

# Configuration
LOG_DIR="/var/log"
APP_LOG_DIR="/home/deploy/E-learning-v3/_Backend/logs"
RETENTION_DAYS=30
NGINX_RETENTION_DAYS=7

echo "📋 Starting log rotation - $(date)"

# Function to rotate logs
rotate_logs() {
    local log_path="$1"
    local retention="$2"
    local pattern="$3"

    echo "🔄 Rotating logs in $log_path (retention: $retention days)"

    if [ -d "$log_path" ]; then
        find "$log_path" -name "$pattern" -type f -mtime "+$retention" -delete
        echo "  ✅ Cleaned up logs older than $retention days"
    else
        echo "  ⚠️ Directory $log_path does not exist"
    fi
}

# Rotate application logs
echo "📄 Rotating application logs..."
rotate_logs "$APP_LOG_DIR" "$RETENTION_DAYS" "*.log"
rotate_logs "$APP_LOG_DIR" "$RETENTION_DAYS" "*.log.*"

# Rotate Nginx logs
echo "🌐 Rotating Nginx logs..."
rotate_logs "$LOG_DIR/nginx" "$NGINX_RETENTION_DAYS" "*.log"

# Rotate Docker logs
echo "🐳 Rotating Docker logs..."
docker system prune -f --volumes > /dev/null 2>&1 || true
docker volume prune -f > /dev/null 2>&1 || true

# Rotate system logs
echo "🖥️ Rotating system logs"
if command -v logrotate &> /dev/null; then
    sudo logrotate -f /etc/logrotate.conf
    echo "  ✅ System log rotation completed"
fi

# Check disk space after rotation
echo "💾 Checking disk space..."
disk_usage=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ "$disk_usage" -gt 80 ]; then
    echo "  ⚠️ Disk usage still high: ${disk_usage}%"

    # Force cleanup if needed
    if [ "$disk_usage" -gt 90 ]; then
        echo "  🚨 Forcing aggressive cleanup..."
        find "$APP_LOG_DIR" -name "*.log*" -type f -mtime +7 -delete
        docker system prune -af > /dev/null 2>&1 || true
    fi
else
    echo "  ✅ Disk usage: ${disk_usage}%"
fi

# Compress large log files
echo "🗜️ Compressing large log files..."
find "$APP_LOG_DIR" -name "*.log" -size +10M -exec gzip {} \;
find "$LOG_DIR/nginx" -name "*.log" -size +50M -exec gzip {} \;

echo "✅ Log rotation completed successfully"
```

### Automated Setup
```bash
# scripts/setup-monitoring.sh

set -e

echo "🔧 Setting up monitoring and logging..."

# Create necessary directories
mkdir -p /var/log/elearning
mkdir -p /home/deploy/scripts
mkdir -p /home/deploy/backups/monitoring

# Copy monitoring scripts
cp scripts/health-monitor.sh /home/deploy/scripts/
cp scripts/log-rotation.sh /home/deploy/scripts/
cp scripts/backup-monitor.sh /home/deploy/scripts/

# Make scripts executable
chmod +x /home/deploy/scripts/*.sh

# Set up cron jobs
echo "⏰ Setting up cron jobs..."
crontab -l > /tmp/current_cron 2>/dev/null || true

# Add monitoring cron jobs
cat >> /tmp/current_cron << 'EOF'

# E-learning Monitoring and Logging
# Health check every 5 minutes
*/5 * * * * /home/deploy/scripts/health-monitor.sh

# Log rotation daily at 2 AM
0 2 * * * /home/deploy/scripts/log-rotation.sh

# Backup monitoring daily at 3 AM
0 3 * * * /home/deploy/scripts/backup-monitor.sh

# Docker cleanup weekly on Sunday at 4 AM
0 4 * * 0 docker system prune -f && docker volume prune -f

EOF

# Install crontab
crontab /tmp/current_cron
rm /tmp/current_cron

echo "✅ Monitoring setup completed"

# Test health monitor script
echo "🧪 Testing health monitor..."
/home/deploy/scripts/health-monitor.sh

echo "🎉 Monitoring and logging setup is complete!"
echo "📋 Scheduled tasks:"
echo "  - Health checks: Every 5 minutes"
echo "  - Log rotation: Daily at 2 AM"
echo "  - Backup monitoring: Daily at 3 AM"
echo "  - Docker cleanup: Weekly on Sunday at 4 AM"
```

## Alerting Configuration

### Slack Integration
```bash
# scripts/slack-alert.sh

#!/bin/bash

send_slack_alert() {
    local severity="$1"
    local message="$2"
    local webhook_url="$SLACK_WEBHOOK_URL"

    if [ -z "$webhook_url" ]; then
        echo "Slack webhook URL not configured"
        return 1
    fi

    # Color codes for different severities
    local color="good"  # green
    case "$severity" in
        "CRITICAL") color="danger" ;;  # red
        "WARNING") color="warning" ;;   # yellow
        "INFO") color="good" ;;        # green
    esac

    # Create payload
    local payload=$(cat <<EOF
{
    "attachments": [
        {
            "color": "$color",
            "title": "E-learning System Alert",
            "text": "$message",
            "fields": [
                {
                    "title": "Severity",
                    "value": "$severity",
                    "short": true
                },
                {
                    "title": "Server",
                    "value": "$(hostname)",
                    "short": true
                },
                {
                    "title": "Timestamp",
                    "value": "$(date '+%Y-%m-%d %H:%M:%S')",
                    "short": true
                }
            ],
            "footer": "E-learning Monitoring",
            "ts": $(date +%s)
        }
    ]
}
EOF
)

    # Send to Slack
    curl -X POST -H 'Content-type: application/json' \
        --data "$payload" \
        "$webhook_url"
}
```

### Telegram Integration
```bash
# scripts/telegram-alert.sh

#!/bin/bash

send_telegram_alert() {
    local message="$1"
    local bot_token="$TELEGRAM_BOT_TOKEN"
    local chat_id="$TELEGRAM_CHAT_ID"

    if [ -z "$bot_token" ] || [ -z "$chat_id" ]; then
        echo "Telegram bot token or chat ID not configured"
        return 1
    fi

    # Format message with markdown
    local formatted_message="🚨 *E-learning System Alert*

$message

*Server:* $(hostname)
*Timestamp:* $(date '+%Y-%m-%d %H:%M:%S')"

    # Send to Telegram
    curl -s -X POST "https://api.telegram.org/bot$bot_token/sendMessage" \
        -d chat_id="$chat_id" \
        -d text="$formatted_message" \
        -d parse_mode="Markdown"
}
```

## Performance Monitoring

### Application Performance Monitoring
```typescript
// src/monitoring/performance.monitor.ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { Logger } from 'nestjs-pino';

@Injectable()
export class PerformanceMonitor implements OnModuleInit {
  private readonly logger = new Logger(PerformanceMonitor.name);
  private metrics: Map<string, any> = new Map();

  onModuleInit() {
    this.startMetricsCollection();
  }

  private startMetricsCollection() {
    setInterval(() => {
      this.collectSystemMetrics();
      this.collectApplicationMetrics();
    }, 60000); // Collect every minute
  }

  private collectSystemMetrics() {
    const memUsage = process.memoryUsage();
    const cpuUsage = process.cpuUsage();

    this.metrics.set('memory', {
      rss: memUsage.rss,
      heapTotal: memUsage.heapTotal,
      heapUsed: memUsage.heapUsed,
      external: memUsage.external,
    });

    this.metrics.set('cpu', {
      user: cpuUsage.user,
      system: cpuUsage.system,
    });

    // Log memory warnings
    const memoryUsagePercent = (memUsage.heapUsed / memUsage.heapTotal) * 100;
    if (memoryUsagePercent > 80) {
      this.logger.warn(`High memory usage: ${memoryUsagePercent.toFixed(2)}%`);
    }
  }

  private collectApplicationMetrics() {
    // This would integrate with your actual metrics collection
    // For example: active connections, request rates, etc.
  }

  recordApiCall(method: string, endpoint: string, duration: number, statusCode: number) {
    this.logger.info({
      event: 'api_call',
      method,
      endpoint,
      duration: `${duration}ms`,
      statusCode,
    });

    // Alert on slow responses
    if (duration > 5000) {
      this.logger.warn(`Slow API response: ${method} ${endpoint} took ${duration}ms`);
    }
  }

  getMetrics() {
    return Object.fromEntries(this.metrics);
  }
}
```

## Troubleshooting Scripts

### Quick Diagnostics
```bash
#!/bin/bash
# scripts/quick-diagnostics.sh

echo "🔍 Quick System Diagnostics - $(date)"
echo "=================================="

# System Overview
echo "📊 System Overview:"
echo "  Uptime: $(uptime -p 2>/dev/null || echo 'N/A')"
echo "  Load: $(uptime | awk -F'load average:' '{print $2}')"
echo "  Users: $(who | wc -l) active users"
echo ""

# Service Status
echo "🐳 Docker Services:"
docker-compose -f docker-compose.prod.yml ps
echo ""

# Recent Errors
echo "❌ Recent Errors (last hour):"
journalctl --since "1 hour ago" --priority=err --no-pager | tail -10
echo ""

# Disk Space
echo "💾 Disk Usage:"
df -h | grep -E '^/dev/' | awk '$5 > 80 {print "⚠️ " $0 " (High)"; next} {print "✅ " $0}'
echo ""

# Memory Usage
echo "🧠 Memory Usage:"
free -h | grep -E '^Mem:|^Swap:' | while read line; do
    if echo "$line" | grep -q "Mem:"; then
        used=$(echo "$line" | awk '{print $3}')
        total=$(echo "$line" | awk '{print $2}')
        echo "  RAM: $used / $total"
    fi
    if echo "$line" | grep -q "Swap:"; then
        used=$(echo "$line" | awk '{print $3}')
        total=$(echo "$line" | awk '{print $2}')
        if [ "$used" != "0B" ]; then
            echo "  ⚠️ Swap: $used / $total (Swap in use)"
        else
            echo "  ✅ Swap: $used / $total"
        fi
    fi
done
echo ""

# Network Connections
echo "🌐 Network Connections:"
ss -tuln | grep -E ":(80|443|3005|3000|5173)" | while read line; do
    port=$(echo "$line" | awk '{print $5}' | cut -d: -f2)
    state=$(echo "$line" | awk '{print $2}')
    if [ "$state" = "LISTEN" ]; then
        echo "  ✅ Port $port: Listening"
    fi
done
echo ""

# Recent Deployments
echo "🚀 Recent Deployments:"
git -C /home/deploy/E-learning-v3 log --oneline --since "1 week ago" | head -5
echo ""

# Last Backup Status
echo "💾 Last Backup Status:"
latest_backup=$(find /home/deploy/backups/database -name "db_backup_*.sql.gz" -type f -printf '%T@ %p\n' | sort -n | tail -1 | cut -d' ' -f2-)
if [ -n "$latest_backup" ]; then
    backup_age=$(( ($(date +%s) - $(stat -c %Y "$latest_backup")) / 86400 ))
    if [ $backup_age -lt 2 ]; then
        echo "  ✅ Database backup: $backup_age days old"
    else
        echo "  ⚠️ Database backup: $backup_age days old"
    fi
else
    echo "  ❌ No database backups found"
fi
echo ""

echo "✅ Quick diagnostics completed"
```

## Documentation & Maintenance

### Monitoring Runbook

#### Daily Checks
- [ ] Review health monitor alerts
- [ ] Check system resource usage
- [ ] Verify backup completion
- [ ] Review application error logs
- [ ] Check SSL certificate status

#### Weekly Reviews
- [ ] Analyze performance trends
- [ ] Review log retention policies
- [ ] Test alerting systems
- [ ] Update monitoring dashboards
- [ ] Review security logs

#### Monthly Maintenance
- [ ] Update monitoring thresholds
- [ ] Test backup and restore procedures
- [ ] Review and rotate alerting contacts
- [ ] Update documentation
- [ ] Performance optimization review

### Contact Information
- **Primary Monitoring Contact:** [Name] - [Phone] - [Email]
- **Secondary Monitoring Contact:** [Name] - [Phone] - [Email]
- **On-call Engineer:** [Name] - [Phone] - [Email]
- **System Administrator:** [Name] - [Phone] - [Email]

### Escalation Procedures

#### Severity Levels
- **P0 - Critical:** System down, data loss, security breach (Response: 15 minutes)
- **P1 - High:** Major functionality impacted (Response: 1 hour)
- **P2 - Medium:** Partial functionality affected (Response: 4 hours)
- **P3 - Low:** Minor issues, documentation requests (Response: 24 hours)

#### Escalation Matrix
1. **Level 1:** Monitoring Analyst → System Administrator
2. **Level 2:** System Administrator → DevOps Engineer
3. **Level 3:** DevOps Engineer → Development Team Lead
4. **Level 4:** Development Team Lead → Management

---

## Appendix: Quick Reference

### Essential Commands
```bash
# Health monitoring
./scripts/health-monitor.sh

# Log rotation
./scripts/log-rotation.sh

# Backup monitoring
./scripts/backup-monitor.sh

# Quick diagnostics
./scripts/quick-diagnostics.sh

# Docker container monitoring
docker stats --no-stream
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# System resource monitoring
htop
iotop
nethogs

# Application logs
docker-compose logs -f app
docker-compose logs -f postgres
docker-compose logs -f redis

# Nginx logs
tail -f /var/log/nginx/elearning_access.log
tail -f /var/log/nginx/elearning_error.log

# System logs
journalctl -f -u docker
journalctl -f -u nginx
```

### Monitoring Paths
- **Application logs:** `/home/deploy/E-learning-v3/_Backend/logs/`
- **Nginx logs:** `/var/log/nginx/`
- **System logs:** `/var/log/`
- **Docker logs:** `/var/lib/docker/containers/`
- **Monitoring scripts:** `/home/deploy/scripts/`
- **Backup logs:** `/home/deploy/backups/`

### Configuration Files
- `docker-compose.prod.yml` - Production services configuration
- `/etc/nginx/sites-available/langsungjago.com` - Nginx configuration
- `/etc/ufw/rules.v4` - Firewall rules
- `/etc/logrotate.d/` - Log rotation rules
- `/etc/crontab` - Scheduled tasks
- `/etc/docker/daemon.json` - Docker daemon configuration

### Monitoring Metrics
- **CPU:** < 80% normal, > 90% critical
- **Memory:** < 80% normal, > 90% critical
- **Disk:** < 80% normal, > 95% critical
- **Response Time:** < 500ms normal, > 5s critical
- **Uptime:** > 99.9% target
- **Error Rate:** < 1% normal, > 5% critical