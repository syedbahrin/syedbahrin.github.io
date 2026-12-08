Below is a step-by-step deployment guide to install Docker Engine and Grafana Docker OpenTelemetry LGTM on your Rocky Linux 9.9 server.

We will deploy the complete observability stack:

    Grafana – dashboards and visualization.

    Loki – log aggregation.

    Tempo – distributed tracing.

    Prometheus – metrics storage.

    OpenTelemetry Collector – receives telemetry from applications.

    Pyroscope – continuous profiling.

1. Server information

|Parameter|Value|
|:-|:-|
|OS|Rocky Linux 9.9|
|Hostname|docker-otel-lgtm|
|IP address|192.168.122.142|
|Container runtime|Docker|
|Deployment|Grafana Docker OTEL LGTM|
|Grafana URL|http://192.168.122.142:3000|

2. Configure hostname

Login to your server and execute:
```
sudo hostnamectl set-hostname docker-otel-lgtm

hostnamectl
hostname -I
```

Update /etc/hosts:
```
sudo tee -a /etc/hosts > /dev/null <<'EOF'
192.168.122.228 awx
192.168.122.142 docker-otel-lgtm
192.168.122.67 k3s101
192.168.122.89 vm101
EOF
```

3. Update Rocky Linux
```
sudo dnf clean all

sudo dnf update -y

sudo dnf install -y \
  curl \
  wget \
  vim \
  git \
  firewalld \
  dnf-plugins-core
```

4. Install Docker Engine

Add the official Docker repository:
```
sudo dnf config-manager --add-repo \
https://download.docker.com/linux/rocky/docker-ce.repo
```

Install Docker Engine and Docker Compose:
```
sudo dnf install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

Enable and start Docker:
```
sudo systemctl enable --now docker
```

Verify Docker:
```
docker --version

docker compose version

sudo systemctl status docker
```

Test Docker:
```
sudo docker run hello-world
```

5. Configure Docker access

To allow your current Linux user to execute Docker commands without sudo:
```
sudo usermod -aG docker $USER
```

Log out and log back in.

Verify:
```
docker ps
```

Note: Membership in the Docker group effectively grants root-level privileges on the host. Only grant access to trusted administrators.

6. Create Docker OTEL LGTM deployment directory
```
sudo mkdir -p /opt/docker-otel-lgtm/data

sudo chown -R $USER:$USER /opt/docker-otel-lgtm

cd /opt/docker-otel-lgtm
```

7. Create Docker Compose configuration

Create the Compose file:
```
vi docker-compose.yml
```

Insert the following:
```

services:
  otel-lgtm:
    image: grafana/otel-lgtm:latest
    container_name: docker-otel-lgtm
    hostname: docker-otel-lgtm

    restart: unless-stopped

    ports:
      # Grafana
      - "3000:3000"

      # OpenTelemetry OTLP gRPC
      - "4317:4317"

      # OpenTelemetry OTLP HTTP
      - "4318:4318"

      # Prometheus
      - "9090:9090"

      # Tempo
      - "3200:3200"

      # Pyroscope
      - "4040:4040"

      # Loki
      - "3100:3100"

    volumes:
      - ./data:/data

    environment:
      - ENABLE_LOGS_ALL=true

    networks:
      - otel-network

networks:
  otel-network:
    driver: bridge

This configuration:

    Uses the official grafana/otel-lgtm image.

    Automatically restarts the container.

    Persists data in /opt/docker-otel-lgtm/data.

    Exposes Grafana and OpenTelemetry endpoints.

The LGTM image includes Grafana, Loki, Tempo, Prometheus and the OpenTelemetry Collector.

9. Deploy Docker OTEL LGTM

Navigate to the deployment directory:
```
cd /opt/docker-otel-lgtm
```

Pull the image:
```
docker compose pull
```

Start the stack:
```
docker compose up -d
```

Check deployment:
```
docker compose ps
```

Check container logs:
```
docker logs -f docker-otel-lgtm
```

Allow some time for the initial startup.
10. Access Grafana

Open your browser:
|Field|Value|
|:-|:-|
|URL|http://192.168.122.142:3000|
|Username|Password|
|admin|admin|

Change the default password after the first login.
11. Verify OpenTelemetry endpoints

Your OTEL LGTM server will provide these endpoints:

|Service|Endpoint|
|:-|:-|
|Grafana|http://192.168.122.142:3000|
|OTLP gRPC|192.168.122.142:4317|
|OTLP HTTP|http://192.168.122.142:4318|
|Prometheus|http://192.168.122.142:9090|
|Tempo|http://192.168.122.142:3200|
|Pyroscope|http://192.168.122.142:4040|

For applications sending OpenTelemetry data, configure:
```
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf

OTEL_EXPORTER_OTLP_ENDPOINT=http://192.168.122.142:4318
```

12. Useful Docker management commands

|Operation|Command|
|:-|:-|
|Start|docker compose up -d|
|Stop|docker compose down|
|Restart|docker compose restart|
|Check status|docker compose ps|
|View logs|docker compose logs -f|
|Pull latest image|docker compose pull|
|Upgrade deployment|docker compose up -d|
|Container resource usage|docker stats|

Check running processes inside the container

Execute:
```
docker top docker-otel-lgtm
```

Check container health
```
docker inspect docker-otel-lgtm \
  --format='Status: {{.State.Status}}
Health: {{.State.Health.Status}}
Started: {{.State.StartedAt}}'
```
Expected:
```
Status: running
Health: healthy
```

Check Grafana and backend endpoints

Run:
```
#!/bin/bash

echo "===================================="
echo " Docker OTEL LGTM Health Check"
echo "===================================="

check_service() {
    NAME="$1"
    URL="$2"

    RESPONSE=$(curl -s --max-time 5 "$URL")

    if [ $? -eq 0 ] && [ -n "$RESPONSE" ]; then
        echo "[OK] $NAME"
        echo "     $RESPONSE"
    else
        echo "[FAILED] $NAME"
    fi

    echo
}
```
Result:
```
check_service "Grafana" \
--format='{{.State.Health.Status}}'======="
====================================
 Docker OTEL LGTM Health Check
====================================
[OK] Grafana
     {
  "database": "ok",
  "version": "13.3.2",
  "commit": "bd754986872f554d30a147ebd605a7fe15881a28"
}

[OK] Prometheus
     Prometheus Server is Healthy.

[OK] Loki
     ready

[OK] Tempo
     ready

[OK] Pyroscope
     ready

====================================
 Docker Container Health
====================================
healthy
````
