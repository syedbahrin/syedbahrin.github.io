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



