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
| dc01-row | 172.16.1.12 | Windows Server 2019 | [[Domain Controller 01 and ADDS Configuration]] |  
| dc02-row | 172.16.1.13 |  Windows Server 2019 | [[Domain Controller 02 and ADDS Configuration]] |
| mgmt01-row | 172.16.1.14 |  Windows Server 2019 GUI| [[Mmgmt01 Configuration]] |
| wks01-row | 172.16.1.100 | Windows 10 | [Workstation 01 Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-01-configurations) |
| wks02-row | 172.16.1.101 | Windows 10 | [Workstation 02 Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-02-configurations) |
| mgmt02-row | 172.16.1.60 | Unbuntu Ansible/Network Manager | |
| dfs01-row | 172.16.1.80| Windows Server 2019/Distributed File System | |
| dfs02-row | 172.16.1.81 | Windows Server 2019/Distributed File System  | |
| util01-row | 172.16.1.15  | CentOS 7 | |

***

# Verification Traceability
[RVTM](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Verification-Traceability) Documentation 

This page includes the RVTM table, hyperlinks to verification tests, and hyperlinks to build documentations

***

# Network Diagrams

## Milestone 1

![ZPHTI-Gm58RlyokElV76wIHP7N4_H7T54LmHgiYoAnARqvgTD2b9Pel8_7VRJgTRbUBq9k5ylCzvmw57FWWN5eKcX6mfa-g5H82lDijKYjC4tJzqVYhAKgjK16NDlMzZX_-htnPB4SI3yDXN4X9Kq0Z9huJFzk1K6Q7Xojc_c0Qun51PDuSJ9N8d2fZ0JwNH1siGAFjZu1f5yHc-YtJkR0L9wPJ9j_ak8QQITGyy4m9WEfNRuyl9GrVwNC](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/8b842101-6151-4820-a7f1-3874027607f8)



