sorry for being a bum for so long, we are so back tho

this lab is for timezones and logging which will eventually be the end of log01

we are fixing the fact that the timezones aren't being recorded in the syslog entry. This makes it challenging to develop a good timeline for events that span across multiple log sources and multiple timezones. 



```bash 
configure
set nat source rule 20 description "NAT from DMZ to LAN"
set nat source rule 20 outbound-interface name eth0
set nat source rule 20 source address 172.16.150.0/24 
set nat source rule 20 translation address masquerade
set service dns forwarding listen-address 172.16.150.2 
set service dns forwarding allow-from 172.16.150.0/24
set service dns forwarding system (should already be on)
commit 
save 
```