# dc01-row Netwroking Configuration

On server startup you're prompted with a password change for the main Administrator account
1. Use `sconfig` to  prompt a config our server
2. For configuring hostname press 2 on the main `sconfig` page. This will prompt a name change, our box is named dc01-row
3. For configuring Network setting press 8 at the `sconfig` page. You'll be brought to the network page
   - You have to pick a network adapter from the prompted list, there is only 1 to chose from
   - From there you can set the IP address and Default gateway by choosing option 1
     - Our IP is set to `172.16.1.12` and our Default Gateway is set to `172.16.1.2`
   - Choosing option 2 allows for you to set a preferred DNS. Our DNS is configured `172.16.1.2`
   - Exiting the Network config can be done by pressing 4
4. Back on the main page we can config our time zone to EST by pressing 9. This will bring up a gui to change the timezone.

# dc01-row AD+DS and Domain Configurations

In dc01-row making sure we can ping properly we can now set up or AD+DS and Domain.
1. Envoke Powershel by typing `powershell` into the CLI
2. Our first install command is `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` this command will install our AD+DS services and our managment tool that will be used on our mgmnt-row machines.
3. To create our domain backrow we use `Install-ADDSForest -DomainName backrow.local` 
4. Follow prompts for a restart of `dc01-row`.

***

After completing these steps, continue from [this point](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mmgmt01-Configuration#domain-joining) in the mgmt01-row documentation.

Additionally, [wks01-row](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-01-configurations) and [wks02](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Firewall-Configuration-Documenation#workstation-02-configurations) should be configured and can now join the domain.  