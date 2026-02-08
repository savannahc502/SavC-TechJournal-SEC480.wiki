# Milestone Overview

This milestone focuses on creating a fully updated, sysprepped Windows Server 2019 baseline image and then using it as the foundation for deploying a new Domain Controller. All Active Directory, DNS, DHCP, and system configuration tasks are performed remotely through PowerShell/SSH, forming the core infrastructure for the environment while requiring complete documentation of every command used.

# Create the Windows Server VM

Installed the ISO, making sure to thin-provision and initially set the VM Network Adapter to the VM Network so it could reach the internet for updates via DHCP.

<p align="center">
  <img width="497" height="380" alt="image" src="https://github.com/user-attachments/assets/a5e17a00-aa62-495a-be17-0d0611c8bfb6" />
</p>
<p align="center">
  1. OS Settings for the VM
</p>


<p align="center">
  <img width="696" height="273" alt="image" src="https://github.com/user-attachments/assets/574cde7d-da2e-4658-a05a-0c4f99c7f1d5" />
</p>
<p align="center">
  2. Storage Selections
</p>


<p align="center">
  <img width="698" height="456" alt="image" src="https://github.com/user-attachments/assets/f9978566-944f-4e17-9ca4-ab0175f44722" />
</p>
<p align="center">
  3. Hardware Settings
</p>


# Windows Installation

<img width="785" height="393" alt="image" src="https://github.com/user-attachments/assets/7ee3cf08-0a21-4c59-b704-60e3bb42935d" />

> [!CAUTION]
> Upon turning the VM on, I kept having boot issues. Eventually, I added an extra CD/DVD Drive with the ISO, which worked. I am not sure why the first drive was refusing to be read properly. 


<p align="center">
  <img width="650" height="344" alt="image" src="https://github.com/user-attachments/assets/260cb646-890d-4eca-952d-60701061b14b" />
</p>
<p align="center">
  Installation Selection is "Desktop Experience"
</p>

> [!NOTE]  
> Selections such as "Install custom" and "Allocated disk space" are chosen

# Sysprepping Windows 

<img width="680" height="247" alt="image" src="https://github.com/user-attachments/assets/39a14669-5047-486c-9849-6b86ffd39c04" />

Once the installation is complete, the administrator password setting page appears. Instead of setting a password, use CTRL+SHIFT+F3 to enter audit mode. 

<p align="center">
  <img width="389" height="301" alt="image" src="https://github.com/user-attachments/assets/1cd55cec-0f01-4021-b3aa-72f3023a5d1e" />
</p>
<p align="center">
  You can close the sysprep dialogue popup
</p>

## SConfig

Open Powershell, enter ‘sconfig’
* Select 5: Change to manual windows updates
* Select 9: Change timezone to Eastern
* Select 6: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)
  * This is going to take multiple reboots, continue rebooting, searching for more updates and installing until no more updates are found!

<p align="center">
  <img width="689" height="241" alt="image" src="https://github.com/user-attachments/assets/1e2d43db-9192-4547-9569-066105bfb188" />
</p>
<p align="center">
  Updates page
</p>

