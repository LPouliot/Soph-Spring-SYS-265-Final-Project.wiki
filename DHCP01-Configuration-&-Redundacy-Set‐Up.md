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

Our goal is to create a redudnant dhcp that coperates with box dhcp01-row and dhcp02-row. This is reffered to as a failover configuration. The failover takes place when one box goes down, the IP's and leases will be picked up by the other box.

To start this configuration we'll need to install and initialize our DHCP services.

1. Utilizing our package manager `yum` we can install dhcp, `sudo yum install dhcp`
2. I would recommend elevating privileges for these next steps `sudo -i`, We need to enable dhcp service on startup and reboot this command is `systemctl enable dhcpd`
3. The commands for configuring our firewall for dhcp utilize `firewall-cmd`
   - To add dhcp as a service to our firewall we use the command `firewall-cmd --add-service=dhcp --permanent`, the --permanent flag is important for keeping this service on our firewall
   - Then we envoke the `firewall-cmd --reload` command to see the changes.
   - To streamline our setup we can add out ports used in our dhcp configs in this step, the command for adding these ports is `firewall-cmd --add-port=847/tcp --permanent --zone=public`
     - this command will be repeated with the 647 port number, this corresponds with the communication ports in our configs
 
Now to configure our DHCP config file. We need to establish a failover peer and a pool that will house our IP ranges. 

This config file is located at /etc/dhcp/dhcpd.conf 

```
failover peer “failover-dhcp” {
  primary;
  address 172.16.1.10:;
  port 847;
  peer address 172.16.1.11;
  peer port 647;
  max-response-delay 180;
  mclt 1800;
  split 128;
  load balance max seconds 3;
}
```

This first part of our primary config states the IP addresses of our box and which ports it'll be communicating with. It also defines the split which refers to the split between the primary and secondary for the purposes of load balancing.

The mclt is the length of time for which a lease may be renewed by either failover peer without contacting the other.

The load balance max seconds allows the user to specify in seconds the cutoff where load balance is disabled.

This config section above is **specific to our primary dhcp01 box**. This next part of our config is gonna be the **same for both boxes**. It's gonna specify the fields we'd normally set in a dhcp config.

```
subnet 172.16.1.0 netmask 255.255.255.0 {
        option routers 172.16.1.2;
        option subnet-mask 255.255.255.0;
        option domain-search "backrow.local";
        option domain-name-servers 172.16.1.12, 172.16.1.13;
        max-lease-time 12600;
        default-lease-time 3600;
        pool {
              failover peer "failover-dhcp":
              range 172.16.1.100 172.16.1.150;
        }
}
```

This section in the config defines the basic parameters of our DHCP service.

1. Our subnet is assigned here and our subnet mask is set to /24
2. Our domain search is set with `backrow.local`
3. Our DNS servers are also defined here in this config
4. The lease time settings are set here as well with `max-lease-time 12600` and `default-lease-time 3600`
5. A pool section has to be defined to first trigger our failover process then identify the operating pool of IP addresses.

After this is done you must use our `systemctl` commands to restart the dhcp and the failover should work properly with your configured `dhcp02` box.

Resources:

https://linux.die.net/man/5/dhcpd.conf

https://kb.isc.org/docs/aa-00502

https://www.lisenet.com/2018/configure-dhcp-failover-with-dynamic-dns-on-centos-7/