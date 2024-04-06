# Milestone 1: Firewall Routing and Workstation Setup
This part of Milestone 1 will walk through the configuration of our PfSense Firewall and our two Windows workstations:
* fw01, 10.0.17.26 (WAN) + 172.16.1.2 (LAN), PfSense
  - WAN's upstream gateway is 10.0.17.2
* wks01, 172.16.1.100, Windows 10
* wks02, 172.16.1.101, Windows 10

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

***
# Workstation 01 Configurations 
Remember to take a snapshot and connect the network adapter to the LAN before starting! 
* 