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

## firewalls for WAN and DMZ

```bash
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log 
set firewall ipv4 name DMZ-to-WAN default-log
```

### assigning firewalls to zones

```bash
set firewall zone WAN from DMZ firewall name DMZ-to-WAN 
set firewall zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```

> this should result in a failed ping from rw01 to web01

<img width="620" height="101" alt="image" src="https://github.com/user-attachments/assets/3aebca8e-93f3-48b6-bcdc-446ae71f9b8c" />


you can also monitor your firewall logs with a tail command (yaaay linux) and use a message simmilar to the one below:

```bash
tail -f /var/log/messages.1 | grep WAN
```

