# Milestone 1
This part of Milestone 1 will walk through the configuration of our mgmt01-row VM:
* IP 172.16.1.14
* Hostname mgmt01-row
* Gateway 172.16.1.2
* DNS 172.16.1.12
* Host backrow.local
* Subnet Mask 255.255.255.0

Additionally, we will be configuring the active directory zone and DNS capabilities on ad01-row through mgmt01-row's Server Manager. 

***
# Mgmt01-row configuration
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

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/598504c8-d71a-436c-81d4-d5368c302879)

***
# Adding DC01

After installation is complete, add ad01 to the list of managed servers.
* Right click on All Servers > Add Servers > type "dc" and click "find now" > select the file server hostname > After completion the all servers category should appear

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/6d7d2944-ee03-4878-b40a-e224a39c5d66)

***
# Active Directory Users 

We are adding the new AD users:
* row (normal user)
* row-adm (named domain admin)
* * Add -adm account to the Domain Admins group

Head to manage in the top right corner > add roles and features > features > add the following:
* Remote Server Administration Tools > Role Administration Tools > AD DS and AD LDS Tools

Pull up search and enter Active Directory Users and Computers
* backrow.local > Users > New > User 
* Do this twice to add both normal and domain name users 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/a2395dc7-29be-45aa-b6a7-f41ce3bc008d)

***
# DNS Manager 

Head back to Server Manager > DNS > Click on DC01-row to access DNS Manager. 

Go into Reverse Lookup Zone > Click New Zone 
* Configure a new zone with the Network ID of 172.16.1

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/8387f473-1b9b-4523-bccb-c1fc5725b4b2)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/a1d607df-aaf7-44ff-9247-46383f336a4b)


Go into Forward Lookup Zone > backrow.local 
* Enter every VM that was saved and check  Update associated pointer (PTR) record 
* Refresh the page and make sure the IP addresses were added to the Reverse Lookup Zone

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/5b3e4a97-6325-4613-8c4f-b60413783ac0)

# AD Linux Security Group

Creating a security group to be used specifically on Llinux machines using our Active Directory Users and Computers tool.

1. Create a new group in our domains User OU, title this linux-admins
2. Add users that you want to have these privileges 
3. Click Apply then OK

Now with our Security group stated we need to add them to the sudoers on our chosen Linux box.

1. Login in and run the command `sudo visudo`
   * This command will all us to edit the sudoers without directly opening the /etc/sudoers file.
2. The line that needs to be added to allow for the security group is `%linux-admins@domainname.local ALL=(ALL) ALL`

After this has been written using `:w` then your privledges have been enacted.



