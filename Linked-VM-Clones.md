# Lab Overview 
For this milestone, I focused on getting PowerShell and PowerCLI up and running on xubuntu‑wan so I could start automating VM extraction and cloning. I used PowerCLI to pull clean base images from DC1, VyOS, and Ubuntu, then followed the linked‑clone workflow to spin up lightweight clones that boot on 480‑WAN and grab DHCP leases. 

# Lab Setup 

First few steps involve preparing the savannah.local environment for automatic deployment. On the xubuntu-wan VM (480-MGMT-Savannah): 

```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

Once ansible is installed, the configuration file for it needs to be edited to set host key checks to false. Add the following to the end of `/etc/ansible/ansible.cfg`:
```
[defaults]
host_key_checking = false
```

<img width="648" height="350" alt="image" src="https://github.com/user-attachments/assets/057c5550-681e-49c1-88c2-74748fd459d0" />

Then, I had to install PowerShell and PowerCLI Libraries: 
```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

Some extras: 
```
sudo apt install remmina onboard
sudo snap install code --classic
```

## Test Connectivity to ESXI 

Before moving to the next step, make sure that the VM can connect to ESXI: 
```
pwsh
Connect-VIServer -Server vcenter.savannah.local
Get-VM
```

<img width="592" height="413" alt="image" src="https://github.com/user-attachments/assets/cf4a674f-cbcb-4df9-910a-56e00764cb3b" />

# Cloning VMs

First, I need to setup some logical organization in VSphere to prep for cloning VMs. 
* Right-click the data center > New Folder > New VM and Template Folder
  * Use this method to create the following folders, putting the already exitisting ones in PROD (short for production): 
    * BASE VMs
    * LINKED VMs
    * PROD

<img width="339" height="250" alt="image" src="https://github.com/user-attachments/assets/16fb803b-82d7-43e6-9e65-fda6b40e1509" />

# Scripting for Clone Creation 

A `full clone` is a completely independent copy of a VM. It has its own files, its own disk, and no ties back to the original. A `linked clone` is lightweight and fast because it shares the base VM’s disk and only stores changes, but it depends on that base snapshot to function (so that base snapshot cannot be deleted).

This script can below can be used to create either. It is stored [here](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/VMClones.ps1). 

> [!WARNING]
> If the `get-vm` command fails in the script, connect to the server again with `Connect-VIServer -Server vcenter.savannah.local`

# Script Testing 

To run the script for the first time: 
```
wget https://raw.githubusercontent.com/savannahc502/SavC-TechJournal-SEC480/refs/heads/main/VMClones.ps1
chmod +x VMClones.ps1
```

To run the script:
```
pwsh
Connect-VIServer -Server vcenter.savannah.local
./VMClones.ps1 
```

> [!NOTE]
> When run, the script gives the Network Adapter "VM Network" by default. If changed to "480-interal," upon booting the VM it will grab an IP from the savannah.local DHCP. 

Here is a screenshot of the Firewall VM being cloned as a Full VM clone: 

<img width="786" height="725" alt="image" src="https://github.com/user-attachments/assets/5774dc03-980d-4374-a8af-2798b5b603a2" />

