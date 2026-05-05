# Zeek

> idk what this really is but imma find out

### Tech Journal: Lab 11 - Zeek Installation and Configuration

[cite_start]This journal outlines the steps required to install, configure, and utilize Zeek for network monitoring and threat hunting within a DMZ environment[cite: 62].

#### 1. Pre-Installation Infrastructure Setup
[cite_start]Before installing Zeek, the `mgmt01` VM must be reconfigured to sit on two network segments[cite: 68, 69]:
* [cite_start]**Add Network Adapter**: Add a second network interface to `mgmt01` in Proxmox[cite: 73].
* **IP Configuration**: 
    * [cite_start]**DMZ Interface**: Assign `172.16.50.6/29` (e.g., `ens160`)[cite: 72, 77].
    * [cite_start]**MGMT Interface**: Assign `172.16.200.13`[cite: 73].
* [cite_start]**Hostname**: Rename the system to `zeek-yourname`[cite: 74].
* [cite_start]**External Access**: Create a wide-open DMZ-to-WAN firewall rule on `edge01` to allow initial updates and installations[cite: 75, 81].
* [cite_start]**NTP Setup**: Install the `ntp` package, enable it on boot, and verify it is synchronizing correctly using `ntpq -p`[cite: 84, 85].

#### 2. Zeek Installation
[cite_start]Zeek is installed via the openSUSE repository for Ubuntu 22.04[cite: 91, 93]:
1.  [cite_start]Add the Zeek repository and GPG key to your sources list[cite: 93].
2.  [cite_start]Update the package manager and install Zeek[cite: 93].
3.  [cite_start]During Postfix configuration, select **LocalOnly**[cite: 95].
4.  [cite_start]The installation directory is located at `/opt/zeek`[cite: 97].

#### 3. Configuration and Deployment
[cite_start]All management actions must be performed as the **root** user[cite: 113].
* [cite_start]**Path Configuration**: Add `/opt/zeek/bin` to the root user's `.profile` and reload it[cite: 112, 114].
* [cite_start]**Node Configuration (`node.cfg`)**: Configure Zeek as a cluster (logger, manager, proxy, and workers)[cite: 100]. [cite_start]Ensure the `interface` names match those identified by `ip a`[cite: 100, 102].
* [cite_start]**Network Definition (`networks.cfg`)**: Define local subnets for the DMZ (`172.16.50.0/29`) and MGMT (`172.16.200.0/28`)[cite: 105].
* [cite_start]**Logging**: Enable JSON logging by appending `@load policy/tuning/json-logs.zeek` to `/opt/zeek/share/zeek/site/local.zeek`[cite: 109].
* [cite_start]**Log Rotation**: In `zeekctl.cfg`, set `LogRotationInterval` to `86400` (24 hours)[cite: 110].
* [cite_start]**Deployment**: Use `zeekctl deploy` to apply and start the new configuration[cite: 117].

#### 4. Offline Traffic Processing
[cite_start]Since live promiscuous mode is not enabled in this Proxmox environment, traffic is processed offline[cite: 122, 123]:
1.  [cite_start]**Capture**: Run `tcpdump` on `edge01` to capture traffic (e.g., DNS port 53) to a `.pcap` file[cite: 126].
2.  [cite_start]**Transfer**: Use `scp` to move the `.pcap` file from the firewall to the Zeek server[cite: 131].
3.  [cite_start]**Process**: Use the command `/opt/zeek/bin/zeek -C -r <file.pcap> policy/tuning/json-logs.zeek` to generate logs[cite: 133].

---

### Lab Requirements and Deliverables
To complete this lab successfully, the following must be documented:
* [cite_start]**Deliverable 1**: Screenshot showing the custom hostname, sudoer user, and successful ping to google.com[cite: 87, 88, 89].
* [cite_start]**Deliverable 2**: Screenshot showing `zeekctl status` with all cluster nodes (logger, manager, proxy, workers) in a **running** state[cite: 118].
* [cite_start]**Deliverable 3**: Screenshot of `dns.log` showing DNS lookups from `wks01` (LAN)[cite: 136, 137].
* [cite_start]**Deliverable 4**: Screenshot of `http.log` showing web host entries[cite: 138].
* [cite_start]**Deliverables 5-7**: Screenshots of `http.log`, `ssh.log`, and `rdp.log` following traffic generation from the `traveler` machine[cite: 147, 57, 59].
* [cite_start]**Deliverable 8**: Tech Journal reflections and a dump of `edge01` configuration commands[cite: 60].
* [cite_start]**Deliverable 9**: Updated network diagram reflecting the new Zeek server and network changes[cite: 61].


---

### Updated Network Architecture
The diagram below reflects the movement of `mgmt01` (now acting as the Zeek server) to the DMZ and MGMT segments.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                          WAN (10.0.17.0/24)                             │
│                                                                         │
│  ┌──────────────────┐                                                   │
│  │  rw01/traveler   │                                                   │
│  │  10.0.17.29      │                                                   │
│  └────────┬─────────┘                                                   │
│           │                                                             │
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
    │                                                 │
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
    │  └───────────────┘  │       │
    │                     │       │
    │  ┌────────────────┐ │       │
    │  │  zeek-aidan    │ │       │
    │  │  (mgmt01)      │ │       │
    │  │  172.16.50.6   │◄┼───────┘
    │  └────────┬───────┘ │
    └───────────┼─────────┘
                │
                │             ┌──────────────────────┐
                │             │    LAN Network       │
                │             │    172.16.150.0/24   │
                │             │                      │
                │             │  ┌────────────────┐  │
                │             │  │  wks01         │  │
                │             │  │  172.16.150.5  │  │
                │             │  └────────────────┘  │
                │             └──────────────────────┘
                │
                │ MGMT Network
                │ 172.16.200.0/28
                │
      ┌─────────▼──────────┐
      │                    │
      │  MGMT Network      │
      │  172.16.200.0/28   │
      │                    │
      │  ┌──────────────┐  │
      │  │ zeek-aidan   │  │
      │  │ (mgmt01)     │  │
      │  │ 172.16.200.13│  │
      │  └──────────────┘  │
      │                    │
      │  ┌──────────────┐  │
      │  │ wazuh-aidan  │  │
      │  │ 172.16.200.10│  │
      │  └──────────────┘  │
      └────────────────────┘
```