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

Change the default password of champuser (or your default user). Then, configure the [/etc/netplan/00-installer-config.yaml](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/00-installer-config.yaml) file to set the IP address, gateway, search domain. and DNS server. 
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

Run the following via PowerShell on dc01 and dc02 (Windows Servers w/out GUI)
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
* Remember, on dc01 and dc02, run `powershell` to open up a PowerShell prompt within the CMD page

mgmt01-row will throw an error if you try to run these commands. Instead, try these steps: 

> Through my troubleshooting and research, I realized that the method of installing OpenSSH Server provided in the lab (PowerShell's Add-WindowsCapability cmdlet) was outdated and errors on occasion. Not much documentation is available on this issue. 
> > Microsoft has also released a newer method to replace the PowerShell Add-WindowsCapability cmdlet --> .msi Windows Installer installation files. 

After consulting other students in SYS-265, they recommended utilizing this [website](https://www.saotn.org/install-openssh-in-windows-server/#google_vignette) that I found in my research and using an OpenSSH for Windows release from the official PowerShell GitHub page. 
1. Download the latest release from https://github.com/PowerShell/Win32-OpenSSH/releases 
2. `Unblock-File .\Downloads\OpenSSH-Win64.zip`
   - Might have to do this from non-administrator PowerShell 
3. `Expand-Archive .\Downloads\OpenSSH-Win64.zip -DestinationPath .`
4. `Copy-Item -Recurse .\OpenSSH-Win64\ 'C:\'`
5. `&icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX`
6. Run the install-sshd.ps1 from the folder: 

![image](https://github.com/savannahc502/SavC-TechJournal-SYS265/assets/113316987/c6c9f077-dd8e-42bf-9a79-af1c49663165)
* https://lazyadmin.nl/powershell/run-a-powershell-script/


7. Set the startup to automatic
  - `&sc.exe config sshd start= auto`
  - `&sc.exe config ssh-agent start= auto`
8. Start the OpenSSH Authentication Agent and SSH Server services
   - `&sc.exe start sshd`
   - `&sc.exe start ssh-agent`
9. Open port 22/tcp on the firewall or create custom rule 
10. Set PowerShell to the default Shell: 
```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

***
## PasswordLess Login on Linux Machines 
For this part, I will be testing on mgmt02-row (Ansible Controller) and util01 

Create a "deployer" user on each Linux box with the same password. 
```
adduser deployer
passwd deployer
usermod -aG adm deployer
usermod -aG sudo deployer
```
* May have to run `usermod -aG wheel deployer` depending on CentOS7 vs. Ubuntu
* Check that the deployer account on each Linux box you want to add to your ansible environment has this account with the same password that can elevate to root

Create the file [/etc/sudoers.d/sys265](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/sys265) and add the line `deployer ALL=(ALL) NOPASSWD: ALL`

***
As the deployer user on mgmt02-row (the Ansible controller), create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on target Linux machines 

```
ssh-keygen
ssh-copy-id -i ~/.ssh/id_rsa.pub username@hostname
eval $(ssh-agent)
ssh-add -t 14400
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/059f4b01-59f4-4778-9dc6-9f50aa91117c)
* Test passowrdless ssh from mgmt02-row as deployer to util01-row

***
## First Ansible Run 
Check for proper Ansible connectivity and start the Ansible directory on the controller: 

As deployer on mgmt02-row: 
```
cd ~
mkdir -p ansible/roles
cd ansible/
echo util01-row >> inventory.txt
cat inventory.txt
ansible all -m ping -i inventory.txt
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/d1c8d60e-1e1e-49b6-b5b7-018ce2d180df)

***
## Testing Ansible Connection
Add the following file to the directory that the ansible commands are being run from the ansible controller (mgmt02-row): [ansible.cfg](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/ansible.cfg)

Edit the [inventory file](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/inventory.txt) to include windows and linux machines. 

For Windows Ping: 
```
ansible windows -i inventory.txt -m win_ping -u row-adm@backrow.local --ask-pass
```

For Linux Ping (with passwordless ssh configured): 
```
ansible linux -m ping -i inventory.txt
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/3b86eea3-78c3-455c-b36b-b1824b8a8cca)


***
## Passwordless Ansible for dhcp01 and dhcp02

This step was done a few days later as I waited for group members to finish up on [dhcp01-row](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/DHCP01-Configuration-&-Redundacy-Set%E2%80%90Up) and [dhcp02-row](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/DHCP02-Configuration-&-Redundacy-Set%E2%80%90Up) configurations. 

First, create the same deployer account for both boxes (these are CentOS7 VMs): 
```
adduser deployer
passwd deployer
usermod -aG adm deployer
usermod -aG wheel deployer
```

On each dhcp machine, copy mgmt02's public key (run these commands from mgmt02):
```
ssh-copy-id -i ~/.ssh/id_rsa.pub username@hostname
eval $(ssh-agent)
ssh-add -t 14400
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/a8c5e046-7907-4240-b9bf-5bc3b9510e49)
* Test passowrdless ssh from mgmt02-row as deployer to dhcp01-row and dhcp02-row

Edit the [inventory file](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/inventory.txt) to include dhcp01-row and dhcp02-row

***
## Final Ansible Connectivity Test for Milestone02

Final test to make sure that util01-row, dc01-row, dc02-row, dhcp01-row, and dhcp02-row can all connect to the ansible controller at mgmt02-row. 

For Windows Ping: 
```
ansible windows -i inventory.txt -m win_ping -u row-adm@backrow.local --ask-pass
```

For Linux Ping (with passwordless ssh configured): 
```
ansible linux -m ping -i inventory.txt
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/2f9b3c95-56c5-4305-b412-0f3d8403dd80)

***
## Util Application Deployment

Installing GitLab on util01-row using Ansible Galaxy playbook by juliovp01
* https://github.com/juliovp01/gitlab-centos
* https://galaxy.ansible.com/ui/standalone/roles/juliovp01/gitlab-centos/install/

Installation Command: `ansible-galaxy role install juliovp01.gitlab-centos`
* Install extra memory on util01-row!!!!

`ansible-playbook -i inventory.txt gitlab.yml` was the command I ran after installing the ansible galaxy playbook. The yaml file I created to control this role installation can be found [here](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/gitlab.yml) on our github. 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/bca077bc-7438-41af-96a0-beb469011366)
* Accessible via http://172.16.1.15
* On util01-row, use the `sudo gitlab-rake "gitlab:password:reset"` command to reset the root password


***
# Use Ansible to Add a New Windows Domain User
Ansible has a module to manage Windows domain users called [community.windows.win_domain_user](https://docs.ansible.com/ansible/latest/collections/community/windows/win_domain_user_module.html), which is a part of the larger [community.windows collective](https://galaxy.ansible.com/ui/repo/published/community/windows/?extIdCarryOver=true&sc_cid=701f2000001OH7YAAW) that publishes community plugins supported by Ansible community to help the management of Windows hosts. 

However, this module is depreciated as of 3.0.0 and the Ansible documentation recommends the [microsoft.ad.user module](https://docs.ansible.com/ansible/latest/collections/microsoft/ad/user_module.html#ansible-collections-microsoft-ad-user-module) instead for active directory management. 

We create a [windows_new_user.yaml](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/windows_new_user.yaml) playbook using the microsoft.ad.user module and tested it against dc01-row using the mgmt02-row Ansible controller. 
* In our case, we had to install the microsoft.ad module. I made an [install_microsoftad.yaml](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/install_microsoftad.yaml) script for this. 
* `ansible-playbook -i inventory.txt windows_new_user.yaml -u row-adm@backrow.local --ask-pass`
* Make sure the spceified OU exists before running the playbook 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/be49db6b-64ec-41d2-93f8-13978b007718)

## Ansible Vault 

For production scripts, it is best practice to encrypt sensitive values like domain usernames and passwords. This can be done using Ansible Vault. One would create a vault file (vault.yml for example) and store the encrypted password there, like such: 
```
domain_password: "your_password"
```

Then, use the `ansible-vault` command to encrypt the file. This command will prompt for an encryption password you will have to remember:
```
ansible-vault encrypt vault.yml
```

***
# Use Ansible to Add a New Linux Local User

The ansible script I wrote that adds a new local user to a Linux host can be found on our GitHub at [linux_new_localuser.yaml](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/linux_new_localuser.yaml)

This script will deploy a new user, then check that the user was made while adding a home directory. After installing the script with `wget`: 
```
eval $(ssh-agent)
ssh-add -t 14400
ansible-playbook -i inventory.txt linux_new_localuser.yaml
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/329b4ee5-63d8-4e11-a232-ea827b71d725)

***
# Final Ansible Connectivity Test for Milestone03

Final boxes that need to be managed by mgmt02-row as an Ansible controller are dfs01-row, df02-row, and docker01-row. 

## Install OpenSSH on dfs01 and dfs02

Run the following via PowerShell on dfs01 and dfs02 (Windows Servers w/out GUI)
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
* Remember, run `powershell` to open up a PowerShell prompt within the CMD page

Open port 22/tcp on the firewall:
```
New-NetFirewallRule -DisplayName "Allow SSH" -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow
```

## PasswordLess Login on docker01-row 
Create a "deployer" user on each Linux box with the same password. 
```
adduser deployer
passwd deployer
usermod -aG adm deployer
usermod -aG sudo deployer
```
* May have to run `usermod -aG wheel deployer` depending on CentOS7 vs. Ubuntu
* Check that the deployer account on each Linux box you want to add to your ansible environment has this account with the same password that can elevate to root

Create the file [/etc/sudoers.d/sys265](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/sys265) and add the line `deployer ALL=(ALL) NOPASSWD: ALL`

Add the key for mgmt02-row to docker01 by running these on mgmt02-row:
```
ssh-copy-id -i ~/.ssh/id_rsa.pub username@hostname
eval $(ssh-agent)
ssh-add -t 14400
```

Edit the [inventory file](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/blob/main/mgmt02-row/inventory.txt) to include new windows and linux machines. 

## Testing Connection

For Windows Ping: 
```
ansible windows -i inventory.txt -m win_ping -u row-adm@backrow.local --ask-pass
```

For Linux Ping (with passwordless ssh configured): 
```
ansible linux -m ping -i inventory.txt
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/e5a44d28-b151-436c-a40a-d7ca934a2c22)


![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/94c3a7e4-dac5-4c39-a398-f7cd1cf35ead)

