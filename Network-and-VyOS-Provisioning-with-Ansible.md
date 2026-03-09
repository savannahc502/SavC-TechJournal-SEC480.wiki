# Lab Introduction 

This milestone focused on extending my [existing 480‑utils PowerShell module](https://github.com/savannahc502/SavC-TechJournal-SEC480/wiki/PowerShell-Module-Build) to support network provisioning and VM management for a new segmented environment called BlueX. The idea is to automate both the virtual networking setup in vSphere and the post‑provisioning configuration using Ansible. I continued working in VS Code and PowerCLI, building new module functions for virtual switch creation, IP retrieval, VM power control, and network adapter changes.

# Networking Functions 

The first part of the milestone required creating a new virtual switch and port group for the BlueX environment. This meant extending my 480‑utils module with a new function (I named mine New-Network) that uses PowerCLI to create both components.

There was a lot of time spent editing this function. Every time I ran it and ran into an error, I went in and added a new error-handling line. For example, adding a line that continues forward if the new network name already exists rather than throwing PowerShell errors. 

[Code](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/modules/480-utils/480-utils.psm1): 
```
function New-Network([PSCustomObject] $conf){
    Write-Host ""
    Write-Host "Create a New Network..." -ForegroundColor Blue
    $net_name = Read-Host "Enter the name for your new network"

    # Get ESXi IP
    $vmhost = Get-VMHost -Name $conf.vm_host

    # Check if Network Name already exists
    $existingSwitch = Get-VirtualSwitch -VMHost $vmhost -Name $net_name -ErrorAction SilentlyContinue
    if ($existingSwitch) {
        Write-Host "A vSwitch named '$net_name' already exists on host $($conf.vm_host)." -ForegroundColor Yellow
        Write-Host "Exiting without making changes."
        return
    }

    # Check if Port Group already exists
    $existingPG = Get-VirtualPortGroup -VMHost $vmhost -Name $net_name -ErrorAction SilentlyContinue
    if ($existingPG) {
        Write-Host "A Port Group named '$net_name' already exists on host $($conf.vm_host)." -ForegroundColor Yellow
        Write-Host "Exiting without making changes."
        return
    }

    # Create the network and port group 
    $vSwitch = New-VirtualSwitch -VMHost $vmhost -Name $net_name
    New-VirtualPortGroup -VirtualSwitch $vSwitch -Name $net_name
    Write-Host "Network '$net_name' created successfully." -ForegroundColor Green
}
```

I also added a Get-IP function that returns the IP and MAC address of the first network interface on a VM. This was much more simple, and I only ran into issues with manual typos. 

[Code](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/modules/480-utils/480-utils.psm1): 
```
function Get-IP()
{
    Write-Host ""
    Write-Host "Retrive IP and MAC Address from the first interface of a VM..." -ForegroundColor Blue
    
    # Get the VM name and check its existence
    $vmName = Read-Host "Enter the name of the VM you wish to retrieve the information of"
    try {
        $vm = Get-VM -Name $vmName -ErrorAction Stop
    }
    catch {
        Write-Host "VM $vmName not found. Try again." -ForegroundColor Red
        return
    }

    # Get the first network adapter and check its existence
    $adapter = $vm | Get-NetworkAdapter | Select-Object -First 1
    if (-not $adapter){
        Write-Host "No network adapters found on the VM." -ForegroundColor Yellow
        return
    }

    # Get the MAC and IP
    $mac = $adapter.MacAddress
    $ip = $vm.Guest.IPAddress

    # If there's multiple IPs, select the first
    if ($ip -is [array]){
        $ip = $ip[0]
    }

    # If there's no IP, tell the user 
    if (-not $ip){
        Write-Host "No IP addresses found" -ForegroundColor Yellow
    }

    # Final information
    Write-Host ""
    Write-Host "VM Name: $vmName" -ForegroundColor Green
    Write-Host "Mac Address: $mac" -ForegroundColor Green
    Write-Host "IP Address: $ip" -ForegroundColor Green
}
```

## Demo Video 01

https://github.com/user-attachments/assets/9c754e4f-7bc0-4bb6-8e73-e75fc5fe1d4f

# BlueX-fw and More Utility Functions

First, I used my `New-480Clone` function to deploy a new linked clone of my firewall to the BlueX network with the name `blueX-fw`. Screenshots from running the function are below. I am leaving the VM powered off for now. 

<img width="743" height="498" alt="image" src="https://github.com/user-attachments/assets/7b9af670-2d6f-490d-9702-b98810620912" />

## Start and Stop VM Function 

Next task was to create a function in the 480-utils module that allows for the user to start or stop a VM at will. 

[Code](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/modules/480-utils/480-utils.psm1): 
```
function StartStop-Box(){
    # Select VM
    $box = Select-VM
    if (-not $box){
        Write-Host "No VM selected." -ForegroundColor Yellow
    }
    
    # Select a stop or start option
    Write-Host "The selected VM is $($box.Name)" -ForegroundColor Green
    Write-Host "1) Start VM"
    Write-Host "2) Stop VM"
    $option = Read-Host "Choose Start or Stop (1-2)"

    # Start or Stop or Invalid
    switch ($option){
        "1" {
            Write-Host "Starting VM..." -ForegroundColor Cyan
            Start-VM -VM $box -Confirm:$false
            Write-Host "VM started." -ForegroundColor Green
        }
        "2" {
            Write-Host "Stopping VM..." -ForegroundColor Cyan
            Stop-VM -VM $box -Confirm:$false
            Write-Host "VM stopped." -ForegroundColor Green
        }
        default {
            Write-Host "Invalid." -ForegroundColor Red
        }
    }
}
```

This part of the lab wasn’t too difficult, and I’ve actually started to really enjoy using the `switch loop` - something I picked up from Natalie Eckles. I also rely on my `Select-VM` function instead of having the user manually type a VM name, which has made the workflow much smoother. I updated the function so it now lists the available folders first and then shows the VMs inside the selected folder, which has made selecting the correct VM much easier and more reliable.

## Set Network Adapter 

Next task was to create a function in the 480-utils module that allows for the user to set the network adapters on a VM. 

[Code](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/modules/480-utils/480-utils.psm1): 
```
function Set-Network() {
    # Select
    $selected_vm = Select-VM
    if (-not $selected_vm) {
        Write-Host "No VM selected." -ForegroundColor Yellow
        return
    }
    
    # Get VM host and adapters and port groups
    $vmhost = $selected_vm.VMHost
    $all_adapters = Get-NetworkAdapter -VM $selected_vm
    $networks = Get-VirtualPortGroup -VMHost $vmhost
    
    # Display networks
    Write-Host "Available Networks:" -ForegroundColor Cyan
    $net_index = 1
    foreach ($network in $networks) {
        Write-Host "[$net_index] $($network.Name)"
        $net_index++
    }
    # Loop through each adapter
    :adapterLoop foreach ($adapter in $all_adapters) {
        Write-Host "Configuring Adapter: $($adapter.Name)" -ForegroundColor Yellow
        Write-Host "0 or [Enter] = Leave disconnected."
        $index_selected = Read-Host "Choose network index (0-$($networks.Count))"
        # Skip 
        if ($index_selected -eq "" -or $index_selected -eq 0) {
            Write-Host "Skipping adapter..." -ForegroundColor Yellow
            continue adapterLoop
        }
        # Validate 
        if ($index_selected -lt 1 -or $index_selected -gt $networks.Count) {
            Write-Host "Selection out of range." -ForegroundColor Red
            continue adapterLoop
        }
        # Apply 
        $selected_net = $networks[$index_selected - 1].Name
        Write-Host "Setting adapter to network: $selected_net" -ForegroundColor Cyan
        $adapter | Set-NetworkAdapter -NetworkName $selected_net -StartConnected:$true -Confirm:$false
    }
    Write-Host "Network configuration complete." -ForegroundColor Green
}
```

At this point, I decided to revamp my driver file because the code was starting to feel clunky, and I had too many options that I was either commenting out or skipping over. Reworking it took some time, but I pulled ideas from the menu systems I wrote in my previous Python and SysAdmin classes, which made the redesign much cleaner and easier to navigate.

## Demo Video 02


https://github.com/user-attachments/assets/86aeb64e-d4d5-4ac2-902f-77d3c9aed37a


# Ansible Install and Ping

The final part of the milestone was installing Ansible on my management VM and running my first Ansible ping.

## Ansible Dependencies 

I referenced https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies for the installation of Ansible dependencies. I completed most of this in previous labs, but it's good to check that they are all set. 

```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

## Ansible Ping Setup

First to setup ansible, create a folder and an inventory file: 
```
mkdir -p ~/ansible
cd ~/ansible
touch hosts
```

In my inventory file, I added: 
```
[blue]
blueX-fw ansible_host=10.0.17.102 ansible_user=vyos
```

Then verify SSH works: 
```
ssh vyos@10.0.17.102
```

SSH Keygen: 
```
ssh-keygen -t ed25519
ssh-copy-id vyos@192.168.X.X
```

## Troubleshooting Ansible Ping

The ping command that I originally tried was NOT working: 
```
ansible -i hosts all -m ping
```

At first, I was getting failed to connect via SSH. After changing the command to be:
```
ansible -i hosts blue -m ping --ask-pass -vvv
```

The connection was successful but the ping was not successful. This is when I gave my error message to Copilot AI to help troubleshoot. After trying mutiple solutions, it was concluded that all my networking and ansible setup was correct. However, running commands to VyOS kept failing because it (the OS) does not support: 
* does not support Python
* does not support raw module execution
* does not support normal shell commands
* does not support vbash -c from non-interactive SSH
* does not support cli-shell-api from non-interactive SSH

Instead, "VyOS requires the VyOS Ansible collection and network_cli connection" (Copilot, 2026). 

My final host file entry read: 
```
[blue]
blueX-fw ansible_host=10.0.17.102 ansible_user=vyos ansible_network_os=vyos.vyos.vyos ansible_connection=network_cli
```

... and the command to test connectivity was: 
```
ansible -i hosts blue -m vyos.vyos.vyos_facts --ask-pass
```

<img width="1072" height="446" alt="image" src="https://github.com/user-attachments/assets/b06b9cee-0500-4d0c-869f-f7afd14ccb06" />

## Demo Video 03

https://github.com/user-attachments/assets/84c7dd3a-98de-4332-9abd-c55b7c49f2c1


# Concluding Demo Video 


https://github.com/user-attachments/assets/25ba2fdf-aded-4fba-b454-168a3d96ab75

