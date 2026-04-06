# Note on Collaboration
Following the mayhem of [Milestone 6](https://github.com/savannahc502/SavC-TechJournal-SEC480/wiki/VyOS-Provisioning-with-Ansible) where my hard drive failed for no apparent good reason, I worked with [Lily Pouliot](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/wiki/Lab%E2%80%9009) to complete this Milestone. This means we wrote the scripts together, deployed VMs on the BlueX network, and recorded the proof video together. 

While we could do a second run of the deployment on the purple network, we wanted to make sure to conserve enough memory space on the ESXi host for the rest of the semester's milestones. To compensate the fact that we are working together, we will be completing an extra component for [Milestone 8](https://github.com/savannahc502/SavC-TechJournal-SEC480/wiki/SIEM-Deployment) later. 

# Lab Introduction
In Milestone 7, we focused on deploying and configuring five Linux servers on the BlueX network. This included setting up three Rocky Linux machines and two Ubuntu machines on a DHCP‑enabled LAN, adjusting network settings on fw‑blue1, and using Ansible to automate both provisioning and post‑provisioning tasks. The work covered everything from creating a Rocky base VM, configuring DHCP and routing, and cloning new Rocky hosts, to applying static IPs, hostnames, SSH keys, and sudo rules through Ansible. By the end of this milestone, all five Linux servers were deployed, configured, and fully integrated into the BlueX environment.

# Base Rocky VM

First, we needed to create a Rocky 9.1 Base VM. 
* Download the [Rocky Linux Minimal ISO](https://rockylinux.org/download) (make sure to choose the minimal option).
* When creating the VM in ESXi, ensure the disk is thin provisioned.
* The steps for creating a VM follow the same process outlined in [Milestone 1](https://github.com/savannahc502/SavC-TechJournal-SEC480/wiki/Firewall-VyOS-and-Ubuntu-VM-Setup).
* Upload the Rocky Linux ISO to the DataStorage folder before starting the VM creation.

VM Specs
* Guest OS: Linux – Rocky Linux (64‑bit)
* Datastore: Datastore 2
* CPU: 2 vCPUs
* Memory: 3 GB
* Disk: 25 GB (Thin Provision)
* Network Adapter 1: 480‑Internal

Once the VM was deployed, `nmtui` was used to manually set the networking settings: 
* IPv4 10.0.17.110
* Gateway 10.0.17.2
* DNS 10.0.17.4 
* Search Domain lily.local
* Hostname 480-ROCKY-lily
* Commands from this lab provided [script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh) were used to sysprep the VM 

# Static Route for BlueX

Next, we needed to SSH into 480-FW and create a static route that allows 480-WAN traffic destined to BlueX network's IP space (10.0.5.0/24) to be routed to the fw-blue1's eth0 interface.

<img width="549" height="352" alt="image" src="https://github.com/user-attachments/assets/0e838a28-4113-4cf7-8f8e-0ad27fa3b0ed" />

```
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200/24
```

<img width="404" height="168" alt="image" src="https://github.com/user-attachments/assets/c402cb29-d415-4858-bec7-89c6c2941483" />

# Ansible for DHCP Pool on bluex-fw

Use an Ansible playbook to configure the DHCP pool on fw‑blue1.

For this milestone, we have to: 
* Use a .yml inventory file instead of .txt (more scalable and structured).
* Use Ansible VyOS modules:
  * vyos_command → run commands like show version.
  * vyos_config → add/remove configuration lines.

For setting this DHCP pool, the lab provided a guide for building Ansible tasks:
```
service {
    dhcp-server {
        global-parameters "local-address 10.0.5.2"
        shared-network-name BLUE1 {
            authoritative
            subnet 10.0.5.0/24 {
                default-router 10.0.5.2
                domain-name blue1.local
                lease 86400
                name-server 10.0.5.5
                range BLUE1--POOL {
                    start 10.0.5.75
                    stop 10.0.5.125
                }
            }
        }
    }
}
```
* Each line corresponds to a VyOS set command.
  * Example: `set service dhcp-server shared-network-name BLUE1 subnet 10.0.5.0/24 lease 86400` 

## Ansible Playbook Run: BlueX DHCP

The playbook for setting up DHCP with a pool on the BlueX firewall is stored in [ansible/vyos-blue-dhcp.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/vyos-blue-dhcp.yml) and connects to the inventory file [ansible/inventories/milestone_7_dhcp.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/inventories/milestone_7_dhcp.yml). 

To run the playbook: 
`ansible-playbook -i inventories/milestone_7_dhcp.yml --ask-pass vyos-blue-dhcp.yml`

After commenting out the line `"set service dhcp-server global-parameters \"local-address {{ lan_ip }}\""` that kept causing our script to fail, it finally worked: 

<img width="387" height="257" alt="image" src="https://github.com/user-attachments/assets/2482fa96-8869-478f-a2c0-bfa4ce8b49a8" />

* Therefore, the only setting that is missing from this configuration as compared to the example in the lab is `global-parameters "local-address 10.0.5.2"`
* Additionally, our DNS/AD/DHCP server IP is 10.0.17.4 rather than 10.0.5.5 (this difference was noted in lab instructions) 

# Explanation of failed `global-parameters`

After doing some research, I found out why I think the lab's example of including the global-parameters "local-address 10.0.5.2" directive fails. The VyOS version used in our environment only supports global-parameters as a raw dhcpd.conf text field, not as a structured VyOS command. Because local-address is not valid dhcpd.conf syntax, VyOS rejects the configuration with a warning that incorrect parameters may crash the DHCP server. As a result, this line cannot be applied on this version of VyOS and is safely omitted. The DHCP server functions correctly without it.

# ESXi License Stopped Working 😐
Of course, our troubles never end. We followed the [documented steps](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/wiki/Extending-ESXi-Host-Trial-License) for resetting the ESXi trial license, and at first things looked promising:
* The host showed a new 60‑day expiration date when checked via vim-cmd.
* However, when we tried to re‑add the host to vCenter, it still refused with an alert saying the license was not valid for this operation.

Even after rebooting the VCSA and restarting services, vCenter continued to reject the host.

After some digging, we concluded that the host and vCenter were still out of sync on license state. We ended up applying a different evaluation key so vCenter would accept the host again.
* We referenced a publicly posted list of VMware evaluation keys here:
* https://gist.github.com/Nyquist-CABJ/da70399eee8bdce0043858614ab22885

Once we applied a fresh evaluation key, vCenter immediately accepted the host and everything started working again.

# 480-Utils for Deploying Linked Clones on Blue Network

Using one of our 480-utils modules, we have to create 3 Rocky linked clones that land on the BlueX network, picking up a DHCP address. The first deliverable video will show the use of our Get-IPs function to display the DHCP assigned ips of Rocky 1 - 3. 

In Savannah's [480-utils.psm1](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/modules/480-utils/480-utils.psm1) file, we added to the `New-480Clone` function. This included the ability to create multiple linked clones at once: 
```
    if ($CloneType -eq "L") {
    # Ask how many linked clones to create
    $count = Read-Host "How many linked clones would you like to create?"
    if (-not ($count -as [int]) -or $count -lt 1) {
        Write-Host "Invalid number entered. Must be a positive integer." -ForegroundColor Red
        return
    }

    # Loop to create the requested number of clones
    for ($i = 1; $i -le $count; $i++) {
        $NewName = "{0}-{1}" -f $CloneName, $i
        Write-Host "Creating linked clone '$NewName'..." -ForegroundColor Cyan
        # Create linked clone
        $linkedvm = New-VM -LinkedClone -Name $NewName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
        # Apply network settings
        $linkedvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName $NetworkName -Confirm:$false
        # Move to output folder
        Move-VM -VM $linkedvm -InventoryLocation (Get-Folder -Name $OutputFolder)
        Write-Host "Linked clone '$NewName' created successfully." -ForegroundColor Green
    }
```
* I struggled with a syntax error for a while, but I sent this function into copilot for review and it found a singular missing bracket (ugh). 

This was successful. Once deployed, the VMs just had to be turned on, and they automatically grabbed a DHCP IP address within the BlueX IP range. 

## Deliverable 1 Demo Video

https://github.com/user-attachments/assets/bde2aad4-8172-47cb-a6ac-e6b32f085bc5

# Post Provisioning Rocky-1-3 with Ansible

Lily spearheaded writing the scripts for Rocky provisioning (deliverable two), while I focused on Ubuntu provisioning (deliverable three). Her original notes can be found in her documentation [here](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/wiki/Lab%E2%80%9009#post-provisioning-rocky-1-3-with-ansible). 

The inventory file: [rocky-vars.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/inventories/rocky-vars.yml)

The playbook file: [rocky-provision.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/rocky-provision.yml)

## Deliverable 2 Demo Video

https://github.com/user-attachments/assets/627fce55-709a-4f97-a2ba-9d81040f7e93


# Post Provisioning Ubuntu 1-2 with Ansible

First, create a keypair in bash on the management VM (480-MGMT-Sav): 
```
ssh-keygen -t rsa -b 4096 -C "admin key"
```

Then, we need to create the Ubuntu VMs. Using the 480-utils module, we can create two linked clones from Lily's Management VM (480-MGMT-Lily) base snapshot. Once turned on, they should grab a DHCP IP address from the BlueX pool. 
* ubuntu-2 10.0.5.78
* ubuntu-1 10.0.5.81

Next, we need an inventory file for the configuration values we want on the two Ubuntu VMs, and a playbook to execute the provisioning. 
* Inventory file: [milestone_7_ubuntu.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/inventories/milestone_7_ubuntu.yml)
* Playbook file:  [ubuntu-blue.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/ubuntu-blue.yml)

Update VSCode by importing the module again and syncing changes. In Bash, run the following and troubleshoot errors as needed: 

```
ansible-playbook -i inventories/milestone_7_ubuntu.yml --ask-pass --ask-become-pass ubuntu-blue.yml
```

After the first run, this more simple command should work: 
```
ansible-playbook -i inventories/milestone_7_ubuntu.yml --ask-pass ubuntu-blue.yml
```

## Deliverable 3 Demo Video

https://github.com/user-attachments/assets/127ece94-cb60-4ea4-8b3c-6eb75e15d9d8


