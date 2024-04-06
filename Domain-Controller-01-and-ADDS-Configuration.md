# dc01-row configuration

On server startup you're prompted with a password change for the main Administrator account
1. You have to evoke Powershell in the CLI. This will prompt a powershell terminal
2. Use `sconfig` to  prompt a config our server
3. For configuring hostname press 2 on the main `sconfig` page. This will prompt a name change
4. For configuring Network setting press 8 at the `sconfig` page. You'll be brought to the network page
   - You have to pick a network adapter from the prompted list, there is only 1 to chose from
   - From there you can set the IP address and Default gaeway by chosing option 1
     - sdfsfsdf
   - Choosing option 2 allows for you to set a perferred DNS. Our DNS is configured `172.16.1.2`

3. We config our time zone to EST and our hostname is changed to dc01-row.
4. 