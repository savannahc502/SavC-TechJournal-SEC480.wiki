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

## Demo Video 

# BlueX-fw and More Utility Functions