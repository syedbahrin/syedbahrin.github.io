## Deploy AWX on awx (k3s) with GitHub Integration

### This procedure deploys a single-node Kubernetes cluster using K3s and installs Ansible AWX through the official AWX Operator.

The deployment uses K3s Local Path Provisioner for persistent storage, NodePort for web access, and GitHub credentials for Ansible project synchronization.
Deployment architecture

|Component|Configuration|
|:-|:-|
|Kubernetes|K3s single-node|
|Hostname|awx|
|Namespace|awx|
|AWX Operator|Version 2.19.1|
|PostgreSQL storage|10Gi|
|AWX projects storage|10Gi|
|Storage provisioner|K3s Local Path|
|AWX Web UI|NodePort 30080|
|Git integration|GitHub PAT|

Configure all four VMs (Rocky Linux 9.9)

|Hostname|IP|
|:-|:-|
|AWX|192.168.122.228|
|docker-otel-lgtm|192.168.122.142|
|k3s101|192.168.122.67|
|vm101|192.168.122.89|

Run these commands on each Rocky Linux VM:
```
sudo dnf update -y

sudo dnf install -y \
  curl \
  wget \
  git \
  vim \
  nano \
  bash-completion \
  net-tools \
  bind-utils \
  iproute \
  iputils \
  tar \
  unzip \
  jq \
  chrony \
  firewalld \
  policycoreutils-python-utils \
  container-selinux
```

Disable swap: Run the following command to turn off all active swap devices and swap files on the node:
```
sudo swapoff -a
```

Prevent Swap After Reboot: Comment out or remove any swap entries in /etc/fstab so swap does not come back when the machine restarts:
```
sudo sed -i.bak '/\sswap\s/ s/^/#/' /etc/fstab
```

Run this command to append all four host entries to /etc/hosts cleanly without duplicates:
```
sudo tee -a /etc/hosts > /dev/null <<'EOF'
192.168.122.228 awx
192.168.122.142 docker-otel-lgtm
192.168.122.67 k3s101
192.168.122.89 vm101
EOF
```

Verify the Entries
Check that the lines were added properly:
```
tail -n 4 /etc/hosts
```

Test name resolution for one of the hosts:
```
getent hosts awx k3s101
```

If you re-run the append command multiple times, it will add duplicate lines. To add entries only when the hostname is not already in /etc/hosts, use this idempotent version instead:
```
printf '%s\n' \
  '192.168.122.228 awx' \
  '192.168.122.142 docker-otel-lgtm' \
  '192.168.122.67 k3s101' \
  '192.168.122.89 vm101' | while read -r ip host; do
    grep -qw "$host" /etc/hosts || echo "$ip $host" | sudo tee -a /etc/hosts > /dev/null
  done
```

Configure networking

Check your network interface:
```
ip addr
ip route
```

Enable IP forwarding:
```
sudo tee /etc/sysctl.d/99-kubernetes.conf <<EOF
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

sudo sysctl --system
```

Install K3s

Install K3s using the official installation script.
```
curl -sfL https://get.k3s.io | sh -s - \
  --write-kubeconfig-mode 640
```

Check the K3s service:
```
sudo systemctl status k3s
```

Check the K3s version:
```
sudo k3s --version
```

Configure kubectl

For security, configure kubectl using the regular Linux user's home directory rather than exposing the Kubernetes configuration to all local users.
```
mkdir -p ~/.kube

sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config

sudo chown "$(id -u):$(id -g)" ~/.kube/config

chmod 600 ~/.kube/config
```

Set the KUBECONFIG environment variable:
```
echo 'export KUBECONFIG=$HOME/.kube/config' \
  >> ~/.bashrc

source ~/.bashrc
```

Verify the Kubernetes cluster:
```
kubectl get nodes -o wide

kubectl get pods -A
```
Expected result:

    Node name: k3s101

    Node status: Ready

    K3s system pods: Running

Prepare Namespace and Host Directories

Create the AWX namespace:
```
kubectl create namespace awx
```

Create the host storage directories:
```
sudo mkdir -p /data/postgres-15
sudo mkdir -p /data/projects
```

Set ownership for the projects directory:
```
sudo chown -R 1000:0 /data/projects
```

Verify:
```
ls -ld /data/postgres-15
ls -ld /data/projects
```

Important storage consideration

K3s Local Path Provisioner dynamically creates storage directories under:
```
/var/lib/rancher/k3s/storage
```

Creating /data/postgres-15 and /data/projects alone does not make Kubernetes use those directories.

For this deployment, use the default local-path StorageClass. If you specifically require the /data directories, configure explicit PersistentVolumes and bind the corresponding PVCs to them instead.

Check the default storage class:
```
kubectl get storageclass
```

Expected:
```
local-path (default)
```

Deploy AWX Operator via Kustomize

The AWX Operator manages the deployment and lifecycle of AWX components on Kubernetes.

Create the deployment directory:
```
mkdir -p ~/awx-deploy

cd ~/awx-deploy
```

Create kustomization.yaml:
```
cat <<'EOF' > kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: awx

resources:
  - github.com/ansible/awx-operator/config/default?ref=2.19.1

images:
  - name: quay.io/ansible/awx-operator
    newTag: 2.19.1
  - name: gcr.io/kubebuilder/kube-rbac-proxy
    newName: quay.io/brancz/kube-rbac-proxy
    newTag: v0.15.0
EOF

kubectl apply -k .
```

Deploy the AWX Operator:
```
kubectl apply -k .
```

Wait for the operator deployment:
```
kubectl rollout status \
  deployment/awx-operator-controller-manager \
  -n awx \
  --timeout=180s
```

Verify the operator:
```
kubectl get pods -n awx

kubectl get deployments -n awx

kubectl get crd awxs.awx.ansible.com
```

Expected result:

    AWX Operator pod: Running

    Operator deployment: Available

    AWX CRD: Registered

Create AWX Instance

Create the AWX custom resource configuration.

File: awx-instance.yaml
```
cat <<'EOF' > awx-instance.yaml
apiVersion: awx.ansible.com/v1beta1
kind: AWX

metadata:
  name: awx
  namespace: awx

spec:
  # Expose AWX through NodePort
  service_type: nodeport
  nodeport_port: 30080

  # PostgreSQL persistent storage
  postgres_storage_class: local-path
  postgres_storage_requirements:
    requests:
      storage: 10Gi

  # AWX projects persistent storage
  projects_persistence: true
  projects_storage_class: local-path
  projects_storage_size: 10Gi
  projects_storage_access_mode: ReadWriteOnce
EOF
```

Apply the AWX configuration:
```
kubectl apply -f awx-instance.yaml
```

Alternatively, check the AWX deployment status:
```
kubectl get awx -n awx

kubectl describe awx awx -n awx
```

Check persistent volume claims:
```
kubectl get pvc -n awx
```

Both PostgreSQL and AWX projects storage should have their PVCs provisioned and bound.

Important: Do not manually delete AWX-managed PVCs during deployment. The AWX Operator manages these resources.

If firewalld is enabled, allow the NodePort:
```
sudo firewall-cmd --permanent \
  --add-port=30080/tcp

sudo firewall-cmd --reload
```

Verify the AWX service:
```
kubectl get svc -n awx
```

Retrieve Initial AWX Admin Password

Retrieve the automatically generated administrator password:
```
kubectl get secret awx-admin-password \
  -n awx \
  -o jsonpath='{.data.password}' \
  | base64 --decode

echo
```

Check firewalld on Rocky Linux 9.9

Run:
```
sudo systemctl is-active firewalld
```

If it returns active, check the current firewall configuration:
```
sudo firewall-cmd --get-active-zones

sudo firewall-cmd --list-all
```

```
sudo firewall-cmd --permanent --add-port=6443/tcp

sudo firewall-cmd --permanent --zone=trusted --add-source=10.42.0.0/16

sudo firewall-cmd --permanent --zone=trusted --add-source=10.43.0.0/16

sudo firewall-cmd --reload
```

And:
```
kubectl top pods -A
```

You should eventually see CPU and memory usage for your awx node and its pods.
```
NAMESPACE     NAME                                      CPU(cores)   MEMORY(bytes)   
NAMESPACE     NAME                                              CPU(cores)   MEMORY(bytes)   
awx           awx-operator-controller-manager-8fb859587-pggjl   1m           47Mi            
awx           awx-postgres-15-0                                 3m           59Mi            
awx           awx-task-7777866-wl2lb                            13m          1249Mi          
awx           awx-web-977667b5b-m6q8v                           5m           1248Mi          
kube-system   coredns-b665f9f77-rl7ww                           1m           14Mi            
kube-system   local-path-provisioner-56c6584955-fs9qj           1m           12Mi            
kube-system   metrics-server-7ff696777f-6vb7r                   3m           24Mi            
kube-system   svclb-traefik-1307fc55-6wtjk                      0m           0Mi             
kube-system   traefik-587fc9b5d6-srcm5                          1m           27Mi        
```

Access AWX Web UI

Once AWX Web and AWX Task are running, retrieve the server IP:
```
hostname -I
```

Access AWX from your workstation:
```
http://192.168.122.228:30080
```

AWX login information:

|Setting|Value|
|:-|:-|
|URL|http://192.168.122.228:30080|
|Username|admin|
|Password	|Retrieved from Kubernetes Secret|

Log in to AWX and change the administrator password.

### Configure GitHub Integration

GitHub integration allows AWX to synchronize Ansible playbooks, roles, and other automation content directly from GitHub repositories.

There are two authentication methods:
Option A: GitHub Personal Access Token (PAT)

Recommended for private GitHub repositories when using HTTPS.

Generate GitHub PAT

Navigate to:

GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens.

Create a token with the following permissions:
|Field|Value|
|:-|:-|
|Token name|AWX|
|Decription||
|resource Owner||
|Expiration||
|Repository access|Public repository|
|Permission||

![Alt text](images/AWX-GitHub-PAT.png)

### Configure GitHub credential in AWX

Navigate to:

Resources → Credentials → Add

|Field|Value|
|:-|:-|
|Name|GitHub-AWX|
|Description|Homelab|
|Organization|Default|
|Credential Type| Source Control|
|Username|AWX|
|Password|Paste the generated password from GitHub|

![Alt text](images/AWX-GitHub-Credentials.png)

### Configure GitHub Project in AWX

Navigate to:

Resources → Projects → Add

|Field|Value|
|:-|:-|
|Name|homelab|
|Description|Homelab|
|Organization|Default|
|Execution Environment|AWX EE (latest)|
|Source Control Type|Git|
|Source Control Branch/Tag/Commit|main|
|Source Control URL|https://github.com/syedbahrin/homelab.git|
|Source Credential|GitHub-AWX|

![Alt text](images/AWX-GitHub-Projects.png)

### Synchronize the repository

Navigate to:

Resources → Projects → Select homelab → Click Sync → Open Jobs to monitor synchronization job

![Alt text](images/AWX-GitHub-Projects-Output.png)

### Create host in inventory

Navigate to:

Resources → Inventories → Add → Add inventory

|Field|Value|
|:-|:-|
|Name|homelab-Rocky-Linux-9|
|Description|Homelab - Rocky Linux 9|
|Organization|Default|

![Alt text](images/AWX-GitHub-Create-new-inventory.png)

### View newly created inventory

Navigate to:

Resources → Inventories

![Alt text](images/AWX-GitHub-Inventories.png)

### View detail

Navigate to:

Resources → Inventories → homelab-Rocky-Linux-9

|Field|Value|
|:-|:-|
|Name|homelab-Rocky-Linux-9|
|Description|SSH credential for Rocky Linux 9.9|
|Organization|Default|
|Credential Type| Machine |
|Username| ansible|
|Password| |
|Privilege Escalation Method|sudo||
|Privilege Escalation Username|root|

![Alt text](images/AWX-GitHub-Create-New-Credential.png)

![Alt text](images/AWX-GitHub-Create-new-inventory-Details.png)

### View newly created inventory

Click on Hosts tab

|Field|Value|
|:-|:-|
|Name|vm1010|
|Description|vm101 - Rocky Linux 9.9 managed host|
|Variables|ansible_host: 192.168.122.89 <br> ansible_port: 22 <br> ansible_user: ansible|

![Alt text](images/AWX-GitHub-Creat-new-host.png)

### Create new template

Resources → Templates → Add

|Field|Value|
|:-|:-|
|Name|Linux-homelab|
|Description||
|Job Type|Run|
|Inventory|homelab-Rocky-Linux-9|
|Project|homelab|
|Execution Environment||
|Playbook|test-connectivity.yml|
|Credential|homelab-Rocky-Linux-9|

![Alt text](images/AWX-GitHub-Create-New-Job-Template.png)

### View Jobs status

Navigate to:

Views → Jobs → 5 - Linux-homelab

![Alt text](images/AWX-GitHub-Jobs-Linux-homelab.png)


