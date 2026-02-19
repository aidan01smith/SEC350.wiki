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

## configuration dump for vyos

``` show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" ```


```bash
# fw-mgmt
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'sec350-LAN'
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'sec350-MGMT'
set nat source
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system
set service ssh port '22'
set system host-name 'fw-mgmt-aidan'
set system name-server '172.16.150.2'
set system option reboot-on-upgrade-failure '5'
set system syslog local facility all level 'info'
set system syslog local facility local7 level 'debug'
```

```bash
# fw01
set interfaces ethernet eth0 address '10.0.17.129/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth0 offload
set interfaces ethernet eth1 address '172.16.150.2/24'
set interfaces ethernet eth1 description 'SEC350-LAN'
set interfaces ethernet eth2 address '172.16.50.2/29'
set interfaces ethernet eth2 description 'SEC350-DMZ'
set nat source rule 10 description 'NAT FROM DMZ TO WAN'
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'nat from dmz to lan'
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'
set nat source rule 30 description 'mgmt-lan'
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
set protocols rip interface eth1
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system
set service ssh port '22'
set system host-name 'fw01-aidan'
set system name-server '10.0.17.2'
set system name-server '172.16.150.2'
set system option reboot-on-upgrade-failure '5'
set system syslog local facility all level 'info'
set system syslog local facility local7 level 'debug'
```