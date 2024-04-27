Distributed File Sharing increases reliability, redundancy, and flexibility when it comes to sharing files across a network. We will be testing Windows OS DFS file services using two Server Core 2019 VMs managed by the existing mgmt01-row and joined to the existing backrow.local domain.

***
# Networking
Network adapter and snapshot reminder
* `sconfig` from command prompt, make updates manual

Two New Machines, Windows Server Core 2019:
* dfs01-row 172.16.1.80
* dfs02-row 172.16.1.81

Using `sconfig`, change the IP address, netmask (255.255.255.0), gateway (172.16.1.2), DNS server (172.16.1.12 and  	172.16.1.13), and hostname. Do not join to the domain until the hostnames are changed (backrow.local with domain admin row\Administrator).
* Joining the domain in this case should automatically add the corresponding forward and reverse lookup zones to the DNS server (accessible through mgmt01-row's server manager). Double check this.

Also a good idea to add a local administrator too each dfs server using `sconfig`
* `net user row-loc password /add` can be used from the CLI to create a new user with a password.
* Note that this poses a security risk since the password will be in plain text in the command history, so it is a good idea to change the password afterwards.

After testing connectivity and DNS name resolution, add both servers to the Server Manager in mgmt01-row: 
* Server Manager > All Servers > Manage > Add Servers

***
# File Server Role
Install the file server role on both dfs01-row and dfs02-row

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/156a284c-f7e3-4402-bcfb-aec0623ae018)

Now, using Server Manager on mgmt01-row, make sure you can enter computer management on dfs01-row to complete requirements for file sharing.

***
# Install DFS

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/9827a0a0-67ad-4e52-a04e-6a0de753c59c)
* Install DFS Management Tools feature as a Remote Server Admin tool for file services on MGMT01.

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/fc8b0983-4f6a-48fe-83d4-f520aebafd2e)
* Add the two server roles DFS Namespace and DFS Replication for file and storage services on MGMT01.

For the next steps in utilizing our DFS we'll need to install Group Policy Management Features. This can be done speratley or installed when installing our DFS Manager on MGMNT01.

<img width="353" alt="image" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/cf30928c-db2a-4739-acee-961a6a1b22c1">

Then we move back to our DFS boxes on Server Manager

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/63122d13-c9c9-462f-aae8-92096bef6a3c)
* Add DFS Replication server role to both DFS1 and DFS2.

Now, make sure you can open the DFS Management Console under file & storage services on MGMT01.

***

# Creating DFS Namespace & Folders

We need to establish a DFS Namespace on our `mgmnt01-row` box. This box will be our namespace server.

First we need to access our `DFS Management` from Server Manager. This should be accessible through the tools dropdown.

On the right hand side there should be some option one being `New Namespace`. Clicking this will start a Installation Wizard for a new namespace.

<img width="390" alt="image" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/b5131c75-7590-4b09-b971-5210ed9c8ac7">


We need to then name the DFS namespace and edit permissions to allow of users to read & write. Our options for this dfs share are going to be domain-based and our local path is the default one `C:\DFSRoots\dfshare`



Creating a new folder in our Namespace will open a pop-up


<img width="662" alt="image" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/4943a84c-7620-4840-b3a6-4384ce82c86a">



Adding our df01 and dfs02 to the DFS Namespace we just created. This will prompt a replication group. This is necessary for our file share.

<img width="492" alt="image" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/81f187e2-9f4e-43f2-899e-a2fae0eccf66">

Follow the rest of the installation wizard and when you reach the topology secection make sure its set to Full mesh

You should complete this installation with all green check marks.

***

# Group Policy: Home Directories and Roaming Profiles

To start this process we need to establish a computer OU. The group we want to establish will house our WKS01 and WKS02 machines. This is the OU we'll enact our Group Policies on.

1. To start we have to open up Active Directory Users and Computers
2. On the top bar click the new OU icon this will create a folder in your domain group.
3. Next we have to move our WKS machines into this new OU. 


Now we are going to create our Group Policy which will house our Home Folder Re-location and Roaming Profiles policy. Looking at the Group Policy Management this is what the folder structure should look like. Our `WKS Computer` OU can be seen in the the sidebar.

<img width="282" alt="image" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/93b5a3cb-9fc8-4722-a633-618857029547">

1. By right clicking our WKS OU and clicking the Create GPO option in the dropdown menu we can start creating the policy
2. We have to name it and after your prompted with the policy management editor

<img width="683" alt="image" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/2a534c4c-52fe-4751-9dba-32034d645fb6">



3. From this menu we can add our policies the path to add our set user home folder policy
   * The path to add and edit is Computer Configuration > Administrative Template > System > User Profile then click set user home folder.
   * The editing window for these policies will look like this:
<img width="683" alt="image" src="https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/a9ab1503-2bc5-4a82-a78d-fee177f5b17c">

4. Enable the policy then continue on to the directory field
5. Use the netshare directory
6. At the end of the directory address add `\%USERNAME%` it should look like this `\\dfs-domain\dfs\%USERNAME%`
   * This `%USERNAME%` acts as a variable for the user to be given there own folder. The user will change and this variable accounts for that.
7. Hitting Okay and Apply will add this to our policy. 

Our next policy will be Roaming Profiles this can be added simultaneously. This policy will create profiles in a remote space, this space being our network share. These will be user based profiles housing the computers directories on DFS remotely.

1. From the same menu we left off on go to the same path Computer Configuration > Administrative Template > System > User Profiles
2. This time find the policy that starts with Set roaming profiles and click edit
3. Enable policy and add our DFS netshare directory
5. Add your dfs path with the `%USERNAME%` variable at the end

Run the command `gpupdate /force` this will forceably update the policy on our OU groups. The population process will take some time at first.

***


# Group Policy Remote Desktop

1. Starting in Group Policy Management Editor, you need to locate our WKS OU
2. By right clicking our WKS OU and clicking the Create GPO option in the drop down menu we can start creating the Remote Desktop policy
2. We have to name it and after your prompted with the policy management editor
4. We need to find the policy which is located at Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections
5. This will open up a policy list and from this list we need to choose "Allow users to connect remotely by using Remote Desktop Services" then click edit
5. After hitting edit the popup will look the same as previous policies. Make sure its enabled
6. There are no other parameters for this policy so hit apply then okay.

Run the command `gpupdate /force` on wks01 and wks02, this will forceably update the policy on our OU groups. The WKS boxes should now be able to remote desktop each other exclusively. 

# Group Policy Corporate Wallpaper

This GPO requires an image that is in a location accessible for all users so that our wallpaper can taken without special permissions. Our .jpg lives on our DFS share. It has a network address rather than a local address. 

Open up the dfs share and put the .jpg into that folder and copy that network address to be used later in the GPO process.

For this GPO we need a file structure so that a wallpaper can be placed on MGMT01 , WKS01, and WKS02. This needs to be done so that our Remote Desktop policy doesn't carry over to MGMT01.


To do this we need to create a new OU.

1. Create a new OU that is titled Corporate Wallpaper
2. We need to move MGMT01 into this new OU
3. Then we need to move our previously created WKS OU into our Corporate Wallpaper OU
4. Exit Active Directory Users and Computers and open up Group Policy Management
5. Right click our Corporate Wallpaper OU in the side bar and select Create a GPO in this domain, and Link it here. Name it Corporate Wallpaper
6. Once created right click and select edit
7. The path our policy is located is User Configuration > Policies > Administrative Templates > Desktop > Desktop from the selection choose Desktop Wallpaper and click edit policy settings
8. In the pop up youll be prompted to enable and add a path to the image. Enable the policy and paste our network path to the wallpaper, press apply then OK

For this GPO we need to identify computers rather than users and the way this is done in Group Policy is by using Loopback processing. This policy allows us to specify that this GPO needs to be applied to computers. Adding this policy to the current one is the same basic process.

1. In our Group Policy Editor for Corporate Wallpaper we need to find the Loopback policy
2. This policy is found in Computer Configuration > Policies > Administrative Templates > System > Group Policy 
3. In the selection find the policy titiled Configure user Group Policy loopback processing mode
4. Click edit policy settings and the same pop up options box will appear
5. Just click Enable and make sure the mode is Replace 
6. Hit Apply then OK and exit

For the quickest implementation of the wallpapers the `gpupdate /force` command should be used and a restart of the workstations.
