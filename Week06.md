<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Journal: Lab 6 - Port Forwarding &amp; Jump Boxes</h1>
<h2>Network Architecture</h2>
<pre><code>WAN (10.0.17.0/24)
    │
    └── rw01/traveler: 10.0.17.29
            │
            │ Port Forwarding via fw01 (10.0.17.129)
            │   - HTTP:80 → 172.16.50.3:80
            │   - SSH:22 → 172.16.50.4:22
            │
    ┌───────▼─────────────────────┐
    │  edge01-aidan (fw01)        │
    │  - eth0 (WAN): 10.0.17.129  │
    │  - eth1 (DMZ): 172.16.50.2  │
    │  - eth2 (LAN): 172.16.150.2 │
    └──────┬─────────────┬────────┘
           │             │
      DMZ  │             │  LAN
           │             │
    ┌──────▼─────┐   ┌──▼──────────────┐
    │ web01      │   │ mgmt01-aidan    │
    │ 172.16.50.3│   │ 172.16.150.10   │
    │            │   └─────────────────┘
    │ jump-aidan │
    │ 172.16.50.4│
    └────────────┘
</code></pre>
<hr>
<h2>Remove Static Route from rw01</h2>
<pre><code class="language-bash">ip route
sudo ip route del 172.16.50.0/29
ip route
</code></pre>
<hr>
<h2>Configure Port Forwarding (DNAT)</h2>
<h3>HTTP to web01</h3>
<pre><code class="language-bash"># On edge01-aidan (fw01)
configure

set nat destination rule 10 description 'HTTP to web01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface name 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'

commit
save
</code></pre>
<p><strong>Test:</strong></p>
<pre><code class="language-bash"># From rw01
curl http://10.0.17.129
</code></pre>
<h3>SSH to jump</h3>
<pre><code class="language-bash"># On edge01-aidan (fw01)
configure

set nat destination rule 20 description 'SSH to jump'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface name 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'

commit
save
</code></pre>
<hr>
<h2>Jump Box Network Configuration</h2>
<h3>Netplan Static IP</h3>
<pre><code class="language-bash"># On jump-aidan
sudo nano /etc/netplan/00-installer-config.yaml
</code></pre>
<pre><code class="language-yaml">network:
  version: 2
  ethernets:
    ens160:
      addresses:
        - 172.16.50.4/29
      gateway4: 172.16.50.2
      nameservers:
        addresses:
          - 172.16.200.11
          - 8.8.8.8
</code></pre>
<pre><code class="language-bash">sudo netplan apply
ip addr show ens160
</code></pre>
<h3>Hostname</h3>
<pre><code class="language-bash">sudo hostnamectl set-hostname jump-aidan
hostname
</code></pre>
<h3>Create Admin User</h3>
<pre><code class="language-bash">sudo useradd -m -s /bin/bash aidan
sudo passwd aidan
sudo usermod -aG sudo aidan
</code></pre>
<h3>Test Connectivity</h3>
<pre><code class="language-bash">curl http://172.16.50.3
</code></pre>
<hr>
<h2>Firewall Rules</h2>
<h3>Allow SSH from LAN to DMZ</h3>
<pre><code class="language-bash"># On edge01-aidan (fw01)
configure

set firewall ipv4 name LAN-TO-DMZ rule 30 action 'accept'
set firewall ipv4 name LAN-TO-DMZ rule 30 description 'Allow SSH from mgmt01 to DMZ'
set firewall ipv4 name LAN-TO-DMZ rule 30 source address '172.16.150.10'
set firewall ipv4 name LAN-TO-DMZ rule 30 destination address '172.16.50.0/29'
set firewall ipv4 name LAN-TO-DMZ rule 30 destination port '22'
set firewall ipv4 name LAN-TO-DMZ rule 30 protocol 'tcp'

commit
save
</code></pre>
<h3>Allow SSH from WAN to jump</h3>
<pre><code class="language-bash">configure

set firewall ipv4 name WAN-TO-DMZ rule 20 action 'accept'
set firewall ipv4 name WAN-TO-DMZ rule 20 description 'Allow SSH from WAN to jump'
set firewall ipv4 name WAN-TO-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-TO-DMZ rule 20 destination port '22'
set firewall ipv4 name WAN-TO-DMZ rule 20 protocol 'tcp'

commit
save
</code></pre>
<h3>SSH Listen on LAN Only</h3>
<pre><code class="language-bash">configure

set service ssh listen-address '172.16.150.2'

commit
save
</code></pre>
<hr>
<h2>SSH Key Setup</h2>
<h3>Generate Key on rw01</h3>
<pre><code class="language-bash"># On rw01/traveler-aidan
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_jump -C "rw01-to-jump-access"
# Enter passphrase

cat ~/.ssh/id_rsa_jump.pub
</code></pre>
<h3>Create Passwordless User on jump</h3>
<pre><code class="language-bash"># On jump-aidan
sudo useradd -m -s /bin/bash aidan-jump
sudo passwd -l aidan-jump

sudo mkdir -p /home/aidan-jump/.ssh
sudo chmod 700 /home/aidan-jump/.ssh
sudo touch /home/aidan-jump/.ssh/authorized_keys
sudo chmod 600 /home/aidan-jump/.ssh/authorized_keys
</code></pre>
<h3>Add Public Key</h3>
<pre><code class="language-bash">sudo nano /home/aidan-jump/.ssh/authorized_keys
# Paste public key from rw01

sudo chown -R aidan-jump:aidan-jump /home/aidan-jump/.ssh
</code></pre>
<h3>Test Passwordless SSH</h3>
<pre><code class="language-bash"># From rw01
ssh -i ~/.ssh/id_rsa_jump aidan-jump@10.0.17.129
</code></pre>
<p><strong>SSH Config (optional):</strong></p>
<pre><code class="language-bash">nano ~/.ssh/config
</code></pre>
<pre><code>Host jump
    HostName 10.0.17.129
    User aidan-jump
    IdentityFile ~/.ssh/id_rsa_jump
</code></pre>
<pre><code class="language-bash">ssh jump
</code></pre>
<hr>
<h2>Internal Admin Account</h2>
<pre><code class="language-bash"># On jump-aidan
sudo useradd -m -s /bin/bash aidan-adm
sudo passwd aidan-adm
sudo usermod -aG sudo aidan-adm

# Verify
groups aidan-jump       # No sudo
groups aidan-adm        # Has sudo
</code></pre>
<h3>SSH Keys from mgmt01</h3>
<pre><code class="language-bash"># On mgmt01-aidan
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_jump_admin -C "mgmt01-to-jump-admin"
ssh-copy-id -i ~/.ssh/id_rsa_jump_admin.pub aidan-adm@172.16.50.4

ssh -i ~/.ssh/id_rsa_jump_admin aidan-adm@172.16.50.4
</code></pre>
<hr>
<h2>Wazuh Agent Installation</h2>
<h3>Download and Transfer</h3>
<pre><code class="language-bash"># On mgmt01-aidan
cd /tmp
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.7.0-1_amd64.deb
scp /tmp/wazuh-agent_4.7.0-1_amd64.deb aidan-adm@172.16.50.4:/tmp/
</code></pre>
<h3>Install on jump</h3>
<pre><code class="language-bash"># On jump-aidan
cd /tmp
sudo WAZUH_MANAGER='172.16.200.10' dpkg -i wazuh-agent_4.7.0-1_amd64.deb

sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
</code></pre>
<h3>Verify</h3>
<pre><code class="language-bash"># On wazuh-aidan
sudo /var/ossec/bin/agent_control -l
</code></pre>
<hr>
<h2>Configuration Summary</h2>
<p><strong>NAT Destination Rules:</strong></p>

Rule | Service | Port | Destination
-- | -- | -- | --
10 | HTTP | 80 | 172.16.50.3
20 | SSH | 22 | 172.16.50.4


<hr>
<h2>Quick Commands</h2>
<p><strong>Port Forwarding:</strong></p>
<pre><code class="language-bash">show nat destination
</code></pre>
<p><strong>Firewall:</strong></p>
<pre><code class="language-bash">show firewall ipv4 name WAN-TO-DMZ
show firewall ipv4 name LAN-TO-DMZ
</code></pre>
<p><strong>SSH Keys:</strong></p>
<pre><code class="language-bash">ssh-keygen -t rsa -b 4096 -f ~/.ssh/keyname -C "comment"
cat ~/.ssh/keyname.pub
ssh-copy-id -i ~/.ssh/keyname.pub user@host
ssh -i ~/.ssh/keyname user@host
</code></pre>
<p><strong>User Management:</strong></p>
<pre><code class="language-bash">sudo useradd -m -s /bin/bash username
sudo passwd username
sudo passwd -l username          # Lock password
sudo usermod -aG sudo username   # Add to sudo
groups username                  # Check groups
</code></pre>
<p><strong>Netplan:</strong></p>
<pre><code class="language-bash">sudo netplan apply
sudo netplan try
</code></pre>
<p><strong>Wazuh:</strong></p>
<pre><code class="language-bash">sudo systemctl status wazuh-agent
sudo /var/ossec/bin/agent_control -l
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<p><strong>SSH Key Auth Fails:</strong></p>
<pre><code class="language-bash"># Fix permissions
sudo chmod 700 /home/aidan-jump/.ssh
sudo chmod 600 /home/aidan-jump/.ssh/authorized_keys
sudo chown -R aidan-jump:aidan-jump /home/aidan-jump/.ssh

# Debug
ssh -vvv -i ~/.ssh/id_rsa_jump aidan-jump@10.0.17.129
sudo tail -f /var/log/auth.log
</code></pre>
<p><strong>Port Forwarding Issues:</strong></p>
<pre><code class="language-bash">show nat destination
show firewall ipv4 name WAN-TO-DMZ
monitor firewall ipv4 name WAN-TO-DMZ
nc -zv 10.0.17.129 22
</code></pre></body></html><!--EndFragment-->
</body>
</html>


***


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 6 Network Diagram</h1>
<h2>Network Architecture - Port Forwarding &amp; Jump Boxes</h2>
<pre><code>┌─────────────────────────────────────────────────────────────────────────┐
│                         WAN (10.0.17.0/24)                              │
│                                                                         │
│  ┌──────────────────┐                                                  │
│  │  rw01/traveler   │                                                  │
│  │  10.0.17.29      │                                                  │
│  └────────┬─────────┘                                                  │
│           │                                                            │
└───────────┼────────────────────────────────────────────────────────────┘
            │
            │ SSH:22 → DNAT → 172.16.50.4:22
            │ HTTP:80 → DNAT → 172.16.50.3:80
            │
    ┌───────▼─────────────────────────────────────────┐
    │         edge01-aidan (fw01)                     │
    │  ┌──────────────────────────────────────────┐   │
    │  │ eth0 (WAN): 10.0.17.129/24               │   │
    │  │ eth1 (DMZ): 172.16.50.2/29               │   │
    │  │ eth2 (LAN): 172.16.150.2/24              │   │
    │  └──────────────────────────────────────────┘   │
    │                                                  │
    │  NAT Destination Rules:                         │
    │    Rule 10: HTTP → 172.16.50.3:80               │
    │    Rule 20: SSH → 172.16.50.4:22                │
    └──────┬──────────────────────┬────────────────────┘
           │                      │
           │ DMZ                  │ LAN
           │ 172.16.50.0/29       │ 172.16.150.0/24
           │                      │
    ┌──────▼──────────────┐       │
    │                     │       │
    │  DMZ Network        │       │
    │  172.16.50.0/29     │       │
    │                     │       │
    │  ┌───────────────┐  │       │
    │  │  web01        │  │       │
    │  │  172.16.50.3  │  │       │
    │  │               │  │       │
    │  │  HTTP Server  │  │       │
    │  └───────────────┘  │       │
    │                     │       │
    │  ┌───────────────┐  │       │
    │  │  jump-aidan   │  │       │
    │  │  172.16.50.4  │  │       │
    │  │               │  │       │
    │  │  Jump Box     │◄─┼───────┼──── SSH from mgmt01
    │  │  Users:       │  │       │
    │  │  - aidan-jump │  │       │     (172.16.150.10)
    │  │  - aidan-adm  │  │       │
    │  │               │  │       │
    │  │  Wazuh Agent  ├──┼───────┼──►  Wazuh Server
    │  └───────────────┘  │       │     (172.16.200.10)
    │                     │       │
    └─────────────────────┘       │
                                  │
                           ┌──────▼───────────────┐
                           │                      │
                           │  LAN Network         │
                           │  172.16.150.0/24     │
                           │                      │
                           │  ┌────────────────┐  │
                           │  │  mgmt01-aidan  │  │
                           │  │  172.16.150.10 │  │
                           │  │                │  │
                           │  │  Management    │  │
                           │  │  Workstation   │  │
                           │  └────────────────┘  │
                           │                      │
                           │  ┌────────────────┐  │
                           │  │  fw-mgmt       │  │
                           │  │  172.16.150.3  │  │
                           │  └────────┬───────┘  │
                           │           │          │
                           └───────────┼──────────┘
                                       │
                                       │ MGMT Network
                                       │ 172.16.200.0/28
                                       │
                              ┌────────▼──────────┐
                              │                   │
                              │  MGMT Network     │
                              │  172.16.200.0/28  │
                              │                   │
                              │  ┌─────────────┐  │
                              │  │ wazuh-aidan │  │
                              │  │ 172.16.200.10│ │
                              │  │             │  │
                              │  │ SIEM Server │  │
                              │  │ Ports:      │  │
                              │  │ - 1514/tcp  │  │
                              │  │ - 1515/tcp  │  │
                              │  └─────────────┘  │
                              │                   │
                              │  ┌─────────────┐  │
                              │  │ mgmt02      │  │
                              │  │ 172.16.200.11│ │
                              │  │             │  │
                              │  │ Domain      │  │
                              │  │ Controller  │  │
                              │  └─────────────┘  │
                              │                   │
                              └───────────────────┘
</code></pre>
<hr>
<h2>Port Forwarding Configuration</h2>
<h3>External Access via fw01 WAN IP (10.0.17.129)</h3>
<p><strong>HTTP Access (Port 80):</strong></p>
<pre><code>rw01 (10.0.17.29) → fw01:80 → DNAT → web01 (172.16.50.3:80)
</code></pre>
<p><strong>SSH Access to Jump Box (Port 22):</strong></p>
<pre><code>rw01 (10.0.17.29) → fw01:22 → DNAT → jump-aidan (172.16.50.4:22)
</code></pre>
<hr>
<h2>User Access Patterns</h2>
<h3>External Access (from rw01)</h3>
<ol>
<li>User on rw01 connects: <code>ssh -i ~/.ssh/id_rsa_jump aidan-jump@10.0.17.129</code></li>
<li>fw01 port forwards to jump-aidan (172.16.50.4:22)</li>
<li>jump-aidan authenticates via SSH key</li>
<li>User lands in unprivileged <code>aidan-jump</code> account</li>
</ol>
<h3>Internal Access (from mgmt01)</h3>
<ol>
<li>Admin on mgmt01 connects: <code>ssh -i ~/.ssh/id_rsa_jump_admin aidan-adm@172.16.50.4</code></li>
<li>Traffic passes through LAN-TO-DMZ firewall rules</li>
<li>jump-aidan authenticates via SSH key</li>
<li>User lands in privileged <code>aidan-adm</code> account (sudo access)</li>
</ol>
<hr>
<h2>Security Zones</h2>

Zone | Network | Purpose
-- | -- | --
WAN | 10.0.17.0/24 | External network (internet)
DMZ | 172.16.50.0/29 | Demilitarized zone (public-facing services)
LAN | 172.16.150.0/24 | Internal corporate network
MGMT | 172.16.200.0/28 | Management network (sensitive services)


<hr>
<p>This diagram shows the complete network topology with port forwarding enabled for external access to DMZ services through the edge firewall.</p></body></html><!--EndFragment-->
</body>
</html>