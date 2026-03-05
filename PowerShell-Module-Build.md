# Lab Introduction 
This lab requires building a reusable PowerShell module for automating vSphere provisioning. I used PowerShell and PowerCLI inside VS Code to set up a basic module structure and then added functions for creating clones from a base snapshot. The goal was to make cloning something that can be done through a module instead of one‑off scripts. 

I often work alongside Lily Pouliot during these labs, so any similarities in this lab come from co-working sessions and collaboration. 

# Installing Git and VSCode

On the xubuntu management vm (480-MGMT-Savannah): 
```
sudo apt update
sudo apt install git 

git config --global user.name "savannahc502" 
git config --global user.email "savannah.ciak@mymail.champlain.edu"
cd ~
git clone "https://github.com/savannahc502/SavC-TechJournal-SEC480.git"
ssh-keygen -t ed25519 -C "savannah.ciak@mymail.champlain.edu"
cat ~/.ssh/id_ed25519.pub
```

In GitHub: Click on the profile > Settings > SSH and GPG Keys > New SSH key > Paste output of previous `cat` command > Select Add SSH Key 

```
cd SavC-TechJournal-SEC480
git remote set-url origin git@github.com:savannahc502/SavC-TechJournal-SEC480.git
git add .
git commit -m "test"
git push
```

To install VSCode: 
```
pwsh
sudo snap install code --classic
```

# PowerCLI and Utils Module (Setup and Concepts) 

A `PowerShell module` is essentially a packaged collection of functions, variables, and resources that can be imported and reused across scripts. `PowerCLI` (VMware’s PowerShell interface) provides the underlying cmdlets for interacting with vCenter, and the module can wrap the cmdlets into customized functions. 

PowerShell modules follow a predictable structure:
* A module folder (named the same as the module)
* A module file (.psm1) that contains the functions
* A module manifest (.psd1) that describes metadata about the module

Now it's time to setup a directory for the Utils Module. While in Powershell (`pwsh`) and in the Tech Journal directory: 
```
mkdir modules
cd ./modules/
mkdir 480-utils
cd ./480-utils/
```

Now it's time to setup the Utils Module and Manifest: 
```
New-ModuleManifest -Path .\480-utils.psd1 -Author "savannahc502" -RootModule '480-utils.psm'
```

This created the .psd1 file with all the default fields. The important part is that it points to the .psm1 file, which I created next:

```
touch 480-utils.psm1
exit
git add .
git commit -m "psm and manifest" 
git push
```

The .psm1 file is empty right now (because I used a simple `touch` command), but will eventual store the functions I create. 

# Using VSCode to Write a Function 

Exit PowerShell and remain in the Tech Journal Directory. Run `code` to open VSCode and select the Tech Journal directory: 

<img width="1347" height="709" alt="image" src="https://github.com/user-attachments/assets/7a4fcb94-91fd-4de4-88a9-15ba4f61914e" />

Test the functionality by creating a banner in `480-utils.psm1` using something similar to the below and save using `Ctrl + S `: 
```
function 480_banner()
{
    Write-Host "Hello 480 Besties!"
}
```

Open the terminal using View > Terminal. Enter `pwd` and copy the current directory. Then, type `code $profile` within `pwsh` and enter this line into the profile file: 

```
$env:PSModulePath = $env:PSModulePath + ":/home/savannah_loc/SavC-TechJournal-SEC480/modules" 
```

`Ctrl + S` to save the file, close and reopen VSCode. In the terminal open `pwsh` and run $env:PSModulePath to check that it was saved properly. Example output: 

<img width="1220" height="327" alt="image" src="https://github.com/user-attachments/assets/98ea3c95-b3ce-4231-a058-52611d9f955c" />

Now, use the following command to import the 480-utils module and test the banner: 
```
Import-Module "/home/savannah_loc/SavC-TechJournal-SEC480/modules" -Force
480_banner
```

Example output of the banner working: 

<img width="1222" height="161" alt="image" src="https://github.com/user-attachments/assets/de162b7c-be34-4f2c-89d9-be1aa59934f7" />

# Install PowerCLI and Check Connection 

Run the following while still in the previous window to install PowerCLI. This gives PowerShell the ability to talk to vCenter — things like connecting, listing VMs, cloning, snapshots, etc: 
```
Install-Module -name VMware.PowerCLI -Scope CurrentUser
```

## Adding the 480_connect Function 

Next, I went back into my module file (480-utils.psm1) and added my first automation function. This wraps the Connect-VIServer command and adds a quick check so it doesn’t try to reconnect if I’m already logged in.

```
function 480_connect([string] $server)
{
    $connect = $global:DefaultVIServer
    if ($connect){
        $msg = "Already connected to: {0}" -f $connect
        Write-Host -ForegroundColor Green $msg
    }else {
        $conn = Connect-VIServer -Server $server
        #if check fails, Connect-VIServer handles exception
    }
}
```

Save the file and run `Import-Module "/home/savannah_loc/SavC-TechJournal-SEC480/modules" -Force` again. Run the new module using the following command and proper parameter: 

```
480_connect -server "vcenter.savannah.local"
``` 

First run of the module: 

<img width="1178" height="173" alt="image" src="https://github.com/user-attachments/assets/871e400b-a60e-49e3-8f9b-8e8995d0e344" />

Second run (error handling): 

<img width="1214" height="103" alt="image" src="https://github.com/user-attachments/assets/507d1757-a883-44e8-8528-2df880f75760" />

# Adding JSON and Driver Files 

Now that the module can load, show a banner, and connect to vCenter, the next step is adding efficiency. Instead of hard‑coding things like VM names or networksdirectly into the script, the data can be stored in a `JSON file`. The JSON file will act as an “input” the module can read, holding information similar to variables, which makes it easier to update and reuse later.

While the JSON file holds the data, the `driver file` tells the module what to do with that data.

[JSON File](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/480.json): 

<img width="513" height="220" alt="image" src="https://github.com/user-attachments/assets/9baef53e-9573-43c9-9ebc-13e11fe1bac6" />

[Driver File](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/480-driver.ps1): 

<img width="794" height="295" alt="image" src="https://github.com/user-attachments/assets/b6e7137e-91a7-477b-929c-84b453430306" />

# Writing the Get-480Config Function 

The driver file currently does three things: 
1. Imports the module
2. Runs the Get-480Config function from 480-utils.psm1
3. Connects to the vcenter server

However, I have not actually written the Get-480Config function yet. The goal of this function will be to import the json file and its information and test the path for accuracy: 

<img width="663" height="256" alt="image" src="https://github.com/user-attachments/assets/2bb6ff31-f47b-4e69-b606-5b606f40898f" />

<img width="513" height="102" alt="image" src="https://github.com/user-attachments/assets/48e6092f-4af7-4774-afa9-ede1ea05cc4c" />

# Writing the Select-VM Function

With the JSON and driver file working, the next step was to add a function that lets me interactively choose a VM from a specific folder in vCenter. The folder name itself comes from the [JSON file](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/480.json) under `working folder`: 

<img width="360" height="240" alt="image" src="https://github.com/user-attachments/assets/2d72ff51-5fb9-45f1-ab88-43748a969d2b" />

In the [driver file](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/480-driver.ps1), I referenced that value through the $conf object created by Get-480Config:
```
Write-Host ""
Write-Host "Now selecting a VM from the folder $($conf.working_folder)"
Select-VM -folder $conf.working_folder
```

I added the following function to [480-utils.psm1](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/modules/480-utils/480-utils.psm1): 

```
function Select-VM([string] $folder)
{
    $select_vm = $null
    try
    {
        $vms = Get-VM -Location $folder
        $index = 1
        foreach($vm in $vms)
        {
            Write-Host [$index] $vm.Name
            $index += 1
        }
        $pick_index = Read-Host "Which index number do you wish to pick?"
        if($pick_index -ge 1 -and $pick_index -le $vms.Count){
            $select_vm = $vms[$pick_index -1]
            Write-Host ""
            Write-Host "You selected " $select_vm.Name -ForegroundColor "Green"
            return $select_vm
        }else{
            Write-Host ""
            Write-Host "Invalid input. Try again." -ForegroundColor "Yellow"
        }
    }
    catch {
        Write-Host ""
        Write-Host "Invalid Folder: $folder" -ForegroundColor "Red"
    }
}
```

This function does the following: 
* It takes a folder name as a parameter.
* It lists all VMs inside that folder and numbers them.
* It prompts me to choose a VM by index.
* It returns the selected VM object so later functions can use it.
* It also includes basic error handling if the folder doesn’t exist.

Running the driver file looks like this now: 

<img width="585" height="415" alt="image" src="https://github.com/user-attachments/assets/8dadd103-bac8-43fa-bf2a-8c678a16572c" />

# Creating the Linked and Full Clone Functions 

The lab instructions conclude with requesting that the two new functions be created in the 480-utils.psm1 module: one to create a linked clone, and one to create a full clone. 

Create a linked or full clone requirements: 
* Note, a full clone should be made from the "Base Snapshot" (which implies you create a temporary linked clone). This is ideal for "live systems" that have a base snapshot in them, like Server 2019 or VyOS.
* A linked clone from the "Base" snapshot

Parameters that need to be gathered either interactively (Read-Host) or via the configuration file: 
* The ESXi server on which this clone is to run
* The datastore where the clone should be stored
* The name of the new clone

Below is the function I wrote, which can also be found in the [480-utils.psm](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/modules/480-utils/480-utils.psm1) file: 

```
function New-480Clone([PSCustomObject]$conf)
{
    # Select the source VM from the folder defined in JSON. 
    # Select-VM function lists VMs and lets the user pick by index number.
    Write-Host ""
    Write-Host "Select the source VM to clone:" -ForegroundColor Blue
    $vm = Select-VM -folder $conf.working_folder

    # Stop if no VM was selected
    if (-not $vm) {
        Write-Host "No VM selected. Try again." -ForegroundColor Red
        return
    }

    # Ask user for the new clone name.
    $CloneName = Read-Host "Enter the name for the new clone"

    # Ask user for clone type and normalize input to uppercase for easy comparison.
    $CloneType = Read-Host "Clone type: 'F' for Full or 'L' for Linked"
    $CloneType = $CloneType.Trim().ToUpper()

    # Resolve config values using ?? fallback. 
    # If the JSON contains the value, use it. Otherwise, it prompts the user for input.
    $SnapshotName = $conf.snapshot ?? (Read-Host "Enter snapshot name")
    $VmHostName   = $conf.vm_host ?? (Read-Host "Enter ESXi host name")
    $Datastore    = $conf.datastore ?? (Read-Host "Enter datastore name")
    $BaseFolder   = $conf.base_folder ?? (Read-Host "Enter BASE folder name")
    $OutputFolder = $conf.output_folder ?? (Read-Host "Enter output folder name") 
    $NetworkName  = $conf.default_network ?? (Read-Host "Enter network/portgroup name")

    # Validate snapshot, host, and datastore.
    try { $snapshot = Get-Snapshot -VM $vm -Name $SnapshotName -ErrorAction Stop }
    catch { Write-Host "Snapshot '$SnapshotName' not found." -ForegroundColor Red; return }

    try { $vmhost = Get-VMHost -Name $VmHostName -ErrorAction Stop }
    catch { Write-Host "Host '$VmHostName' not found." -ForegroundColor Red; return }

    try { $ds = Get-Datastore -Name $Datastore -ErrorAction Stop }
    catch { Write-Host "Datastore '$Datastore' not found." -ForegroundColor Red; return }

    # A full clone must be created from a temporary linked clone.
    if ($CloneType -eq "F") {
        Write-Host " "
        Write-Host "Creating temporary linked clone..." -ForegroundColor Cyan
        $TempName = "{0}.linked.tmp" -f $vm.Name   # Name for temporary linked clone

        # Create temporary linked clone from base snapshot.
        $linkedvm = New-VM -LinkedClone -Name $TempName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

        Write-Host "Converting to full clone '$CloneName'..." -ForegroundColor Cyan

        # Create full clone from temporary linked clone.
        $newvm = New-VM -Name $CloneName -VM $linkedvm -VMHost $vmhost -Datastore $ds

        # Apply network settings from JSON.
        $newvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName $NetworkName -Confirm:$false

        # Snapshot the new full clone so it matches the base snapshot.
        $newvm | New-Snapshot -Name $SnapshotName | Out-Null

        # Remove temporary linked clone. If removal fails, warn the user.
        try { $linkedvm | Remove-VM -Confirm:$false }
        catch { Write-Host "Warning: Could not remove temporary clone." -ForegroundColor Yellow }

        # Move full clone into BASE folder.
        Move-VM -VM $newvm -InventoryLocation (Get-Folder -Name $OutputFolder)

        Write-Host "Full clone '$CloneName' created successfully." -ForegroundColor Green
        return
    }

    # Direct linked clone from base snapshot.
    if ($CloneType -eq "L") {
        Write-Host " "
        Write-Host "Creating linked clone '$CloneName'..." -ForegroundColor Cyan

        # Create linked clone directly from base snapshot.
        $linkedvm = New-VM -LinkedClone -Name $CloneName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds

        # Apply network settings.
        $linkedvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName $NetworkName -Confirm:$false

        # Move linked clone into output folder.
        Move-VM -VM $linkedvm -InventoryLocation (Get-Folder -Name $OutputFolder)

        Write-Host "Linked clone '$CloneName' created successfully." -ForegroundColor Green
        return
    }

    # Invalid clone type entered by the user.
    Write-Host "Invalid selection. Must be 'F' or 'L'." -ForegroundColor Red
}
```