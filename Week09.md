<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Journal: Lab 9 - Ad Hoc VPN with SSH</h1>
<h2>Network Architecture</h2>
<pre><code>rw01/traveler (WAN)
    │
    │ SSH Tunnel with Port Forwarding
    │   Local Port 3389 → jump → mgmt02:3389
    │
    └── SSH → jump-aidan (172.16.50.4)
            │
            └── RDP → mgmt02-aidan (172.16.200.11:3389)

Flow: traveler:3389 → SSH tunnel → jump → mgmt02:3389
Connect: mstsc /v:localhost:3389
</code></pre>
<hr>
<h2>Enable RDP on mgmt02</h2>
<pre><code class="language-powershell"># On mgmt02-aidan
# Enable RDP via GUI: System Properties → Remote → Allow remote connections

# Or via PowerShell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0

# Enable firewall rule
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

# Verify RDP is enabled
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections"
</code></pre>
<hr>
<h2>Create Local Administrator</h2>
<pre><code class="language-powershell"># On mgmt02-aidan
# Create local admin user
net user aidan-adm ComplexPassword123! /add
net localgroup Administrators aidan-adm /add

# Verify
net user aidan-adm
net localgroup Administrators
</code></pre>
<hr>
<h2>Firewall Rules for RDP</h2>
<h3>DMZ to LAN (jump to MGMT network)</h3>
<pre><code class="language-bash"># On edge01-aidan (fw01)
configure

set firewall ipv4 name DMZ-TO-LAN rule 40 action 'accept'
set firewall ipv4 name DMZ-TO-LAN rule 40 description 'Allow RDP from jump to MGMT'
set firewall ipv4 name DMZ-TO-LAN rule 40 source address '172.16.50.4'
set firewall ipv4 name DMZ-TO-LAN rule 40 destination address '172.16.200.11'
set firewall ipv4 name DMZ-TO-LAN rule 40 destination port '3389'
set firewall ipv4 name DMZ-TO-LAN rule 40 protocol 'tcp'

commit
save
</code></pre>
<h3>LAN to MGMT (fw-mgmt firewall)</h3>
<pre><code class="language-bash"># On fw-mgmt-aidan
configure

set firewall ipv4 name LAN-TO-MGMT rule 40 action 'accept'
set firewall ipv4 name LAN-TO-MGMT rule 40 description 'Allow RDP to mgmt02'
set firewall ipv4 name LAN-TO-MGMT rule 40 destination address '172.16.200.11'
set firewall ipv4 name LAN-TO-MGMT rule 40 destination port '3389'
set firewall ipv4 name LAN-TO-MGMT rule 40 protocol 'tcp'

commit
save
</code></pre>
<hr>
<h2>SSH Tunnel with Port Forwarding</h2>
<h3>Method 1: PowerShell (Windows OpenSSH Client)</h3>
<pre><code class="language-powershell"># On rw01/traveler-aidan
# Create SSH tunnel with local port forwarding
ssh -N -L 3389:172.16.200.11:3389 aidan-jump@10.0.17.129 -i C:\Users\champuser\.ssh\id_rsa_jump

# Parameters explained:
# -N : No command execution (tunnel only)
# -L : Local port forwarding
# 3389:172.16.200.11:3389 : Local port 3389 → mgmt02:3389
# aidan-jump@10.0.17.129 : Jump box via fw01 WAN IP
# -i : SSH key for authentication
</code></pre>
<p><strong>In a separate PowerShell window:</strong></p>
<pre><code class="language-powershell"># Connect via RDP to localhost (tunneled to mgmt02)
mstsc /v:localhost:3389
</code></pre>
<h3>Method 2: Using PuTTY</h3>
<p><strong>PuTTY Configuration:</strong></p>
<ol>
<li>
<p><strong>Session:</strong></p>
<ul>
<li>Host Name: <code>10.0.17.129</code></li>
<li>Port: <code>22</code></li>
</ul>
</li>
<li>
<p><strong>Connection → SSH → Auth:</strong></p>
<ul>
<li>Private key file: Browse to <code>id_rsa_jump.ppk</code></li>
</ul>
</li>
<li>
<p><strong>Connection → SSH → Tunnels:</strong></p>
<ul>
<li>Source port: <code>3389</code></li>
<li>Destination: <code>172.16.200.11:3389</code></li>
<li>Click <strong>Add</strong></li>
</ul>
</li>
<li>
<p><strong>Session:</strong></p>
<ul>
<li>Save the session</li>
<li>Click <strong>Open</strong></li>
</ul>
</li>
<li>
<p><strong>Login:</strong></p>
<ul>
<li>Username: <code>aidan-jump</code></li>
</ul>
</li>
</ol>
<p><strong>Then connect via RDP:</strong></p>
<pre><code>mstsc /v:localhost:3389
</code></pre>
<hr>
<h2>Automated Script (PowerShell)</h2>
<pre><code class="language-powershell"># Create rdp-tunnel.ps1
$jumpHost = "10.0.17.129"
$jumpUser = "aidan-jump"
$sshKey = "C:\Users\champuser\.ssh\id_rsa_jump"
$targetHost = "172.16.200.11"
$localPort = 3389
$remotePort = 3389

Write-Host "Creating SSH tunnel to $targetHost via $jumpHost..." -ForegroundColor Yellow

# Start SSH tunnel in background
$sshProcess = Start-Process ssh -ArgumentList "-N", "-L", "${localPort}:${targetHost}:${remotePort}", "${jumpUser}@${jumpHost}", "-i", $sshKey -PassThru -WindowStyle Hidden

# Wait for tunnel to establish
Start-Sleep -Seconds 3

Write-Host "Tunnel established. Launching Remote Desktop..." -ForegroundColor Green

# Launch RDP
Start-Process mstsc -ArgumentList "/v:localhost:${localPort}"

Write-Host "Press Enter to close the tunnel..." -ForegroundColor Yellow
Read-Host

# Clean up
Stop-Process -Id $sshProcess.Id -Force
Write-Host "Tunnel closed." -ForegroundColor Red
</code></pre>
<p><strong>Usage:</strong></p>
<pre><code class="language-powershell">.\rdp-tunnel.ps1
</code></pre>
<hr>
<h2>Testing</h2>
<h3>Verify SSH Tunnel</h3>
<pre><code class="language-powershell"># Check if tunnel is established
netstat -an | findstr :3389

# Should show:
# TCP    127.0.0.1:3389    0.0.0.0:0    LISTENING
</code></pre>
<h3>Test RDP Connection</h3>
<pre><code class="language-powershell"># Test RDP to localhost (should connect to mgmt02)
mstsc /v:localhost:3389

# Login credentials:
# Username: aidan-adm
# Password: ComplexPassword123!
</code></pre>
<hr>
<h2>How SSH Tunneling Works</h2>
<p><strong>Port Forwarding Mechanism:</strong></p>
<pre><code>[traveler PC]                [jump-aidan]              [mgmt02]
    │                             │                         │
    │ 1. RDP client → localhost:3389
    │                             │                         │
    │ 2. SSH tunnel forwards →    │                         │
    │                             │                         │
    │                      3. jump forwards RDP →           │
    │                             │                    4. mgmt02 RDP
    │                             │                         │
    │ 5. RDP data ← SSH tunnel ←  │                         │
    │                             │  ← encrypted SSH ←      │
</code></pre>
<p><strong>Advantages:</strong></p>
<ul>
<li>Encrypted RDP traffic through SSH tunnel</li>
<li>Single port (22) exposed on firewall</li>
<li>Jump box acts as VPN endpoint</li>
<li>No VPN client needed</li>
</ul>
<hr>
<h2>Firewall Rules Summary</h2>
<p><strong>DMZ-TO-LAN (fw01):</strong></p>

Rule | Service | Source | Destination | Port
-- | -- | -- | -- | --
40 | RDP | 172.16.50.4 | 172.16.200.11 | 3389


<hr>
<h2>Quick Commands</h2>
<p><strong>SSH Tunnel:</strong></p>
<pre><code class="language-bash"># Basic tunnel
ssh -N -L localport:targethost:targetport user@jumphost

# With key authentication
ssh -N -L 3389:172.16.200.11:3389 aidan-jump@10.0.17.129 -i ~/.ssh/id_rsa_jump

# With verbose output (debugging)
ssh -v -N -L 3389:172.16.200.11:3389 aidan-jump@10.0.17.129 -i ~/.ssh/id_rsa_jump
</code></pre>
<p><strong>RDP:</strong></p>
<pre><code class="language-powershell"># Connect to localhost (tunneled)
mstsc /v:localhost:3389

# Check listening ports
netstat -an | findstr :3389
</code></pre>
<p><strong>Firewall:</strong></p>
<pre><code class="language-bash"># View rules
show firewall ipv4 name DMZ-TO-LAN
show firewall ipv4 name LAN-TO-MGMT

# Monitor traffic
monitor firewall ipv4 name DMZ-TO-LAN
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<p><strong>SSH Tunnel Not Establishing:</strong></p>
<pre><code class="language-powershell"># Test SSH connection first
ssh aidan-jump@10.0.17.129 -i C:\Users\champuser\.ssh\id_rsa_jump

# Check for port conflicts
netstat -an | findstr :3389

# Kill existing RDP listeners
Get-Process | Where-Object {$_.Name -eq "TermService"} | Stop-Process

# Verbose SSH for debugging
ssh -vvv -N -L 3389:172.16.200.11:3389 aidan-jump@10.0.17.129 -i C:\Users\champuser\.ssh\id_rsa_jump
</code></pre>
<p><strong>RDP Connection Fails:</strong></p>
<pre><code class="language-bash"># On jump-aidan - test connectivity to mgmt02
nc -zv 172.16.200.11 3389

# On fw01 - verify firewall rules
show firewall ipv4 name DMZ-TO-LAN

# Monitor firewall
monitor firewall ipv4 name DMZ-TO-LAN
</code></pre>
<p><strong>Firewall Blocking:</strong></p>
<pre><code class="language-bash"># On fw01
show log firewall ipv4 name DMZ-TO-LAN

# Check for drops
sudo tail -f /var/log/messages | grep DROP
</code></pre>
<hr>
<h2>SSH Tunnel Variations</h2>
<p><strong>Multiple Port Forwards:</strong></p>
<pre><code class="language-bash"># Forward both RDP and another service
ssh -N -L 3389:172.16.200.11:3389 -L 445:172.16.200.11:445 aidan-jump@10.0.17.129 -i ~/.ssh/id_rsa_jump
</code></pre>
<p><strong>Dynamic Port Forwarding (SOCKS Proxy):</strong></p>
<pre><code class="language-bash"># Create SOCKS proxy on port 1080
ssh -D 1080 aidan-jump@10.0.17.129 -i ~/.ssh/id_rsa_jump

# Configure browser to use localhost:1080 as SOCKS5 proxy
</code></pre>
<p><strong>Remote Port Forwarding:</strong></p>
<pre><code class="language-bash"># Make local service accessible on remote host
ssh -R remoteport:localhost:localport user@remotehost
</code></pre>
<hr>
<h2>Security Considerations</h2>
<p><strong>Advantages of SSH Tunneling:</strong></p>
<ul>
<li>RDP traffic encrypted by SSH</li>
<li>Only SSH port (22) exposed externally</li>
<li>Authentication via SSH keys</li>
<li>Jump box provides access control</li>
<li>All traffic logged on jump box</li>
</ul>
<p><strong>Best Practices:</strong></p>
<ul>
<li>Use strong SSH keys (4096-bit RSA minimum)</li>
<li>Protect SSH private keys with passphrases</li>
<li>Limit jump box SSH access with firewall rules</li>
<li>Monitor jump box logs for suspicious activity</li>
<li>Use separate accounts for external/internal access</li>
<li>Implement fail2ban on jump box for brute force protection</li>
</ul>
<hr>
<h2>Alternative: SSH Config File</h2>
<p>Create <code>~/.ssh/config</code>:</p>
<pre><code>Host jump-rdp
    HostName 10.0.17.129
    User aidan-jump
    IdentityFile ~/.ssh/id_rsa_jump
    LocalForward 3389 172.16.200.11:3389
</code></pre>
<p><strong>Usage:</strong></p>
<pre><code class="language-bash"># Start tunnel
ssh -N jump-rdp

# In another terminal
mstsc /v:localhost:3389
</code></pre></body></html><!--EndFragment-->
</body>
</html>