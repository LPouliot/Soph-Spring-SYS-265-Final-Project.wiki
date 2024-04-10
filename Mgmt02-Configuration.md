# Milestone 2

VM Information: 
* Ubuntu
* IP 172.16.1.60
* Hostname mgmt02-row
* Gateway 172.16.1.2
* DNS 172.16.1.12
* Host backrow.local
* Subnet Mask 255.255.255.0

***
# mgmt02 netplan configuration 
Change the default password of champuser (or your default user). Then, configure the [/etc/netplan/00-installer-config.yaml](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/netplan_mgmt02.yaml) file to set the 

```
sudo passwd champuser
cd /etc/netplan
sudo vi 00-installer-config.yaml
```
