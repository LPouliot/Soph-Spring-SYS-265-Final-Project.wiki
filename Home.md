Welcome to the Soph-Spring-SYS-265-Final-Project wiki!

## Final Project VMs

| Hostname | IP | Description | 
| -------- | --------------- | ----------- | 
| fw01 | 10.0.17.26 + 172.16.1.2 | 255.255.252.0 | 
| docker01| 172.16.1.5| 255.255.254.0 | 
| dhcp01 | 172.16.1.10| 255.255.254.0 | 
| dhcp02| 172.16.1.11 | 255.255.255.0 |
| dc01 | 172.16.1.12| 255.255.255.0 |
| dc02 | 172.16.1.13 | 255.255.255.0 |
| mgmt01 | 172.16.1.14 | 255.255.255.0 |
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