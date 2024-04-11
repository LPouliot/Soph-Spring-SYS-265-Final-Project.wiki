# dhcp01 Network Configuration
 Upon creating our new user row we can assign this box with a hostname and configure our network settings.

1. The choice used for this network config is a tool called `nmtui`, this graphical configuration can be triggered by typing the command of the same name `nmtui`
2. Once executed you can choose between 3 choices to change the hostname you can navigate to Set system hostname, once there you can fill in the field provided with the new hostname. In our case it is `dhcp01-row`
3. Once executed you're prompted with three choices the first being Edit a Connection, once chosen click the first network that's displayed on the list
4. You've now reached the Edit Connection page, the fields will be filled in accordingly
   - IPv4 Configuration will be changed to Manual
   - Addresses will be configured to `172.16.1.10/24`
   - The Gateway field will be changed to `172.16.1.2`
   - DNS servers will be configured to `172.16.1.12`
   - This box will be domain joined so the search domain field can be changed to `backrow.local`

# dchp01 Redundancy Configuration