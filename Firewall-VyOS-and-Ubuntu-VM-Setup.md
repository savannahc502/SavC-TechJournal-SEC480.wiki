# Ubuntu Setup 

<img width="540" height="328" alt="image" src="https://github.com/user-attachments/assets/b06ebe3b-a533-4d9e-bde6-4cdf489d07dd" />

<img width="422" height="437" alt="image" src="https://github.com/user-attachments/assets/6bfbf1a6-bd55-4a1b-b340-b9da7985245d" />

* Turn on the Xubuntu box, and make sure the networking cable is on the VM network for now
* Follow the installation instructions

*** 
Download and run this script: https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh 
* `Chmod +x` to the file to be executable 

Once the script installation is complete, remove files that are no longer needed and shut down using `shutdown -h now`. 

Before moving on, save it as a “base” snapshot. 
* We can use this snapshot for mass provisioning later

***
<img width="767" height="623" alt="image" src="https://github.com/user-attachments/assets/6f9b41d7-5b37-4cb8-9d55-0e451939ad2d" />

* Change the VM to the 480-internal network. 

> [!WARNING]
> Change the CD/DVD Drive setting to `Host Device` 

***

<img width="726" height="191" alt="image" src="https://github.com/user-attachments/assets/52f07834-54b1-4183-8a1e-e18a5d243319" />

Logged in and made a new sudo user “savannah_loc” which is different from the admin account savannah 

*** 
<img width="708" height="576" alt="image" src="https://github.com/user-attachments/assets/ee1b9b08-812f-4d75-9cd2-aa5fe46e93c2" />

Edit the networking settings. 

Once the firewall is setup with rules to allow traffic from the 10.0.17.0/24 netowork, Ubuntu will be able to access the internet. 

# Firewall Setup

When the firewall is turned on, go through the setup for VyOS using the defaults. The goal right now is to get some basic settings and take a snaphot before customizing it. 

Run these starting commands to prep the VM for provisioning: 

```
configure

delete interfaces ethernet eth1 hw-id
delete interfaces ethernet eth0 hw-id

set interfaces ethernet eth0 address dhcp
set service ssh listen-address 0.0.0.0

save
exit 
poweroff
```

> [!WARNING]
> At this point, make sure to change from the ISO to the Host for the CD/Drive option in the VM's settings. Also make sure both adapters are on `VM Network`

Once the CD/Drive option is changed to host, take a snapshot of the firewall to use as a base later on. 

## Customize the Firewall

<img width="707" height="173" alt="image" src="https://github.com/user-attachments/assets/4faa1309-d1ac-48ac-86a6-2859aa0d2aaa" />

Change the second Network Adapter to `480-internal`, which will be the 10.0.17.2 side connected to the VM network. 

***

I then applied custom settings to the Firewall in accordance to the [Network Diagram](https://github.com/savannahc502/SavC-TechJournal-SEC480/wiki/Hardware-and-ESXI-Setup#network-diagram). 

The commands are saved in the code page at [Milestone1_Firewall.txt](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/Milestone1_Firewall.txt).
