# Lab Introduction 
This lab requires building a reusable PowerShell module for automating vSphere provisioning. I used PowerShell and PowerCLI inside VS Code to set up a basic module structure and then added functions for creating clones from a base snapshot. The goal was to make cloning something that can be done through a module instead of one‑off scripts. 

# Installing Git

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

In GitHub: Click on your profile picture > Settings > SSH and GPG Keys > New SSH key > Paste output of previous `cat` command > Select Add SSH Key 

# Installing VSCode and Utils Setup 

