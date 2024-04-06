Welcome to the Soph-Spring-SYS-265-Final-Project wiki!

## Final Project VMs

| Hostname | IP | Description | Notes |
| -------- | --------------- | ----------- | ---------- | ------ |
| fw01 | 10.0.17.26 + 172.16.1.2 | PFSense Firewall | | 
| docker01| 172.16.1.5| Unbuntu Docker Server | |
| dhcp01 | 172.16.1.10| CentOS 7 DHCP | |
| dhcp02| 172.16.1.11 | CentOS 7 DHCP | |   
| dc01 | 172.16.1.12| | Windows Server 2019 | |  
| dc02 | 172.16.1.13 |  Windows Server 2019 | |
| mgmt01 | 172.16.1.14 |  Windows Server 2019 GUI| |
| wks01 | 172.16.1.100 | Windows 10| |
| wks02 | 172.16.1.101 | Windows 10 | |
| mgmt02 | 172.16.1.60 | Unbuntu Ansible/Network Manager | |
| dfs01 | 192.168.9.0 | Windows Server 2019/Distributed File System | |
| dfs02 | 192.168.9.0 | Windows Server 2019/Distributed File System  | |
| util01 | 172.16.1.15  | CentOS 7 | |


***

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