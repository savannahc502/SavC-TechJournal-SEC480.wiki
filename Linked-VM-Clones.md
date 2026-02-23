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