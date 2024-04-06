Welcome to the Soph-Spring-SYS-265-Final-Project wiki!

## Final Project VMs

| Hostname | LAN IP | Description | 
| -------- | --------------- | ----------- | 
| fw01 | 192.168.0.0 | 255.255.252.0 | 
| docker01| 192.168.4.0 | 255.255.254.0 | 
| dhcp01 | 192.168.6.0 | 255.255.254.0 | 
| dhcp02| 192.168.8.0 | 255.255.255.0 |
| dc01 | 192.168.9.0 | 255.255.255.0 |
| dc02 | 192.168.9.0 | 255.255.255.0 |
| mgmt01 | 192.168.9.0 | 255.255.255.0 |
| wks01 | 192.168.9.0 | 255.255.255.0 |
| wks02 | 192.168.9.0 | 255.255.255.0 |
| mgmt02 | 192.168.9.0 | 255.255.255.0 |
| dfs01 | 192.168.9.0 | 255.255.255.0 |
| dfs02 | 192.168.9.0 | 255.255.255.0 |
| util01 | 192.168.9.0 | 255.255.255.0 |


em0 (WAN) and em1 (LAN) configured according to proper IP and network adapters

- [ ] WAN IP is [10.0.17.26/24](http://10.0.17.26/24)
- [ ] WAN Upstream is 10.0.17.2
 Pfsense browser GUI to complete configuration
- [ ] Hostname
- [ ] Domain
- [ ] Primary DNS Server (8.8.8.8 if DNS is not configured yet)
- [ ] Uncheck block RFC1918 Private Networks (Step 4)
- [ ] If you change the password, take steps to remember it
- [ ] EST timezone