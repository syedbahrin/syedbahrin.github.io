Configure all four VMs (Rocky Linux 9.9)

Run these commands on each Rocky Linux VM:
```
sudo dnf update -y

sudo dnf install -y \
  vim \
  curl \
  wget \
  git \
  bind-utils \
  bash-completion \
  chrony \
  tar \
  unzip \
  firewalld \
  policycoreutils-python-utils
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

Apply the official K3s firewall requirements

If firewalld is active, keep it enabled and apply the recommended K3s rules:
```
sudo firewall-cmd --permanent --add-port=6443/tcp

sudo firewall-cmd --permanent --zone=trusted --add-source=10.42.0.0/16

sudo firewall-cmd --permanent --zone=trusted --add-source=10.43.0.0/16

sudo firewall-cmd --reload
```

Restart metrics-server
```
sudo /usr/local/bin/kubectl -n kube-system rollout restart deployment metrics-server
```

Wait a little, then check:
```
sudo /usr/local/bin/kubectl -n kube-system get pods
```

Verify metrics
```
sudo /usr/local/bin/kubectl top nodes
```

And:
```
sudo /usr/local/bin/kubectl top pods -A
```

You should eventually see CPU and memory usage for your awx node and its pods.
```
NAMESPACE     NAME                                      CPU(cores)   MEMORY(bytes)   
kube-system   coredns-b665f9f77-25tzn                   1m           14Mi            
kube-system   local-path-provisioner-56c6584955-ccxgl   1m           12Mi            
kube-system   metrics-server-686d969b89-6q2ts           3m           22Mi            
kube-system   svclb-traefik-2adafb93-t2gwx              0m           0Mi             
kube-system   traefik-587fc9b5d6-ndsjn                  1m           28Mi 
```


