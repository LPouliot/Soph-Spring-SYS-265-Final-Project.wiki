# Milestone 03 Final Traceability Requirements

## Expectations
* Incorporating the following [GitHub features](https://github.com/features#features-project-management): [Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis), [Issues](https://docs.github.com/en/issues), [Labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels), [Milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones) and [Boards](https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/customizing-the-board-layout)
* Docker service is deployed
* DFS based profiles
* Ansible Services
* Ansible Users
* Group Policy completed
* Final Documentation Complete


***
# Final Milestone 03 Submission Video

Final submission videos are split up into several parts for this section due to GitHub video size limitations

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/fcf95cea-8e6c-43af-9334-bf78388339e9

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/d5052e5f-74ad-47d5-a292-baa47eceb625


https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/25983e1d-242d-49c6-b1f7-3c50d339a7a6


https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/c7522b84-55ea-441d-82f5-54e78282a926


https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/ea30152d-05ab-41bc-b08a-1d40f98ed4b0



***
# RVTM 3.2 and 11.1
[MGMT2](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mgmt02-Configuration) will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. Here I demonstrate Ansible control over dfs01-row, dfs02-row, and docker01-row. 

This RVTM also satisfies RVTM 11, which is using Ansible to install and `apt` package. 

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/af3493b9-31b3-44d3-896b-fc3a0dfb3289

# RVTM 5.4
All Windows machines and one Linux VM must be joined to the backrow.local domain. This video shows the df01-row and dfs02-row outputs for the `ipconfig` command, and shows the active directory listing of all of the needed machines. 

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/dc595412-dd78-4622-8f03-d2f1ef7659a5

# RVTM 6.1
The Linux security group that's configured will be able to sudo in a domain joined linux system. This video shows the AD group configuration and the code added to the sudoers file on the domain joined system. 

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/1643f804-0b06-469e-a081-4e50ae40a7d9


# RVTM 7.1 


[Docker and Docker Compose](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Docker-Configuration) have been configured and installed in the Docker01-row VM. This video also displays the installation of a website backed with PHP, Docker Compose, Nginx, and MariaDB.

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113251856/9aa20154-7dcb-49cf-9cf2-60bc87056d02

# RVTM 8.1
The policy being demonstrated shows the remote desktop capabilities of the `WKS01` + `WKS02` and how that policy is configured in `MGMT01`. This is done through Group Policy Management

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/08a55f5b-cc71-4ec5-bdf3-9c55a7bf65e6


# RVTM 9.1
This video demonstrated the location for the wallpaper file and the policy that allows us to load a new wallpaper for WKS01 + WKS02 + MGMT01. This also shows the file structure so these policies don't conflict with previously made ones.

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/7f9d4103-4338-4143-8457-be22a67c30cb


# RVTM 10.1
DFS based profiles are shown along with their new directory in the our network share. The combined policies allow for profile roaming and directory relocation. The OU that houses our WKS01 + WKS02 computers is also discussed.

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/112894794/7942fd59-72e8-4b8c-8708-a52316085f6d


# RVTM 13.1
Use Ansible to [add a new Linux local user](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mgmt02-Configuration#use-ansible-to-add-a-new-linux-local-user) that can be an SSH user or one with a password.

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/c9974894-3348-42c8-99d2-3b01eee5a2d8

# RVTM 14.1
Use Ansible to [add a new Windows domain user](https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/wiki/Mgmt02-Configuration#use-ansible-to-add-a-new-windows-domain-user).

https://github.com/LPouliot/Soph-Spring-SYS-265-Final-Project/assets/113316987/3acc1b25-9c37-4e7d-8426-d8f6b495b1da


