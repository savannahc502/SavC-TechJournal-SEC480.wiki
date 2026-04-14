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

## Note on Invoke-VMScript 
`Invoke‑VMScript` is a PowerCLI command that lets us run commands inside a virtual machine without logging into it ([source](https://powercli-core.readthedocs.io/en/latest/cmd_invoke.html)). For this milestone, we used `Invoke‑VMScript` to run netsh commands inside our Windows Server VM so we could set a static IP address. 

## Deliverable 1 Demo Video

Once the static IP was applied and the DHCP adapter issue was resolved, we were able to connect to the VM at 10.0.5.5 and verify the configuration. 

https://github.com/user-attachments/assets/81e8cb99-4422-4bda-a0b6-ba09e605c627


# ADDS Deployment Over Ansible

The next part of the lab required that we create an Ansible Playbook to do the following on dc-blue1:
* Set the local admin password
* Set the hostname (followed by reboot)
* Create a New Forest/Domain called something like BLUE.local (reboot)
* Create OU structure in AD

## WinRM Setup 
First, we wanted to test the Ansible connection to the Windows server. This failed, and after some research, we realized that our Windows server needed to have [WinRM](https://oneuptime.com/blog/post/2026-02-21-how-to-use-ansible-to-manage-windows-hosts-with-https-winrm/view) setup in order for Ansible to communicate properly. 

On the Windows Server, we ran: 
```powershell
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $true
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $true
netsh advfirewall firewall add rule name="WinRM HTTP" dir=in action=allow protocol=TCP localport=5985
Restart-Service WinRM
```

Using the following command, we were able to confirm that the Ansible connection was working:
```bash
ansible -i inventories/windows.yml servers -m ansible.windows.win_ping
```

## Ansible Files 

We had to create four files for this lab: 
1) `/ansible/inventories/windows.yml`
   * The Ansible inventory file listing the Windows host. This tells Ansible where the DC is and is used by `dc-setup.yml` to target the host.  
2) `/ansible/group_vars/servers.yml`
   * A variable file for all hosts in the servers group. `dc-setup.yml` reads these values when renaming the host and creating the domain. 
3) `/ansible/dc-setup.yml`
   * The main Ansible playbook that automates the entire domain controller setup. It uses variables from `servers.yml`, targets the host defined in `windows.yml`, and copies and executes the OU script `ou.ps1.j2`
4) `/ansible/windows_server/files/winServer/ou.ps1.j2`
   * A PowerShell script template that creates the BLUE1 OU structure. Copied to the Windows Server by `dc-setup.yml` and is executed after AD DS is fully initialized. 
   * The OU script creates the folder‑like structure inside Active Directory where all BLUE1 users, computers, and groups will eventually live. It’s kept as its own script because PowerShell handles nested OU creation more reliably than Ansible.


### Ansible Inventory 
The Ansible inventory that was referenced in the previous section, which we wrote first to test the Ansible connection, is [windows.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/inventories/windows.yml): 
```yaml
all:
  children:
    servers:
      hosts:
        dc-blue1:
          ansible_host: 10.0.5.5
          ansible_user: deployer
          ansible_connection: winrm
          ansible_winrm_transport: basic
          ansible_winrm_port: 5985
          ansible_winrm_server_cert_validation: ignore
```

### Group Variables 
The group variable file, which could be included in the playbook or in its own file, is [ansible/group_vars/servers.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/group_vars/servers.yml):
```yaml
hostname: dc-blue1
domain: BLUE.local
```

> [!NOTE]
> Upon running the playbook the first time, we got an error related to an undefined variable for `hostname`. This is because servers.yml was originally located in `ansible/windows_server/group_vars/servers.yml`. However, Ansible autoloads from `ansible/group_vars/`. Once the file structure was corrected, that issue was resolved. 

### Playbook 
THE MEAT (aka the playbook) is [/ansible/dc-setup.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/dc-setup.yml):
```yaml
- name: domain Controller Config
  hosts: servers
  vars_prompt:
    - name: password
      prompt: Enter new local admin password
      private: yes

  tasks:
    - name: set new local admin password
      ansible.windows.win_user:
        name: Administrator
        password: "{{ password }}"
        password_expired: false
        update_password: always

    - name: hostname
      ansible.windows.win_hostname:
        name: "{{ hostname }}"
      register: hostname_change

    - name: reboot
      ansible.windows.win_reboot:
      when: hostname_change.reboot_required

    - name: new forest
      microsoft.ad.domain:
        dns_domain_name: "{{ domain }}"
        safe_mode_password: "{{ password }}"
      register: domain_install

    - name: reboot
      ansible.windows.win_reboot:
        test_command: 'exit (Get-Service -Name DNS).Status -ne "Running"'
      when: domain_install.reboot_required

    - name: DNS forwarder
      ansible.windows.win_shell: Add-DnsServerForwarder -IPAddress 10.0.5.2

    - name: wait for AD to finish
      ansible.builtin.pause:
        seconds: 60

    - name: wait for WinRM 
      ansible.windows.win_wait_for:
        port: 5985
        delay: 10
        timeout: 300

    - name: copy OU script
      ansible.builtin.copy:
        src: /home/admin/SavC-TechJournal-SEC480/ansible/windows_server/files/winServer/ou.ps1.j2
        dest: C:\Users\Administrator\ou.ps1

    - name: create OU structure
      ansible.windows.win_shell: |
        powershell -ExecutionPolicy Bypass -File C:\Users\Administrator\ou.ps1
```

> [!CAUTION]
> Originally, we used `ansible.windows.win_domain` instead of `microsoft.ad.domain` as the module for the `new forest` task. We received an error that the module was removed and to use the latter instead. 

### OU Script 

The OU script can be found at [/ansible/windows_server/files/winServer/ou.ps1.j2](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/windows_server/files/winServer/ou.ps1.j2): 
```powershell
Import-Module ActiveDirectory

New-ADOrganizationalUnit -Name "BLUE1" -Path "DC=BLUE,DC=local" -ProtectedFromAccidentalDeletion $false

New-ADOrganizationalUnit -Name "Accounts" -Path "OU=BLUE1,DC=BLUE,DC=local" -ProtectedFromAccidentalDeletion $false
New-ADOrganizationalUnit -Name "Groups" -Path "OU=BLUE1,DC=BLUE,DC=local" -ProtectedFromAccidentalDeletion $false
New-ADOrganizationalUnit -Name "Computers" -Path "OU=BLUE1,DC=BLUE,DC=local" -ProtectedFromAccidentalDeletion $false
New-ADOrganizationalUnit -Name "Servers" -Path "OU=BLUE1,DC=BLUE,DC=local" -ProtectedFromAccidentalDeletion $false
New-ADOrganizationalUnit -Name "Workstations" -Path "OU=BLUE1,DC=BLUE,DC=local" -ProtectedFromAccidentalDeletion $false
```

## SSH Setup for Domain Admin Login

The lab required logging in via SSH as a domain admin and running AD commands. On the Windows Server: 
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

Start-Service sshd
Set-Service -Name sshd -StartupType Automatic

New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
```

Update the SSHD Config: 
```powershell
notepad "C:\ProgramData\ssh\sshd_config"

# Uncomment the lines: 
# PasswordAuthentication yes
# PubkeyAuthentication yes

Restart-Service sshd
```

## Deliverable 2 Demo Video

Run the Ansible Playbook: 
```
ansible-playbook -i inventories/windows.yml dc-setup.yml --ask-pass
```

SSH into the Windows Server: 
```bash
ssh 'BLUE\Administrator'@10.0.5.5
```

Run the lab confirmation commmands: 
```powershell
hostname
whoami
Get-ADGroupMember -Identity "Domain Admins"
Get-ADOrganizationalUnit -LDAPFilter '(name=*)' -SearchBase 'OU=BLUE1,DC=BLUE,DC=local' | Format-Table Name
```


https://github.com/user-attachments/assets/3b33b115-7857-4982-ae29-e93aeab57634


# Deliverable 3 Script Walk Through Video

https://github.com/user-attachments/assets/1c204491-e60e-44f6-b1bb-94d42f20d400

# Resources 
* https://madlabber.wordpress.com/2019/09/08/creating-a-new-active-directory-forest-with-ansible/
* https://learn.microsoft.com/powershell/module/activedirectory/new-adorganizationalunit
* https://learn.microsoft.com/windows-server/administration/openssh/openssh_install_firstuse
* https://learn.microsoft.com/windows/win32/winrm/portal
* https://learn.microsoft.com/windows/win32/winrm/connecting-to-winrm
* https://galaxy.ansible.com/ui/repo/published/microsoft/ad/
* https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_user_module.html
* https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_hostname_module.html
* https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_reboot_module.html
* https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_shell_module.html
* https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_copy_module.html
* https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_wait_for_module.html