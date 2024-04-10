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
# mgmt02 netplan Configuration 

Change the default password of champuser (or your default user). Then, configure the [/etc/netplan/00-installer-config.yaml](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/netplan_mgmt02.yaml) file to set the IP address, gateway, search domain. and DNS server. 
```
cd /etc/netplan
sudo vi 00-installer-config.yaml
```

After editing the file accordingly, use this to save and confirm the changes:  
```
sudo netplan apply
ip addr
ip route show
```

***
# mgmt02-row Configurations 

## mgmt02 Hostname Configuration 

```
cd ~
cd /etc/netplan
sudo vi /etc/hostname
```
* ubuntu should be the only phrase in the file, change it to desired hostname (mgmt02-row) 

```
sudo vi /etc/hosts
```
* update in the same way

For Cloud Ubuntu 20.04 Only: 
```
sudo vi /etc/cloud/cloud.cfg 
```
* Make sure the line preserve_hostname is set to TRUE.

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/f3fed5ac-e0ae-4c57-96ef-339a12b3a4b6)

```
sudo systemctl reboot
```