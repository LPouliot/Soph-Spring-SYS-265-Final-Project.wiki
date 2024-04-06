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