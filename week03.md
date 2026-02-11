# Segmentation and Start of Wazuh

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