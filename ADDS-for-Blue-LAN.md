# Lab Introduction 

For Milestone 9, we set up a new Windows Server on the BLUE1 network and turned it into a domain controller. We used our 480‑Utils PowerCLI functions to clone a Windows Server 2019 VM, place it on the BLUE‑LAN, and configure a static IP address. After the server was ready, we used Ansible to automate the rest of the setup — setting the local admin password, changing the hostname, creating the BLUE.local domain, adding DNS forwarders, and building the OU structure. 

# Set-WindowsIP Function and Invoke-VMScript

As part of this Milestone, we needed to deploy a new Windows Server 2019 VM on the BlueX network and configure it to act as a domain controller. After cloning the VM and placing it on the BLUE‑LAN, the next step was to assign it a static IP address. 
> [!CAUTION]
> VMs and network adapters can be tricky in virtualized environments!!! In our case, the default network adapter inside the cloned Windows Server VM did not initialize correctly, so Windows didn’t detect any usable network interface. To fix this, we had to add a second network adapter in vSphere. However, adding a second adapter introduces another issue: Windows will often prefer the DHCP address from the first adapter instead of the static IP you configure on the second one. To work around this, we set a “fake” static IP on the adapter we intended to use, then disabled or removed the original DHCP adapter. This entire problem would be avoidable if the base VM had VMware Tools installed properly and the network adapter was recognized on first boot.

Here is the function we used to apply the static IP to dc-blue1:

```powershell
function Set-WindowsIP {
    Write-Host "Select the VM to set a static IP on" -ForegroundColor Cyan
    $vm = Select-VM

    if (-not $vm) {
        Write-Host "No VM selected." -ForegroundColor Red
        return
    }

    $user = Read-Host "Enter the Windows username"
    $pass = Read-Host "Enter the password for $user" -AsSecureString

    # convert secure password
    $plain = [System.Net.NetworkCredential]::new("", $pass).Password

    # hard-coded for blue1 dc
    $cmd = @"
netsh interface ip set address "Ethernet0" static 10.0.5.5 255.255.255.0 10.0.5.2 1
netsh interface ip set dnsservers "Ethernet0" static 10.0.5.2
ipconfig /all
"@

    Write-Host "Applying static IP settings..." -ForegroundColor Yellow

    $result = Invoke-VMScript -VM $vm `
        -ScriptText $cmd `
        -GuestUser $user `
        -GuestPassword $plain `
        -ScriptType bat

    Write-Host $result.ScriptOutput
    Write-Host "Static IP set successfully." -ForegroundColor Green
}

```

This function:
* Lets us select the VM
* Prompts for Windows credentials
* Runs netsh inside the guest OS
* Sets the static IP, mask, gateway, and DNS
* Prints the results using ipconfig /all

## Note on Invoke-VMScript 
`Invoke‑VMScript` is a PowerCLI command that lets us run commands inside a virtual machine without logging into it ([source](https://powercli-core.readthedocs.io/en/latest/cmd_invoke.html)). For this milestone, we used `Invoke‑VMScript` to run netsh commands inside our Windows Server VM so we could set a static IP address. 

## Deliverable 1 Demo Video

Once the static IP was applied and the DHCP adapter issue was resolved, we were able to connect to the VM at 10.0.5.5 and verify the configuration. 

https://github.com/user-attachments/assets/81e8cb99-4422-4bda-a0b6-ba09e605c627


# ADDS Deployment Over Ansible