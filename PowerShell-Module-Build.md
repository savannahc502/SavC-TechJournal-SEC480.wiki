# Lab Introduction 
This lab requires building a reusable PowerShell module for automating vSphere provisioning. I used PowerShell and PowerCLI inside VS Code to set up a basic module structure and then added functions for creating clones from a base snapshot. The goal was to make cloning something that can be done through a module instead of one‑off scripts. 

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
