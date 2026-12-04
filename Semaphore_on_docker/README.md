|Field|Value|
|:-|:-|
|Operating System|RockyLinux 10.3 Minimal|
|Container runtime|Docker Engine|
|Orchestration|Docker Compose|
|Semaphore|Semaphore UI|
|Database|SQLite|
|Git integration|GitHub|
|Dedicated Linux account|ansible|
|Mount point|/opt/semaphore (for persistent Semaphore configuration and database storage)|

**Phase 1 – Configure DNS**
First, identify the active NetworkManager connection.
```
sudo nmcli connection show --active
```
Check the connection name and device. Assuming the connection profile is enp2s0, configure DNS:
```
sudo nmcli connection modify enp2s0 ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli connection modify enp2s0 ipv4.ignore-auto-dns yes
sudo nmcli connection up enp2s0
```
Validate:
```
cat /etc/resolv.conf
nmcli device show enp2s0 | grep IP4.DNS
getent hosts registry-1.docker.io
getent hosts github.com
```
DNS resolution should return IP addresses for both Docker Hub and GitHub.

**Phase 2 – Install Docker Engine**
Install prerequisites:
```
sudo dnf update -y
sudo dnf install -y \
  dnf-plugins-core \
  curl \
  wget \
  git \
  vim \
  nano \
  iptables \
  openssl \
  openssh-clients \
  python3 \
  python3-pip
```
Add Docker repository:
```
sudo dnf config-manager \
  --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```
Install Docker Engine and Compose:
```
sudo dnf install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```
Enable Docker:
```
sudo systemctl enable --now docker
```
Verify:
```
sudo systemctl status docker
sudo docker version
sudo docker compose version
sudo docker info
```
Test Docker:
```
sudo docker run --rm hello-world
```
**Phase 3 – Configure Ansible Automation Account and SSH Authentication**

Overview

We will configure a dedicated ansible Linux account for SSH-based automation between the Semaphore server and managed Linux servers.

The configuration involves:

1. Creating a dedicated Ansible account on the automation server.
2. Generating a dedicated SSH key pair.
3. Creating the Ansible account on each managed Linux server.
4. Installing the SSH public key on managed servers.
5. Configuring passwordless sudo for automation.
6. Testing SSH connectivity and remote privilege escalation.

**Environment**
|Component|Hostname|IP Address|
|:-|:-|:-|
|Automation server|rk01|xxx.xxx.xxx.xxx|
|Managed server|k3s01|xxx.xxx.xxx.xxx|
|Automation account|ansible| |
|SSH authentication|ED25519 key| |

**Create Ansible account on the automation server**

Run these commands on rk01 server.
```
sudo useradd -m -s /bin/bash ansible
```

Set an initial password:
```
sudo passwd ansible
```

The password is used initially to facilitate SSH public-key installation if required. SSH key authentication will be used for subsequent connections.

**Create the SSH directory**
```
sudo install -d -m 700 \
  -o ansible -g ansible \
  /home/ansible/.ssh
```

**Configure sudo permissions**
Open the sudoers configuration:
```
sudo visudo -f /etc/sudoers.d/ansible
```

Add the following:
```
ansible ALL=(ALL) NOPASSWD: ALL
```

This allows the Ansible account to execute commands with root privileges without an interactive sudo password prompt.

Set the correct permissions:
```
sudo chmod 440 /etc/sudoers.d/ansible
```

Validate the configuration:
```
sudo visudo -cf /etc/sudoers.d/ansible
```

Verify the account:
```
id ansible
```

**Generate SSH key pair**

Generate a dedicated SSH key pair for Ansible automation.

The key must be generated as the ansible account, not as root.

**Switch to the Ansible account**
```
sudo -iu ansible
```

**Generate an ED25519 SSH key pair**
```
ssh-keygen -t ed25519 \
  -f ~/.ssh/id_ed25519 \
  -C "ansible@semaphore"
```

When prompted for a passphrase, you can leave it empty for this homelab environment.

**Security consideration:** An unencrypted private key is convenient for unattended automation but must be protected carefully. For production, consider using an encrypted key with an appropriate credential-management or SSH agent solution.

**Verify the generated keys**
```
ls -la ~/.ssh/
```

Expected directory structure:
```
/home/ansible/.ssh/
├── id_ed25519
└── id_ed25519.pub
```

Verify the public key fingerprint:
```
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

The two files serve different purposes:
|File|Purpose|
|:-|:-|
|id_ed25519|Private key – retained on the automation server and imported into Semaphore|
|id_ed25519.pub|Public key – installed on managed Linux servers|

**Important:** Never distribute or copy the private key to managed servers.

**Create Ansible account on k3s01**

Next, configure the managed Linux server.

Connect to k3s01 using your existing administrative account:
```
ssh sysadmin@xxx.xxx.xxx.xxx
```

**Create the Ansible account**
```
sudo useradd -m -s /bin/bash ansible
```

Set an initial password:
```
sudo passwd ansible
```

**Create the SSH directory**
```
sudo install -d -m 700 \
  -o ansible -g ansible \
  /home/ansible/.ssh
```

**Configure sudo permissions**

Open the sudoers configuration:
```
sudo visudo -f /etc/sudoers.d/ansible
```

Add:
```
ansible ALL=(ALL) NOPASSWD: ALL
```

Set the correct permissions:
```
sudo chmod 440 /etc/sudoers.d/ansible
```

Validate the sudoers configuration:
```
sudo visudo -cf /etc/sudoers.d/ansible
```

Verify the account and sudo privileges:
```
id ansible
sudo -l -U ansible
```

At this point, both the automation server and k3s01 have a dedicated ansible account.

**Install SSH public key on k3s01**
Return to the automation server.

**Switch to the Ansible account**
```
sudo -iu ansible
```

**Copy the public key to k3s01**

Execute:
```
ssh-copy-id -i ~/.ssh/id_ed25519.pub \
  ansible@xxx.xxx.xxx.xxx
```

When prompted, enter the initial password configured for the ansible account on k3s01.

The command automatically installs the public key into:
```
/home/ansible/.ssh/authorized_keys
```

Expected confirmation:
```
Number of key(s) added: 1
```

**Verify SSH key permissions on k3s01**

If necessary, connect using your administrative account and verify:
```
sudo chown -R ansible:ansible /home/ansible/.ssh
sudo chmod 700 /home/ansible/.ssh
sudo chmod 600 /home/ansible/.ssh/authorized_keys
```

**Test passwordless SSH authentication**

Return to the automation server and ensure you are operating as the ansible account.

**Test SSH connectivity**
```
ssh ansible@xxx.xxx.xxx.xxx
```

Expected result:

You should be able to log in to k3s01 without entering the account password.

**Test sudo privilege escalation**

Once connected to k3s01, execute:
```
sudo whoami
```

Expected output:
```
root
```

This confirms that the Ansible account can execute privileged commands without an interactive sudo password prompt.

Exit the SSH session:
```
exit
```

**Test remote command execution**

Back on the automation server, execute:
```
ssh ansible@k3s01 \
  "hostname && whoami && sudo whoami"
```

Expected output:
```
k3s01
ansible
root
```

This confirms:
SSH key-based authentication is working.
The remote session runs under the ansible account.
Passwordless sudo privilege escalation is working.
Remote command execution is successful.

**Phase 4 – Deploy Semaphore with SQLite**
Create deployment directory:
```
su - sysadmin
sudo mkdir -p /opt/semaphore
sudo chown "$USER":"$USER" /opt/semaphore
cd /opt/semaphore
```

If sysadmin also needs to run Docker without sudo, separately add it to the Docker group:
```
sudo usermod -aG docker sysadmin
```

Refresh the Docker group in your current session
```
newgrp docker
```

Verify group membership
```
id
```

Generate a secure administrator password and encryption key:
```
SEMAPHORE_ADMIN_PASSWORD=$(openssl rand -base64 24)
SEMAPHORE_ACCESS_KEY_ENCRYPTION=$(head -c32 /dev/urandom | base64)
```

Create the .env file:
```
cat > .env <<EOF
SEMAPHORE_ADMIN_PASSWORD=${SEMAPHORE_ADMIN_PASSWORD}
SEMAPHORE_ACCESS_KEY_ENCRYPTION=${SEMAPHORE_ACCESS_KEY_ENCRYPTION}
EOF
```

Secure the file:
```
chmod 600 .env
```

Display the generated admin password so you can save it:
```
cat .env
```
Keep these credentials somewhere secure.

Create Docker Compose configuration:
```
vim compose.yaml
```

Paste:
```

services:
  semaphore:
    image: semaphoreui/semaphore:latest
    container_name: semaphore
    hostname: semaphore
    restart: unless-stopped

    ports:
      - "3000:3000"

    volumes:
      - ./data:/var/lib/semaphore

    environment:
      SEMAPHORE_DB_DIALECT: sqlite
      SEMAPHORE_DB_PATH: /var/lib/semaphore
      SEMAPHORE_PLAYBOOK_PATH: /tmp/semaphore/

      SEMAPHORE_ADMIN: admin
      SEMAPHORE_ADMIN_PASSWORD: ${SEMAPHORE_ADMIN_PASSWORD}
      SEMAPHORE_ADMIN_NAME: Administrator
      SEMAPHORE_ADMIN_EMAIL: admin@localhost

      SEMAPHORE_ACCESS_KEY_ENCRYPTION: ${SEMAPHORE_ACCESS_KEY_ENCRYPTION}
```

The persistent Docker volume protects SQLite data when the container is recreated.

**Validate and start Semaphore**
```
cd /opt/semaphore
docker compose config
```

Pull the image and start the service:
```
docker compose pull
docker compose up -d
```

Check deployment:
```
docker compose ps
docker compose logs --tail=100 semaphore
docker inspect semaphore --format '{{.State.Status}}'
```

Test HTTP:
```
curl -I http://localhost:3000
```

Open Semaphore:
**http://SERVER-IP:3000**

Login:
| Field     | Value               |
| :-------- | :------------------ |
| Username  | admin               |
| Password  | Your .env password  |
| Database  | SQLite              |

On the Rocky Linux server, check whether Ansible is installed inside the Semaphore container:
```
docker exec -it semaphore ansible --version
```
If Ansible is missing, install it in a custom container image rather than modifying the running container.
Important: Ansible must be available inside the container

Semaphore is the UI; Ansible is the execution engine. The official getting-started guide requires Git and Ansible to be available on the execution host or runner.

First, check your container:
```
docker exec semaphore ansible --version
docker exec semaphore ansible-playbook --version
docker exec semaphore git --version
```
If Ansible is missing, let me know the output. We should build a custom Semaphore image with Ansible installed so it survives container recreation and upgrades.

**Phase 5 – Configure firewall**
If you are using firewalld, allow Semaphore access from your trusted LAN.
```
sudo firewall-cmd --permanent --add-port=3000/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-ports
```
For a homelab, this is convenient. For a shared or production network, restrict access to trusted source addresses instead of exposing port 3000 to every network.

**Phase 6 - Prepare for Semaphore integration**
The Linux automation account and SSH authentication have now been configured. The next step is to integrate the SSH private key with Semaphore so that it can authenticate with and manage remote Linux servers.

**1. Create Your First Semaphore Project**

Log in to the Semaphore web interface.

Navigate to the **Projects** section and select **New Project**.

Configure the project as follows:

|Setting|Value|
|:-|:-|
|Project Name|Infrastructure Management|

Select **Create Project**.

Once the project has been created, you should see the following main sections:

    Task Templates
    Repositories
    Inventory
    Key Store
    Variable Groups
    Workflows
    Schedule

These components provide the foundation for organizing and executing Ansible automation tasks through Semaphore.

**2. Locate the SSH private key**

On the automation server, the SSH key pair generated for the ansible account is located at:

Private key:
```
/home/ansible/.ssh/id_ed25519
```

Public key:
```
/home/ansible/.ssh/id_ed25519.pub
```

The private key will be imported into Semaphore, while the corresponding public key must be installed in the authorized_keys file of the remote Linux accounts that Semaphore will manage.

**3. Configure Semaphore credentials**

Log in to the Semaphore web interface.

Navigate to:

**Key Store → New Key**

Configure the SSH credential:
|Setting|Value|
|:-|:-|
|Name|ansible-ssh-key|
|Type|SSH|
|Username|ansible|
|Private key|Contents of id_ed25519|
|Passphrase|Leave empty if no passphrase was configured|

To obtain the private key contents, run the following command on the automation server:
```
sudo cat /home/ansible/.ssh/id_ed25519

```
Copy the entire contents, including the BEGIN and END lines, and paste them into the Private Key field.

Save the credential.

**Important:** Semaphore runs inside its own Docker container. It uses the SSH credentials configured through its web interface to authenticate with managed Linux servers. It does not automatically inherit the SSH identity of the ansible account on the automation server.

The ansible account is used to generate and maintain the SSH key pair. Semaphore uses the imported private key independently when executing automation tasks.

**Security considerations**

For this controlled homelab environment, the configuration provides convenient SSH-based automation access. However, observe the following security practices:

1. Dedicated automation account: Use a dedicated ansible account instead of root for remote automation.
2. SSH authentication: Prefer SSH public-key authentication over password-based authentication.
3. Private key protection: Restrict access to the private key and never expose it in Git repositories, scripts, or unauthorized locations.
4. Sudo permissions: NOPASSWD: ALL grants unrestricted root-level privilege escalation. Consider limiting permitted commands in production environments.
5. Network access: Restrict SSH access to authorized automation hosts wherever practical.
6. Account consistency: Ensure that the required automation account exists on every managed Linux server and that its SSH public key is authorized.
7. Key management: Establish a process for backing up, rotating, and revoking SSH keys when necessary.

**4. Prepare a Git Repository**

For initial testing, you can use the official Semaphore demo repository:

https://github.com/semaphoreui/semaphore-demo

Within your Semaphore project, navigate to:

**Repositories → New Repository**

Configure the repository as follows:

|Setting|Value|
|:-|:-|
|Name|Homelab-Semaphore|
|Git URL|https://github.com/syedbahrin/Homelab-Semaphore.git|
|Branch|main|
|Access Key|ansible-ssh-key|

Save the repository configuration.

For actual infrastructure management, I recommend creating a separate private Git repository to store your Ansible playbooks, inventories, and related automation files.

This provides better control over version history, access permissions, and infrastructure configuration.

**5. Configure SSH Credentials for Managed Rocky Linux Servers**

The SSH credential created earlier can be used if the same private key and remote account are authorized on the managed servers.

Alternatively, create a separate credential specifically for managing your Rocky Linux servers.

Navigate to:

**Key Store → New Key**

Configure the following settings:
|Setting|Value|
|:-|:-|
|Name|ansible-ssh-key|
|Type|SSH|
|Username|ansible|
|Private Key|Contents of the corresponding SSH private key|
|Passphrase|none|

Save the credential.

**Important:** The corresponding public key must already be installed in the remote account's ~/.ssh/authorized_keys file on each managed Rocky Linux server.

The SSH username configured in the credential must match the remote Linux account that owns the authorized public key.

**6. Create an Ansible Inventory**

An inventory defines the Linux servers that Ansible will manage.

Navigate to:

**Inventory → New Inventory**

For this example, create a static inventory containing two Rocky Linux servers.

**Inventory name:** Rocky Linux Servers

**Inventory content:**
```
[rocky_servers]
k3s01 ansible_host=xxx.xxx.xxx.xxx

[rocky_servers:vars]
ansible_user=ansible
ansible_become=true
ansible_python_interpreter=/usr/bin/python3
```
Replace the example IP addresses with the actual addresses of your managed servers.

Configure the inventory settings:

|Setting|Value|
|:-|:-|
|Name|Rocky Linux Servers|
|Type|Static|
|User Credentials|ansible-ssh-key|

Save the inventory.

**Note:** Ensure that ansible_user matches the username configured in your SSH credential. If both are defined, keep them consistent to avoid authentication issues.

The ansible_become=true setting enables privilege escalation when required by your playbooks.

**7. Create Your First Ansible Playbook**

Now that the repository and inventory are configured, create a simple playbook to verify connectivity with the managed Rocky Linux servers.

Inside your Git repository, create the following file:

**Filename:** test-connectivity.yml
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
        msg: "{{ ansible_distribution }} {{ ansible_distribution_version }}"

    - name: Check uptime
      ansible.builtin.command: uptime
      register: server_uptime
      changed_when: false

    - name: Display uptime
      ansible.builtin.debug:
        var: server_uptime.stdout
```

This playbook performs three basic checks:

1. Displays the hostname of each managed server.
2. Retrieves and displays the operating system distribution and version.
3. Executes the uptime command and displays the server uptime.

The gather_facts: yes setting allows Ansible to collect system information before executing the tasks.

The changed_when: false setting ensures that the uptime check does not incorrectly report a configuration change.

Once the playbook is ready, commit and push it to your Git repository.

**8. Create a Semaphore Task Template**

A Task Template defines how Semaphore executes an Ansible playbook using a selected repository, inventory, and credentials.

Navigate to:

**Task Templates → New Template**

Configure the template as follows:

|Setting|Value|
|:-|:-|
|Name|Test Rocky Connectivity|
|Playbook|test-connectivity.yml|
|Inventory|Rocky Linux Servers|
|Repository|Semaphore Demo or your own repository|
|Type|Ansible|

Save the template.

Once created, select Run to execute the playbook.

Semaphore will retrieve the playbook from the configured Git repository, connect to the managed Rocky Linux servers using the configured SSH credentials, and execute the Ansible tasks.

**9. Verify the Automation Results**

After the task completes, review the execution output in the Semaphore interface.

You should see successful results showing:

    The hostname of each managed Rocky Linux server.
    The detected operating system distribution and version.
    The current uptime of each server.

If all tasks complete successfully, this confirms that:

1. Semaphore can access the configured Git repository.
2. The inventory correctly identifies the managed Linux servers.
3. SSH public-key authentication is working.
4. Ansible can establish connections to the remote servers.
5. The initial Ansible playbook executes successfully.

At this stage, your Semaphore environment is ready for basic Ansible automation.

You can now proceed to develop additional playbooks for package management, system updates, user administration, service management, and other infrastructure automation tasks.
