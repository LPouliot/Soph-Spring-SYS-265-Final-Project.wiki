# dc02-row Network Configuration
On server startup you're prompted with a the same password change for the main Administrator account. 
1. Use `sconfig` to  prompt a config of our server
2. For configuring hostname press 2 on the main `sconfig` page. This will prompt a name change, our secondary domain controller will be named dc02-row
3. For configuring Network setting press 8 at the `sconfig` page. You'll be brought to the network page
   - You have to pick a network adapter from the prompted list, there is only 1 to chose from
   - From there you can set the IP address and Default gateway by choosing option 1
     - Our IP is set to `172.16.1.13` and our Default Gateway is set to `172.16.1.2`
   - Choosing option 2 allows for you to set a preferred DNS. For this secondary box we will be using both DNS fields. The first DNS address will be our Primary Domain Controllers IP `172.16.1.12` and our second DNS address will be our gateway `172.16.1.2`
   - Exiting the Network config can be done by pressing 4
4. Back on the main page we can config our time zone to EST by pressing 9. This will bring up a gui to change the timezone.

# dc02-row Redundancy ADDS Configuration
Now with a configured dc02-row box we can add our ADDS Domain Tools and Create a redundant Active Directory.
1. Start by opeing powershell on `dc02-row` by typing `powershell` in to the CLI
2. These two commands were used in the Primary Domain Controller installation, the commands are `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`. These commands install all the ADDS Domain tools
3. Instead of creating a forest and domain name we need to promote the server to a domain controller in an existing domain
   - The command istelf is made up of multiple operations `Install-ADDSDomainController -InstallDns -Credential (Get-Credential <DomainName\Administrator>) -DomainName <DomainName> -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "<Administrator Password>" -Force)`
   - The fields with the DomainaName would be changed with backrow.local and the user being used for the credentials is the backrow\administrator
   - There is a field for password where it has to be typed out in plain text this field would benefit from an automated action. 
4. After this command has been run properly there will be a prompt and requires the user to type Y
5. This will prompt a restart and after dc02-row has rebooted it will have joined the domain and will be promoted.

# On mgmt01-row
We now need to add dc02-row to our Server Manager dashboard and change its management status.
1. Signed in using our row-adm domain user we can access Server Manager
2. In Server Manager you can right click All Servers and add a server this will open up another window where you can search for the dc02-row box and add it to our Server Manager
3. After dc02-diego has been added you have to right click the entry and then naviagte to Manage As, this will prompt you with a credential window and you have to sign in with backrow\administrator credentials. This will allow the for proper configuration within Server Manager


Additionally, [mgmnt01-row](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mmgmt01-Configuration) should now register two domain controllers on the Server Manager Active Directory Users and Computers.

[Source](https://learn.microsoft.com/en-us/answers/questions/59818/how-to-install-secondary-domain-controller-as-serv)