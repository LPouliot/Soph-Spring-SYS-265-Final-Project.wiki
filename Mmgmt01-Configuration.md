# Milestone 1
This part of Milestone 1 will walk through the configuration of our mgmt01-row VM:
* IP 172.16.1.14
* Host name mgmt01-row
* Gateway 172.16.1.2
* DNS 8.8.8.8
* Host backrow.local
* Subnet Mask 255.255.255.0

***
# mgmt01-row configuration
Remember to take a snapshot and connect the network adapters before starting!

1) Change the PC name to mgmt01-row in settings (type PC Name in the search bar, then "Rename this PC"). 
2) Add a local admin user
   - lusrmgr.msc (Account System Settings) > Users > Add New User (row-loc) > Password Never Expires
   - Add row-loc to the Administrators Group 
   - Disable champuser
3) Manually configure the IPv4 settings on the workstation. Control Panel > Network and Internet > Network and Sharing Center > Ethernet 0 > Properties > IPv4 Properties > Internet Protocol Version 4
   - 172.16.1.14 IP Address
   - 255.255.255.0 Subnet Mask
   - 172.16.1.2 Default Gateway 
   - 172.16.1.12 DNS ***This is important to be able to join the domain***
 
***
# Domain Joining 
First, make sure to follow the steps in [Domain Controller 01 and ADDS Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-01-and-ADDS-Configuration) to set up a forest and domain. 

To join the domain on mgmt01-row, go to Control Panel > System and Security > System > Change Settings > Change > Select member of domain and write in "backrow.local"  
* This will ask for a login, use backrow\administrator
* System will reboot ***Make sure hostname and IP are accurate before this***

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/851a1118-f007-4fed-9d0a-0ef41c948a0e)


After reboot, login as the domain administrator 

***
# Server Manager
Open up the server manager GUI
* mgmt01-row will show up as itself in the "All Servers" section

Head to manage in the top right corner > add roles and features > features > add the following:
* Remote Server Administration Tools > Role Administration Tools > File Services Tools & DHCP Server Tools & DNS Server Tools

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/abb4b6b3-d32f-457e-a010-aafc99187881)

***
# Adding DC01

After installation is complete, add ad01 to the list of managed servers.
* Right click on All Servers > Add Servers > type "dc" and click "find now" > select the file server hostname > After completion the all servers category should appear





