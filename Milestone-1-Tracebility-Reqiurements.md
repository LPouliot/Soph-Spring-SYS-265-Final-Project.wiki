# Milestone 01 Final Traceability Requirements

## Expectations:

* Routing works (systems can talk to one another and route to the internet)
* Domain Users are created
* Domain Joined ws1, ws2
* Redundant ADDS (this means that either can be down and that domain services are still
provided)

## Deligations:

* Routing (LAN-LAN, LAN-WAN) - Savannah
  * Show all VMs pinging each other and then pinging Google
* Main joined wks1 and wks2 - Savannah
  * Show that wks1 and Wks2 are on the domain 
  * Show Configuration Pages 
* Redundant ADD - Diego
  * Little test showing that everything still works even if one the AD domains is down
  * Show Configuration Pages
* Reference Network Diagram - Diego
* Domain Users - Lily 
  * Go into Active Directory to show that the two users are there 
  * Show off mgmt01-documentation 
* Show off RVTM Table - Lily

***
# Final Milestone 01 Submission Video 

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/e539e79d-3215-4f76-94f0-d6984cc90102


***
# RVTM 1.1 

Redundant AD infrastructure using DC2 when DC1 is turned down. We are still able to manage AD and login via W1 & W2 & MGMT1

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/dee09dd9-fcb4-4170-b0ff-3b08d0abc4e1


***
# RVTM 1.2

Redundant AD infrastructure using DC1 when DC2 is turned down. We are still able to manage AD and login via W1 & W2 & MGMT1

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/ddadd48c-ae50-4139-894e-7410daf8093b

***
# RVTM 5.1

[MGMT1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mmgmt01-Configuration), [DC1](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-01-and-ADDS-Configuration), [DC2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-02-and-ADDS-Configuration), and workstations [wks01](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-01-configurations) [wks02](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-02-configurations) are in the active directory. 


<img width="649" alt="Screen Shot 2024-04-06 at 8 22 43 PM" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/71f8cdd4-0876-428a-8e12-60f61807433c">

<img width="649" alt="Screen Shot 2024-04-06 at 8 22 52 PM" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/4414d4ad-1785-417d-83c4-16439d6b55f0">


***
# RVTM 5.2 
All Windows Systems are joined to the domain (dfs1 and dfs2 not configured at this point)

<img width="649" alt="Screen Shot 2024-04-06 at 8 13 38 PM" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/7c93a28a-d3e4-47df-a7e6-2969c97d70ad">

* dc01-row sconfig settings showing backrow.local domain

***

<img width="649" alt="Screen Shot 2024-04-06 at 8 13 54 PM" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/aa37fb43-3c7b-43cb-b7a1-98adcc9552c2">

* dc02-row sconfig settings showing backrow.local domain

***

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/6b75f6bd-56c8-4b8f-a381-508a4d2911b0)
* CMD prompt on mgmt01-row showing backrow.local domain

***

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/6e24ca25-e289-45e9-8be4-50db35bcd15f)
* CMD prompt on wks01-row showing backrow.local domain

***

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/a8b7001a-08bf-4685-9d16-b5eaf4050796)
* CMD prompt on wks02-row showing backrow.local domain


***


