Distributed File Sharing increases reliability, redundancy, and flexibility when it comes to sharing files across a network. We will be testing Windows OS DFS file services using two Server Core 2019 VMs managed by the existing mgmt01-row and joined to the existing backrow.local domain.

***
Network adapter and snapshot reminder
* `sconfig` from command prompt, make updates manual

Two New Machines, Windows Server Core 2019:
* dfs01-row 172.16.1.80
* dfs02-row 172.16.1.81

Using `sconfig`, change the IP address, netmask (255.255.255.0), gateway (172.16.1.2), DNS server (172.16.1.12 and  	172.16.1.13), and hostname. Do not join to the domain until the hostnames are changed (backrow.local with domain admin row\Administrator).
* Joining the domain in this case should automatically add the corresponding forward and reverse lookup zones to the DNS server (accessible through mgmt01-row's server manager). Double check this.

Also a good idea to add a local administrator too each dfs server using `sconfig`
* n`et user row-loc password /add` can be used from the CLI to create a new user with a password.
* Note that this poses a security risk since the password will be in plain text in the command history, so it is a good idea to change the password afterwards.

After testing connectivity and DNS name resolution, add both servers to the Server Manager in mgmt01-row: 
* Server Manager > All Servers > Manage > Add Servers
