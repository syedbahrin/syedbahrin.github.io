# Rocky Linux 10.3 Homelab

## Docker Engine, Ansible and Semaphore UI with SQLite

**Purpose:** Deploy Semaphore UI on a Rocky Linux 10.3 server using
Docker Compose and SQLite, then use it to run Ansible playbooks from
GitHub against managed Linux hosts.

------------------------------------------------------------------------

## 1. Environment and design

  Component                   Value
  --------------------------- --------------------------
  Operating system            Rocky Linux 10.3 Minimal
  Container runtime           Docker Engine
  Container orchestration     Docker Compose
  Automation interface        Semaphore UI
  Semaphore database          SQLite
  Source control              GitHub
  Automation account          `ansible`
  Persistent host directory   `/opt/semaphore`
  Semaphore web port          TCP 3000
  SSH authentication          ED25519 key pair

Example host roles:

  Role                          Hostname   Address
  ----------------------------- ---------- --------------
  Semaphore automation server   `rk01`     `<RK01_IP>`
  Managed Linux server          `k3s01`    `<K3S01_IP>`

Replace the placeholders with the actual addresses in your environment.
The examples assume the active NetworkManager profile is named `enp2s0`;
verify this before running network commands.

### How the components fit together

1.  Docker Compose starts the Semaphore container.
2.  Semaphore stores its application data in the persistent
    `/opt/semaphore` host directory.
3.  Semaphore retrieves playbooks from the configured GitHub repository.
4.  Semaphore runs Ansible inside its container.
5.  Ansible connects to managed hosts as the dedicated `ansible` account
    using SSH key authentication.
6.  Ansible uses `sudo` on the managed host when a task requires
    elevated privileges.

> **Important:** The SSH private key imported into Semaphore is used by
> the Semaphore execution environment. It is not automatically inherited
> from the Linux account on the Docker host.

------------------------------------------------------------------------

## 2. Phase 1 -- Configure DNS

Run on the automation server (`rk01`).

### 2.1 Identify the active connection

``` bash
sudo nmcli connection show --active
```

Confirm the connection profile and device. The following examples assume
the profile is `enp2s0`.

### 2.2 Configure DNS

``` bash
sudo nmcli connection modify enp2s0 ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli connection modify enp2s0 ipv4.ignore-auto-dns yes
sudo nmcli connection up enp2s0
```

If your connection profile has a different name, substitute it in the
commands.

### 2.3 Validate DNS

``` bash
cat /etc/resolv.conf
nmcli device show enp2s0 | grep IP4.DNS
getent hosts registry-1.docker.io
getent hosts github.com
```

**Expected result:** DNS lookup returns one or more IP addresses for
Docker Hub and GitHub.

------------------------------------------------------------------------

## 3. Phase 2 -- Install Docker Engine and Compose

Run on `rk01`.

### 3.1 Update the operating system and install prerequisites

``` bash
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

### 3.2 Add the official Docker repository

``` bash
sudo dnf config-manager \
  --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

### 3.3 Install Docker Engine and Compose plugin

``` bash
sudo dnf install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

### 3.4 Enable and start Docker

``` bash
sudo systemctl enable --now docker
```

### 3.5 Validate Docker

``` bash
sudo systemctl --no-pager --full status docker
sudo docker version
sudo docker compose version
sudo docker info
```

Run a test container:

``` bash
sudo docker run --rm hello-world
```

**Expected result:** Docker prints its successful test message and
exits.

------------------------------------------------------------------------

## 4. Phase 3 -- Create the Ansible automation account and configure SSH

Use a dedicated, non-root account named `ansible` on both the automation
server and each managed Linux server.

### 4.1 Create the account on `rk01`

Run on the automation server:

``` bash
sudo useradd --create-home --shell /bin/bash ansible
sudo passwd ansible
```

The password is only needed if you use password-based access during
initial key installation. Subsequent automation will use SSH public-key
authentication.

Create the SSH directory:

``` bash
sudo install -d -m 700 -o ansible -g ansible /home/ansible/.ssh
```

### 4.2 Configure sudo on `rk01`

Create a dedicated sudoers file:

``` bash
sudo visudo -f /etc/sudoers.d/ansible
```

Add:

``` text
ansible ALL=(ALL) NOPASSWD: ALL
```

Set permissions and validate:

``` bash
sudo chmod 440 /etc/sudoers.d/ansible
sudo visudo -cf /etc/sudoers.d/ansible
sudo id ansible
sudo sudo -l -U ansible
```

> `NOPASSWD: ALL` gives the automation account unrestricted root-level
> privilege escalation. This is convenient for a controlled homelab, but
> is broader than recommended for production. Restrict permitted
> commands and privileges in a production environment.

### 4.3 Generate an ED25519 key pair on `rk01`

Switch to the automation account:

``` bash
sudo -iu ansible
```

Generate the key pair:

``` bash
ssh-keygen -t ed25519 \
  -f ~/.ssh/id_ed25519 \
  -C "ansible@rk01"
```

For an unattended homelab workflow, you may leave the passphrase empty.
An unencrypted private key must be protected carefully. For production,
use an approved secret-management or SSH-agent approach.

Verify the files and fingerprint:

``` bash
ls -la ~/.ssh/
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

The key pair consists of:

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `id_ed25519`                        Private key; keep on the automation
                                      server and import its contents into
                                      Semaphore

  `id_ed25519.pub`                    Public key; install on each managed
                                      host
  -----------------------------------------------------------------------

**Never copy the private key to a managed server or commit it to
GitHub.**

Exit the `ansible` shell when finished:

``` bash
exit
```

### 4.4 Create the account on the managed server `k3s01`

Connect using an existing administrative account:

``` bash
ssh sysadmin@<K3S01_IP>
```

Create the account:

``` bash
sudo useradd --create-home --shell /bin/bash ansible
sudo passwd ansible
sudo install -d -m 700 -o ansible -g ansible /home/ansible/.ssh
```

Configure sudo:

``` bash
sudo visudo -f /etc/sudoers.d/ansible
```

Add:

``` text
ansible ALL=(ALL) NOPASSWD: ALL
```

Set permissions and validate:

``` bash
sudo chmod 440 /etc/sudoers.d/ansible
sudo visudo -cf /etc/sudoers.d/ansible
sudo id ansible
sudo sudo -l -U ansible
```

### 4.5 Install the public key on `k3s01`

Return to `rk01` and switch to the automation account:

``` bash
sudo -iu ansible
```

Copy the public key to the managed host:

``` bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub ansible@<K3S01_IP>
```

Enter the initial password for the `ansible` account on `k3s01` when
prompted.

The public key should be added to:

``` text
/home/ansible/.ssh/authorized_keys
```

If permissions need correction, run on `k3s01` using an administrative
account:

``` bash
sudo chown -R ansible:ansible /home/ansible/.ssh
sudo chmod 700 /home/ansible/.ssh
sudo chmod 600 /home/ansible/.ssh/authorized_keys
```

### 4.6 Test SSH and sudo

From `rk01`, while operating as the `ansible` account:

``` bash
ssh ansible@<K3S01_IP>
```

The connection should succeed without asking for the account password if
the key was installed correctly.

On `k3s01`, run:

``` bash
whoami
sudo whoami
```

Expected output:

``` text
ansible
root
```

Exit the SSH session:

``` bash
exit
```

Run a non-interactive remote test from `rk01`:

``` bash
ssh ansible@<K3S01_IP> \
  "hostname && whoami && sudo whoami"
```

Expected output:

``` text
k3s01
ansible
root
```

This confirms SSH key authentication, the remote account identity and
passwordless sudo.

------------------------------------------------------------------------

## 5. Phase 4 -- Deploy Semaphore UI with SQLite

Run on `rk01`.

### 5.1 Create the persistent application directory

``` bash
sudo mkdir -p /opt/semaphore/data
sudo chown -R "$USER":"$USER" /opt/semaphore
cd /opt/semaphore
```

The Compose file will bind-mount `/opt/semaphore/data` into the
container at `/var/lib/semaphore`. This keeps the SQLite data on the
host when the container is recreated.

### 5.2 Optional: allow the administration account to run Docker without sudo

``` bash
sudo usermod -aG docker "$USER"
```

Refresh the group membership by logging out and back in, or start a new
shell with:

``` bash
newgrp docker
```

Verify:

``` bash
id
docker ps
```

> Membership in the `docker` group effectively grants root-level control
> of the host. Use it only for trusted administrators. Otherwise,
> continue to run Docker commands with `sudo`.

### 5.3 Generate Semaphore secrets

Generate an administrator password and a 32-byte access-key encryption
secret:

``` bash
SEMAPHORE_ADMIN_PASSWORD="$(openssl rand -base64 24)"
SEMAPHORE_ACCESS_KEY_ENCRYPTION="$(head -c 32 /dev/urandom | base64)"
```

Create the `.env` file:

``` bash
cat > /opt/semaphore/.env <<EOF
SEMAPHORE_ADMIN_PASSWORD=${SEMAPHORE_ADMIN_PASSWORD}
SEMAPHORE_ACCESS_KEY_ENCRYPTION=${SEMAPHORE_ACCESS_KEY_ENCRYPTION}
EOF
```

Protect the file:

``` bash
chmod 600 /opt/semaphore/.env
```

Display the initial credentials so you can store them securely:

``` bash
cat /opt/semaphore/.env
```

Record the administrator password in a secure password manager. Do not
commit `.env` to Git.

### 5.4 Create the Docker Compose file

``` bash
vim /opt/semaphore/compose.yaml
```

Use this configuration:

``` yaml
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

The SQLite configuration and `/var/lib/semaphore` volume follow the
official Semaphore Docker installation example. The host bind mount
makes that data persistent under `/opt/semaphore/data`. See the
[official Docker installation
guide](https://semaphoreui.com/docs/admin-guide/installation/docker).

### 5.5 Validate and start Semaphore

Check the Compose configuration:

``` bash
cd /opt/semaphore
docker compose config
```

Pull the image and start the service:

``` bash
docker compose pull
docker compose up -d
```

### 5.6 Validate the deployment

``` bash
docker compose ps
docker compose logs --tail=100 semaphore
docker inspect semaphore --format '{{.State.Status}}'
```

Check the HTTP endpoint:

``` bash
curl -I http://localhost:3000
```

A successful HTTP response confirms that the web service is responding.
Then open:

``` text
http://<RK01_IP>:3000
```

Log in with:

  -----------------------------------------------------------------------
  Field                               Value
  ----------------------------------- -----------------------------------
  Username                            `admin`

  Password                            Value of `SEMAPHORE_ADMIN_PASSWORD`
                                      in `/opt/semaphore/.env`

  Database                            SQLite
  -----------------------------------------------------------------------

### 5.7 Verify Ansible and Git inside the container

The official Semaphore Docker image includes Ansible tooling. Verify the
actual running image:

``` bash
docker exec semaphore ansible --version
docker exec semaphore ansible-playbook --version
docker exec semaphore git --version
```

If a command is unavailable, inspect the image and logs before changing
anything. Prefer a documented custom image or the official dependency
mechanism over manually modifying a running container. Semaphore's
Docker documentation describes mounting a `requirements.txt` file for
additional Python packages.

------------------------------------------------------------------------

## 6. Phase 5 -- Configure firewall access

If `firewalld` is active, allow access to Semaphore from the trusted
LAN.

Check firewall status:

``` bash
sudo systemctl is-active firewalld
sudo firewall-cmd --get-active-zones
```

For a simple homelab LAN rule:

``` bash
sudo firewall-cmd --permanent --add-port=3000/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-ports
```

If the server is on a shared or production network, restrict access to
trusted source addresses rather than opening port 3000 to every source.

Do not expose the Semaphore web interface directly to the public
internet. Use an appropriately secured reverse proxy with TLS if remote
access is required.

------------------------------------------------------------------------

## 7. Phase 6 -- Configure Semaphore and GitHub

### 7.1 Create a Semaphore project

Log in to the Semaphore web interface.

Navigate to **Projects → New Project**.

Create:

  Setting        Value
  -------------- -----------------------------
  Project name   `Infrastructure Management`

The project contains the resources used by its automation tasks,
including repositories, inventories, key store entries and task
templates.

### 7.2 Add the SSH private key to Semaphore

The key pair was generated under:

``` text
/home/ansible/.ssh/id_ed25519
/home/ansible/.ssh/id_ed25519.pub
```

The private key is imported into Semaphore. The public key must already
be present in the `authorized_keys` file of the matching remote
`ansible` account.

On `rk01`, display the private key as the `ansible` account:

``` bash
sudo -u ansible cat /home/ansible/.ssh/id_ed25519
```

Copy the complete output, including the BEGIN and END lines. Do not
share it in chat, GitHub, tickets or other untrusted locations.

In Semaphore, open the project and navigate to **Key Store → New Key**.

Create the SSH key:

  Setting       Value
  ------------- --------------------------------------------------
  Name          `ansible-ssh-key`
  Type          SSH
  Username      `ansible`
  Private key   Complete contents of `id_ed25519`
  Passphrase    Leave blank only if no passphrase was configured

Save the key.

> The key's username must match the remote account that owns the
> corresponding public key. Semaphore uses this stored credential when
> it connects to managed hosts.

### 7.3 Create or prepare the GitHub repository

Use a dedicated repository for your infrastructure automation, for
example:

``` text
https://github.com/<GITHUB_USERNAME>/Homelab-Semaphore.git
```

Recommended repository layout:

``` text
Homelab-Semaphore/
├── inventory/
│   └── rocky-linux.ini
├── playbooks/
│   └── test-connectivity.yml
└── README.md
```

Create a private repository if it will contain internal host details or
infrastructure configuration.

For a public HTTPS repository, no Git authentication key is normally
required. For a private repository, configure a separate GitHub
credential in Semaphore, such as an appropriately scoped token or deploy
key. **Do not reuse the Linux SSH automation key as the GitHub
credential.**

### 7.4 Add the repository to Semaphore

In the project, navigate to **Repositories → New Repository**.

For a public repository:

  --------------------------------------------------------------------------------------------------
  Setting                             Value
  ----------------------------------- --------------------------------------------------------------
  Name                                `Homelab-Semaphore`

  Git URL                             `https://github.com/<GITHUB_USERNAME>/Homelab-Semaphore.git`

  Branch                              `main`

  Access key                          None, if the repository is public
  --------------------------------------------------------------------------------------------------

For a private repository, select the separate GitHub credential created
for repository access.

Save the repository and verify that Semaphore can retrieve it.

### 7.5 Create an Ansible inventory

Create `inventory/rocky-linux.ini` in the Git repository:

``` ini
[rocky_servers]
k3s01 ansible_host=<K3S01_IP>

[rocky_servers:vars]
ansible_user=ansible
ansible_become=true
ansible_python_interpreter=/usr/bin/python3
```

Replace `<K3S01_IP>` with the managed host's actual IP address.

In Semaphore, navigate to **Inventory → New Inventory**.

  Setting            Value
  ------------------ -------------------------------
  Name               `Rocky Linux Servers`
  Type               Static
  Inventory          Contents of `rocky-linux.ini`
  User credentials   `ansible-ssh-key`

Save the inventory.

The inventory's `ansible_user` and the SSH credential username must
agree. `ansible_become=true` enables privilege escalation for tasks that
need it.

### 7.6 Create the first connectivity playbook

Create `playbooks/test-connectivity.yml` in the Git repository:

``` yaml
---
- name: Test Rocky Linux connectivity
  hosts: rocky_servers
  gather_facts: true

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

This playbook:

1.  Connects to the hosts in `rocky_servers`.
2.  Collects system facts.
3.  Displays the inventory hostname.
4.  Displays the operating system distribution and version.
5.  Runs `uptime` and displays its output.

`changed_when: false` ensures that the read-only uptime check is not
reported as a configuration change.

Commit and push the files to the `main` branch:

``` bash
git add inventory/rocky-linux.ini playbooks/test-connectivity.yml README.md
git commit -m "Add Rocky Linux connectivity test"
git push origin main
```

### 7.7 Create a Semaphore task template

In the project, navigate to **Task Templates → New Template**.

Configure:

  Setting      Value
  ------------ -----------------------------------
  Name         `Test Rocky Connectivity`
  Type         Ansible
  Repository   `Homelab-Semaphore`
  Inventory    `Rocky Linux Servers`
  Playbook     `playbooks/test-connectivity.yml`

Save the template.

Select **Run** to execute the playbook.

### 7.8 Verify the task output

A successful run should show:

-   The managed host hostname (`k3s01`).
-   The detected Rocky Linux distribution and version.
-   The host uptime.
-   A successful task status.

Successful execution confirms that:

1.  Semaphore can retrieve the GitHub repository.
2.  The inventory identifies the managed server.
3.  SSH public-key authentication works.
4.  Ansible can connect to the remote Linux host.
5.  Privilege escalation works where required.
6.  The playbook executes successfully.

------------------------------------------------------------------------

## 8. Troubleshooting checklist

  --------------------------------------------------------------------------------
  Symptom                             Checks
  ----------------------------------- --------------------------------------------
  Docker cannot resolve registry      Check DNS with
                                      `getent hosts registry-1.docker.io`

  Docker service is stopped           `sudo systemctl status docker`

  Semaphore container exits           `docker compose logs --tail=200 semaphore`

  Semaphore web page is unavailable   Check `docker compose ps`, port 3000 and
                                      firewall rules

  SQLite data does not persist        Confirm `/opt/semaphore/data` is mounted at
                                      `/var/lib/semaphore`

  SSH reports `Permission denied`     Confirm the inventory user, Semaphore SSH
                                      credential username, public key and file
                                      permissions

  SSH works manually but not in       Confirm the private key imported into
  Semaphore                           Semaphore matches the public key on the
                                      target

  `sudo` prompts for a password       Validate `/etc/sudoers.d/ansible` with
                                      `visudo -cf` and check `ansible_become=true`

  Git repository cannot be cloned     Verify repository URL, branch and separate
                                      GitHub credentials for private repositories

  Ansible command is unavailable      Check `ansible --version` and
                                      `ansible-playbook --version` inside the
                                      Semaphore execution environment
  --------------------------------------------------------------------------------

Useful commands:

``` bash
# Docker and Semaphore
sudo systemctl status docker
cd /opt/semaphore
docker compose ps
docker compose logs --tail=100 semaphore
docker exec semaphore ansible-playbook --version
docker exec semaphore git --version

# SSH from the automation server
sudo -iu ansible
ssh -v ansible@<K3S01_IP>
ssh ansible@<K3S01_IP> "hostname && whoami && sudo whoami"

# Sudo configuration on the managed host
sudo visudo -cf /etc/sudoers.d/ansible
sudo sudo -l -U ansible

# Persistent data mount
docker inspect semaphore --format '{{json .Mounts}}'
```

------------------------------------------------------------------------

## 9. Operational and security recommendations

1.  **Protect secrets:** Keep `.env`, private SSH keys and GitHub
    credentials out of source control.
2.  **Protect the Semaphore database:** Back up `/opt/semaphore/data`
    regularly. Stop or quiesce the service before taking a simple
    filesystem-level SQLite backup to avoid capturing an inconsistent
    live database.
3.  **Pin image versions:** After validating an upgrade, consider
    replacing `latest` with a specific tested Semaphore image tag.
4.  **Limit privilege:** `NOPASSWD: ALL` is acceptable only as a
    deliberate homelab convenience. Apply least privilege in production.
5.  **Protect the web interface:** Restrict port 3000 to trusted clients
    and use TLS for shared or remote access.
6.  **Separate credentials:** Use one credential for Linux SSH access
    and a different credential for private GitHub repository access.
7.  **Rotate keys:** Maintain a process for replacing and revoking SSH
    keys.
8.  **Keep execution tooling consistent:** Validate Ansible, collections
    and Python dependencies in the same environment that runs Semaphore
    tasks.
9.  **Limit parallel jobs:** Semaphore tasks execute Ansible and other
    automation processes; set a sensible project concurrency limit for a
    small VM.

------------------------------------------------------------------------

## 10. Completion checklist

-   [ ] DNS resolution works on `rk01`.
-   [ ] Docker Engine and Docker Compose are installed.
-   [ ] Docker `hello-world` test succeeds.
-   [ ] `ansible` account exists on `rk01` and `k3s01`.
-   [ ] ED25519 key pair is generated on `rk01`.
-   [ ] Public key is installed on `k3s01`.
-   [ ] SSH login works without account-password authentication.
-   [ ] `sudo whoami` returns `root` on `k3s01`.
-   [ ] Semaphore container is running.
-   [ ] Semaphore data is persisted under `/opt/semaphore/data`.
-   [ ] Semaphore web UI is reachable on port 3000 from the trusted LAN.
-   [ ] Ansible and Git are available inside the Semaphore execution
    environment.
-   [ ] SSH private key is configured in Semaphore Key Store.
-   [ ] GitHub repository is configured with the correct repository
    credential.
-   [ ] Inventory is configured with the correct host and SSH user.
-   [ ] Connectivity playbook completes successfully.

**End state:** Semaphore UI is running on `rk01` with SQLite-backed
persistent storage. It retrieves Ansible playbooks from GitHub and
manages `k3s01` over SSH as the dedicated `ansible` account, using sudo
for privileged tasks.

------------------------------------------------------------------------

## Official references

-   [Semaphore UI -- Docker
    installation](https://semaphoreui.com/docs/admin-guide/installation/docker)
-   [Semaphore UI --
    Prerequisites](https://semaphoreui.com/docs/introduction/prerequisites)
-   [Semaphore UI -- Getting
    Started](https://semaphoreui.com/docs/getting-started)
-   [Docker Engine installation on
    CentOS](https://docs.docker.com/engine/install/centos/)
-   [Ansible documentation](https://docs.ansible.com/)
