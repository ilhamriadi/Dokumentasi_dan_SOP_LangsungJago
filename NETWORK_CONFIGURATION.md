# Network Configuration Guide

## Overview

Dokumen ini berisi panduan lengkap untuk konfigurasi jaringan aplikasi E-learning-v3, mencakup Docker networking, reverse proxy configuration, SSL setup, dan security hardening.

## Network Architecture

### Network Topology
```
Internet
    ↓
[Firewall/UFW]
    ↓
[Load Balancer] (Optional)
    ↓
[Nginx Reverse Proxy] (Port 80, 443)
    ↓
[Docker Network] (langsungjago-network)
    ├── Backend API (Port 3005)
    ├── Frontend App (Port 3000/5173)
    ├── PostgreSQL (Port 5432)
    ├── Redis (Port 6379)
    └── Mailpit (Port 1025, 8025)
```

### Network Components

#### External Networks
- **langsungjago-network:** Docker bridge network untuk inter-container communication
- **host:** Host network untuk system services
- **bridge:** Default Docker bridge network

#### Port Mappings
```
Host Port → Container Port → Service
35432    → 5432          → PostgreSQL
36379    → 6379          → Redis
8025     → 8025          → Mailpit Web UI
1025     → 1025          → Mailpit SMTP
3005     → 3005          → Backend API
3000     → 3000          → Frontend Production
5173     → 5173          → Frontend Development
80       → Nginx         → HTTP (External)
443      → Nginx         → HTTPS (External)
```

## Docker Network Configuration

### External Network Setup

#### Create Docker Network
```bash
# Create external bridge network
docker network create langsungjago-network

# Verify network creation
docker network ls | grep langsungjago

# Inspect network details
docker network inspect langsungjago-network
```

#### Network Configuration Details
```bash
# Show network configuration
docker network inspect langsungjago-network | jq '.[0]'

# Expected output:
{
  "Name": "langsungjago-network",
  "Driver": "bridge",
  "Scope": "local",
  "EnableIPv6": false,
  "IPAM": {
    "Driver": "default",
    "Config": [
      {
        "Subnet": "172.20.0.0/16",
        "Gateway": "172.20.0.1"
      }
    ]
  },
  "Containers": {},
  "Options": {}
}
```

#### Custom Network Configuration
```bash
# Create network with custom subnet
docker network create \
  --driver bridge \
  --subnet=172.20.0.0/16 \
  --gateway=172.20.0.1 \
  --opt com.docker.network.bridge.name=langsungjago-br \
  langsungjago-network

# Create network with specific IP range
docker network create \
  --driver bridge \
  --subnet=172.20.0.0/24 \
  --ip-range=172.20.0.128/25 \
  --gateway=172.20.0.1 \
  langsungjago-network
```

#### Docker Compose Network Configuration
```yaml
# docker-compose.yml
version: '3.8'

networks:
  langsungjago-network:
    external: true
    name: langsungjago-network

services:
  app:
    networks:
      - langsungjago-network
    # Static IP assignment (optional)
    networks:
      langsungjago-network:
        ipv4_address: 172.20.0.10

  postgres:
    networks:
      - langsungjago-network
    networks:
      langsungjago-network:
        ipv4_address: 172.20.0.20

  redis:
    networks:
      - langsungjago-network
    networks:
      langsungjago-network:
        ipv4_address: 172.20.0.30
```

### Container Network Resolution

#### Service Discovery
```bash
# Test DNS resolution within Docker network
docker-compose exec app ping postgres
docker-compose exec app ping redis
docker-compose exec app ping mailpit

# Test service connectivity
docker-compose exec app curl -f http://postgres:5432
docker-compose exec app curl -f http://redis:6379

# Network connectivity test
docker-compose exec app netstat -tlnp
docker-compose exec postgres netstat -tlnp
```

#### Container IP Management
```bash
# List container IPs
docker network inspect langsungjago-network | jq '.[0].Containers | to_entries | .[] | {name: .value.Name, ip: .value.IPv4Address}'

# Check specific container IP
docker inspect langsungjago-app-prod | jq '.[0].NetworkSettings.Networks.langsungjago-network.IPAddress'

# Assign static IP to container
docker-compose up -d --scale app=1
docker network connect --ip 172.20.0.10 langsungjago-network langsungjago-app-prod
```

## Reverse Proxy Configuration

### Nginx Installation & Setup

#### Install Nginx
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nginx -y

# CentOS/RHEL
sudo yum install nginx -y
# atau
sudo dnf install nginx -y

# Start and enable Nginx
sudo systemctl start nginx
sudo systemctl enable nginx

# Verify Nginx status
sudo systemctl status nginx
```

#### Nginx Basic Configuration
```nginx
# /etc/nginx/nginx.conf
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
    worker_connections 1024;
    use epoll;
    multi_accept on;
}

http {
    # Basic Settings
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    server_tokens off;

    # Include MIME types
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Logging Settings
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    # Gzip Settings
    gzip on;
    gzip_disable "msie6";
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        application/atom+xml
        image/svg+xml;

    # Rate Limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;

    # Include site configurations
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

### Production Site Configuration

#### Main Site Configuration
```nginx
# /etc/nginx/sites-available/langsungjago.com
server {
    listen 80;
    server_name langsungjago.com www.langsungjago.com;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name langsungjago.com www.langsungjago.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/langsungjago.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/langsungjago.com/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/live/langsungjago.com/chain.pem;

    # SSL Settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self'; connect-src 'self'; frame-ancestors 'self';" always;

    # Client Max Body Size (for file uploads)
    client_max_body_size 50M;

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
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 300s;
        proxy_connect_timeout 75s;
    }

    # Backend API
    location /api/ {
        # Rate limiting
        limit_req zone=api burst=20 nodelay;

        proxy_pass http://localhost:3005;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 300s;
        proxy_connect_timeout 75s;

        # CORS Headers
        add_header Access-Control-Allow-Origin $http_origin always;
        add_header Access-Control-Allow-Credentials true always;
        add_header Access-Control-Allow-Methods 'GET, POST, PUT, DELETE, OPTIONS' always;
        add_header Access-Control-Allow-Headers 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization' always;

        # Handle preflight requests
        if ($request_method = 'OPTIONS') {
            add_header Access-Control-Max-Age 1728000;
            add_header Content-Type 'text/plain; charset=utf-8';
            add_header Content-Length 0;
            return 204;
        }
    }

    # Login endpoint with stricter rate limiting
    location /api/auth/login {
        limit_req zone=login burst=5 nodelay;

        proxy_pass http://localhost:3005;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
        proxy_connect_timeout 75s;
    }

    # Static Files (Uploads)
    location /uploads/ {
        alias /home/deploy/E-learning-v3/_Backend/uploads/;

        # Security
        location ~* \.(php|jsp|asp|sh|py)$ {
            deny all;
        }

        # Cache static files
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header X-Content-Type-Options nosniff;

        # Logging
        access_log off;
    }

    # Health Check Endpoint
    location /health {
        proxy_pass http://localhost:3005/health;
        access_log off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Deny access to sensitive files
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }

    location ~ ~$ {
        deny all;
        access_log off;
        log_not_found off;
    }
}
```

#### API Subdomain Configuration
```nginx
# /etc/nginx/sites-available/api.langsungjago.com
server {
    listen 80;
    server_name api.langsungjago.com;

    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.langsungjago.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/api.langsungjago.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.langsungjago.com/privkey.pem;

    # SSL Settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;

    # Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Rate Limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=30r/s;

    location / {
        limit_req zone=api burst=50 nodelay;

        proxy_pass http://localhost:3005;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_read_timeout 300s;
        proxy_connect_timeout 75s;

        # CORS Headers
        add_header Access-Control-Allow-Origin "*" always;
        add_header Access-Control-Allow-Credentials true always;
        add_header Access-Control-Allow-Methods 'GET, POST, PUT, DELETE, OPTIONS' always;
        add_header Access-Control-Allow-Headers 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization' always;

        if ($request_method = 'OPTIONS') {
            add_header Access-Control-Max-Age 1728000;
            add_header Content-Type 'text/plain; charset=utf-8';
            add_header Content-Length 0;
            return 204;
        }
    }
}
```

### SSL Certificate Management

#### Let's Encrypt Setup
```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx -y

# Stop Nginx temporarily for port 80
sudo systemctl stop nginx

# Obtain SSL certificate
sudo certbot certonly --standalone \
  --email admin@langsungjago.com \
  --agree-tos \
  --no-eff-email \
  -d langsungjago.com \
  -d www.langsungjago.com \
  -d api.langsungjago.com

# Restart Nginx
sudo systemctl start nginx

# Verify certificate
sudo certbot certificates
```

#### Auto-Renewal Configuration
```bash
# Test renewal
sudo certbot renew --dry-run

# Setup automatic renewal
sudo crontab -e
# Add line:
0 3 * * * /usr/bin/certbot renew --quiet --post-hook "systemctl reload nginx"

# Verify renewal timer
systemctl list-timers certbot
```

#### SSL Security Configuration
```nginx
# /etc/nginx/snippets/ssl-params.conf
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;

ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_session_tickets off;

ssl_stapling on;
ssl_stapling_verify on;

resolver 8.8.8.8 8.8.4.4 valid=300s;
resolver_timeout 5s;

# HSTS
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;

# OCSP Stapling
ssl_trusted_certificate /etc/letsencrypt/live/langsungjago.com/chain.pem;
```

## Firewall Configuration

### UFW (Uncomplicated Firewall)

#### Basic UFW Setup
```bash
# Reset UFW rules
sudo ufw --force reset

# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH
sudo ufw allow ssh

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow application ports (if needed for direct access)
sudo ufw allow 3005/tcp  # Backend API (direct)
sudo ufw allow 3000/tcp  # Frontend (direct)
sudo ufw allow 5173/tcp  # Frontend development

# Allow database ports (internal only - not recommended for external)
# sudo ufw allow from 10.0.0.0/8 to any port 35432  # PostgreSQL
# sudo ufw allow from 10.0.0.0/8 to any port 36379  # Redis

# Enable UFW
sudo ufw --force enable

# Check status
sudo ufw status verbose
```

#### Advanced UFW Configuration
```bash
# Rate limiting for SSH
sudo ufw limit ssh

# Specific IP access for sensitive ports
sudo ufw allow from 192.168.1.0/24 to any port 35432  # PostgreSQL
sudo ufw allow from 192.168.1.0/24 to any port 36379  # Redis

# Allow monitoring access
sudo ufw allow from MONITORING_IP to any port 80
sudo ufw allow from MONITORING_IP to any port 443

# Deny specific IPs (optional)
sudo ufw deny from SUSPICIOUS_IP

# Log denied connections
sudo ufw logging on

# View rules
sudo ufw show added
sudo ufw status numbered
```

### IPTables Configuration

#### IPTables Rules (Alternative to UFW)
```bash
#!/bin/bash
# iptables-setup.sh

# Flush existing rules
sudo iptables -F
sudo iptables -X
sudo iptables -t nat -F
sudo iptables -t nat -X
sudo iptables -t mangle -F
sudo iptables -t mangle -X

# Default policies
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

# Allow established/related connections
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Allow local loopback
sudo iptables -A INPUT -i lo -j ACCEPT

# Allow SSH
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

# Allow HTTP/HTTPS
sudo iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

# Allow application ports (if needed)
sudo iptables -A INPUT -p tcp --dport 3005 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 3000 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

# Allow Docker traffic
sudo iptables -A INPUT -i docker0 -j ACCEPT
sudo iptables -A FORWARD -i docker0 -j ACCEPT
sudo iptables -A FORWARD -o docker0 -j ACCEPT

# Rate limiting
sudo iptables -A INPUT -p tcp --dport 22 -m limit --limit 3/min --limit-burst 3 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -j DROP

# Log dropped packets
sudo iptables -A INPUT -j LOG --log-prefix "Dropped: " --log-level 4
sudo iptables -A INPUT -j DROP

# Save rules
sudo iptables-save | sudo tee /etc/iptables/rules.v4

# Install iptables-persistent
sudo apt install iptables-persistent -y
```

## Load Balancing Configuration

### Nginx Load Balancer

#### Upstream Configuration
```nginx
# /etc/nginx/nginx.conf (http block)
upstream backend_pool {
    server 127.0.0.1:3005 weight=1 max_fails=3 fail_timeout=30s;
    # server 127.0.0.1:3006 weight=1 max_fails=3 fail_timeout=30s; # Second instance
    # server 127.0.0.1:3007 weight=1 max_fails=3 fail_timeout=30s; # Third instance

    # Health check
    keepalive 32;
}

upstream frontend_pool {
    server 127.0.0.1:3000 weight=1 max_fails=3 fail_timeout=30s;
    # server 127.0.0.1:3001 weight=1 max_fails=3 fail_timeout=30s;

    keepalive 32;
}
```

#### Load Balancing Configuration
```nginx
# /etc/nginx/sites-available/load-balancer
server {
    listen 443 ssl http2;
    server_name langsungjago.com www.langsungjago.com;

    # SSL Configuration
    ssl_certificate /etc/letsencrypt/live/langsungjago.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/langsungjago.com/privkey.pem;

    # Load Balancing for API
    location /api/ {
        proxy_pass http://backend_pool;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Sticky sessions (if needed)
        # ip_hash;

        # Health check
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
    }

    # Load Balancing for Frontend
    location / {
        proxy_pass http://frontend_pool;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Network Security

### Security Headers

#### Content Security Policy
```nginx
# CSP Header for application
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self'; connect-src 'self'; frame-ancestors 'self'; form-action 'self';" always;

# Strict CSP for API
add_header Content-Security-Policy "default-src 'none'; script-src 'self'; connect-src 'self'; img-src 'self' data:; font-src 'self';" always;
```

#### Other Security Headers
```nginx
# Frame protection
add_header X-Frame-Options "SAMEORIGIN" always;  # or "DENY"

# MIME type sniffing protection
add_header X-Content-Type-Options "nosniff" always;

# XSS protection
add_header X-XSS-Protection "1; mode=block" always;

# Referrer policy
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# HSTS (HTTPS only)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

# Feature policy
add_header Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=(), usb=()" always;
```

### Rate Limiting

#### Advanced Rate Limiting
```nginx
# Define rate limiting zones
http {
    # API rate limiting
    limit_req_zone $binary_remote_addr zone=api_general:10m rate=30r/s;
    limit_req_zone $binary_remote_addr zone=api_auth:10m rate=5r/m;
    limit_req_zone $binary_remote_addr zone=api_upload:10m rate=2r/m;

    # Connection limiting
    limit_conn_zone $binary_remote_addr zone=conn_limit_per_ip:10m;

    # Download rate limiting
    limit_req_zone $binary_remote_addr zone=download:10m rate=3r/s;
}

server {
    # Apply connection limits
    limit_conn conn_limit_per_ip 20;

    location /api/ {
        limit_req zone=api_general burst=60 nodelay;
        proxy_pass http://backend_pool;
    }

    location /api/auth/ {
        limit_req zone=api_auth burst=10 nodelay;
        proxy_pass http://backend_pool;
    }

    location /api/upload {
        limit_req zone=api_upload burst=5 nodelay;
        proxy_pass http://backend_pool;
    }

    location /uploads/ {
        limit_req zone=download burst=10 nodelay;
        alias /home/deploy/E-learning-v3/_Backend/uploads/;
    }
}
```

### DDoS Protection

#### Nginx DDoS Mitigation
```nginx
# /etc/nginx/nginx.conf (http block)
# Limit connections per IP
limit_conn_zone $binary_remote_addr zone=addr:10m;

# Limit request rate
limit_req_zone $binary_remote_addr zone=one:10m rate=1r/s;
limit_req_zone $binary_remote_addr zone=two:10m rate=10r/s;

server {
    # Connection limits
    limit_conn addr 10;

    # Request limits for specific endpoints
    location /api/auth/login {
        limit_req zone=one burst=5 nodelay;
        proxy_pass http://backend_pool;
    }

    location /api/ {
        limit_req zone=two burst=20 nodelay;
        proxy_pass http://backend_pool;
    }

    # Timeout settings
    client_body_timeout 10s;
    client_header_timeout 10s;
    keepalive_timeout 5 5;
    send_timeout 10s;

    # Buffer size limits
    client_body_buffer_size 1K;
    client_header_buffer_size 1k;
    large_client_header_buffers 2 1k;
    client_max_body_size 50M;

    # Drop malformed requests
    if ($request_method !~ ^(GET|HEAD|POST|PUT|DELETE|OPTIONS)$ ) {
        return 444;
    }

    # Protect against certain attacks
    if ($http_user_agent ~* LWP::Simple|BBBike|wget) {
        return 403;
    }

    # Block certain referrers
    if ($http_referer ~* (babes|click|diamond|forsale|girl|jewelry|love|nudit|organic|poker|porn|poweroversoftware|sex|teen|video|webcam|zippo) ) {
        return 403;
    }
}
```

## Network Monitoring

### Connection Monitoring
```bash
#!/bin/bash
# network-monitor.sh

echo "🔍 Network Monitoring - $(date)"

# Active connections
echo "📊 Active Connections:"
ss -tuln | grep -E ":(80|443|3005|3000|5173|35432|36379)"

# Docker network statistics
echo "🐳 Docker Network Stats:"
docker network ls
echo ""

echo "📈 Docker Network Usage:"
docker stats --no-stream --format "table {{.Container}}\t{{.NetIO}}\t{{.BlockIO}}"

# Nginx status
echo "🌐 Nginx Status:"
curl -s http://localhost/nginx_status 2>/dev/null || echo "Nginx status module not enabled"

# SSL Certificate status
echo "🔒 SSL Certificate Status:"
for domain in langsungjago.com api.langsungjago.com; do
    cert_info=$(openssl s_client -connect $domain:443 -servername $domain 2>/dev/null | openssl x509 -noout -dates 2>/dev/null)
    if [ $? -eq 0 ]; then
        echo "✅ $domain: Active ($(echo $cert_info | grep notAfter | cut -d= -f2))"
    else
        echo "❌ $domain: Certificate issue"
    fi
done

# Port scanning protection
echo "🛡️ Port Scan Detection:"
sudo journalctl -u ufw --since "1 hour ago" | grep -c "UFW BLOCK" || echo "No recent blocks"

# Network latency
echo "⏱️ Network Latency:"
ping -c 3 8.8.8.8 | tail -1

# Bandwidth usage
echo "📶 Bandwidth Usage:"
vnstat -s 2>/dev/null || echo "vnstat not installed"
```

### Nginx Status Module
```nginx
# /etc/nginx/conf.d/status.conf
server {
    listen 127.0.0.1:8080;
    server_name localhost;

    location /nginx_status {
        stub_status on;
        access_log off;
        allow 127.0.0.1;
        deny all;
    }

    location /php_status {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $fastcgi_script_name;
        allow 127.0.0.1;
        deny all;
    }
}
```

## Network Troubleshooting

### Network Diagnostics
```bash
#!/bin/bash
# network-diagnostics.sh

echo "🔧 Network Diagnostics - $(date)"

# Test basic connectivity
echo "🌍 Internet Connectivity:"
ping -c 3 8.8.8.8 && echo "✅ Internet OK" || echo "❌ Internet Issue"

# DNS resolution
echo "🔍 DNS Resolution:"
nslookup langsungjago.com && echo "✅ DNS OK" || echo "❌ DNS Issue"

# Port connectivity
echo "🔌 Port Connectivity:"
for port in 80 443 3005 3000; do
    if nc -z localhost $port 2>/dev/null; then
        echo "✅ Port $port: Open"
    else
        echo "❌ Port $port: Closed"
    fi
done

# Docker network connectivity
echo "🐳 Docker Network:"
docker network inspect langsungjago-network > /dev/null 2>&1
if [ $? -eq 0 ]; then
    echo "✅ Docker network exists"

    # Test container connectivity
    docker-compose exec app ping -c 1 postgres > /dev/null 2>&1
    if [ $? -eq 0 ]; then
        echo "✅ Container connectivity OK"
    else
        echo "❌ Container connectivity issue"
    fi
else
    echo "❌ Docker network missing"
fi

# Nginx configuration test
echo "🌐 Nginx Configuration:"
sudo nginx -t && echo "✅ Nginx config OK" || echo "❌ Nginx config error"

# SSL certificate validation
echo "🔒 SSL Certificate:"
openssl s_client -connect langsungjago.com:443 -servername langsungjago.com < /dev/null 2>/dev/null | openssl x509 -noout -dates 2>/dev/null
if [ $? -eq 0 ]; then
    echo "✅ SSL Certificate valid"
else
    echo "❌ SSL Certificate issue"
fi

# Firewall status
echo "🛡️ Firewall Status:"
sudo ufw status | grep -q "Status: active" && echo "✅ Firewall active" || echo "⚠️ Firewall inactive"
```

### Common Issues & Solutions

#### Network Not Found Error
```bash
# Error: "network langsungjago-network not found"
# Solution:
docker network create langsungjago-network

# Or with specific subnet
docker network create \
  --driver bridge \
  --subnet=172.20.0.0/16 \
  --gateway=172.20.0.1 \
  langsungjago-network
```

#### Container Cannot Connect
```bash
# Error: Container cannot reach other containers
# Solution:
# Check network connectivity
docker-compose exec app ping postgres

# Check network configuration
docker network inspect langsungjago-network

# Recreate network
docker network rm langsungjago-network
docker network create langsungjago-network
docker-compose down && docker-compose up -d
```

#### Port Already in Use
```bash
# Error: Port already in use
# Solution:
# Find process using port
sudo lsof -i :3005
sudo netstat -tulpn | grep :3005

# Kill process
sudo kill -9 <PID>

# Or change port mapping in docker-compose.yml
```

#### SSL Certificate Issues
```bash
# Error: SSL certificate not working
# Solution:
# Check certificate status
sudo certbot certificates

# Re-obtain certificate
sudo certbot certonly --standalone -d langsungjago.com -d www.langsungjago.com

# Check Nginx SSL configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

## Performance Optimization

### Network Performance Tuning

#### TCP Optimizations
```bash
# /etc/sysctl.conf
# Network performance tuning
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
net.ipv4.tcp_congestion_control = bbr

# Enable BBR congestion control
modprobe tcp_bbr
echo "tcp_bbr" >> /etc/modules-load.d/bbr.conf

# Apply settings
sudo sysctl -p
```

#### Nginx Performance
```nginx
# Performance optimizations
worker_processes auto;
worker_connections 2048;
use epoll;
multi_accept on;

# Keep alive connections
keepalive_timeout 30;
keepalive_requests 1000;

# TCP optimizations
tcp_nopush on;
tcp_nodelay on;

# Buffers
client_body_buffer_size 128k;
client_max_body_size 50m;
client_header_buffer_size 3m;
large_client_header_buffers 4 256k;

# File descriptors
worker_rlimit_nofile 65535;

# Gzip optimization
gzip_comp_level 6;
gzip_min_length 1000;
gzip_proxied any;
gzip_vary on;
```

### Caching Configuration

#### Nginx Caching
```nginx
# /etc/nginx/nginx.conf
# Cache configuration
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=app_cache:10m max_size=1g inactive=60m use_temp_path=off;

server {
    # Cache static files
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff|woff2|ttf|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header X-Content-Type-Options nosniff;
    }

    # Cache API responses
    location /api/health {
        proxy_cache app_cache;
        proxy_cache_valid 200 5m;
        proxy_cache_key "$scheme$request_method$host$request_uri";
        proxy_cache_bypass $http_pragma $http_authorization;
        proxy_pass http://backend_pool;
    }
}
```

## Documentation & Maintenance

### Network Configuration Checklist

#### Initial Setup
- [ ] Docker network created and configured
- [ ] Nginx installed and configured
- [ ] SSL certificates obtained and configured
- [ ] Firewall rules configured
- [ ] Security headers implemented
- [ ] Rate limiting configured
- [ ] Monitoring and logging setup

#### Regular Maintenance
- [ ] SSL certificate renewal verification
- [ ] Firewall rules review
- [ ] Network performance monitoring
- [ ] Security headers audit
- [ ] Rate limiting adjustment
- [ ] Backup configuration review
- [ ] Documentation updates

### Network Documentation

#### IP Address Allocation
```
Docker Network: 172.20.0.0/16
- Gateway: 172.20.0.1
- Backend API: 172.20.0.10-172.20.0.19
- Frontend: 172.20.0.20-172.20.0.29
- PostgreSQL: 172.20.0.30
- Redis: 172.20.0.31
- Mailpit: 172.20.0.32
```

#### Port Mapping
```
External → Internal
80 → Nginx (HTTP)
443 → Nginx (HTTPS)
3005 → Backend API
3000 → Frontend Production
5173 → Frontend Development
35432 → PostgreSQL
36379 → Redis
8025 → Mailpit Web UI
1025 → Mailpit SMTP
```

#### Contact Information
- **Network Administrator:** [Name] - [Phone] - [Email]
- **System Administrator:** [Name] - [Phone] - [Email]
- **Security Team:** [Name] - [Phone] - [Email]

---

## Appendix: Quick Reference

### Essential Commands
```bash
# Docker network management
docker network create langsungjago-network
docker network ls
docker network inspect langsungjago-network
docker network rm langsungjago-network

# Nginx management
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl restart nginx
sudo nginx -s reload

# SSL management
sudo certbot certificates
sudo certbot renew --dry-run
sudo certbot certonly --standalone -d domain.com

# Firewall management
sudo ufw status
sudo ufw allow 80/tcp
sudo ufw enable
sudo ufw disable
```

### Important Files
- `/etc/nginx/nginx.conf` - Main Nginx configuration
- `/etc/nginx/sites-available/` - Site configurations
- `/etc/letsencrypt/live/` - SSL certificates
- `/etc/docker/daemon.json` - Docker daemon configuration
- `/etc/ufw/*` - Firewall rules
- `/etc/sysctl.conf` - Network kernel parameters

### Configuration Templates
- Docker network setup scripts
- Nginx site configurations
- SSL certificate management
- Firewall rule sets
- Monitoring and alerting scripts