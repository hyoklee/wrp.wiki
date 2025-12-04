# DataHub Deployment Guide for Podman

This guide documents the complete steps to deploy DataHub using Podman
on Ares master.
Compute node doesn't have enough space on `/tmp/`.
Use NVMe partition in `.config/containers/storage.conf`.

## System Information

- **Platform:** Linux (Ubuntu-based)
- **Podman Version:** 5.6.2
- **DataHub Version:** v1.2.0
- **Working Directory:** `/mnt/common/hyoklee/.datahub/quickstart`
- **User Home:** `/home/hyoklee`

## Prerequisites

### Required Tools
```bash
# Podman and related tools
/home/hyoklee/miniconda3/bin/podman --version
/home/hyoklee/miniconda3/bin/podman-compose --version

# DataHub CLI
/home/hyoklee/miniconda3/bin/datahub version

# Container runtime
/home/hyoklee/miniconda3/bin/runc --version

# DNS resolver for containers
/home/hyoklee/miniconda3/bin/aardvark-dns --version
```

## Configuration Steps

### 1. Podman Configuration

Create `/home/hyoklee/.config/containers/containers.conf`:

```toml
[engine]
runtime = "runc"
helper_binaries_dir = ["/home/hyoklee/miniconda3/libexec/podman"]

[engine.runtimes]
runc = [
  "/home/hyoklee/miniconda3/bin/runc"
]
```

**Why these settings:**
- `runtime = "runc"`: The default crun v0.16 only supports OCI spec 1.0.0, but DataHub containers use OCI spec 1.2.1
- `helper_binaries_dir`: Required for rootlessport and aardvark-dns to enable port forwarding and DNS resolution

### 2. DNS Configuration

Create symlink for aardvark-dns:
```bash
ln -sf /home/hyoklee/miniconda3/bin/aardvark-dns /home/hyoklee/miniconda3/libexec/podman/aardvark-dns
```

**Why:** Podman needs aardvark-dns in the libexec directory for container name resolution.

### 3. DataHub Configuration

#### Environment Variables

Create `/home/hyoklee/.datahub/quickstart/.env`:

```bash
DATAHUB_VERSION=v1.2.0
UI_INGESTION_DEFAULT_CLI_VERSION=1.2.0
HOME=/home/hyoklee
```

#### Docker Compose File

Download and modify the compose file:

```bash
cd /home/hyoklee/.datahub/quickstart
curl -L -o docker-compose.yml \
  https://raw.githubusercontent.com/datahub-project/datahub/v1.2.0/docker/quickstart/docker-compose.quickstart-profile.yml
```

**Required Change - MySQL Port:**
Edit `docker-compose.yml` and change MySQL port from 3306 to 3307 (line 271):

```yaml
    ports:
    - mode: ingress
      target: 3306
      published: '3307'  # Changed from 3306 to avoid conflict
      protocol: tcp
```

**Why:** Port 3306 is already in use by another MySQL instance on the system.

## Deployment Process

### Method 1: Using podman-compose (Partial)

This method starts the infrastructure but has issues with health checks:

```bash
cd /home/hyoklee/.datahub/quickstart

# Deploy infrastructure and setup containers
/home/hyoklee/miniconda3/bin/podman-compose --profile quickstart up -d
```

**Issue:** Health checks don't complete properly, preventing dependent services from starting automatically.

### Method 2: Manual Container Deployment (Recommended)

#### Step 1: Deploy Infrastructure

```bash
cd /home/hyoklee/.datahub/quickstart
/home/hyoklee/miniconda3/bin/podman-compose --profile quickstart up -d
```

Wait for setup containers to complete (~2-3 minutes). Verify:

```bash
/home/hyoklee/miniconda3/bin/podman ps -a
```

You should see:
- `datahub_kafka-setup_1` - Exited (0)
- `datahub_mysql-setup_1` - Exited (0)
- `datahub_opensearch-setup_1` - Exited (0)
- `datahub_system-update-quickstart_1` - Exited (0)

#### Step 2: Start DataHub GMS (Backend)

```bash
/home/hyoklee/miniconda3/bin/podman run -d \
  --name datahub_datahub-gms-quickstart_1 \
  --network datahub_network \
  --hostname datahub-gms \
  -p 8080:8080 \
  -e DATAHUB_SERVER_TYPE=quickstart \
  -e DATAHUB_TELEMETRY_ENABLED=false \
  -e EBEAN_DATASOURCE_DRIVER=com.mysql.jdbc.Driver \
  -e EBEAN_DATASOURCE_HOST=mysql:3306 \
  -e EBEAN_DATASOURCE_USERNAME=datahub \
  -e EBEAN_DATASOURCE_PASSWORD=datahub \
  -e EBEAN_DATASOURCE_URL='jdbc:mysql://mysql:3306/datahub?verifyServerCertificate=false&useSSL=true&useUnicode=yes&characterEncoding=UTF-8&enabledTLSProtocols=TLSv1.2' \
  -e ELASTICSEARCH_HOST=search \
  -e ELASTICSEARCH_PORT=9200 \
  -e ELASTICSEARCH_PROTOCOL=http \
  -e ELASTICSEARCH_USE_SSL=false \
  -e ENTITY_REGISTRY_CONFIG_PATH=/datahub/datahub-gms/resources/entity-registry.yml \
  -e KAFKA_BOOTSTRAP_SERVER=broker:29092 \
  -e SCHEMA_REGISTRY_TYPE=INTERNAL \
  -e KAFKA_SCHEMAREGISTRY_URL=http://datahub-gms:8080/schema-registry/api/ \
  -e GRAPH_SERVICE_IMPL=elasticsearch \
  -e JAVA_OPTS='-Xms1g -Xmx1g' \
  -e MAE_CONSUMER_ENABLED=true \
  -e MCE_CONSUMER_ENABLED=true \
  -e PE_CONSUMER_ENABLED=true \
  -v /home/hyoklee/.datahub/plugins:/etc/datahub/plugins \
  -v /home/hyoklee/.datahub/search:/etc/datahub/search \
  acryldata/datahub-gms:v1.2.0
```

**Startup time:** ~40-45 seconds

#### Step 3: Start DataHub Frontend

```bash
/home/hyoklee/miniconda3/bin/podman run -d \
  --name datahub_frontend-quickstart_1 \
  --network datahub_network \
  --hostname datahub-frontend-react \
  -p 9002:9002 \
  -e DATAHUB_GMS_HOST=datahub-gms \
  -e DATAHUB_GMS_PORT=8080 \
  -e DATAHUB_SECRET=YouKnowNothing \
  -e KAFKA_BOOTSTRAP_SERVER=broker:29092 \
  -v /home/hyoklee/.datahub/plugins:/etc/datahub/plugins \
  acryldata/datahub-frontend-react:v1.2.0
```

## Verification

### Check Container Status

```bash
/home/hyoklee/miniconda3/bin/podman ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

Expected output:
```
NAMES                             STATUS                       PORTS
datahub_mysql_1                   Up (starting)                0.0.0.0:3307->3306/tcp
datahub_opensearch_1              Up (starting)                0.0.0.0:9200->9200/tcp
datahub_kafka-broker_1            Up (starting)                0.0.0.0:9092->9092/tcp
datahub_frontend-quickstart_1     Up                           0.0.0.0:9002->9002/tcp
datahub_datahub-gms-quickstart_1  Up                           0.0.0.0:8080->8080/tcp
```

### Test Services

```bash
# Test OpenSearch
curl http://localhost:9200

# Test MySQL connectivity
mysqladmin ping -h 127.0.0.1 -P 3307 -u datahub -pdatahub

# Test Kafka
nc -zv localhost 9092

# Test DataHub Frontend
curl -s -o /dev/null -w "%{http_code}" http://localhost:9002

# Test DataHub GMS
curl http://localhost:8080/health
```

### Check Logs

```bash
# GMS logs
/home/hyoklee/miniconda3/bin/podman logs datahub_datahub-gms-quickstart_1

# Frontend logs
/home/hyoklee/miniconda3/bin/podman logs datahub_frontend-quickstart_1

# Infrastructure logs
/home/hyoklee/miniconda3/bin/podman logs datahub_kafka-broker_1
/home/hyoklee/miniconda3/bin/podman logs datahub_mysql_1
/home/hyoklee/miniconda3/bin/podman logs datahub_opensearch_1
```

## Accessing DataHub

- **Web UI:** http://localhost:9002
- **API:** http://localhost:8080
- **Default Credentials:**
  - Username: `datahub`
  - Password: `datahub`

## Port Mappings

| Service    | Container Port | Host Port | Purpose                |
|------------|----------------|-----------|------------------------|
| MySQL      | 3306           | 3307      | Database               |
| OpenSearch | 9200           | 9200      | Search index           |
| Kafka      | 9092           | 9092      | Message broker         |
| GMS        | 8080           | 8080      | Backend API            |
| Frontend   | 9002           | 9002      | Web UI                 |

## Managing the Deployment

### Start All Services

```bash
cd /home/hyoklee/.datahub/quickstart

# Start infrastructure
/home/hyoklee/miniconda3/bin/podman start datahub_kafka-broker_1 datahub_mysql_1 datahub_opensearch_1

# Wait 30 seconds, then start application services
sleep 30
/home/hyoklee/miniconda3/bin/podman start datahub_datahub-gms-quickstart_1 datahub_frontend-quickstart_1
```

### Stop All Services

```bash
/home/hyoklee/miniconda3/bin/podman stop datahub_datahub-gms-quickstart_1 datahub_frontend-quickstart_1
/home/hyoklee/miniconda3/bin/podman stop datahub_kafka-broker_1 datahub_mysql_1 datahub_opensearch_1
```

### Restart Services

```bash
/home/hyoklee/miniconda3/bin/podman restart datahub_datahub-gms-quickstart_1 datahub_frontend-quickstart_1
```

### Remove All Containers (Clean Slate)

```bash
cd /home/hyoklee/.datahub/quickstart

# Remove all containers
/home/hyoklee/miniconda3/bin/podman ps -aq | while read cid; do
  /home/hyoklee/miniconda3/bin/podman rm -f $cid 2>/dev/null || true
done

# Remove volumes (WARNING: This deletes all data!)
/home/hyoklee/miniconda3/bin/podman volume ls -q | while read vid; do
  /home/hyoklee/miniconda3/bin/podman volume rm -f $vid 2>/dev/null || true
done

# Remove network
/home/hyoklee/miniconda3/bin/podman network rm datahub_network
```

## Troubleshooting

### Issue: Health checks stuck in "starting"

**Symptom:** Infrastructure containers show "(starting)" status indefinitely.

**Cause:** Podman health checks not executing properly.

**Solution:** Health checks don't affect functionality. Services are operational despite "starting" status. Bypass by manually starting dependent services.

### Issue: Port 3306 already in use

**Symptom:** MySQL container fails to start with "port already in use" error.

**Cause:** Another MySQL instance is running on the default port.

**Solution:** Already configured to use port 3307 in docker-compose.yml.

### Issue: DNS resolution fails

**Symptom:** Containers can't resolve each other by hostname (e.g., "mysql", "broker").

**Cause:** aardvark-dns not installed or not in correct location.

**Solution:**
```bash
/home/hyoklee/miniconda3/bin/conda install -y -c conda-forge aardvark-dns
ln -sf /home/hyoklee/miniconda3/bin/aardvark-dns /home/hyoklee/miniconda3/libexec/podman/aardvark-dns
```

### Issue: OCI runtime errors ("crun: unknown version")

**Symptom:** Containers fail to start with "crun: unknown version specified" error.

**Cause:** Default crun v0.16 doesn't support OCI spec 1.2.1 used by DataHub images.

**Solution:** Switch to runc runtime (already configured in containers.conf).

### Issue: GMS fails to start - schema registry errors

**Symptom:** GMS crashes with "Unable to parse error message from schema registry" or schema registration errors.

**Cause:** Missing or incorrect schema registry configuration.

**Solution:** Ensure `SCHEMA_REGISTRY_TYPE=INTERNAL` is set in GMS environment variables.

### Issue: GMS fails to start - entity registry not found

**Symptom:** GMS crashes with "entity-registry.yml (No such file or directory)".

**Cause:** Missing `ENTITY_REGISTRY_CONFIG_PATH` environment variable.

**Solution:** Ensure `ENTITY_REGISTRY_CONFIG_PATH=/datahub/datahub-gms/resources/entity-registry.yml` is set.

## Data Persistence

DataHub data is stored in named volumes:
- `datahub_broker` - Kafka data
- `datahub_mysqldata` - MySQL database
- `datahub_osdata` - OpenSearch indices

These volumes persist across container restarts but will be lost if volumes are removed.

## Backup and Restore

### Backup

```bash
# Backup MySQL
/home/hyoklee/miniconda3/bin/podman exec datahub_mysql_1 \
  mysqldump -u datahub -pdatahub datahub > datahub_backup.sql

# Export OpenSearch indices
curl -X GET "localhost:9200/_cat/indices?v"
```

### Restore

```bash
# Restore MySQL
cat datahub_backup.sql | /home/hyoklee/miniconda3/bin/podman exec -i datahub_mysql_1 \
  mysql -u datahub -pdatahub datahub
```

## Performance Tuning

Current memory allocations:
- **GMS:** 1GB heap (`-Xms1g -Xmx1g`)
- **OpenSearch:** 512MB-1GB
- **Kafka:** 256MB

To increase GMS memory, modify the `JAVA_OPTS` environment variable:
```bash
-e JAVA_OPTS='-Xms2g -Xmx2g'
```

## Known Limitations

1. **Health Checks:** Infrastructure containers show "(starting)" status indefinitely but are fully functional.
2. **Docker Compose:** Cannot use `docker-compose` CLI directly due to health check dependency issues. Use manual deployment method instead.
3. **Port Conflicts:** MySQL runs on non-standard port 3307 due to conflict with existing MySQL instance.
4. **Podman Version:** Requires Podman 5.6+ for proper network and runtime support.

## Additional Resources

- DataHub Documentation: https://datahubproject.io/docs/
- Podman Documentation: https://docs.podman.io/
- Docker Compose file reference: https://github.com/datahub-project/datahub/tree/v1.2.0/docker/quickstart

## Quick Reference Commands

```bash
# View all containers
/home/hyoklee/miniconda3/bin/podman ps -a

# View logs
/home/hyoklee/miniconda3/bin/podman logs -f <container_name>

# Execute command in container
/home/hyoklee/miniconda3/bin/podman exec -it <container_name> bash

# Check resource usage
/home/hyoklee/miniconda3/bin/podman stats

# View networks
/home/hyoklee/miniconda3/bin/podman network ls

# View volumes
/home/hyoklee/miniconda3/bin/podman volume ls
```
