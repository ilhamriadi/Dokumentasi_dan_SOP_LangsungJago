# SOP Volume Management & Data Persistence

## Overview

Dokumen ini berisi Standard Operating Procedure (SOP) untuk management volume dan backup data pada aplikasi E-learning-v3 yang menggunakan Docker containerization.

## Volume Architecture

### Data Classification

#### Critical Data (Must be backed up)
- **PostgreSQL Database:** User data, courses, transactions, logs
- **User Uploads:** Avatars, course materials, documents
- **Application Logs:** Error logs, audit trails
- **Configuration Files:** SSL certificates, custom configurations

#### Non-Critical Data (Can be regenerated)
- **Redis Cache:** Session data, temporary cache
- **Docker Images:** Application images (dapat di-rebuild)
- **Build Artifacts:** Frontend build files

### Volume Structure

#### Docker Named Volumes
```yaml
volumes:
  # Development Volumes
  postgres_data:           # Development database
  redis_data:             # Development cache

  # Production Volumes
  postgres_data_prod:      # Production database
  redis_data_prod:        # Production cache
```

#### Bind Mounts (Production)
```yaml
volumes:
  - ./uploads:/app/uploads                    # User uploaded files
  - ./logs:/app/logs                        # Application logs
  - ./backups:/backups                      # Backup storage
  - ./ssl:/etc/ssl/certs                    # SSL certificates
  - ./config/nginx:/etc/nginx/conf.d       # Nginx configuration
```

## Backup Strategy

### Backup Schedule

#### Automated Daily Backups
- **Time:** 02:00 AM WIB (off-peak hours)
- **Frequency:** Every day
- **Retention:** 30 days local, 90 days cloud

#### Weekly Full Backups
- **Time:** Sunday 01:00 AM WIB
- **Scope:** Complete system backup
- **Retention:** 12 weeks

#### Monthly Archive Backups
- **Time:** 1st of month, 12:00 AM WIB
- **Scope:** Full system with logs and configurations
- **Retention:** 12 months

### Backup Components

#### 1. Database Backup
```bash
#!/bin/bash
# backup-database.sh

set -e

# Configuration
BACKUP_DIR="/home/deploy/backups/database"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
DB_NAME="hackgrowth_db"
DB_USER="postgres"
BACKUP_FILE="$BACKUP_DIR/db_backup_$TIMESTAMP.sql"
COMPRESSED_FILE="$BACKUP_FILE.gz"

# Create backup directory
mkdir -p $BACKUP_DIR

echo "📦 Starting database backup..."

# Create database backup
docker-compose -f docker-compose.prod.yml exec -T postgres pg_dump \
  -U $DB_USER \
  -d $DB_NAME \
  --verbose \
  --clean \
  --if-exists \
  --format=plain \
  --no-owner \
  --no-privileges > $BACKUP_FILE

# Compress backup
echo "🗜️ Compressing backup..."
gzip $BACKUP_FILE

# Verify backup integrity
echo "🔍 Verifying backup integrity..."
gunzip -t $COMPRESSED_FILE

# Update symlink untuk latest backup
ln -sf $COMPRESSED_FILE "$BACKUP_DIR/latest_backup.sql.gz"

# Log backup completion
echo "$(date): Database backup completed: $COMPRESSED_FILE" >> $BACKUP_DIR/backup.log

# Cleanup old backups (keep last 30 days)
echo "🧹 Cleaning up old backups..."
find $BACKUP_DIR -name "db_backup_*.sql.gz" -mtime +30 -delete

# Display backup info
BACKUP_SIZE=$(du -h $COMPRESSED_FILE | cut -f1)
echo "✅ Database backup completed!"
echo "📁 File: $COMPRESSED_FILE"
echo "📏 Size: $BACKUP_SIZE"

# Optional: Upload to cloud storage
if [ "$UPLOAD_TO_CLOUD" = "true" ]; then
    echo "☁️ Uploading to cloud storage..."
    aws s3 cp $COMPRESSED_FILE s3://elearning-backups/database/
    echo "✅ Cloud upload completed!"
fi
```

#### 2. Application Files Backup
```bash
#!/bin/bash
# backup-app-files.sh

set -e

# Configuration
BACKUP_DIR="/home/deploy/backups/application"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
APP_DIR="/home/deploy/E-learning-v3"
BACKUP_FILE="$BACKUP_DIR/app_files_backup_$TIMESTAMP.tar.gz"
UPLOAD_DIR="$APP_DIR/_Backend/uploads"

# Create backup directory
mkdir -p $BACKUP_DIR

echo "📦 Starting application files backup..."

# Create tar backup of uploads directory
echo "📁 Backing up uploads directory..."
tar -czf $BACKUP_FILE \
    -C $UPLOAD_DIR \
    avatars \
    courses \
    subjects \
    topics \
    withdrawals

# Verify backup integrity
echo "🔍 Verifying backup integrity..."
tar -tzf $BACKUP_FILE > /dev/null

# Log backup completion
echo "$(date): Application files backup completed: $BACKUP_FILE" >> $BACKUP_DIR/backup.log

# Cleanup old backups (keep last 30 days)
echo "🧹 Cleaning up old backups..."
find $BACKUP_DIR -name "app_files_backup_*.tar.gz" -mtime +30 -delete

# Display backup info
BACKUP_SIZE=$(du -h $BACKUP_FILE | cut -f1)
echo "✅ Application files backup completed!"
echo "📁 File: $BACKUP_FILE"
echo "📏 Size: $BACKUP_SIZE"

# Optional: Upload to cloud storage
if [ "$UPLOAD_TO_CLOUD" = "true" ]; then
    echo "☁️ Uploading to cloud storage..."
    aws s3 cp $BACKUP_FILE s3://elearning-backups/application/
    echo "✅ Cloud upload completed!"
fi
```

#### 3. Configuration Backup
```bash
#!/bin/bash
# backup-config.sh

set -e

# Configuration
BACKUP_DIR="/home/deploy/backups/config"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
APP_DIR="/home/deploy/E-learning-v3"
BACKUP_FILE="$BACKUP_DIR/config_backup_$TIMESTAMP.tar.gz"

# Create backup directory
mkdir -p $BACKUP_DIR

echo "📦 Starting configuration backup..."

# Create tar backup of configuration files
tar -czf $BACKUP_FILE \
    -C $APP_DIR \
    _Backend/.env \
    _Frontend/.env \
    docker-compose.prod.yml \
    nginx/ \
    ssl/ \
    scripts/

# Verify backup integrity
echo "🔍 Verifying backup integrity..."
tar -tzf $BACKUP_FILE > /dev/null

# Log backup completion
echo "$(date): Configuration backup completed: $BACKUP_FILE" >> $BACKUP_DIR/backup.log

# Display backup info
BACKUP_SIZE=$(du -h $BACKUP_FILE | cut -f1)
echo "✅ Configuration backup completed!"
echo "📁 File: $BACKUP_FILE"
echo "📏 Size: $BACKUP_SIZE"
```

### Automated Backup Setup

#### Cron Jobs Configuration
```bash
# Edit crontab
crontab -e

# Add backup schedules
# Database backup - Daily at 2 AM
0 2 * * * /home/deploy/E-learning-v3/scripts/backup-database.sh

# Application files backup - Daily at 2:30 AM
30 2 * * * /home/deploy/E-learning-v3/scripts/backup-app-files.sh

# Configuration backup - Weekly on Sunday at 3 AM
0 3 * * 0 /home/deploy/E-learning-v3/scripts/backup-config.sh

# Log rotation - Daily at 4 AM
0 4 * * * /home/deploy/E-learning-v3/scripts/rotate-logs.sh

# Health check - Every 15 minutes
*/15 * * * * /home/deploy/E-learning-v3/scripts/health-check.sh
```

#### Systemd Timer (Alternative to Cron)
```ini
# /etc/systemd/system/elearning-backup.timer
[Unit]
Description=E-learning Backup Timer
Requires=elearning-backup.service

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

```ini
# /etc/systemd/system/elearning-backup.service
[Unit]
Description=E-learning Backup Service
After=docker.service

[Service]
Type=oneshot
User=deploy
Group=deploy
WorkingDirectory=/home/deploy/E-learning-v3
ExecStart=/home/deploy/E-learning-v3/scripts/full-backup.sh
StandardOutput=journal
StandardError=journal
```

```bash
# Enable and start timer
sudo systemctl enable elearning-backup.timer
sudo systemctl start elearning-backup.timer

# Check timer status
systemctl list-timers elearning-backup
```

## Restore Procedures

### Database Restore

#### Full Database Restore
```bash
#!/bin/bash
# restore-database.sh

set -e

# Check arguments
if [ $# -eq 0 ]; then
    echo "Usage: $0 <backup_file>"
    echo "Example: $0 /home/deploy/backups/database/db_backup_20241201_020000.sql.gz"
    exit 1
fi

BACKUP_FILE=$1
TEMP_FILE="/tmp/restore_temp.sql"

# Verify backup file exists
if [ ! -f "$BACKUP_FILE" ]; then
    echo "❌ Backup file not found: $BACKUP_FILE"
    exit 1
fi

echo "🔄 Starting database restore from: $BACKUP_FILE"

# Stop application services
echo "⏹️ Stopping application services..."
docker-compose -f docker-compose.prod.yml stop app

# Decompress backup if needed
if [[ $BACKUP_FILE == *.gz ]]; then
    echo "📦 Decompressing backup..."
    gunzip -c $BACKUP_FILE > $TEMP_FILE
else
    TEMP_FILE=$BACKUP_FILE
fi

# Create backup of current database (safety measure)
echo "📋 Creating safety backup of current database..."
CURRENT_BACKUP="/home/deploy/backups/emergency/db_backup_before_restore_$(date +%Y%m%d_%H%M%S).sql"
mkdir -p $(dirname $CURRENT_BACKUP)
docker-compose -f docker-compose.prod.yml exec -T postgres pg_dump -U postgres hackgrowth_db > $CURRENT_BACKUP

# Restore database
echo "🔄 Restoring database..."
docker-compose -f docker-compose.prod.yml exec -T postgres psql -U postgres hackgrowth_db < $TEMP_FILE

# Cleanup temporary file
rm -f $TEMP_FILE

# Restart services
echo "▶️ Restarting services..."
docker-compose -f docker-compose.prod.yml start app

# Verify restore
echo "🔍 Verifying database restore..."
sleep 10
if docker-compose -f docker-compose.prod.yml exec postgres pg_isready -U postgres; then
    echo "✅ Database restore completed successfully!"
    echo "📋 Safety backup saved at: $CURRENT_BACKUP"
else
    echo "❌ Database restore failed!"
    echo "🔄 Rolling back to safety backup..."
    docker-compose -f docker-compose.prod.yml exec -T postgres psql -U postgres hackgrowth_db < $CURRENT_BACKUP
    docker-compose -f docker-compose.prod.yml start app
    exit 1
fi
```

#### Point-in-Time Restore
```bash
#!/bin/bash
# point-in-time-restore.sh

set -e

# Configuration
TARGET_TIME="$1"  # Format: "2024-12-01 14:30:00"

if [ -z "$TARGET_TIME" ]; then
    echo "Usage: $0 'YYYY-MM-DD HH:MM:SS'"
    exit 1
fi

echo "🕒 Starting point-in-time restore to: $TARGET_TIME"

# This requires WAL archiving to be configured in PostgreSQL
# Example configuration needed in postgresql.conf:
# wal_level = replica
# archive_mode = on
# archive_command = 'cp %p /var/lib/postgresql/wal_archive/%f'

# Restore procedure
echo "⚠️ Point-in-time restore requires advanced PostgreSQL configuration"
echo "📚 Please refer to PostgreSQL PITR documentation"
echo "🔧 Consider using pgBackRest or Barman for production PITR"
```

### Application Files Restore

#### Uploads Directory Restore
```bash
#!/bin/bash
# restore-app-files.sh

set -e

# Check arguments
if [ $# -eq 0 ]; then
    echo "Usage: $0 <backup_file>"
    echo "Example: $0 /home/deploy/backups/application/app_files_backup_20241201_020000.tar.gz"
    exit 1
fi

BACKUP_FILE=$1
UPLOAD_DIR="/home/deploy/E-learning-v3/_Backend/uploads"

# Verify backup file exists
if [ ! -f "$BACKUP_FILE" ]; then
    echo "❌ Backup file not found: $BACKUP_FILE"
    exit 1
fi

echo "🔄 Starting application files restore from: $BACKUP_FILE"

# Create backup of current uploads directory
echo "📋 Creating safety backup of current uploads..."
CURRENT_BACKUP="/home/deploy/backups/emergency/uploads_backup_before_restore_$(date +%Y%m%d_%H%M%S).tar.gz"
mkdir -p $(dirname $CURRENT_BACKUP)
tar -czf $CURRENT_BACKUP -C $UPLOAD_DIR .

# Extract backup
echo "📦 Extracting backup..."
tar -xzf $BACKUP_FILE -C $UPLOAD_DIR

# Fix permissions
echo "🔧 Fixing permissions..."
chmod -R 755 $UPLOAD_DIR
chown -R deploy:deploy $UPLOAD_DIR

# Verify restore
echo "🔍 Verifying restore..."
if [ -d "$UPLOAD_DIR/avatars" ] && [ -d "$UPLOAD_DIR/courses" ]; then
    echo "✅ Application files restore completed successfully!"
    echo "📋 Safety backup saved at: $CURRENT_BACKUP"
else
    echo "❌ Application files restore failed!"
    echo "🔄 Rolling back to safety backup..."
    tar -xzf $CURRENT_BACKUP -C $UPLOAD_DIR
    exit 1
fi
```

### Disaster Recovery

#### Complete System Restore
```bash
#!/bin/bash
# disaster-recovery.sh

set -e

echo "🚨 STARTING DISASTER RECOVERY PROCEDURE"
echo "⚠️ This will restore the entire system from backup"

# Configuration
BACKUP_DATE="$1"  # Format: YYYYMMDD
RECOVERY_DIR="/home/deploy/recovery"

if [ -z "$BACKUP_DATE" ]; then
    echo "Usage: $0 <backup_date>"
    echo "Example: $0 20241201"
    echo ""
    echo "Available backup dates:"
    ls /home/deploy/backups/database/ | grep -o "db_backup_[0-9]*" | cut -d'_' -f3 | sort -u
    exit 1
fi

# Create recovery directory
mkdir -p $RECOVERY_DIR

echo "📅 Recovering from backup date: $BACKUP_DATE"

# Find backup files
DB_BACKUP=$(find /home/deploy/backups/database -name "db_backup_${BACKUP_DATE}*.sql.gz" | head -1)
APP_BACKUP=$(find /home/deploy/backups/application -name "app_files_backup_${BACKUP_DATE}*.tar.gz" | head -1)
CONFIG_BACKUP=$(find /home/deploy/backups/config -name "config_backup_${BACKUP_DATE}*.tar.gz" | head -1)

# Verify backup files exist
for backup in "$DB_BACKUP" "$APP_BACKUP" "$CONFIG_BACKUP"; do
    if [ ! -f "$backup" ]; then
        echo "❌ Backup file not found: $backup"
        exit 1
    fi
done

echo "✅ All backup files found"
echo "📄 Database: $DB_BACKUP"
echo "📁 Application: $APP_BACKUP"
echo "⚙️ Configuration: $CONFIG_BACKUP"

# Stop all services
echo "⏹️ Stopping all services..."
docker-compose -f docker-compose.prod.yml down

# Restore configuration
echo "⚙️ Restoring configuration..."
tar -xzf $CONFIG_BACKUP -C /home/deploy/

# Restore application files
echo "📁 Restoring application files..."
tar -xzf $APP_BACKUP -C /home/deploy/E-learning-v3/_Backend/uploads/

# Start database only
echo "🗄️ Starting database..."
docker-compose -f docker-compose.prod.yml up -d postgres

# Wait for database to be ready
echo "⏳ Waiting for database to be ready..."
for i in {1..30}; do
    if docker-compose -f docker-compose.prod.yml exec postgres pg_isready -U postgres; then
        echo "✅ Database is ready"
        break
    fi
    echo "⏳ Waiting for database... ($i/30)"
    sleep 2
done

# Restore database
echo "🔄 Restoring database..."
TEMP_DB_FILE="/tmp/disaster_restore.sql"
gunzip -c $DB_BACKUP > $TEMP_DB_FILE
docker-compose -f docker-compose.prod.yml exec -T postgres psql -U postgres hackgrowth_db < $TEMP_DB_FILE
rm -f $TEMP_DB_FILE

# Start all services
echo "▶️ Starting all services..."
docker-compose -f docker-compose.prod.yml up -d

# Wait for services to be ready
echo "⏳ Waiting for services to be ready..."
sleep 30

# Verify system health
echo "🔍 Verifying system health..."

# Check database
if docker-compose -f docker-compose.prod.yml exec postgres pg_isready -U postgres; then
    echo "✅ Database: Healthy"
else
    echo "❌ Database: Failed"
    exit 1
fi

# Check application
if curl -f http://localhost:3005/health; then
    echo "✅ Application: Healthy"
else
    echo "❌ Application: Failed"
    exit 1
fi

# Check frontend
if curl -f http://localhost:3000; then
    echo "✅ Frontend: Healthy"
else
    echo "❌ Frontend: Failed"
    exit 1
fi

echo "🎉 DISASTER RECOVERY COMPLETED SUCCESSFULLY!"
echo "📅 System restored from backup: $BACKUP_DATE"
echo "🔍 Please verify all functionality is working correctly"
```

## Volume Maintenance

### Volume Health Monitoring
```bash
#!/bin/bash
# volume-health-check.sh

echo "🔍 Volume Health Check - $(date)"

# Check PostgreSQL volume
POSTGRES_SIZE=$(docker exec langsungjago_postgres_prod du -sh /var/lib/postgresql/data 2>/dev/null | cut -f1)
if [ -n "$POSTGRES_SIZE" ]; then
    echo "✅ PostgreSQL Volume: $POSTGRES_SIZE"
else
    echo "❌ PostgreSQL Volume: Inaccessible"
fi

# Check Redis volume
REDIS_SIZE=$(docker exec langsungjago_redis_prod du -sh /data 2>/dev/null | cut -f1)
if [ -n "$REDIS_SIZE" ]; then
    echo "✅ Redis Volume: $REDIS_SIZE"
else
    echo "❌ Redis Volume: Inaccessible"
fi

# Check upload directory
UPLOAD_SIZE=$(du -sh /home/deploy/E-learning-v3/_Backend/uploads 2>/dev/null | cut -f1)
if [ -n "$UPLOAD_SIZE" ]; then
    echo "✅ Uploads Volume: $UPLOAD_SIZE"
else
    echo "❌ Uploads Volume: Inaccessible"
fi

# Check backup directory
BACKUP_SIZE=$(du -sh /home/deploy/backups 2>/dev/null | cut -f1)
if [ -n "$BACKUP_SIZE" ]; then
    echo "✅ Backups Volume: $BACKUP_SIZE"
else
    echo "❌ Backups Volume: Inaccessible"
fi

# Check disk space
DISK_USAGE=$(df / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -lt 80 ]; then
    echo "✅ Disk Usage: ${DISK_USAGE}% (OK)"
else
    echo "⚠️ Disk Usage: ${DISK_USAGE}% (High)"
fi

# Check backup age
LATEST_DB_BACKUP=$(find /home/deploy/backups/database -name "db_backup_*.sql.gz" -type f -printf '%T@ %p\n' | sort -n | tail -1 | cut -d' ' -f2-)
if [ -n "$LATEST_DB_BACKUP" ]; then
    BACKUP_AGE=$(( ($(date +%s) - $(stat -c %Y "$LATEST_DB_BACKUP")) / 86400 ))
    if [ $BACKUP_AGE -lt 2 ]; then
        echo "✅ Latest Database Backup: $BACKUP_AGE days old"
    else
        echo "⚠️ Latest Database Backup: $BACKUP_AGE days old (OLD)"
    fi
else
    echo "❌ No database backups found"
fi
```

### Volume Cleanup
```bash
#!/bin/bash
# volume-cleanup.sh

set -e

echo "🧹 Volume Cleanup - $(date)"

# Cleanup Docker unused volumes
echo "🗑️ Cleaning up unused Docker volumes..."
docker volume prune -f

# Cleanup old logs
echo "🗑️ Cleaning up old logs..."
find /home/deploy/E-learning-v3/logs -name "*.log" -mtime +30 -delete
find /var/log -name "*docker*" -mtime +7 -delete

# Cleanup old backups beyond retention policy
echo "🗑️ Cleaning up old backups beyond retention..."

# Database backups (keep 30 days)
find /home/deploy/backups/database -name "db_backup_*.sql.gz" -mtime +30 -delete

# Application backups (keep 30 days)
find /home/deploy/backups/application -name "app_files_backup_*.tar.gz" -mtime +30 -delete

# Configuration backups (keep 12 weeks)
find /home/deploy/backups/config -name "config_backup_*.tar.gz" -mtime +84 -delete

# Emergency backups (keep 7 days)
find /home/deploy/backups/emergency -name "*backup*" -mtime +7 -delete

# Cleanup temporary files
echo "🗑️ Cleaning up temporary files..."
rm -rf /tmp/restore_*
rm -rf /tmp/backup_*

# Docker system cleanup
echo "🗑️ Docker system cleanup..."
docker system prune -f

echo "✅ Volume cleanup completed"
```

### Volume Migration

#### Data Migration to New Server
```bash
#!/bin/bash
# migrate-volumes.sh

set -e

# Configuration
OLD_SERVER="$1"
NEW_SERVER="$2"
SSH_KEY="$3"

if [ $# -ne 3 ]; then
    echo "Usage: $0 <old_server> <new_server> <ssh_key_path>"
    echo "Example: $0 user@old-server.com user@new-server.com ~/.ssh/id_rsa"
    exit 1
fi

echo "🔄 Starting volume migration from $OLD_SERVER to $NEW_SERVER"

# Create migration directory
MIGRATION_DIR="/tmp/elearning_migration_$(date +%Y%m%d_%H%M%S)"
mkdir -p $MIGRATION_DIR

echo "📦 Exporting volumes from old server..."

# Export PostgreSQL data
ssh -i $SSH_KEY $OLD_SERVER "docker exec langsungjago_postgres_prod pg_dump -U postgres hackgrowth_db | gzip" > $MIGRATION_DIR/postgres_data.sql.gz

# Export application files
ssh -i $SSH_KEY $OLD_SERVER "tar -czf - -C /home/deploy/E-learning-v3/_Backend/uploads ." > $MIGRATION_DIR/uploads.tar.gz

# Export configuration files
ssh -i $SSH_KEY $OLD_SERVER "tar -czf - -C /home/deploy/E-learning-v3/_Backend .env docker-compose.prod.yml" > $MIGRATION_DIR/config.tar.gz

echo "📤 Transferring data to new server..."
scp -i $SSH_KEY $MIGRATION_DIR/* $NEW_SERVER:/tmp/

echo "🔄 Importing volumes on new server..."

# Import PostgreSQL data
ssh -i $SSH_KEY $NEW_SERVER "gunzip -c /tmp/postgres_data.sql.gz | docker exec -i langsungjago_postgres_prod psql -U postgres hackgrowth_db"

# Import application files
ssh -i $SSH_KEY $NEW_SERVER "mkdir -p /home/deploy/E-learning-v3/_Backend/uploads && tar -xzf /tmp/uploads.tar.gz -C /home/deploy/E-learning-v3/_Backend/uploads"

# Import configuration files
ssh -i $SSH_KEY $NEW_SERVER "tar -xzf /tmp/config.tar.gz -C /home/deploy/E-learning-v3/_Backend"

# Cleanup
rm -rf $MIGRATION_DIR
ssh -i $SSH_KEY $NEW_SERVER "rm -f /tmp/postgres_data.sql.gz /tmp/uploads.tar.gz /tmp/config.tar.gz"

echo "✅ Volume migration completed successfully!"
echo "🔍 Please verify the new server is working correctly before decommissioning the old server"
```

## Security & Compliance

### Backup Encryption
```bash
#!/bin/bash
# encrypt-backup.sh

set -e

BACKUP_FILE="$1"
ENCRYPTED_FILE="$BACKUP_FILE.enc"
GPG_RECIPIENT="backup-admin@example.com"

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: $0 <backup_file>"
    exit 1
fi

echo "🔒 Encrypting backup: $BACKUP_FILE"

# Encrypt with GPG
gpg --trust-model always --encrypt -r "$GPG_RECIPIENT" --output "$ENCRYPTED_FILE" "$BACKUP_FILE"

# Verify encryption
gpg --decrypt --quiet "$ENCRYPTED_FILE" > /dev/null

# Delete original file (securely)
shred -u "$BACKUP_FILE"

echo "✅ Backup encrypted successfully"
echo "🔒 Encrypted file: $ENCRYPTED_FILE"
echo "🗑️ Original file securely deleted"
```

### Access Control
```bash
#!/bin/bash
# setup-backup-permissions.sh

set -e

BACKUP_USER="backup"
BACKUP_DIR="/home/deploy/backups"

# Create backup user with limited access
sudo useradd -r -s /bin/false $BACKUP_USER

# Set ownership and permissions
sudo chown -R deploy:deploy $BACKUP_DIR
sudo chmod 750 $BACKUP_DIR

# Set specific permissions for backup files
find $BACKUP_DIR -type f -name "*.sql.gz" -exec chmod 640 {} \;
find $BACKUP_DIR -type f -name "*.tar.gz" -exec chmod 640 {} \;

# Create backup group
sudo groupadd backup-team
sudo usermod -a -G backup-team deploy

# Allow backup user to read backup files
sudo setfacl -R -m u:$BACKUP_USER:rx $BACKUP_DIR
sudo setfacl -R -m u:$BACKUP_USER:r $BACKUP_DIR/*

echo "✅ Backup permissions configured"
echo "👤 Backup user: $BACKUP_USER"
echo "📁 Backup directory: $BACKUP_DIR"
```

## Monitoring & Alerts

### Backup Monitoring
```bash
#!/bin/bash
# backup-monitor.sh

set -e

# Configuration
SLACK_WEBHOOK="$SLACK_BACKUP_WEBHOOK"
BACKUP_DIR="/home/deploy/backups"
ALERT_THRESHOLD_DAYS=2

echo "🔍 Backup Monitoring - $(date)"

# Check latest database backup
LATEST_DB_BACKUP=$(find $BACKUP_DIR/database -name "db_backup_*.sql.gz" -type f -printf '%T@ %p\n' | sort -n | tail -1 | cut -d' ' -f2-)

if [ -z "$LATEST_DB_BACKUP" ]; then
    send_alert "❌ No database backups found!"
    exit 1
fi

BACKUP_AGE=$(( ($(date +%s) - $(stat -c %Y "$LATEST_DB_BACKUP")) / 86400 ))

if [ $BACKUP_AGE -gt $ALERT_THRESHOLD_DAYS ]; then
    send_alert "⚠️ Latest database backup is $BACKUP_AGE days old (threshold: $ALERT_THRESHOLD_DAYS days)"
fi

# Check backup file integrity
if ! gzip -t "$LATEST_DB_BACKUP" 2>/dev/null; then
    send_alert "❌ Latest database backup is corrupted: $LATEST_DB_BACKUP"
    exit 1
fi

# Check disk space
DISK_USAGE=$(df $BACKUP_DIR | awk 'NR==2 {print $5}' | sed 's/%//')
if [ $DISK_USAGE -gt 85 ]; then
    send_alert "⚠️ Backup disk usage is ${DISK_USAGE}% (threshold: 85%)"
fi

echo "✅ Backup monitoring completed - All checks passed"

send_alert() {
    MESSAGE="$1"
    echo "$MESSAGE"

    if [ -n "$SLACK_WEBHOOK" ]; then
        curl -X POST -H 'Content-type: application/json' \
            --data "{\"text\":\"🚨 E-learning Backup Alert: $MESSAGE\"}" \
            "$SLACK_WEBHOOK"
    fi

    # Send email alert (optional)
    if [ -n "$ALERT_EMAIL" ]; then
        echo "$MESSAGE" | mail -s "E-learning Backup Alert" "$ALERT_EMAIL"
    fi
}
```

## Documentation & Training

### Backup Runbook

#### Daily Checklist
- [ ] Verify automated backups completed successfully
- [ ] Check backup file integrity
- [ ] Monitor disk space usage
- [ ] Review backup logs for errors
- [ ] Verify cloud backup synchronization

#### Weekly Checklist
- [ ] Test restore procedure with non-production data
- [ ] Review backup retention policies
- [ ] Update backup documentation
- [ ] Check security patches on backup systems

#### Monthly Checklist
- [ ] Perform full system restore test
- [ ] Review and update disaster recovery plan
- [ ] Audit backup access permissions
- [ ] Update contact information for emergencies

### Team Training

#### Backup Administrator Training
1. **Backup Procedures:** Daily, weekly, monthly backup operations
2. **Restore Procedures:** Database, application, and full system restores
3. **Troubleshooting:** Common backup and restore issues
4. **Security:** Access control and encryption procedures
5. **Monitoring:** Alert handling and performance monitoring

#### Developer Training
1. **Data Importance:** Understanding critical vs non-critical data
2. **Backup Impact:** How application changes affect backup strategy
3. **Recovery Testing:** Participating in disaster recovery drills
4. **Data Handling:** Best practices for sensitive data management

---

## Emergency Procedures

### Contact Information
- **Primary Backup Administrator:** [Name] - [Phone] - [Email]
- **Secondary Backup Administrator:** [Name] - [Phone] - [Email]
- **System Administrator:** [Name] - [Phone] - [Email]
- **Management Contact:** [Name] - [Phone] - [Email]

### Escalation Procedures
1. **Level 1 (Minor Issues):** Backup administrator handles within 4 hours
2. **Level 2 (Major Issues):** System administrator notified within 1 hour
3. **Level 3 (Critical Issues):** Management notified within 30 minutes

### Incident Reporting
```bash
# Report backup incident
echo "Backup Failure Report - $(date)" >> /home/deploy/backups/incident.log
echo "Service: Database Backup" >> /home/deploy/backups/incident.log
echo "Error: [Detailed error message]" >> /home/deploy/backups/incident.log
echo "Impact: [Business impact description]" >> /home/deploy/backups/incident.log
echo "Action Taken: [Immediate actions]" >> /home/deploy/backups/incident.log
echo "---" >> /home/deploy/backups/incident.log
```

## Appendix: Quick Reference

### Essential Commands
```bash
# Manual database backup
./scripts/backup-database.sh

# Restore database
./scripts/restore-database.sh /path/to/backup.sql.gz

# Check volume health
./scripts/volume-health-check.sh

# Disaster recovery
./scripts/disaster-recovery.sh 20241201

# Monitor backups
./scripts/backup-monitor.sh
```

### Important Paths
- **Database Backups:** `/home/deploy/backups/database/`
- **Application Backups:** `/home/deploy/backups/application/`
- **Configuration Backups:** `/home/deploy/backups/config/`
- **Uploads Directory:** `/home/deploy/E-learning-v3/_Backend/uploads/`
- **PostgreSQL Data:** Docker volume `postgres_data_prod`
- **Redis Data:** Docker volume `redis_data_prod`