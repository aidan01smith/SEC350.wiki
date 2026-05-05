# Windows Logging and AD

> oh my god joining my workstation to my domain was one of the worst things ever

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Journal: Lab 10 - Windows Logging &amp; Active Directory</h1>
<h2>Network Architecture</h2>
<pre><code>MGMT Network (172.16.200.0/28)
    │
    ├── mgmt02-aidan (172.16.200.11) - Domain Controller
    │   - Domain: aidan.local
    │   - DNS Server
    │   - Wazuh Agent
    │
    └── wazuh-aidan (172.16.200.10) - SIEM Server
            │
            └── Receives logs from:
                - mgmt02 (Windows DC)
                - wks01 (Windows workstation)

LAN Network (172.16.150.0/24)
    │
    └── wks01-aidan (172.16.150.50)
        - Domain Member: aidan.local
        - Wazuh Agent
</code></pre>
<hr>
<h2>Part 1: Active Directory Domain Services</h2>
<h3>Install AD DS on mgmt02</h3>
<pre><code class="language-powershell"># On mgmt02-aidan
# Install AD DS role
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Promote to Domain Controller
Install-ADDSForest `
    -DomainName "aidan.local" `
    -DomainNetbiosName "AIDAN" `
    -InstallDns `
    -SafeModeAdministratorPassword (ConvertTo-SecureString "SecurePass123!" -AsPlainText -Force) `
    -Force

# Server will restart
</code></pre>
<h3>Create Domain Admin User</h3>
<pre><code class="language-powershell"># After reboot
New-ADUser -Name "aidan-adm" `
    -SamAccountName "aidan-adm" `
    -UserPrincipalName "aidan-adm@aidan.local" `
    -AccountPassword (ConvertTo-SecureString "ComplexPass123!" -AsPlainText -Force) `
    -Enabled $true `
    -PasswordNeverExpires $true

# Add to Domain Admins
Add-ADGroupMember -Identity "Domain Admins" -Members "aidan-adm"

# Verify
Get-ADGroupMember -Identity "Domain Admins"
</code></pre>
<h3>Create Regular Domain User</h3>
<pre><code class="language-powershell">New-ADUser -Name "aidan" `
    -SamAccountName "aidan" `
    -UserPrincipalName "aidan@aidan.local" `
    -AccountPassword (ConvertTo-SecureString "UserPass123!" -AsPlainText -Force) `
    -Enabled $true `
    -PasswordNeverExpires $true

# Verify
Get-ADUser -Identity "aidan"
</code></pre>
<hr>
<h2>Part 2: Firewall Configuration for Domain Join</h2>
<h3>LAN to MGMT (fw-mgmt)</h3>
<pre><code class="language-bash"># On fw-mgmt-aidan
configure

# DNS
set firewall ipv4 name LAN-TO-MGMT rule 50 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 50 description 'Allow DNS to mgmt02'
set firewall ipv4 name LAN-TO-MGMT rule 50 destination address '172.16.200.11'
set firewall ipv4 name LAN-TO-MGMT rule 50 destination port '53'
set firewall ipv4 name LAN-TO-MGMT rule 50 protocol 'tcp_udp'

# LDAP
set firewall ipv4 name LAN-TO-MGMT rule 51 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 51 description 'Allow LDAP to mgmt02'
set firewall ipv4 name LAN-TO-MGMT rule 51 destination address '172.16.200.11'
set firewall ipv4 name LAN-TO-MGMT rule 51 destination port '389,636'
set firewall ipv4 name LAN-TO-MGMT rule 51 protocol 'tcp'

# Kerberos
set firewall ipv4 name LAN-TO-MGMT rule 52 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 52 description 'Allow Kerberos to mgmt02'
set firewall ipv4 name LAN-TO-MGMT rule 52 destination address '172.16.200.11'
set firewall ipv4 name LAN-TO-MGMT rule 52 destination port '88'
set firewall ipv4 name LAN-TO-MGMT rule 52 protocol 'tcp_udp'

# SMB
set firewall ipv4 name LAN-TO-MGMT rule 53 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 53 description 'Allow SMB to mgmt02'
set firewall ipv4 name LAN-TO-MGMT rule 53 destination address '172.16.200.11'
set firewall ipv4 name LAN-TO-MGMT rule 53 destination port '445,139'
set firewall ipv4 name LAN-TO-MGMT rule 53 protocol 'tcp'

# RPC
set firewall ipv4 name LAN-TO-MGMT rule 54 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 54 description 'Allow RPC to mgmt02'
set firewall ipv4 name LAN-TO-MGMT rule 54 destination address '172.16.200.11'
set firewall ipv4 name LAN-TO-MGMT rule 54 destination port '135'
set firewall ipv4 name LAN-TO-MGMT rule 54 protocol 'tcp'

# Dynamic RPC
set firewall ipv4 name LAN-TO-MGMT rule 55 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 55 description 'Allow dynamic RPC to mgmt02'
set firewall ipv4 name LAN-TO-MGMT rule 55 destination address '172.16.200.11'
set firewall ipv4 name LAN-TO-MGMT rule 55 destination port '49152-65535'
set firewall ipv4 name LAN-TO-MGMT rule 55 protocol 'tcp'

commit
save
</code></pre>
<h3>DNS Forwarding on fw-mgmt</h3>
<pre><code class="language-bash">configure

set service dns forwarding listen-address '172.16.150.3'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding name-server '172.16.200.11'

commit
save
</code></pre>
<hr>
<h2>Part 3: Join wks01 to Domain</h2>
<h3>Configure DNS on wks01</h3>
<pre><code class="language-powershell"># On wks01-aidan
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "172.16.200.11"

# Add route to MGMT network
New-NetRoute -DestinationPrefix "172.16.200.0/28" -NextHop "172.16.150.3" -InterfaceAlias "Ethernet" -PolicyStore PersistentStore

# Test DNS
nslookup aidan.local 172.16.200.11
</code></pre>
<h3>Join Domain</h3>
<pre><code class="language-powershell"># Join wks01 to domain
Add-Computer -DomainName "aidan.local" -Credential (Get-Credential) -Restart

# After restart, verify
(Get-WmiObject Win32_ComputerSystem).Domain
# Output: aidan.local

whoami
# Output: aidan\aidan-adm

ipconfig /all
# Should show DNS suffix: aidan.local
</code></pre>
<p><strong>Deliverable 1:</strong> Screenshot showing <code>whoami</code> as domain user and <code>ipconfig /all</code> with domain suffix</p>
<hr>
<h2>Part 4: Install Wazuh Agents</h2>
<h3>Install on wks01 (has internet via LAN)</h3>
<pre><code class="language-powershell"># On wks01-aidan
# Download agent
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.0-1.msi -OutFile C:\Temp\wazuh-agent.msi

# Install with manager IP
msiexec /i C:\Temp\wazuh-agent.msi /q WAZUH_MANAGER="172.16.200.10" WAZUH_REGISTRATION_SERVER="172.16.200.10"

# Start agent
NET START WazuhSvc
</code></pre>
<h3>Install on mgmt02 (no internet)</h3>
<p><strong>Transfer agent from wks01 to mgmt02:</strong></p>
<pre><code class="language-powershell"># On wks01 - copy to shared location or use RDP
Copy-Item C:\Temp\wazuh-agent.msi \\mgmt02\C$\Temp\

# Or download on mgmt01 and SCP to mgmt02
# On mgmt01-aidan (if Linux):
wget https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.0-1.msi
# Transfer via RDP or SMB to mgmt02
</code></pre>
<p><strong>Install on mgmt02:</strong></p>
<pre><code class="language-powershell"># On mgmt02-aidan
msiexec /i C:\Temp\wazuh-agent.msi /q WAZUH_MANAGER="172.16.200.10" WAZUH_REGISTRATION_SERVER="172.16.200.10"

NET START WazuhSvc
</code></pre>
<h3>Verify Registration</h3>
<pre><code class="language-bash"># On wazuh-aidan
sudo /var/ossec/bin/agent_control -l

# Should show:
# - wks01-aidan
# - mgmt02-aidan
</code></pre>
<p><strong>Deliverable 2:</strong> Screenshot showing both agents registered in Wazuh</p>
<hr>
<h2>Part 5: Windows Event Logging Tests</h2>
<h3>Test 1: Successful Domain Login (wks01)</h3>
<pre><code class="language-powershell"># On wks01
# Log out and log back in as domain user
# Username: aidan@aidan.local
# Password: UserPass123!
</code></pre>
<p><strong>Find in Wazuh:</strong></p>
<ul>
<li>Navigate to Wazuh dashboard</li>
<li>Filter by agent: wks01-aidan</li>
<li>Search for Event ID: 4624 (Successful Logon)</li>
<li>Filter: <code>data.win.eventdata.targetUserName: aidan</code></li>
</ul>
<p><strong>Deliverable 3:</strong> Screenshot of Wazuh event showing successful login</p>
<hr>
<h3>Test 2: Failed Domain Login (wks01)</h3>
<pre><code class="language-powershell"># On wks01 login screen
# Username: eviluser@aidan.local
# Password: WrongPassword123!
# Login should fail
</code></pre>
<p><strong>Find in Wazuh:</strong></p>
<ul>
<li>Filter by agent: wks01-aidan</li>
<li>Search for Event ID: 4625 (Failed Logon)</li>
<li>Filter: <code>data.win.eventdata.targetUserName: eviluser</code></li>
</ul>
<p><strong>Deliverable 4:</strong> Screenshot of Wazuh event showing failed login for eviluser</p>
<hr>
<h3>Test 3: Successful RDP Connection</h3>
<pre><code class="language-powershell"># On wks01
mstsc /v:mgmt02.aidan.local

# Login with:
# Username: aidan-adm@aidan.local
# Password: ComplexPass123!
</code></pre>
<p><strong>Find in Wazuh:</strong></p>
<ul>
<li>Filter by agent: mgmt02-aidan</li>
<li>Search for Event ID: 4624 (Successful Logon)</li>
<li>Logon Type: 10 (RemoteInteractive)</li>
<li>Filter: <code>data.win.eventdata.logonType: 10</code></li>
<li>Check for: <code>data.win.eventdata.targetUserName: aidan-adm</code></li>
</ul>
<p><strong>Alternatively - Kerberos Authentication:</strong></p>
<ul>
<li>Event ID: 4768 (Kerberos TGT Request)</li>
<li>Event ID: 4769 (Kerberos Service Ticket)</li>
</ul>
<p><strong>Deliverable 5:</strong> Screenshot of Wazuh event showing RDP connection/authentication</p>
<hr>
<h3>Test 4: Failed RDP Connection</h3>
<pre><code class="language-powershell"># On wks01
mstsc /v:mgmt02.aidan.local

# Login with:
# Username: aidan-adm@aidan.local
# Password: WrongPassword!!!
# Should fail
</code></pre>
<p><strong>Find in Wazuh:</strong></p>
<ul>
<li>Filter by agent: mgmt02-aidan</li>
<li>Search for Event ID: 4625 (Failed Logon)</li>
<li>Logon Type: 10 (RemoteInteractive)</li>
<li>Check for:
<ul>
<li><code>data.win.eventdata.targetUserName: aidan-adm</code></li>
<li><code>data.win.eventdata.logonType: 10</code></li>
<li><code>data.win.eventdata.ipAddress: 172.16.150.50</code> (wks01 IP)</li>
<li><code>data.win.eventdata.workstationName: wks01-aidan</code></li>
</ul>
</li>
</ul>
<p><strong>Deliverable 6:</strong> Screenshot showing failed RDP attempt with source address/hostname</p>
<hr>
<h2>Active Directory Ports Reference</h2>

Service | Ports | Protocol | Purpose
-- | -- | -- | --
DNS | 53 | TCP/UDP | Name resolution
Kerberos | 88 | TCP/UDP | Authentication
RPC | 135 | TCP | Remote Procedure Call
NetBIOS | 139 | TCP | SMB over NetBIOS
LDAP | 389 | TCP | Directory queries
SMB | 445 | TCP | File sharing
LDAPS | 636 | TCP | LDAP over SSL
Dynamic RPC | 49152-65535 | TCP | Dynamic ports


<hr>
<h2>Wazuh Query Examples</h2>
<p><strong>Search for specific user:</strong></p>
<pre><code>data.win.eventdata.targetUserName: "aidan"
</code></pre>
<p><strong>Search for RDP logins:</strong></p>
<pre><code>data.win.eventdata.logonType: 10 AND data.win.system.eventID: 4624
</code></pre>
<p><strong>Search for failed logins:</strong></p>
<pre><code>data.win.system.eventID: 4625
</code></pre>
<p><strong>Search by source IP:</strong></p>
<pre><code>data.win.eventdata.ipAddress: "172.16.150.50"
</code></pre>
<p><strong>Search by event and user:</strong></p>
<pre><code>data.win.system.eventID: 4624 AND data.win.eventdata.targetUserName: "aidan-adm"
</code></pre>
<hr>
<h2>Quick Commands</h2>
<p><strong>Active Directory:</strong></p>
<pre><code class="language-powershell"># Verify domain
Get-ADDomain

# List domain users
Get-ADUser -Filter *

# Check domain membership
(Get-WmiObject Win32_ComputerSystem).Domain

# List domain controllers
Get-ADDomainController -Filter *

# View domain admins
Get-ADGroupMember -Identity "Domain Admins"
</code></pre>
<p><strong>Wazuh Agent:</strong></p>
<pre><code class="language-powershell"># Check status
NET START | findstr Wazuh

# Start agent
NET START WazuhSvc

# Stop agent
NET STOP WazuhSvc

# View agent info
C:\Program Files (x86)\ossec-agent\ossec-agent.exe -v
</code></pre>
<p><strong>Firewall:</strong></p>
<pre><code class="language-bash"># View LAN-TO-MGMT rules
show firewall ipv4 name LAN-TO-MGMT

# View DNS forwarding
show service dns forwarding
</code></pre>
<p><strong>DNS:</strong></p>
<pre><code class="language-powershell"># Test DNS resolution
nslookup aidan.local
nslookup mgmt02.aidan.local

# View DNS servers
Get-DnsClientServerAddress

# Set DNS server
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "172.16.200.11"
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Domain Join Fails:</strong></p>
<pre><code class="language-powershell"># Test DNS resolution
nslookup aidan.local

# Test connectivity to DC
Test-Connection -ComputerName 172.16.200.11

# Test AD ports
Test-NetConnection -ComputerName 172.16.200.11 -Port 389
Test-NetConnection -ComputerName 172.16.200.11 -Port 88
Test-NetConnection -ComputerName 172.16.200.11 -Port 445

# Check firewall rules on fw-mgmt
show firewall ipv4 name LAN-TO-MGMT
</code></pre>
<p><strong>Wazuh Agent Not Reporting:</strong></p>
<pre><code class="language-powershell"># Check agent status
NET START | findstr Wazuh

# Restart agent
NET STOP WazuhSvc
NET START WazuhSvc

# Check agent configuration
type "C:\Program Files (x86)\ossec-agent\ossec.conf" | findstr address

# Test connectivity to Wazuh
Test-NetConnection -ComputerName 172.16.200.10 -Port 1514
</code></pre>
<p><strong>Events Not Appearing in Wazuh:</strong></p>
<pre><code class="language-bash"># On wazuh-aidan
# Check agent is connected
sudo /var/ossec/bin/agent_control -l

# View agent logs
sudo tail -f /var/ossec/logs/ossec.log

# Restart Wazuh manager
sudo systemctl restart wazuh-manager
</code></pre>
<p><strong>RDP Connection Issues:</strong></p>
<pre><code class="language-powershell"># Verify RDP is enabled on mgmt02
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections"
# Should be 0

# Test RDP port
Test-NetConnection -ComputerName mgmt02.aidan.local -Port 3389

# Check firewall rules
# On fw-mgmt
show firewall ipv4 name LAN-TO-MGMT
</code></pre>

</body>
</html>