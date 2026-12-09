K3s + OpenTelemetry LGTM setup on Rocky Linux 10.3

We will use k3s201 (10.10.10.172) as the Kubernetes server and deploy the OpenTelemetry LGTM stack on it.

We will use the OpenTelemetry Collector on vm01 to forward telemetry to the K3s host.

Assumptions:

    No firewalld.

    SELinux disabled.

    k3s201 has a static IP of 10.10.10.172.

    vm01 can communicate with 10.10.10.172.

    Commands are executed as root unless stated otherwise.

2. Prepare Rocky Linux 10.3

Run on k3s201.

2.1 Set hostname and disable firewall/SELinux
```
**hostnamectl set-hostname k3s201

systemctl disable --now firewalld 2>/dev/null || true

setenforce 0 2>/dev/null || true

sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config**
```

Verify:
```
getenforce
systemctl is-active firewalld
hostnamectl
ip -br addr
```

Expected:

    SELinux: Disabled (after reboot).

    firewalld: inactive.

    Hostname: k3s201.

    IP: 10.10.10.172.

2.2 Install prerequisites
```
dnf update -y

dnf install -y \
  curl \
  wget \
  tar \
  git \
  vim \
  jq \
  chrony \
  iproute-tc \
  iptables \
  conntrack-tools \
  socat \
  ethtool \
  kernel-modules-extra
```


The objective is to monitor vm01 from the LGTM stack running on K3s.
Enable time synchronization:
```
systemctl enable --now chronyd
```

Load required kernel modules:
```
cat > /etc/modules-load.d/k3s.conf <<'EOF'
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter
```

Configure networking:
```
cat > /etc/sysctl.d/99-k3s.conf <<'EOF'
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sysctl --system
```

Check:
```
lsmod | grep -E 'overlay|br_netfilter'
sysctl net.ipv4.ip_forward
```

Rocky Linux 10 follows the RHEL 10 kernel requirements, including kernel-modules-extra for K3s. 

3. Install K3s server

We will use the default Flannel networking and embedded SQLite datastore. This is suitable for a single-server lab environment.

3.1 Configure K3s
```
mkdir -p /etc/rancher/k3s

cat > /etc/rancher/k3s/config.yaml <<'EOF'
write-kubeconfig-mode: "0644"
node-name: k3s201
node-ip: 10.10.10.172
advertise-address: 10.10.10.172
tls-san:
  - 10.10.10.172
  - k3s201
cluster-cidr: 10.42.0.0/16
service-cidr: 10.43.0.0/16
flannel-backend: vxlan
secrets-encryption: true
EOF
```

3.2 Install
```
curl -sfL https://get.k3s.io | sh -s - \
  --write-kubeconfig-mode 640
```

Enable and check:
```
systemctl enable --now k3s

systemctl status k3s
```

Check Kubernetes:
```
kubectl get nodes -o wide
kubectl get pods -A
```

Expected node:
```
NAME     STATUS   ROLES
k3s201   Ready    control-plane,master
```

3.3 Configure kubectl
```
mkdir -p ~/.kube

cp /etc/rancher/k3s/k3s.yaml ~/.kube/config

chmod 600 ~/.kube/config

kubectl get nodes
```

4. Deploy OpenTelemetry LGTM on K3s

We will use Grafana's official grafana/otel-lgtm image.

LGTM provides:
|Component|Purpose|
|:-|:-|
|Grafana|Visualization and dashboards|
|Loki|Log storage|
|Grafana Tempo||Distributed traces|
|Prometheus|Metrics|
|OpenTelemetry Collector|Telemetry ingestion|

The LGTM image is intended for development, demonstrations and testing. For this lab, it is a convenient all-in-one observability backend.

4.1 Create namespace
```
kubectl create namespace observability
```

4.2 Create persistent storage

For this single-node setup, use K3s's default local-path storage provisioner.
```
kubectl get storageclass
```
Expected:
```
local-path (default)
```

4.3 Deploy LGTM

Create the manifest:
```
mkdir -p /opt/otel-lgtm
cd /opt/otel-lgtm

cat > lgtm.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: lgtm-data
  namespace: observability
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 20Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lgtm
  namespace: observability
spec:
  replicas: 1
  selector:
    matchLabels:
      app: lgtm
  template:
    metadata:
      labels:
        app: lgtm
    spec:
      containers:
        - name: lgtm
          image: grafana/otel-lgtm:latest
          imagePullPolicy: IfNotPresent
          ports:
            - name: grafana
              containerPort: 3000
            - name: otlp-grpc
              containerPort: 4317
            - name: otlp-http
              containerPort: 4318
          volumeMounts:
            - name: data
              mountPath: /data
          readinessProbe:
            tcpSocket:
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
          livenessProbe:
            tcpSocket:
              port: 3000
            initialDelaySeconds: 60
            periodSeconds: 20
          resources:
            requests:
              cpu: 500m
              memory: 1Gi
            limits:
              memory: 4Gi
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: lgtm-data
---
apiVersion: v1
kind: Service
metadata:
  name: lgtm
  namespace: observability
spec:
  type: NodePort
  selector:
    app: lgtm
  ports:
    - name: grafana
      port: 3000
      targetPort: 3000
      nodePort: 30030
    - name: otlp-grpc
      port: 4317
      targetPort: 4317
      nodePort: 30317
    - name: otlp-http
      port: 4318
      targetPort: 4318
      nodePort: 30318
EOF

kubectl apply -f lgtm.yaml
```

Note: The latest image is convenient for initial testing. For a repeatable installation, pin the image to a tested release tag or digest after validating it.


4.4 Check deployment
```
kubectl get pods -n observability -o wide

kubectl get svc -n observability

kubectl get pvc -n observability
```

Wait for readiness:
```
kubectl rollout status deployment/lgtm -n observability \
  --timeout=300s
```
4.5 Access Grafana


5. Configure telemetry ingestion for vm01

Now we configure vm01 to send metrics, logs and traces to LGTM.

The ingestion endpoints are:

|Signal|Destination|
|:-|:-|
|OTLP gRPC|10.10.10.172:30317|
|OTLP HTTP|10.10.10.172:30318|
|Grafana|10.10.10.172:30030|

Recommended Use OTLP HTTP for the initial setup because it is straightforward to configure.
5.1 Install OpenTelemetry Collector on vm01

The following example assumes vm01 is Rocky Linux / RHEL-based.
```
dnf install -y curl wget tar
```

Download the OpenTelemetry Collector Contrib binary from the official release repository:

OpenTelemetry Collector releases 
```
sudo yum update

sudo yum -y install wget systemctl

wget https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.166.0/otelcol_0.166.0_linux_amd64.rpm

sudo rpm -ivh otelcol_0.166.0_linux_amd64.rpm
```

Install the binary as /usr/local/bin/otelcol-contrib and make it executable:
```
install -d /etc/otelcol-contrib

tar -xzf otelcol-contrib_*.tar.gz

install -m 0755 otelcol-contrib \
  /usr/local/bin/otelcol-contrib
```

If vm01 uses ARM64, download the corresponding ARM64 archive instead.

5.2 Configure the Collector

Create the configuration directory:
```
mkdir -p /etc/otelcol-contrib
```

Create:
```
vi /etc/otelcol-contrib/config.yaml
```

```
receivers:
  hostmetrics:
    collection_interval: 15s
    scrapers:
      cpu:
      load:
      memory:
      disk:
      filesystem:
      network:
      paging:
      processes:

  filelog:
    include:
      - /var/log/messages
      - /var/log/secure
      - /var/log/cron
    exclude:
      - /var/log/*.gz
    start_at: end
    include_file_path: true

processors:
  resourcedetection:
    detectors: [system]
    timeout: 5s
    override: false

  resource:
    attributes:
      - key: host.name
        value: vm01
        action: upsert
      - key: deployment.environment
        value: lab
        action: upsert

  batch:
    timeout: 5s
    send_batch_size: 1024

exporters:
  otlphttp:
    endpoint: http://10.10.10.172:30318
    compression: gzip
    timeout: 10s

  debug:
    verbosity: basic

service:
  telemetry:
    logs:
      level: info

  pipelines:
    metrics:
      receivers: [hostmetrics]
      processors: [resourcedetection, resource, batch]
      exporters: [otlphttp]

    logs:
      receivers: [filelog]
      processors: [resourcedetection, resource, batch]
      exporters: [otlphttp, debug]
```

This initial configuration collects:

    CPU utilization.

    Memory utilization.

    Disk usage.

    Filesystem utilization.

    Network activity.

    System load.

    Process information.

    System logs.

It does not yet collect distributed application traces. Those require application instrumentation or another trace receiver.

5.3 Create systemd service
```
cat > /etc/systemd/system/otelcol-contrib.service <<'EOF'
[Unit]
Description=OpenTelemetry Collector Contrib
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/otelcol-contrib \
  --config=/etc/otelcol-contrib/config.yaml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

Enable and start:
```
systemctl daemon-reload

systemctl enable --now otelcol-contrib

systemctl status otelcol-contrib
```

Check logs:
```
journalctl -u otelcol-contrib -f
```

5.4 Check network connectivity

From vm01:
```
curl -v http://10.10.10.172:30318/
```

An HTTP error such as 404 is acceptable for this simple connectivity test: it demonstrates that an HTTP service responded. It does not by itself prove successful telemetry ingestion.

Check the K3s service:
```
kubectl get svc -n observability lgtm
```

And inspect the LGTM pod logs:
```
kubectl logs -n observability deployment/lgtm --tail=100
```

The Collector configuration follows the official receiver, processor, exporter and pipeline model. 

6. Configure Grafana to observe vm01

Open:
Grafana on k3s201 

Log in and check the following.
6.1 Verify data sources

The LGTM stack includes provisioned data sources for:

    Prometheus – metrics

    Loki – logs

    Tempo – traces

Open:

Grafana → Connections → Data sources

Check that these data sources are available.
6.2 Query vm01 metrics

Go to:

Grafana → Explore → Prometheus

Try these PromQL queries.

CPU:
```
100 - (
  avg by (host_name) (
    rate(system_cpu_time_seconds_total{
      state="idle",
      host_name="vm01"
    }[5m])
  ) * 100
)
```

Memory:
```
system_memory_usage_bytes{
  host_name="vm01",
  state="used"
}
```

Disk:
```
system_filesystem_usage_bytes{
  host_name="vm01"
}
```

Network:
```
rate(system_network_io_bytes_total{
  host_name="vm01"
}[5m])
```

Metric names and attribute-to-label mappings can vary with Collector and backend versions. If a query returns no data, inspect available metrics in Explore and use the actual labels shown there.
6.3 Query vm01 logs

Go to:

Grafana → Explore → Loki

Try:
```
{host_name="vm01"}
```

Filter for errors:
```
{host_name="vm01"} |~ "(?i)error|failed|critical"
```

7. Enable application traces from vm01 (optional)

If vm01 runs applications such as Java, Python, Node.js or .NET, configure them to send traces to LGTM.

Set these environment variables for an application:
```
export OTEL_SERVICE_NAME=vm01-application
export OTEL_EXPORTER_OTLP_ENDPOINT=http://10.10.10.172:30318
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
```

8. Create a vm01 monitoring dashboard

I recommend a dashboard named:

VM01 - Linux Server Monitoring

Suggested panels:




