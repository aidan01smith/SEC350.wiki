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

### setting an IP for an interface
```bash
configure
set interfaces ethernet ethX address IPADDRESS/MASK
commit
save
```

## configuring the DNS and the gateway of the router
```bash
configure
# 10.0.17.2 is the gateway for the class
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 
set system name-server 10.0.17.2
commit
save
```


## updating NAT rules on fw01 (why were these not in here before)
```bash 
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```


## Accessing DMZ From rw01

> omg make sure you use netplan for configuration cuz like it did not wanna work for networkmanager because the interface wasn't managed by it. 

netplan config:

<img width="384" height="210" alt="image" src="https://github.com/user-attachments/assets/af496233-7322-4467-846c-135e6d0fc889" />

you should be able to access a webserver on web01 from that

# rsyslog on log01

> this is gonna be important for the future

**make sure to uncomment these lines in /etc/rsyslog.conf**

<img width="482" height="144" alt="image" src="https://github.com/user-attachments/assets/9dc071c1-b9a8-4808-8b13-e806fc71778e" />

1. install rsyslog via package manager
2. configure firewall so it can make sure the port 514/tcp and /udp are being transmitted 

<img width="411" height="18" alt="image" src="https://github.com/user-attachments/assets/1c40038a-229e-4ee1-8234-6e87008fd8ff" />

3. have rsyslog installed on the other box you are testing (web01 in this case) 
4. make and configure the /etc/rsyslog.d conf file in web01 (sec350.conf in this case) - it is literally one line 

<img width="205" height="21" alt="image" src="https://github.com/user-attachments/assets/39de6334-df38-446f-ae56-25926d49eea1" />

5. test the connections after restarting the service

<img width="450" height="25" alt="image" src="https://github.com/user-attachments/assets/411250aa-ff83-40b1-9a39-a8477ed92446" />

<img width="529" height="19" alt="image" src="https://github.com/user-attachments/assets/5030e569-bffd-4978-a074-cdd6c643c48c" />

it should output with this on log01

<img width="718" height="159" alt="image" src="https://github.com/user-attachments/assets/23516df9-0309-4852-b306-f414c2e663e6" />


# Network Diagram
<img width="1440" height="1144" alt="image" src="https://github.com/user-attachments/assets/a2fde9c2-7781-4d5f-a28b-4f4e264dfbd3" />

