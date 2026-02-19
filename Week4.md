# 4.1 - Wazuh Article
lorum ipsum

# 4.2 - Network Firewalls

this is the other portion of the lab in which we actually use vyos as a firewall

## create and link firewall zones to interfaces 

> I swapped LAN and DMZ interfaces on accident so they might be different for you in the future. Make sure these are correct though

```bash
conf
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone LAN member interface eth1
set firewall zone DMZ member interface eth2
commit 
save
```

