# Milestone 1: Firewall Routing and Workstation Setup
This part of Milestone 1 will walk through the configuration of our PfSense Firewall and our two Windows workstations:
* fw01-row, 10.0.17.26 (WAN) + 172.16.1.2 (LAN), PfSense
  - WAN's upstream gateway is 10.0.17.2
* wks01-row, 172.16.1.100, Windows 10
* wks02-row, 172.16.1.101, Windows 10

***
# Firewall Configurations
Remember to take a snapshot and connect the network adapters before starting! 
- For VCenter: Click through all the drop-downs and enter the firewall interface. There is an edit icon to the right of the VM's name. Add New Device > New Network Adapter.
> From there, the first Network adapter can be allocated to the WAN and the second Network adapter to the LAN. This is the virtual way of cabling the separate networks.

The next step is to configure and assign the two interfaces that were just cabled. Turn on the Firewall (under "Actions") and launch the web console
> Follow the prompts for Option 1, assigning the WAN Interface name to "em0" and the Lan Interface to "em1." Say no to assigning VLANS.

Using Option 2, proceed with configuring the IPv4 address for WAN. 
* Say no to using DHCP (we are instead manually assigning IPs). 
* For the WAN we used the assigned IP Addresses given to us by the professor, ours being 10.0.17.26/24. 
* The upstream gateway is 10.0.17.2, which will also be the IPv4 name server. 
* No need to configure IPv6 right now, and say no to HTTP (we will be using HTTPS).
* Follow the same steps for the LAN, this time assigning 172.16.1.2/24. There is no upstream gateway. 

At the end, it should look like the image below:

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/e2235ad5-6c48-452a-983b-85c9536d19f2)

We now need to use the web GUI for PfSense to continue with firewall configuration, so we will set up Workstation 01 first. 

***
# Workstation 01 Configurations 
Remember to take a snapshot and connect the network adapter to the LAN before starting! 
* wks01-row, 172.16.1.100, Windows 10
* Use default champuser login 

1) Change the PC name to wks01-row in settings (type PC Name in the search bar, then "Rename this PC"). 
2) Add a local admin user
   - lusrmgr.msc (Account System Settings) > Users > Add New User (row-loc) > Password Never Expires
   - Add row-loc to the Administrators Group 
   - Disable champuser
3) Manually configure the IPv4 settings on the workstation. Control Panel > Network and Internet > Network and Sharing Center > Ethernet 0 > Properties > IPv4 Properties > Internet Protocol Version 4
   - 172.16.1.100 IP Address
   - 255.255.255.0 Subnet Mask
   - 172.16.1.2 Default Gateway 
   - 8.8.8.8 DNS > ***Will change this later when AD-DNS is configured*** 

Later, come back to wks01-row after following the steps in [Domain Controller 01 and ADDS Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-01-and-ADDS-Configuration) and join it to the domain:
* Change the DNS to 172.16.1.12
* Go to Control Panel > System and Security > System > Change Settings > Change > Select member of domain and write in "backrow.local".
* This will ask for a login, use backrow\administrator

Additionally, enable ″File and Printer Sharing (echo request - incoming ICMPv4 traffic)″ for domain and private on Inbound and Outbound firewall rules on wks01-row. 

***
# Continued: Firewall Configurations
On a browser in wks01-row, navigate to https://172.16.1.2/ and login using admin/pfsense
* hostname: fw01-row
* domain: backrow.local
* Primary DNS server 8.8.8.8 > ***Will change this later when AD-DNS is configured*** 
* Uncheck block RFC1918 Private Networks (Step 4)
* Change the password, take steps to remember it
* EST timezone 

***
# Workstation 02 Configurations 
Remember to take a snapshot and connect the network adapter to the LAN before starting! 
* wks02-row, 172.16.1.101, Windows 10
* Use default champuser login 

1) Change the PC name to wks02-row in settings (type PC Name in the search bar, then "Rename this PC"). 
2) Add a local admin user
   - lusrmgr.msc (Account System Settings) > Users > Add New User (row-loc) > Password Never Expires
   - Add row-loc to the Administrators Group 
   - Disable champuser
3) Manually configure the IPv4 settings on the workstation. Control Panel > Network and Internet > Network and Sharing Center > Ethernet 0 > Properties > IPv4 Properties > Internet Protocol Version 4
   - 172.16.1.101 IP Address
   - 255.255.255.0 Subnet Mask
   - 172.16.1.2 Default Gateway 
   - 8.8.8.8 DNS > ***Will change this later when AD-DNS is configured*** 

Later, come back to wks02-row after following the steps in [Domain Controller 01 and ADDS Configuration](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Domain-Controller-01-and-ADDS-Configuration) and join it to the domain:
* Change the DNS to 172.16.1.12
* Go to Control Panel > System and Security > System > Change Settings > Change > Select member of domain and write in "backrow.local".
* This will ask for a login, use backrow\administrator

Additionally, enable ″File and Printer Sharing (echo request - incoming ICMPv4 traffic)″ for domain and private on Inbound and Outbound firewall rules on wks02-row. 