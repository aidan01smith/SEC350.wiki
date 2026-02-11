sorry for being a bum for so long, we are so back tho

this lab is for timezones and logging which will eventually be the end of log01

we are fixing the fact that the timezones aren't being recorded in the syslog entry. This makes it challenging to develop a good timeline for events that span across multiple log sources and multiple timezones. 


## updating the logs of rsyslog in linux boxes

> literally just go into /etc/rsyslog.conf and edit out the default time stamp entries it's not that hard

you can test this with tail or with:

<img width="587" height="78" alt="image" src="https://github.com/user-attachments/assets/54e167b9-1267-4c97-a1c3-878e22cc0806" />


## updating nat on the firewall to make sure it can have the LAN have connection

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

## logger test

wget this file in your /etc/rsyslog.d/ directory:

https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf

restart rsyslog

> I had to create the remote-syslog directory in /var/log/remote-syslog but that may have been a skill issue to begin with

create a logging event from the previous lab:

```bash

# on web01:
logger -t sec-350 test web01tolog01 custom rsyslog config [your name]

# on log01:
ls -lR --color /var/log/remote-syslog/
cat /var/log/remote-syslog/web01-[yourname]/[log file name]
```