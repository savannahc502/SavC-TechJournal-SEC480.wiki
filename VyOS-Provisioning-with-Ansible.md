# Note on ESXi Host Trial License

If the trial license for the host trial has expired, use the instructions [here](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/wiki/Extending-ESXi-Host-Trial-License) to reset the expiration date. 

# Lab Introduction 

This lab uses Ansible to provision a new VyOS firewall for the blue network. This milestone focuses on generating a full configuration from a Jinja2 template, applying it through an Ansible playbook, and validating the results before and after deployment. 

# Hard Drive Failure

Soooo... how did we get here? Well, sometimes hardware just does not like to work, unfortunately. At this point in the semester my hard drive decided to fail on my ESXI host. Working alongside my professor, he came up with a plan -- get adopted by my friend and classmate @lpouliot and work in her environment. This will require some work-arounds and unique setups, but we will get through this together. 

# 480-MGMT-Sav and Purple Network 

In order to complete the lab in Lily's environment, I need my own management box named 480-MGMT-Sav and create a "purple" network similar to the blue network. 

We used her [utils module](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/Modules/480-Utils/480-Utils.psm1) to create a clone of her already existing management VM to issue the new one. 

<img width="1689" height="614" alt="image" src="https://github.com/user-attachments/assets/009bfa83-9075-4a4b-9523-4324e7899928" />

* The clone needed to have the adapter changed to 480-internal 
* IP Address automatically assigned to 192.168.3.53

We then used Lily's mangement box and module to create a new virtual switch and port group for `purplex`. 

<img width="1635" height="498" alt="image(4)" src="https://github.com/user-attachments/assets/09bc0a84-354e-4b7f-ad78-fca3e9793cc2" />

<img width="1365" height="429" alt="image(5)" src="https://github.com/user-attachments/assets/bd7b575a-d116-470c-8f19-6fc48a1dc69d" />

We then used the module to deploy a `linked` clone of the base firewall VM and set the second network adapter to the `purplex-port`. 

<img width="1713" height="672" alt="image" src="https://github.com/user-attachments/assets/8688d8db-0b43-4027-a93d-c78f668f5dc8" />

***

Next, I manually changed the new 480-MGMT-Sav ubuntu box to have the hostname `480-MGMT-Sav` and manually set the IP Address to `10.0.17.101`. A matching DNS forward/reverse lookup was created for it too. 

<img width="1576" height="497" alt="image" src="https://github.com/user-attachments/assets/5c2045b1-22b2-4682-ab13-98777c4c8fb8" />

# Dependencies

I then started to prep the management box for ansible and vscode: 

```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

Once ansible is installed, the configuration file for it needs to be edited to set host key checks to false. Add the following to the end of /etc/ansible/ansible.cfg:
```
[defaults]
host_key_checking = false
```

Some more dependencies for PowerCLI: 
```
sudo apt install remmina onboard
sudo snap install code --classic
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

# Test Connectivity to VCenter

```
pwsh
Connect-VIServer -Server vcenter.lily.local
Get-VM
```

<img width="576" height="644" alt="image" src="https://github.com/user-attachments/assets/945e09ee-319d-462a-9e20-815c5ee43112" />

# Installing Git and VSCode

```
sudo apt install git 
git config --global user.name "savannahc502" 
git config --global user.email "savannah.ciak@mymail.champlain.edu"
cd ~
git clone "https://github.com/savannahc502/SavC-TechJournal-SEC480.git"
ssh-keygen -t ed25519 -C "savannah.ciak@mymail.champlain.edu"
cat ~/.ssh/id_ed25519.pub
```

In GitHub: Click on the profile > Settings > SSH and GPG Keys > New SSH key > Paste output of previous cat command > Select Add SSH Key

```
cd SavC-TechJournal-SEC480
git remote set-url origin git@github.com:savannahc502/SavC-TechJournal-SEC480.git
git add .
git commit -m "test"
git push
```
Exit PowerShell and remain in the Tech Journal Directory. Run code to open VSCode and select the Tech Journal directory. 

# VyOS Provisioning with Ansible

Now, it's time to complete the lab as intended. First, take a snapshot of `purplex-fw` and `480-MGMT-Sav` marked as something like `pre-ansible.`

Then, copy the configuration file from the previous firewall (in this case I used Lily's from [here](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/ansible/inventories/files/vyos/config.boot.j2)) and save it to it's own folder under Ansible. This file was originally copied from the demo video for the lab. 

Since the new [config.boot.j2](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/vyos/config.boot.j2) file uses curly brackets as variable placeholders, we need to create a text file that holds the specific configuration settings we want to deploy onto `purplex-fw`. This file is [fw-purple1-vars.txt](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/vyos/fw-purple1-vars.txt).

***
In order to complete that file, we need to first log into the purplex-fw and assign it a temporary IP address. This is because we cannot run Ansible against a VM without IP connection! 

<img width="793" height="551" alt="image" src="https://github.com/user-attachments/assets/bd946e80-f2c2-4578-9530-7f5e4262b9f6" />

Test the connection between the `purplex-fw` and the `480-MGMT-Sav`: 

<img width="624" height="308" alt="image" src="https://github.com/user-attachments/assets/87f8516e-8508-4735-ab24-c01db52d6126" />

*** 

Time to make the ansible script, found at [vyos-config.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/vyos/vyos-config.yml). 

Now we can iteratively test the script and edit as needed. To run it, in VSCode open up a terminal in the github directory and use the `pwsh` command to enter PS CLI. 
- First run: I had to fix where I was pointing the script to look for the config.boot.j2 file. 
- Second run: The "Commit Configuration" task failed. I tried adding a "Enter configuration mode" task 
- Third run: The "Enter configuration" task worked but commit failed again. Tried commenting out the enter, commit, and save configuration tasks.

Fourth run output: 
<img width="962" height="537" alt="image" src="https://github.com/user-attachments/assets/75e00c5f-4b6b-47a3-ad9f-5ad597b8d9af" />

# Demo Video

https://github.com/user-attachments/assets/665d19ff-b504-40c7-ba1a-bbc074d051e4

