# Util VM Configuration

# Milestone 2
This part of Milestone 2 will walk through the configuration of our util01-row VM:

* IP 172.16.1.15/24
* Hostname util01-row
* Gateway 172.16.1.2
* DNS 172.16.1.12
* Host backrow.local

### Make sure the VM is connected through the LAN network adapter and there is a snapshot before anything changes. 
* Login using the default credentials

***

## Util01 Setup

### Type nmtui to bring up Network Manager TUI
* Edit a connection > edit 

### Head over to IPv4 Configuration and change it from Automatic to Manual, then hit Show. Then add the following:
* Addresses 
* Gateway
* DNS Servers 
* Search Domains 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/def664eb-d16a-458c-a91f-ea60a24913cd)

### Press OK > Back > Set system hostname 
* change it to util01-row 
* then hit OK

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/185b4add-9643-4620-88b2-4a3f01555c88)

### To exit the TUI, type in clear. Then do the following to update the system:
* systemctl restart network


### To change the existing root user's existing password: 
* passwd (user)

***

## Disable Root SSH

### Disable remote root ssh access within the PermitRootLogin in the sshd_config file.
* Use the command vi `/etc/ssh/sshd_config` or nano `/etc/ssh/sshd_config`
* Remove the # and change yes to no 
*:w to write and :wq to write and quit

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/5ef1f9c9-ee63-4c91-9b1b-a6c1c5ddaba1)

### both restart and start sshd
* systemctl restart sshd
* systemctl start sshd

***

## Adding util01-row to the DNS server 

### Head over to Mgmt01-row VM 
* Server Manager > DNS > Click on dc01-row > DNS Manager 
* Forward Lookup Zones > backrow.local > click on New Host (A or AAAA)
* Add the required information for the new host and include a PTR record 

### The change on dc01 will update dc02 as the two active directories are in sync 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/1f56b331-0fa0-4cda-b5b0-eb63c103537e)


***

## Ansible Stuff Is Here 

 Since I don't want to lose stuff 

[deploy_apache_server Ansible Galaxy](https://galaxy.ansible.com/ui/standalone/roles/allanroque/deploy_apache_server/documentation/)

[deploy_apache_server Github](https://github.com/allanroque/deploy_apache_server)

### The idea:
* This role provides a straightforward Apache web server installation, perfect for testing and demonstration purposes. It's designed for simplicity, enabling quick deployment of an Apache environment suited for development, demos, or educational use.

* [More notes from previous lab](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/wiki/Lab%E2%80%9006#sys265-lab05--automation-with-ansible)

* [.yml example](https://github.com/savannahc502/SavC-TechJournal-SYS255/blob/main/final_lemp_local_install.yml#L20)







