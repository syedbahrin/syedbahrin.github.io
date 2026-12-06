How to create Inventory in AWX

1. Configure AWX Inventory<br>
Go to Resources → Inventories → K3S-Inventory → Groups.<br>
Create this group:<br>

|Field|Value|
|:-|:-|
|Name|rocky_servers|
|Description|Rocky Linux servers|

Save it.<br>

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


