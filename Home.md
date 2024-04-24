# Introduction
Welcome to the Soph-Spring-SYS-265-Final-Project Wiki! This project was completed by Lily Pouliot, Savannah Ciak, and Diego Perez as a final project for their SYS265 (System Administration II) class at Champlain College. 

Our goal was to build a medium-sized enterprise from scratch using VMs that were deployed to us on Vcenter. We were tasked with completing this using GitHub issues, wikis, labels, milestones, and boards, most of which were unfamiliar to us before. This documentation will include comprehensive build documentation and verification tests in the form of a simplified Requirements Verification Traceability Matrix (RVTM). 

# Final Project VMs

| Hostname | IP | Description | Notes |
| ----------- | --------------- | ----------- | ---------- |
| fw01-row | 10.0.17.26 (WAN) + 172.16.1.2 (LAN) | PFSense Firewall | [[Firewall Configuration Documenation]] | 
| docker01-row| 172.16.1.5| Unbuntu Docker Server | [Docker Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Docker-Configuration) |
| dhcp01-row | 172.16.1.10| CentOS 7 DHCP | [dhcp01 Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/DHCP01-Configuration-&-Redundacy-Set%E2%80%90Up) |
| dhcp02-row| 172.16.1.11 | CentOS 7 DHCP | [dhcp02 Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/DHCP02-Configuration-&-Redundacy-Set%E2%80%90Up) |   
| dc01-row | 172.16.1.12 | Windows Server 2019 | [[Domain Controller 01 and ADDS Configuration]] |  
| dc02-row | 172.16.1.13 |  Windows Server 2019 | [[Domain Controller 02 and ADDS Configuration]] |
| mgmt01-row | 172.16.1.14 |  Windows Server 2019 GUI| [Mmgmt01 Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mgmt01-Configuration) |
| wks01-row | 172.16.1.100 | Windows 10 | [Workstation 01 Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-01-configurations) |
| wks02-row | 172.16.1.101 | Windows 10 | [Workstation 02 Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-02-configurations) |
| mgmt02-row | 172.16.1.60 | Unbuntu Ansible/Network Manager | [mgmt02-row configuration as an Ansible Controller](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mgmt02-Configuration) |
| dfs01-row | 172.16.1.80| Windows Server 2019/Distributed File System | [dfs01 and dfs02 Configurations](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/dfs01-and-dfs02-Configurations) |
| dfs02-row | 172.16.1.81 | Windows Server 2019/Distributed File System  | [dfs01 and dfs02 Configurations](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/dfs01-and-dfs02-Configurations) |
| util01-row | 172.16.1.15  | CentOS 7 | [Util01-row Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Util01-Configuration) |

***

# Verification Traceability

### [RVTM](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Verification-Traceability) Documentation 

This page includes the RVTM table, hyperlinks to verification tests, and hyperlinks to build documentations

***

# Network Diagrams

## Milestone 1


![fLJlRzCm4Ftkl-B8bu6qvXTR9pP06wj0ayQO26X2W2RFlgPU7JkoNS8qzN_7RjgiAmfKOELBtjszT-zyoR5rrBXP9SdEnBdQ7YP9BQaAICnqbL339gAY3WTSqDBGYX3oH2WcPnm1NkhnM31C2ZG_qDY4rhKKZ3gXrRLTOAyViZUJENNqXbhiCWbnmac4uakH3_VXhL1KmgNHjyWSNA1hj9d2g6q31l1UIBHEAuGq-wRW4zBg4DvGDZMwWQ](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/127279b2-45ed-4d3b-93e2-569e4dca2dd5)



## Milestone 2


![fLHXJzH04FtUNp7s2vf0hwrmH503Sf6G818h8KO9sTlEzHQskytkdfKO_hkprwFS7LORRVgXVJFpthpfTWwiOyRDIXbiJ9shxDvWK4ccF19nNGwOuLDHCeTRkM25OMKG1C-4udAM8y1hFPa8ZeCCpNSqTi2gIWhEdD3gsiwnju_PwyavSspCBBQPGU24amZPbomTxi1xePY4SwDla3iuGrThSmkZfWtOWWz2edLQ8SJfDmMVaPLxy8xnMw](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/4b80eb4e-6f15-4880-b8b3-70c02967984b)


## Milestone 3


![fLLXJzim4FsUNt7B5pO9qYH0OR1DC2ec9CRGCeIcRKAkuwQcZXqvxZ8qyTztJjBG5hnbMzGFwRkxz-wT7VkeD4IRUIwyZQanHNam61I2I8i4LEK3ekcKvyImhPIJJ9FSyxndN58nJnd0ApMPSCe62TFVcIu7f2W4fyHm9M_A6dlpaBsUd193ngHaNQRd6Mu4W-Hp4WztuPHB8k1Igrj63LmmKoazWr7J1cp1UovOQPHa46v_bV29aVm0tX](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/b946eb4b-9773-4d64-9f50-9a3e71243b25)

