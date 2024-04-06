# Milestone 1
This part of Milestone 1 will walk through the configuration of our mgmt01-row VM:
* IP 172.16.1.14
* Host name Mgmt01-row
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
   - 8.8.8.8 DNS > ***Will change this later when AD-DNS is configured*** 

***
# Server Manager




