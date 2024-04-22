The Requirements Verification Traceability Matrix (RVTM) below is numbered according to our professor's requirements. 

[Traceability Proof for Milestone 1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-1-Tracebility-Reqiurements) | RVTM 1.1, 1.2, 5.1, 5.2

[Traceability Proof for Milestone 2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-2-Final-Traceability-Requirements) | RVTM 2.1, 3.1, 4.1, 5.3, 12.1

[Traceability Proof for Milestone 3](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-3-Final-Traceability-Requirements) | RVTM 13.1, 14.1

***

| Requirement | Description | Test | 
| ------ | -------------------------- | ------- |
| Num.1| Redundant AD infrastructure using [DC1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-01-and-ADDS-Configuration) + [DC2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-02-and-ADDS-Configuration). One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. | [1.1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-1-Tracebility-Reqiurements#rvtm-11) [1.2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-1-Tracebility-Reqiurements#rvtm-12) |
| Num.2 | [DHCP1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/DHCP01-Configuration-&-Redundacy-Set%E2%80%90Up) and [DHCP2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/DHCP02-Configuration-&-Redundacy-Set%E2%80%90Up) should provide DHCP services to your LAN. They should also be-redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [2.1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-2-Final-Traceability-Requirements#rvtm-21) |
| Num.3 | [MGMT2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mgmt02-Configuration) will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [3.1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-2-Final-Traceability-Requirements#rvtm-31) | 
| Num.4 | [Util](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Util01-Configuration) will be a system that you can provision with a [new application](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mgmt02-Configuration#util-application-deployment) via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook. | [4.1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-2-Final-Traceability-Requirements#rvtm-41) | 
| Num.5 | [MGMT1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mmgmt01-Configuration), [DC1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-01-and-ADDS-Configuration), [DC2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-02-and-ADDS-Configuration), [DFS1, DFS2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/dfs01-and-dfs02-Configurations) and your workstations [wks01](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-01-configurations) [wks02](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-02-configurations) represent your Active Directory Infrastructure. Your domain should be your groupname.local (backrow.local). Join all Windows systems to the domain and at least one of your Linux systems. | [5.1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-1-Tracebility-Reqiurements#rvtm-51) [5.2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-1-Tracebility-Reqiurements#rvtm-52) [5.3](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-2-Final-Traceability-Requirements#rvtm-53) |
| Num.6 | Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub requirements). |  |
| Num.7 | Install [docker](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Docker-Configuration) and a wiki/application of your choice on docker. (NOT WORDPRESS!) |  |
| Num.8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. |  |
| Num.9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. |  |
| Num.10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. |  |
| Num.11 | Use Ansible to install an apt-package. | |
| Num.12 | Use Ansible to install a yum package. | [12.1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-2-Final-Traceability-Requirements#rvtm-121) |
| Num.13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [13.1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-3-Final-Traceability-Requirements#rvtm-131) |
| Num.14 | Use Ansible to add a new Windows domain user. | [14.1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Milestone-3-Final-Traceability-Requirements#rvtm-141) |


