Lab 4.1 - Wazuh SIEM Implementation

---

## Wazuh SIEM Deployment and Attack Detection

For this lab, I deployed Wazuh SIEM on the wazuh-aidan host (172.16.200.10) in the MGMT network using the all-in-one installation script. The deployment included the Wazuh manager, indexer, and dashboard components, providing a complete security monitoring solution. I configured log forwarding from all network segments by implementing rsyslog on Linux hosts (nginx-aidan, jump-aidan, mgmt01-aidan) to send syslog to port 514, installing Wazuh agents on Windows systems (wks01-aidan, mgmt02-aidan), and configuring VyOS routers (edge01-aidan, fw-mgmt-aidan) to forward system logs. The most challenging aspect was configuring firewall rules across the multi-tier architecture - I had to create specific allow rules on edge01 for DMZ-to-MGMT traffic (ports 1514/1515 TCP) and on fw-mgmt for LAN-to-MGMT traffic to ensure all agents could communicate with the Wazuh manager. Additionally, I had to add static routes on several systems to ensure proper routing between network segments, particularly for MGMT02 to reach the DMZ network.

To demonstrate MITRE ATT&CK technique detection, I implemented T1078 (Valid Accounts) using a brute force attack simulation against jump-aidan. I created an automated bash script that used sshpass to generate 10 failed SSH authentication attempts with both non-existent usernames (e.g., "fakeuser") and valid usernames with incorrect passwords over a 2-minute window. The attack targeted jump-aidan at 172.16.50.4, simulating an adversary attempting to gain initial access through credential guessing. Wazuh detected the attack in real-time, triggering multiple correlation rules within 5 seconds of the first failed attempt: Rule 5710 (non-existent user login attempts), Rule 5712 (SSH brute force pattern detection), and Rule 5720 (multiple authentication failures). The Wazuh dashboard automatically mapped these alerts to MITRE ATT&CK technique T1078 under the Initial Access tactic, providing clear visibility into the attack chain and allowing me to see the complete timeline of the 20 failed authentication attempts with source IP correlation.

The key takeaways from this lab were the critical importance of centralized logging for security visibility across segmented networks and the power of real-time threat detection using a SIEM platform. Wazuh's integration with the MITRE ATT&CK framework provided a standardized approach to understanding and categorizing the attack, making it easier to communicate findings and understand the adversary's tactics. I learned that deploying a SIEM in a multi-tier firewall environment requires careful planning of firewall rules and routing to ensure log sources can reach the central collector, and that the choice between agent-based and syslog-based forwarding depends on the system type and the depth of visibility required - Linux systems worked well with syslog for simplicity, while Windows systems benefited from the full Wazuh agent for better event parsing and file integrity monitoring capabilities.

---

**Evidence Collected:**
- Screenshots of Wazuh dashboard showing T1078 detection
- Alert logs from /var/ossec/logs/alerts/alerts.log
- MITRE ATT&CK technique mapping visualization
- Timeline showing 20 failed authentication attempts over 2-minute window
- Source IP correlation and brute force pattern detection







***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Journal: Lab 4.2 - Network Firewalls</h1>
<p><strong>Date:</strong> May 5, 2026<br>
<strong>Student:</strong> Aidan<br>
<strong>Lab:</strong> VyOS Zone-Based Firewall Configuration</p>
<hr>
<h2>Network Architecture</h2>
<pre><code>WAN (10.0.17.0/24)
    │
    └── edge01-aidan (fw01)
        ├── eth0: WAN (10.0.17.129/24)
        ├── eth1: DMZ (172.16.50.2/29)
        └── eth2: LAN (172.16.150.2/24)

DMZ (172.16.50.0/29)
    ├── web01/nginx-aidan: 172.16.50.3
    └── jump-aidan: 172.16.50.4

LAN (172.16.150.0/24)
    ├── fw-mgmt-aidan
    │   ├── eth0: LAN (172.16.150.3/24)
    │   └── eth1: MGMT (172.16.200.2/28)
    ├── mgmt01-aidan: 172.16.150.10
    └── wks01-aidan: 172.16.150.50

MGMT (172.16.200.0/28)
    ├── wazuh-aidan: 172.16.200.10
    └── mgmt02-aidan: 172.16.200.11
</code></pre>
<hr>
<h2>Task 1: Configuring edge01-aidan (fw01)</h2>
<h3>Zone Creation and Linking</h3>
<pre><code class="language-bash">configure

# Create zones
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2

commit
save
</code></pre>
<hr>
<h3>WAN ↔ DMZ Firewalls</h3>
<p><strong>WAN-TO-DMZ (Inbound to web server):</strong></p>
<pre><code class="language-bash">configure

# Create firewall with default drop
set firewall ipv4 name WAN-TO-DMZ default-action 'drop'
set firewall ipv4 name WAN-TO-DMZ enable-default-log

# Allow HTTP to web01
set firewall ipv4 name WAN-TO-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-TO-DMZ rule 10 description 'Allow HTTP to web01'
set firewall ipv4 name WAN-TO-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-TO-DMZ rule 10 destination port '80'
set firewall ipv4 name WAN-TO-DMZ rule 10 protocol 'tcp'

# Link to zone
set zone-policy zone WAN from DMZ firewall name 'WAN-TO-DMZ'

commit
save
</code></pre>
<p><strong>DMZ-TO-WAN (Return traffic):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name DMZ-TO-WAN default-action 'drop'
set firewall ipv4 name DMZ-TO-WAN enable-default-log

# Allow established/related connections back out
set firewall ipv4 name DMZ-TO-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-TO-WAN rule 1 description 'Allow established/related'
set firewall ipv4 name DMZ-TO-WAN rule 1 state 'established'
set firewall ipv4 name DMZ-TO-WAN rule 1 state 'related'

# Link to zone
set zone-policy zone DMZ from WAN firewall name 'DMZ-TO-WAN'

commit
save
</code></pre>
<hr>
<h3>DMZ ↔ LAN Firewalls</h3>
<p><strong>DMZ-TO-LAN (Allow Wazuh agents):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name DMZ-TO-LAN default-action 'drop'
set firewall ipv4 name DMZ-TO-LAN enable-default-log

# Allow Wazuh agent connections
set firewall ipv4 name DMZ-TO-LAN rule 10 action 'accept'
set firewall ipv4 name DMZ-TO-LAN rule 10 description 'Allow Wazuh agents from DMZ'
set firewall ipv4 name DMZ-TO-LAN rule 10 destination address '172.16.200.10'
set firewall ipv4 name DMZ-TO-LAN rule 10 destination port '1514,1515'
set firewall ipv4 name DMZ-TO-LAN rule 10 protocol 'tcp'

# Link to zone
set zone-policy zone DMZ from LAN firewall name 'DMZ-TO-LAN'

commit
save
</code></pre>
<p><strong>LAN-TO-DMZ (Web + SSH access):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name LAN-TO-DMZ default-action 'drop'
set firewall ipv4 name LAN-TO-DMZ enable-default-log

# Rule 1: Allow established/related
set firewall ipv4 name LAN-TO-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-TO-DMZ rule 1 description 'Allow established/related'
set firewall ipv4 name LAN-TO-DMZ rule 1 state 'established'
set firewall ipv4 name LAN-TO-DMZ rule 1 state 'related'

# Rule 10: Allow HTTP to web01
set firewall ipv4 name LAN-TO-DMZ rule 10 action 'accept'
set firewall ipv4 name LAN-TO-DMZ rule 10 description 'Allow HTTP from LAN to web01'
set firewall ipv4 name LAN-TO-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name LAN-TO-DMZ rule 10 destination port '80'
set firewall ipv4 name LAN-TO-DMZ rule 10 protocol 'tcp'

# Rule 20: Allow SSH from mgmt01 to DMZ
set firewall ipv4 name LAN-TO-DMZ rule 20 action 'accept'
set firewall ipv4 name LAN-TO-DMZ rule 20 description 'Allow SSH from mgmt01 to DMZ'
set firewall ipv4 name LAN-TO-DMZ rule 20 source address '172.16.150.10'
set firewall ipv4 name LAN-TO-DMZ rule 20 destination address '172.16.50.0/29'
set firewall ipv4 name LAN-TO-DMZ rule 20 destination port '22'
set firewall ipv4 name LAN-TO-DMZ rule 20 protocol 'tcp'

# Link to zone
set zone-policy zone LAN from DMZ firewall name 'LAN-TO-DMZ'

commit
save
</code></pre>
<hr>
<h3>LAN ↔ WAN Firewalls (Internet Access)</h3>
<p><strong>LAN-TO-WAN (Outbound internet):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name LAN-TO-WAN default-action 'drop'
set firewall ipv4 name LAN-TO-WAN enable-default-log

# Allow LAN to initiate WAN connections
set firewall ipv4 name LAN-TO-WAN rule 10 action 'accept'
set firewall ipv4 name LAN-TO-WAN rule 10 description 'Allow LAN to internet'

# Link to zone
set zone-policy zone LAN from WAN firewall name 'LAN-TO-WAN'

commit
save
</code></pre>
<p><strong>WAN-TO-LAN (Return internet traffic):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name WAN-TO-LAN default-action 'drop'
set firewall ipv4 name WAN-TO-LAN enable-default-log

# Allow established/related
set firewall ipv4 name WAN-TO-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-TO-LAN rule 1 description 'Allow established/related from WAN'
set firewall ipv4 name WAN-TO-LAN rule 1 state 'established'
set firewall ipv4 name WAN-TO-LAN rule 1 state 'related'

# Link to zone
set zone-policy zone WAN from LAN firewall name 'WAN-TO-LAN'

commit
save
</code></pre>
<hr>
<h2>Task 2: Configuring fw-mgmt-aidan</h2>
<h3>Zone Creation</h3>
<pre><code class="language-bash">configure

# Create zones
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1

commit
save
</code></pre>
<hr>
<h3>LAN ↔ MGMT Firewalls</h3>
<p><strong>LAN-TO-MGMT (Access to Wazuh):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name LAN-TO-MGMT default-action 'drop'
set firewall ipv4 name LAN-TO-MGMT enable-default-log

# Rule 10: Allow Wazuh agents (1514, 1515)
set firewall ipv4 name LAN-TO-MGMT rule 10 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 10 description 'Allow Wazuh agents from LAN'
set firewall ipv4 name LAN-TO-MGMT rule 10 destination address '172.16.200.10'
set firewall ipv4 name LAN-TO-MGMT rule 10 destination port '1514,1515'
set firewall ipv4 name LAN-TO-MGMT rule 10 protocol 'tcp'

# Rule 20: Allow HTTPS from mgmt01 to Wazuh
set firewall ipv4 name LAN-TO-MGMT rule 20 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 20 description 'Allow HTTPS from mgmt01 to Wazuh'
set firewall ipv4 name LAN-TO-MGMT rule 20 source address '172.16.150.10'
set firewall ipv4 name LAN-TO-MGMT rule 20 destination address '172.16.200.10'
set firewall ipv4 name LAN-TO-MGMT rule 20 destination port '443'
set firewall ipv4 name LAN-TO-MGMT rule 20 protocol 'tcp'

# Rule 30: Allow SSH from mgmt01 to Wazuh
set firewall ipv4 name LAN-TO-MGMT rule 30 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 30 description 'Allow SSH from mgmt01 to Wazuh'
set firewall ipv4 name LAN-TO-MGMT rule 30 source address '172.16.150.10'
set firewall ipv4 name LAN-TO-MGMT rule 30 destination address '172.16.200.10'
set firewall ipv4 name LAN-TO-MGMT rule 30 destination port '22'
set firewall ipv4 name LAN-TO-MGMT rule 30 protocol 'tcp'

# Link to zone
set zone-policy zone LAN from MGMT firewall name 'LAN-TO-MGMT'

commit
save
</code></pre>
<p><strong>MGMT-TO-LAN (Access to LAN and DMZ):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name MGMT-TO-LAN default-action 'drop'
set firewall ipv4 name MGMT-TO-LAN enable-default-log

# Rule 1: Allow established/related
set firewall ipv4 name MGMT-TO-LAN rule 1 action 'accept'
set firewall ipv4 name MGMT-TO-LAN rule 1 description 'Allow established/related'
set firewall ipv4 name MGMT-TO-LAN rule 1 state 'established'
set firewall ipv4 name MGMT-TO-LAN rule 1 state 'related'

# Rule 10: Allow MGMT to LAN
set firewall ipv4 name MGMT-TO-LAN rule 10 action 'accept'
set firewall ipv4 name MGMT-TO-LAN rule 10 description 'Allow MGMT to LAN'
set firewall ipv4 name MGMT-TO-LAN rule 10 destination address '172.16.150.0/24'

# Rule 20: Allow MGMT to DMZ
set firewall ipv4 name MGMT-TO-LAN rule 20 action 'accept'
set firewall ipv4 name MGMT-TO-LAN rule 20 description 'Allow MGMT to DMZ'
set firewall ipv4 name MGMT-TO-LAN rule 20 destination address '172.16.50.0/29'

# Link to zone
set zone-policy zone MGMT from LAN firewall name 'MGMT-TO-LAN'

commit
save
</code></pre>
<hr>
<h2>Routing Configuration</h2>
<p><strong>On MGMT02 (Windows):</strong></p>
<pre><code class="language-powershell"># Add route to DMZ via fw-mgmt
route ADD 172.16.50.0 MASK 255.255.255.248 172.16.200.2 -p
</code></pre>
<p><strong>On fw-mgmt:</strong></p>
<pre><code class="language-bash">configure

# Route to DMZ via edge01
set protocols static route 172.16.50.0/29 next-hop 172.16.150.2

# Default route via edge01
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

commit
save
</code></pre>
<p><strong>On edge01:</strong></p>
<pre><code class="language-bash">configure

# Route to MGMT via fw-mgmt
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3

commit
save
</code></pre>
<hr>
<h2>Monitoring and Troubleshooting Commands</h2>
<p><strong>Monitor firewall in real-time:</strong></p>
<pre><code class="language-bash">monitor firewall ipv4 name WAN-TO-DMZ
</code></pre>
<p><strong>View firewall logs:</strong></p>
<pre><code class="language-bash">sudo tail -f /var/log/messages
sudo tail -f /var/log/messages | grep DMZ-TO-LAN
</code></pre>
<p><strong>Show firewall configuration:</strong></p>
<pre><code class="language-bash">show firewall ipv4 name WAN-TO-DMZ
show firewall ipv4 name DMZ-TO-LAN
show zone-policy zone
</code></pre>
<p><strong>Show firewall statistics:</strong></p>
<pre><code class="language-bash">show firewall ipv4 name WAN-TO-DMZ statistics
</code></pre>
<p><strong>Export configuration:</strong></p>
<pre><code class="language-bash">show configuration commands
show configuration commands &gt; /tmp/fw01-config-backup.txt
</code></pre>
<hr>
<h2>Testing Commands</h2>
<p><strong>From rw01/traveler (external):</strong></p>
<pre><code class="language-bash">wget http://172.16.50.3
curl http://172.16.50.3
</code></pre>
<p><strong>From wks01 (LAN):</strong></p>
<pre><code class="language-bash">curl http://172.16.50.3
curl https://champlain.edu
</code></pre>
<p><strong>From mgmt01 (LAN):</strong></p>
<pre><code class="language-bash">ssh testwazuhafterfirewall@172.16.50.3
ssh testfwmgmt@172.16.50.3
</code></pre>
<p><strong>From mgmt02 (MGMT):</strong></p>
<pre><code class="language-bash">wget http://172.16.50.3
ping -c 4 172.16.150.10
ping -c 4 8.8.8.8  # Should fail - no internet access
</code></pre>
<hr>
<h2>Firewall Rules Summary</h2>
<h3>edge01-aidan (fw01)</h3>

From Zone | To Zone | Rule | Action | Ports | Source | Destination
-- | -- | -- | -- | -- | -- | --
WAN | DMZ | 10 | accept | 80/tcp | any | 172.16.50.3
DMZ | WAN | 1 | accept | any | any | any (est/rel)
DMZ | LAN | 10 | accept | 1514,1515/tcp | any | 172.16.200.10
LAN | DMZ | 1 | accept | any | any | any (est/rel)
LAN | DMZ | 10 | accept | 80/tcp | any | 172.16.50.3
LAN | DMZ | 20 | accept | 22/tcp | 172.16.150.10 | 172.16.50.0/29
LAN | WAN | 10 | accept | any | any | any
WAN | LAN | 1 | accept | any | any | any (est/rel)


</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Journal: Lab 4.2 - Network Firewalls</h1>
<p><strong>Date:</strong> May 5, 2026<br>
<strong>Student:</strong> Aidan<br>
<strong>Lab:</strong> VyOS Zone-Based Firewall Configuration</p>
<hr>
<h2>Network Architecture</h2>
<pre><code>WAN (10.0.17.0/24)
    │
    └── edge01-aidan (fw01)
        ├── eth0: WAN (10.0.17.129/24)
        ├── eth1: DMZ (172.16.50.2/29)
        └── eth2: LAN (172.16.150.2/24)

DMZ (172.16.50.0/29)
    ├── web01/nginx-aidan: 172.16.50.3
    └── jump-aidan: 172.16.50.4

LAN (172.16.150.0/24)
    ├── fw-mgmt-aidan
    │   ├── eth0: LAN (172.16.150.3/24)
    │   └── eth1: MGMT (172.16.200.2/28)
    ├── mgmt01-aidan: 172.16.150.10
    └── wks01-aidan: 172.16.150.50

MGMT (172.16.200.0/28)
    ├── wazuh-aidan: 172.16.200.10
    └── mgmt02-aidan: 172.16.200.11
</code></pre>
<hr>
<h2>Task 1: Configuring edge01-aidan (fw01)</h2>
<h3>Zone Creation and Linking</h3>
<pre><code class="language-bash">configure

# Create zones
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2

commit
save
</code></pre>
<hr>
<h3>WAN ↔ DMZ Firewalls</h3>
<p><strong>WAN-TO-DMZ (Inbound to web server):</strong></p>
<pre><code class="language-bash">configure

# Create firewall with default drop
set firewall ipv4 name WAN-TO-DMZ default-action 'drop'
set firewall ipv4 name WAN-TO-DMZ enable-default-log

# Allow HTTP to web01
set firewall ipv4 name WAN-TO-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-TO-DMZ rule 10 description 'Allow HTTP to web01'
set firewall ipv4 name WAN-TO-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-TO-DMZ rule 10 destination port '80'
set firewall ipv4 name WAN-TO-DMZ rule 10 protocol 'tcp'

# Link to zone
set zone-policy zone WAN from DMZ firewall name 'WAN-TO-DMZ'

commit
save
</code></pre>
<p><strong>DMZ-TO-WAN (Return traffic):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name DMZ-TO-WAN default-action 'drop'
set firewall ipv4 name DMZ-TO-WAN enable-default-log

# Allow established/related connections back out
set firewall ipv4 name DMZ-TO-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-TO-WAN rule 1 description 'Allow established/related'
set firewall ipv4 name DMZ-TO-WAN rule 1 state 'established'
set firewall ipv4 name DMZ-TO-WAN rule 1 state 'related'

# Link to zone
set zone-policy zone DMZ from WAN firewall name 'DMZ-TO-WAN'

commit
save
</code></pre>
<hr>
<h3>DMZ ↔ LAN Firewalls</h3>
<p><strong>DMZ-TO-LAN (Allow Wazuh agents):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name DMZ-TO-LAN default-action 'drop'
set firewall ipv4 name DMZ-TO-LAN enable-default-log

# Allow Wazuh agent connections
set firewall ipv4 name DMZ-TO-LAN rule 10 action 'accept'
set firewall ipv4 name DMZ-TO-LAN rule 10 description 'Allow Wazuh agents from DMZ'
set firewall ipv4 name DMZ-TO-LAN rule 10 destination address '172.16.200.10'
set firewall ipv4 name DMZ-TO-LAN rule 10 destination port '1514,1515'
set firewall ipv4 name DMZ-TO-LAN rule 10 protocol 'tcp'

# Link to zone
set zone-policy zone DMZ from LAN firewall name 'DMZ-TO-LAN'

commit
save
</code></pre>
<p><strong>LAN-TO-DMZ (Web + SSH access):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name LAN-TO-DMZ default-action 'drop'
set firewall ipv4 name LAN-TO-DMZ enable-default-log

# Rule 1: Allow established/related
set firewall ipv4 name LAN-TO-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-TO-DMZ rule 1 description 'Allow established/related'
set firewall ipv4 name LAN-TO-DMZ rule 1 state 'established'
set firewall ipv4 name LAN-TO-DMZ rule 1 state 'related'

# Rule 10: Allow HTTP to web01
set firewall ipv4 name LAN-TO-DMZ rule 10 action 'accept'
set firewall ipv4 name LAN-TO-DMZ rule 10 description 'Allow HTTP from LAN to web01'
set firewall ipv4 name LAN-TO-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name LAN-TO-DMZ rule 10 destination port '80'
set firewall ipv4 name LAN-TO-DMZ rule 10 protocol 'tcp'

# Rule 20: Allow SSH from mgmt01 to DMZ
set firewall ipv4 name LAN-TO-DMZ rule 20 action 'accept'
set firewall ipv4 name LAN-TO-DMZ rule 20 description 'Allow SSH from mgmt01 to DMZ'
set firewall ipv4 name LAN-TO-DMZ rule 20 source address '172.16.150.10'
set firewall ipv4 name LAN-TO-DMZ rule 20 destination address '172.16.50.0/29'
set firewall ipv4 name LAN-TO-DMZ rule 20 destination port '22'
set firewall ipv4 name LAN-TO-DMZ rule 20 protocol 'tcp'

# Link to zone
set zone-policy zone LAN from DMZ firewall name 'LAN-TO-DMZ'

commit
save
</code></pre>
<hr>
<h3>LAN ↔ WAN Firewalls (Internet Access)</h3>
<p><strong>LAN-TO-WAN (Outbound internet):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name LAN-TO-WAN default-action 'drop'
set firewall ipv4 name LAN-TO-WAN enable-default-log

# Allow LAN to initiate WAN connections
set firewall ipv4 name LAN-TO-WAN rule 10 action 'accept'
set firewall ipv4 name LAN-TO-WAN rule 10 description 'Allow LAN to internet'

# Link to zone
set zone-policy zone LAN from WAN firewall name 'LAN-TO-WAN'

commit
save
</code></pre>
<p><strong>WAN-TO-LAN (Return internet traffic):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name WAN-TO-LAN default-action 'drop'
set firewall ipv4 name WAN-TO-LAN enable-default-log

# Allow established/related
set firewall ipv4 name WAN-TO-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-TO-LAN rule 1 description 'Allow established/related from WAN'
set firewall ipv4 name WAN-TO-LAN rule 1 state 'established'
set firewall ipv4 name WAN-TO-LAN rule 1 state 'related'

# Link to zone
set zone-policy zone WAN from LAN firewall name 'WAN-TO-LAN'

commit
save
</code></pre>
<hr>
<h2>Task 2: Configuring fw-mgmt-aidan</h2>
<h3>Zone Creation</h3>
<pre><code class="language-bash">configure

# Create zones
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1

commit
save
</code></pre>
<hr>
<h3>LAN ↔ MGMT Firewalls</h3>
<p><strong>LAN-TO-MGMT (Access to Wazuh):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name LAN-TO-MGMT default-action 'drop'
set firewall ipv4 name LAN-TO-MGMT enable-default-log

# Rule 10: Allow Wazuh agents (1514, 1515)
set firewall ipv4 name LAN-TO-MGMT rule 10 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 10 description 'Allow Wazuh agents from LAN'
set firewall ipv4 name LAN-TO-MGMT rule 10 destination address '172.16.200.10'
set firewall ipv4 name LAN-TO-MGMT rule 10 destination port '1514,1515'
set firewall ipv4 name LAN-TO-MGMT rule 10 protocol 'tcp'

# Rule 20: Allow HTTPS from mgmt01 to Wazuh
set firewall ipv4 name LAN-TO-MGMT rule 20 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 20 description 'Allow HTTPS from mgmt01 to Wazuh'
set firewall ipv4 name LAN-TO-MGMT rule 20 source address '172.16.150.10'
set firewall ipv4 name LAN-TO-MGMT rule 20 destination address '172.16.200.10'
set firewall ipv4 name LAN-TO-MGMT rule 20 destination port '443'
set firewall ipv4 name LAN-TO-MGMT rule 20 protocol 'tcp'

# Rule 30: Allow SSH from mgmt01 to Wazuh
set firewall ipv4 name LAN-TO-MGMT rule 30 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 30 description 'Allow SSH from mgmt01 to Wazuh'
set firewall ipv4 name LAN-TO-MGMT rule 30 source address '172.16.150.10'
set firewall ipv4 name LAN-TO-MGMT rule 30 destination address '172.16.200.10'
set firewall ipv4 name LAN-TO-MGMT rule 30 destination port '22'
set firewall ipv4 name LAN-TO-MGMT rule 30 protocol 'tcp'

# Link to zone
set zone-policy zone LAN from MGMT firewall name 'LAN-TO-MGMT'

commit
save
</code></pre>
<p><strong>MGMT-TO-LAN (Access to LAN and DMZ):</strong></p>
<pre><code class="language-bash">configure

# Create firewall
set firewall ipv4 name MGMT-TO-LAN default-action 'drop'
set firewall ipv4 name MGMT-TO-LAN enable-default-log

# Rule 1: Allow established/related
set firewall ipv4 name MGMT-TO-LAN rule 1 action 'accept'
set firewall ipv4 name MGMT-TO-LAN rule 1 description 'Allow established/related'
set firewall ipv4 name MGMT-TO-LAN rule 1 state 'established'
set firewall ipv4 name MGMT-TO-LAN rule 1 state 'related'

# Rule 10: Allow MGMT to LAN
set firewall ipv4 name MGMT-TO-LAN rule 10 action 'accept'
set firewall ipv4 name MGMT-TO-LAN rule 10 description 'Allow MGMT to LAN'
set firewall ipv4 name MGMT-TO-LAN rule 10 destination address '172.16.150.0/24'

# Rule 20: Allow MGMT to DMZ
set firewall ipv4 name MGMT-TO-LAN rule 20 action 'accept'
set firewall ipv4 name MGMT-TO-LAN rule 20 description 'Allow MGMT to DMZ'
set firewall ipv4 name MGMT-TO-LAN rule 20 destination address '172.16.50.0/29'

# Link to zone
set zone-policy zone MGMT from LAN firewall name 'MGMT-TO-LAN'

commit
save
</code></pre>
<hr>
<h2>Routing Configuration</h2>
<p><strong>On MGMT02 (Windows):</strong></p>
<pre><code class="language-powershell"># Add route to DMZ via fw-mgmt
route ADD 172.16.50.0 MASK 255.255.255.248 172.16.200.2 -p
</code></pre>
<p><strong>On fw-mgmt:</strong></p>
<pre><code class="language-bash">configure

# Route to DMZ via edge01
set protocols static route 172.16.50.0/29 next-hop 172.16.150.2

# Default route via edge01
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

commit
save
</code></pre>
<p><strong>On edge01:</strong></p>
<pre><code class="language-bash">configure

# Route to MGMT via fw-mgmt
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3

commit
save
</code></pre>
<hr>
<h2>Monitoring and Troubleshooting Commands</h2>
<p><strong>Monitor firewall in real-time:</strong></p>
<pre><code class="language-bash">monitor firewall ipv4 name WAN-TO-DMZ
</code></pre>
<p><strong>View firewall logs:</strong></p>
<pre><code class="language-bash">sudo tail -f /var/log/messages
sudo tail -f /var/log/messages | grep DMZ-TO-LAN
</code></pre>
<p><strong>Show firewall configuration:</strong></p>
<pre><code class="language-bash">show firewall ipv4 name WAN-TO-DMZ
show firewall ipv4 name DMZ-TO-LAN
show zone-policy zone
</code></pre>
<p><strong>Show firewall statistics:</strong></p>
<pre><code class="language-bash">show firewall ipv4 name WAN-TO-DMZ statistics
</code></pre>
<p><strong>Export configuration:</strong></p>
<pre><code class="language-bash">show configuration commands
show configuration commands &gt; /tmp/fw01-config-backup.txt
</code></pre>
<hr>
<h2>Testing Commands</h2>
<p><strong>From rw01/traveler (external):</strong></p>
<pre><code class="language-bash">wget http://172.16.50.3
curl http://172.16.50.3
</code></pre>
<p><strong>From wks01 (LAN):</strong></p>
<pre><code class="language-bash">curl http://172.16.50.3
curl https://champlain.edu
</code></pre>
<p><strong>From mgmt01 (LAN):</strong></p>
<pre><code class="language-bash">ssh testwazuhafterfirewall@172.16.50.3
ssh testfwmgmt@172.16.50.3
</code></pre>
<p><strong>From mgmt02 (MGMT):</strong></p>
<pre><code class="language-bash">wget http://172.16.50.3
ping -c 4 172.16.150.10
ping -c 4 8.8.8.8  # Should fail - no internet access
</code></pre>
<hr>

<h3>edge01-aidan (fw01)</h3>

From Zone | To Zone | Rule | Action | Ports | Source | Destination
-- | -- | -- | -- | -- | -- | --
WAN | DMZ | 10 | accept | 80/tcp | any | 172.16.50.3
DMZ | WAN | 1 | accept | any | any | any (est/rel)
DMZ | LAN | 10 | accept | 1514,1515/tcp | any | 172.16.200.10
LAN | DMZ | 1 | accept | any | any | any (est/rel)
LAN | DMZ | 10 | accept | 80/tcp | any | 172.16.50.3
LAN | DMZ | 20 | accept | 22/tcp | 172.16.150.10 | 172.16.50.0/29
LAN | WAN | 10 | accept | any | any | any
WAN | LAN | 1 | accept | any | any | any (est/rel)