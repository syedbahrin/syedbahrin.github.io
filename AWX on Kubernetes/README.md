Deploy K3s and AWX on k3s101 with GitHub Integration

This procedure deploys a single-node Kubernetes cluster using K3s and installs Ansible AWX through the official AWX Operator.

The deployment uses K3s Local Path Provisioner for persistent storage, NodePort for web access, and GitHub credentials for Ansible project synchronization.
Deployment architecture

|Component|Configuration|
|:-|:-|
|Kubernetes|K3s single-node|
|Hostname|k3s101|
|Namespace|awx|
|AWX Operator|Version 2.19.1|
|PostgreSQL storage|10Gi|
|AWX projects storage|10Gi|
|Storage provisioner|K3s Local Path|
|AWX Web UI|NodePort 30080|
|Git integration|GitHub PAT or SSH Deploy Key|

Prerequisites: A Linux server running a compatible RHEL/Fedora-based distribution, sudo privileges, internet connectivity, and a static IP address or DHCP reservation.
1. Prepare k3s101

SSH into k3s101 and update the operating system (Rocky Linux 10.3).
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

Disable swap:
Run the following command to turn off all active swap devices and swap files on the node:
```
sudo swapoff -a
```

Prevent Swap After Reboot:
Comment out or remove any swap entries in /etc/fstab so swap does not come back when the machine restarts:
```
sudo sed -i.bak '/\sswap\s/ s/^/#/' /etc/fstab
```

Configure time synchronization
Enable Chrony:
```
sudo systemctl enable --now chronyd
```

Verify:
```
chronyc tracking
```

Check time sources:
```
chronyc sources -v
```

Correct time synchronization is important for Kubernetes certificates, authentication and application logs.

Configure networking

Enable IP forwarding:
```
sudo tee /etc/sysctl.d/99-kubernetes.conf <<EOF
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

sudo sysctl --system
```

2. Install K3s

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

3. Prepare Namespace and Host Directories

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

4. Deploy AWX Operator via Kustomize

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

5. Create AWX Instance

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

Monitor the deployment:
```
kubectl get pods,svc,pvc -n awx -w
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
6. Access AWX Web UI

Once AWX Web and AWX Task are running, retrieve the server IP:
```
hostname -I
```

Access AWX from your workstation:
```
http://<k3s101-ip>:30080
```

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

For hostname-based access and HTTPS, you can alternatively configure K3s Traefik Ingress with TLS.

7. Retrieve Initial AWX Admin Password

Retrieve the automatically generated administrator password:
```
kubectl get secret awx-admin-password \
  -n awx \
  -o jsonpath='{.data.password}' \
  | base64 --decode

echo
```

AWX login information:

|Setting|Value|
|:-|:-|
|URL|http://<k3s101-ip>:30080|
|Username|admin|
|Password	|Retrieved from Kubernetes Secret|

Log in to AWX and change the administrator password.

8. Configure GitHub Integration

GitHub integration allows AWX to synchronize Ansible playbooks, roles, and other automation content directly from GitHub repositories.

There are two authentication methods:
Option A: GitHub Personal Access Token (PAT)

Recommended for private GitHub repositories when using HTTPS.

Step 1. Generate GitHub PAT

Navigate to:

GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens.

Create a token with the following permissions:
|Permission|Access|
|:-|:-|
|Repository access|Selected repositories|
|Contents|Read-only|
|Metadata|Read-only|

Step 2. Create GitHub credential in AWX

Navigate to:

Resources → Credentials → Add.

## Pending








## Pending

How to create Inventory in AWX

1. Configure AWX Inventory<br>
Go to Resources → Inventories → K3S-Inventory → Groups.<br>
Create this group:<br>

|Field|Value|
|:-|:-|
|Name|rocky_servers|
|Description|Rocky Linux servers|

Then open rocky_servers → Hosts → Add and select k3s201.<br>
Your inventory should look like:<br>

```
ansible_host: 10.10.10.150
ansible_user: ansible
ansible_connection: ssh
ansible_python_interpreter: auto_silent
```

2. Your Ansible playbook
Create this file in your GitHub repository:<br>
check-rocky-connectivity.yml<br>

```
---
- name: Test Rocky Linux connectivity
  hosts: rocky_servers
  gather_facts: yes

  tasks:
    - name: Display hostname
      ansible.builtin.debug:
        msg: "Connected to {{ inventory_hostname }}"

    - name: Display operating system
      ansible.builtin.debug:
        msg: "{{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}"

    - name: Check uptime
      ansible.builtin.command: uptime
      register: server_uptime
      changed_when: false

    - name: Display uptime
      ansible.builtin.debug:
        var: server_uptime.stdout
```

3. Configure AWX Job Template
Go to Resources → Templates → Add → Add job template.<br>
Use these settings:<br>

|Field|Value|
|:-|:-|
|Name|Check-Rocky-Connectivity|
|Job Type|Run|
|Inventory|K3S-Inventory|
|Project|K3S-Monitor|
|Playbook|test-connectivity.yml|
|Credentials|SSH-k3s201|
|Verbosity|1 (Verbose)|

Click Save.
4. Expected AWX job output

When you launch the job, you should see something similar to:

AWX Output:
```
ok: [k3s201]
TASK [Display hostname] ********************************************************
ok: [k3s201] => {
    "msg": "Connected to k3s201"
}
TASK [Display operating system] ************************************************
ok: [k3s201] => {
    "msg": "Rocky 10.3"
}
TASK [Check uptime] ************************************************************
ok: [k3s201]
TASK [Display uptime] **********************************************************
ok: [k3s201] => {
    "server_uptime.stdout": " 16:07:25 up 14:44,  3 users,  load average: 0.48, 0.45, 0.28"
}
PLAY RECAP *********************************************************************
k3s201                     : ok=5    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

5. Important prerequisites

On k3s201, check:
```
cat /etc/rocky-release
python3 --version
sudo systemctl status sshd
```
Make sure:

    Rocky Linux is installed.
    SSH service is running.
    Python 3 is installed.
    AWX execution environment can reach 10.10.10.150:22.
    The ansible account can log in using the configured SSH key.

One recommendation: Your current playbook already does more than a basic connectivity test. It verifies SSH access, gathers OS information, and checks uptime. This is a good foundation for a Rocky Linux server health-check project.

You can later extend it to check disk usage, memory utilization, CPU load and system service status.


