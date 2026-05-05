# Zeek

> idk what this really is but imma find out

#### 1. Pre-Installation Infrastructure Setup
Before installing Zeek, the `mgmt01` VM must be reconfigured to sit on two network segments:
* **Add Network Adapter**: Add a second network interface to `mgmt01` in Proxmox.
* **IP Configuration**: 
    * **DMZ Interface**: Assign `172.16.50.6/29` (e.g., `ens160`).
    * **MGMT Interface**: Assign `172.16.200.13`.
* **Hostname**: Rename the system to `zeek-yourname`.
* **External Access**: Create a wide-open DMZ-to-WAN firewall rule on `edge01` to allow initial updates and installations.
* **NTP Setup**: Install the `ntp` package, enable it on boot, and verify it is synchronizing correctly using `ntpq -p`.

#### 2. Zeek Installation
Zeek is installed via the openSUSE repository for Ubuntu 22.04:
1.  Add the Zeek repository and GPG key to your sources list.
2.  Update the package manager and install Zeek.
3.  During Postfix configuration, select **LocalOnly**.
4.  The installation directory is located at `/opt/zeek`.

#### 3. Configuration and Deployment
All management actions must be performed as the **root** user.
* **Path Configuration**: Add `/opt/zeek/bin` to the root user's `.profile` and reload it.
* **Node Configuration (`node.cfg`)**: Configure Zeek as a cluster (logger, manager, proxy, and workers). Ensure the `interface` names match those identified by `ip a`.
* **Network Definition (`networks.cfg`)**: Define local subnets for the DMZ (`172.16.50.0/29`) and MGMT (`172.16.200.0/28`).
* **Logging**: Enable JSON logging by appending `@load policy/tuning/json-logs.zeek` to `/opt/zeek/share/zeek/site/local.zeek`.
* **Log Rotation**: In `zeekctl.cfg`, set `LogRotationInterval` to `86400` (24 hours).
* **Deployment**: Use `zeekctl deploy` to apply and start the new configuration.

#### 4. Offline Traffic Processing
Since live promiscuous mode is not enabled in this Proxmox environment, traffic is processed offline:
1.  Run `tcpdump` on `edge01` to capture traffic (e.g., DNS port 53) to a `.pcap` file.
2.  Use `scp` to move the `.pcap` file from the firewall to the Zeek server.
3.  Use the command `/opt/zeek/bin/zeek -C -r <file.pcap> policy/tuning/json-logs.zeek` to generate logs.

---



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