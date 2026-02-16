# Segmentation and Start of Wazuh

<img width="385" height="442" alt="image" src="https://github.com/user-attachments/assets/5d4a4a4a-834a-4d87-8a10-9558b12f8db1" />

## making new nat rule 30 from mgmt to wan
> always pretty much the same configs from previous labs. I should script this

```bash
configure
set nat source rule 30 description "nat from mgmt to wan"
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
set service dns forwarding listen-address 172.16.200.2
commit 
save 
```


## forwarding dns on new interfaces

> gateway next-hop (static route) & name server to your FW01’s LAN interface address 
set dns forwarding such that requests are allowed from your management subnet and management interface


```bash 
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
set service dns forwarding listen-address 172.16.200.2 
set service dns forwarding allow-from 172.16.200.0/28
set service dns forwarding system
commit 
save
```

## rip on fw01 and fw-mgmt

```bash

# On fw01, enable RIP on eth2(LAN) and advertise the DMZ Network
set protocols rip interface eth2
#share routes to the DMZ
set protocols rip network 172.16.50.0/29

# On fw-mgmt, Enable RIP on eth0(LAN) and advertise the MGMT network
set protocols rip interface eth0
#share routes to the management network
set protocols rip network '172.16.200.0/28'
```


DO NOT FORGET TO SET NAT ON FW-MGMT

```bash
set nat source rule 30 description "mgmt-lan"
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
set service dns forwarding allow-from 172.16.200.0/28
set system name-server 172.16.150.2
```


# delete syslog for fw01

```bash
conf
delete system syslog remote 172.16.50.5
commit
save
```