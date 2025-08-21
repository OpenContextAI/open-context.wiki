# Installation and Setup Guide

This guide provides comprehensive instructions for installing and configuring OpenContext in various environments.

## Prerequisites

- **Docker**: 20.10 or later
- **Docker Compose**: 2.0 or later
- **Git**: Any recent version
- **Minimum 4GB RAM** 
- **Minimum 10GB disk space** 

## Quick Installation

### 1. Clone Repository

```bash
git clone https://github.com/OpenContextAI/open-context.git
cd open-context
```

### 2. Start Services

```bash
# Start all services in background
docker compose up -d

# View startup logs
docker compose logs -f
```

### 3. Download Embedding Model

```bash
# Download the default embedding model (required for first run)
docker compose exec ollama ollama pull dengcao/Qwen3-Embedding-0.6B:F16
```

### 4. Verify Installation

```bash
# Check service health
curl http://localhost:8080/actuator/health

# Expected response:
# {"status":"UP","groups":["liveness","readiness"]}
```

### 5. Access Interfaces

- **Admin UI**: http://localhost:3001
- **Core API**: http://localhost:8080
- **API Documentation**: http://localhost:8080/swagger-ui/index.html
- **Elasticsearch**: http://localhost:9200
- **MinIO Console**: http://localhost:9001

## Detailed Setup

### Docker Compose Configuration

OpenContext uses Docker Compose to orchestrate multiple services. The main configuration file is `docker-compose.yml` in the project root.

#### Service Overview

| Service | Internal Port | External Port | Purpose |
|---------|---------------|---------------|---------|
| open-context-core | 8080 | 8080 | Main application backend |
| open-context-admin-ui | 3000 | 3001 | Web administration interface |
| open-context-mcp-adapter | 3000 | 3000 | MCP protocol gateway |
| postgres | 5432 | 5432 | Metadata database |
| elasticsearch | 9200 | 9200 | Search engine and vector store |
| kibana | 5601 | 5601 | Elasticsearch management UI |
| ollama | 11434 | 11434 | Local embedding model server |
| minio | 9000 | 9000 | Object storage for documents |
| minio-console | 9001 | 9001 | MinIO web interface |
| unstructured-api | 8000 | - | Document parsing service |

### Environment Configuration

#### Production Environment Variables

Create a `.env` file in the project root:

```bash
# Core application
SPRING_PROFILES_ACTIVE=docker
OPENCONTEXT_API_KEY=your-secure-production-key

# Database credentials
POSTGRES_DB=opencontext
POSTGRES_USER=opencontext_user
POSTGRES_PASSWORD=secure-database-password

# Object storage credentials
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=secure-minio-password

# Optional: GPU acceleration
OLLAMA_RUNTIME=nvidia
```

#### Generating Secure Keys

```bash
# Generate a secure API key
openssl rand -hex 32

# Generate database password
openssl rand -base64 32
```

### Advanced Configuration

#### Custom Application Settings

Override default settings by creating `application-local.yml`:

```yaml
# Application-specific settings
app:
  search:
    snippet-max-length: 100
    bm25-weight: 0.4
    vector-weight: 0.6
  embedding:
    batch-size: 20
  content:
    default-max-tokens: 50000

# File upload limits
spring:
  servlet:
    multipart:
      max-file-size: 200MB
      max-request-size: 200MB

# Database connection pool
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
```

#### Elasticsearch Configuration

For production deployments, create `elasticsearch/elasticsearch.yml`:

```yaml
cluster.name: opencontext-cluster
node.name: opencontext-node-1

# Memory settings
bootstrap.memory_lock: true

# Network settings
network.host: 0.0.0.0
discovery.type: single-node

# Security settings (for production)
xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true
```

#### Ollama Model Management

```bash
# List available models
docker compose exec ollama ollama list

# Pull additional embedding models
docker compose exec ollama ollama pull nomic-embed-text
docker compose exec ollama ollama pull mxbai-embed-large

# Remove unused models
docker compose exec ollama ollama rm old-model-name

# Check model information
docker compose exec ollama ollama show dengcao/Qwen3-Embedding-0.6B:F16
```

## Production Deployment

### Docker Compose Production

Create `docker-compose.prod.yml` for production:

```yaml
version: '3.8'

services:
  open-context-core:
    build: ./core
    environment:
      SPRING_PROFILES_ACTIVE: prod
      OPENCONTEXT_API_KEY: ${OPENCONTEXT_API_KEY}
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 4G
          cpus: '2'
    restart: unless-stopped
    
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./backups:/backups
    deploy:
      resources:
        limits:
          memory: 2G
    restart: unless-stopped

  elasticsearch:
    build: ./elasticsearch
    environment:
      ES_JAVA_OPTS: "-Xms2g -Xmx2g"
      bootstrap.memory_lock: true
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - elasticsearch_data:/usr/share/elasticsearch/data
    deploy:
      resources:
        limits:
          memory: 4G
    restart: unless-stopped

volumes:
  postgres_data:
  elasticsearch_data:
  minio_data:
```

### Reverse Proxy Configuration

#### Nginx Configuration

```nginx
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # Core API
    location /api/ {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # Admin UI
    location / {
        proxy_pass http://localhost:3001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### Traefik Configuration

```yaml
version: '3.8'

services:
  traefik:
    image: traefik:v2.10
    command:
      - "--api.dashboard=true"
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencrypt.acme.tlschallenge=true"
      - "--certificatesresolvers.letsencrypt.acme.email=admin@your-domain.com"
      - "--certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json"
    labels:
      - "traefik.http.routers.api.rule=Host(`traefik.your-domain.com`)"
      - "traefik.http.routers.api.tls.certresolver=letsencrypt"
    
  open-context-core:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.api.rule=Host(`api.your-domain.com`)"
      - "traefik.http.routers.api.tls.certresolver=letsencrypt"
      - "traefik.http.services.api.loadbalancer.server.port=8080"
```

## Backup and Recovery

### Database Backup

```bash
# Create backup
docker compose exec postgres pg_dump -U opencontext_user opencontext > backup-$(date +%Y%m%d).sql

# Restore from backup
docker compose exec -T postgres psql -U opencontext_user opencontext < backup-20250821.sql
```

### Elasticsearch Backup

```bash
# Create snapshot repository
curl -X PUT "localhost:9200/_snapshot/backup_repo" -H 'Content-Type: application/json' -d'
{
  "type": "fs",
  "settings": {
    "location": "/usr/share/elasticsearch/snapshots"
  }
}'

# Create snapshot
curl -X PUT "localhost:9200/_snapshot/backup_repo/snapshot_$(date +%Y%m%d)"

# Restore snapshot
curl -X POST "localhost:9200/_snapshot/backup_repo/snapshot_20250821/_restore"
```

### MinIO Backup

```bash
# Install MinIO client
docker run --rm -it --entrypoint=/bin/sh minio/mc

# Configure MinIO client
mc alias set local http://localhost:9000 minioadmin your-minio-password

# Backup documents
mc mirror local/opencontext-documents /backup/documents/

# Restore documents
mc mirror /backup/documents/ local/opencontext-documents
```

## Troubleshooting

### Common Issues

#### Services Not Starting

```bash
# Check service status
docker compose ps

# View logs for specific service
docker compose logs open-context-core

# Restart specific service
docker compose restart open-context-core
```

#### Memory Issues

```bash
# Check memory usage
docker stats

# Increase memory limits in docker-compose.yml
deploy:
  resources:
    limits:
      memory: 8G
```

#### Port Conflicts

```bash
# Check port usage
netstat -tulpn | grep :8080

# Change ports in docker-compose.yml
ports:
  - "8081:8080"  # Map to different external port
```

#### Database Connection Issues

```bash
# Test database connection
docker compose exec open-context-core pg_isready -h postgres -p 5432

# Reset database
docker compose down
docker volume rm open-context_postgres_data
docker compose up -d
```

#### Elasticsearch Issues

```bash
# Check Elasticsearch health
curl http://localhost:9200/_cluster/health

# Reset Elasticsearch data
docker compose down
docker volume rm open-context_elasticsearch_data
docker compose up -d

# Check Elasticsearch logs
docker compose logs elasticsearch
```

### Performance Optimization

#### JVM Tuning

Set JVM options in `docker-compose.yml`:

```yaml
open-context-core:
  environment:
    JAVA_OPTS: >
      -Xms2g -Xmx4g
      -XX:+UseG1GC
      -XX:G1HeapRegionSize=16m
      -XX:+UseContainerSupport
      -XX:MaxRAMPercentage=75.0
```

#### Elasticsearch Tuning

```yaml
elasticsearch:
  environment:
    ES_JAVA_OPTS: "-Xms4g -Xmx4g"
    bootstrap.memory_lock: true
  ulimits:
    memlock:
      soft: -1
      hard: -1
```

### Monitoring Setup

#### Application Metrics

```bash
# View health endpoints
curl http://localhost:8080/actuator/health
curl http://localhost:8080/actuator/metrics
curl http://localhost:8080/actuator/info
```

#### Log Aggregation

Configure structured logging in `application.yml`:

```yaml
logging:
  level:
    com.opencontext: INFO
  pattern:
    console: "%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n"
  config: classpath:logback-spring.xml
```

## Security Hardening

### API Key Management

```bash
# Generate strong API key
openssl rand -hex 32

# Set in environment
export OPENCONTEXT_API_KEY="your-generated-key"

# Rotate API key
docker compose down
# Update OPENCONTEXT_API_KEY
docker compose up -d
```

### Network Security

```yaml
# Create isolated network
networks:
  opencontext-internal:
    driver: bridge
    internal: true
  opencontext-external:
    driver: bridge

services:
  open-context-core:
    networks:
      - opencontext-internal
      - opencontext-external
  
  postgres:
    networks:
      - opencontext-internal  # Only internal access
```

### File System Permissions

```bash
# Set proper ownership
sudo chown -R 1000:1000 ./data
sudo chmod -R 755 ./data

# Secure configuration files
chmod 600 .env
chmod 600 application-local.yml
```

This concludes the comprehensive installation and setup guide. For additional configuration options, refer to the Spring Boot and Elasticsearch documentation.