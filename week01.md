# Setting Up the Network


The IPs are as follows:

| Box Name | WAN IP | DMZ IP | LAN IP | MGMT IP |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| fw01, edge01 | 10.0.17.129/24 | 172.16.50.2/29 | 172.16.150.2/24 |  |
| web01, nginx|  | 172.16.50.3/29 |  |  |
| log01 |  | 172.16.50.5/29 |  |  |
| jump |  | 172.16.50.4/29 |  |  |
| rw01, traveler | 10.0.17.29/24 |  |  |  | 
| wks01 |  |  | 172.16.150.50/24 |  |
| fw01-mgmt |  |  | 172.16.150.3/24 | 172.16.200.2/28 |
| mgmt01 (linux) |  |  | 172.16.150.10/24 |  | 
| wazuh (mgmt) |  |  |  | 172.16.200.10/28 |
| mgmt02 (windows) |  |  |  | 172.16.200.11/28 |
| ca |  |  |  | 172.16.200.12/28 | 
     
## configuring rw01

> This is the "road warrior" machine

first thing to do is update the network config and give it an IP
- since it is debian based, we used netplan. Pretty simple and I have done this before so no need to mark it here.
- after that, I tested connectivity and it works for the default gateway given in the lab instructions for accessing champlain.edu


## configuring fw01

> vyos box being used as a routher this week nad a firewall in later weeks

### setting the hostname
```bash
configure
set system host-name fw1-yourname
commit
save
exit
```

### setting the description of each interface 
```bash
configure
set interfaces ethernet eth0 description SEC350-WAN
commit
save
exit
```

