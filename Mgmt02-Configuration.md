# Milestone 2

MGMT2 will be an Ansible controller system that can control the entire domain, with the exception of Windows workstations and the firewall. We should be able to run interactive commands against all these systems.

VM Information: 
* Ubuntu
* IP 172.16.1.60
* Hostname mgmt02-row
* Gateway 172.16.1.2
* DNS 172.16.1.12
* Host backrow.local
* Subnet Mask 255.255.255.0

***
## mgmt02 netplan Configuration 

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

***
## mgmt02 Privileged User and DNS Configuration 

```
useradd deployer
passwd deployer
usermod -aG adm deployer
usermod -aG sudo deployer
```

***DNS Configuration***: Add the forward and reverse lookup for mgmt02-row (172.16.1.60) on dc01-row (if redundancy is set, should automatically update to dc02-row). 

***
## mgmt02 Domain Joining 

```
sudo apt-get install realmd
realm discover backrow.local
```

Install all the required packets listed in this output. In my use case, run the following:
```
sudo apt-get update
sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
sudo realm join backrow.local
```

***
# Installing Ansible and OpenSSH

## Ansible on mgmt02-row

```
sudo apt install ansible sshpass python3-paramiko 
```

## Install OpenSSH on mgmt01, dc01, and dc02

Run the following via PowerShell on mgmt01, dc01, and dc02
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
* Remember, on dc01 and dc02, run `powershell` to open up a PowerShell prompt within the CMD page