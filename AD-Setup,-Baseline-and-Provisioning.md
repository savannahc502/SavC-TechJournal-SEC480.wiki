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

## Installing VMware Tools

After completing all Windows Updates in Audit Mode:
* In the ESXi host console, open the VM.

<img width="460" height="258" alt="image" src="https://github.com/user-attachments/assets/03949c62-71b2-4e6e-8bdf-6e51ad45f303" />

* Click the gear icon → Guest OS → Install VMware Tools.
* The ISO mounts automatically inside the VM.

<img width="395" height="350" alt="image" src="https://github.com/user-attachments/assets/afa2234f-738e-4d3e-aff4-209a50604fcc" />

* Run the installer inside Windows Server.
* Select Typical installation.
* Reboot when prompted.

## Sysprep Script

Download the script: 
```
wget https://tinyurl.com/480sysprep -OutFile C:\sysprep.ps1
```

DO NOT Run the script. Instead: 
* Run each line manually instead of executing the script all at once.
* Uncomment any commented lines before running.
* Ignore Write-Host lines.
* Power configuration lines at the end are not required.

Before running Sysprep, reboot the VM to clear any existing sysprep sessions:
```
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
```

If you see “sysprep tool is already running”, close the Sysprep window and try again. If it persists:
* Reboot the VM.
* Close the Sysprep dialog.
* Re-run the command.

# Preparing the VM for Snapshot
1. Shut down the VM.
1. Remove the ISO/CDROM from VM Settings → CD/DVD Drive.
1. Verify the VM has no MAC address assigned in ESXi.
   1. If it does:
   1. Remove the network adapter
   1. Re-add a new one
1. Change CDROM to Host Device (can remain connected).
1. Ensure the VM is powered off.
1. Take the Base Snapshot 

# Active Directory Deployment (SSH‑Only Configuration)

After creating the baseline snapshot:
1. Boot the VM.
1. Set the Administrator password.
1. Set the static IP according to the assignment sheet.
1. Access the server only via SSH from your Xubuntu management box.

## Network Configurations 

> [!WARNING]
> The Network Connections folder was completely gone. Solution: Add another Network Adapter with the 480-Internal



| Setting | Value |
| ------- | ----- |
| Segment | 480‑WAN |
| IP | 10.0.17.4/24 |
| Gateway | 10.0.17.2 (VyOS) |
| DNS | 10.0.17.2 initially |
| Hostname | dc1 |

Rename Computer: 
```
Rename-Computer -NewName "dc1" -Restart
```

## Active Directory Installation

```
ssh deployer@10.0.17.4
```

<img width="832" height="610" alt="image" src="https://github.com/user-attachments/assets/ce784a0e-0af4-44f6-9c52-e95d9e1dedbd" />


```
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName savannah.local -InstallDNS

New-ADUser -Name savannah-adm -AccountPassword $pw -enabled:$true -confirm:$false
Add-ADGroupMember -Identity "Domain Admins" -Members savannah-adm -confirm:$false
Add-ADGroupMember -Identity "Enterprise Admins" -Members savannah-adm -confirm:$false

Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ReplicationScope “Domain”

Add-DnsServerResourceRecordA -Name "480-FW-Savannah" -ZoneName "savannah.local" -AllowUpdateAny -IPv4Address "10.0.17.2" -CreatePtr
Add-DnsServerResourceRecordA -Name "vcenter.savannah.local" -ZoneName "savannah.local" -AllowUpdateAny -IPv4Address "10.0.17.3" -CreatePtr
Add-DnsServerResourceRecordA -Name "480-MGMT-Savannah" -ZoneName "savannah.local" -AllowUpdateAny -IPv4Address "10.0.17.100" -CreatePtr
Add-DnsServerResourceRecordA -Name "dc1" -ZoneName "savannah.local" -AllowUpdateAny -IPv4Address "10.0.17.4" -CreatePtr

Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerv4Scope 
Set-DhcpServerv4OptionValue -DnsDomain savannah.local -DnsServer 10.0.17.4
Set-DhcpServerv4OptionValue -Router 10.0.17.2
Add-DhcpServerInDC -DnsName "dc1.savannah.local"
```

<img width="431" height="133" alt="image" src="https://github.com/user-attachments/assets/880bb332-d91b-4861-bc1f-25b65ac0f0ed" />

# Video Demo

https://github.com/user-attachments/assets/323ae4ae-b724-4889-996a-9107ee08a4ca


