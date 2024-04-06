# Introduction
Welcome to the Soph-Spring-SYS-265-Final-Project Wiki! This project was completed by Lily Pouliot, Savannah Ciak, and Diego Perez as a final project for their SYS265 (System Administration II) class at Champlain College. 

Our goal was to build a medium-sized enterprise from scratch using VMs that were deployed to us on Vcenter. We were tasked with completing this using GitHub issues, wikis, labels, milestones, and boards, most of which were unfamiliar to us before. This documentation will include comprehensive build documentation and verification tests in the form of a simplified Requirements Verification Traceability Matrix (RVTM). 

# Final Project VMs

| Hostname | IP | Description | Notes |
| ----------- | --------------- | ----------- | ---------- |
| fw01-row | 10.0.17.26 (WAN) + 172.16.1.2 (LAN) | PFSense Firewall | [[Firewall Configuration Documenation]] | 
| docker01-row| 172.16.1.5| Unbuntu Docker Server | |
| dhcp01-row | 172.16.1.10| CentOS 7 DHCP | |
| dhcp02-row| 172.16.1.11 | CentOS 7 DHCP | |   
| dc01-row | 172.16.1.12 | Windows Server 2019 | |  
| dc02-row | 172.16.1.13 |  Windows Server 2019 | |
| mgmt01-row | 172.16.1.14 |  Windows Server 2019 GUI| |
| wks01-row | 172.16.1.100 | Windows 10 | [Workstation 01 Configuration Documentation](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-01-configurations) |
| wks02-row | 172.16.1.101 | Windows 10 | |
| mgmt02-row | 172.16.1.60 | Unbuntu Ansible/Network Manager | |
| dfs01-row | 172.16.1.80| Windows Server 2019/Distributed File System | |
| dfs02-row | 172.16.1.81 | Windows Server 2019/Distributed File System  | |
| util01-row | 172.16.1.15  | CentOS 7 | |

***

# Verification Traceability
[RVTM](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Verification-Traceability) Documentation 

This page includes the RVTM table, hyperlinks to verification tests, and hyperlinks to build documentations