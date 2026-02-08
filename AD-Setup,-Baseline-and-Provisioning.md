# Milestone Overview

This milestone focuses on creating a fully updated, sysprepped Windows Server 2019 baseline image and then using it as the foundation for deploying a new Domain Controller. All Active Directory, DNS, DHCP, and system configuration tasks are performed remotely through PowerShell/SSH, forming the core infrastructure for the environment while requiring complete documentation of every command used.

# Create the Windows Server VM

Installed the ISO, making sure to thin-provision and initially set the VM Network Adapter to the VM Network so it could reach the internet for updates via DHCP.


<img width="497" height="380" alt="image" src="https://github.com/user-attachments/assets/a5e17a00-aa62-495a-be17-0d0611c8bfb6" />
