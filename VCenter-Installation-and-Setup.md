# Introduction to Milestone 2.2

In this milestone I deployed the vCenter Server Appliance and integrated it into my existing SEC‑480 environment. The goal was to get vCenter up and running, create my datacenter, and bring my ESXi host under centralized management through vSphere.

vCenter acts as the management plane for VMware environments, letting you control multiple ESXi hosts from one interface, while a datacenter is the top‑level container you build your virtual infrastructure inside. Adding the ESXi host to vCenter is what ties everything together so the host, its VMs, and its resources can all be managed centrally.

# Pre-Lab Steps

## IP Address Updates

<img width="467" height="270" alt="image" src="https://github.com/user-attachments/assets/356df6fb-656f-47a3-8fd5-e0ac4400ed4e" />

Update IPv4 settings so MGMT1 uses your DC as DNS:
* DNS Server: 10.0.17.4
* Search Domain: savannah.local

Now that is done, test by using ssh to log into the domain admin account on the Windows Server: 
```
ssh SAVANNAH/savannah-adm@10.0.17.4
```

## VCenter and ESXI Lookup 

Ensure connectivity and nslookup for the super, which can be done by confirming it with `nslookup vcenter.savannah.local` or by adding an entry for it in /etc/hosts: 

<img width="476" height="255" alt="image" src="https://github.com/user-attachments/assets/dac86313-beec-4a6d-b60e-f56c1b08e241" />

Add DNS record for ESXi: 
```
Add-DnsServerResourceRecordA -Name "super-3" -ZoneName "savannah.local" -AllowUpdateAny -IPv4Address "192.168.3.203" -CreatePtr
```

<img width="564" height="412" alt="image" src="https://github.com/user-attachments/assets/e9f68187-59c5-4aa0-9d8c-1b90fa921566" />

## Time Settings 

<img width="791" height="356" alt="image" src="https://github.com/user-attachments/assets/822ffa45-2df8-47bc-b007-6e1cec588cbd" />

Ensure your ESXI host is synched to ntp.org
* Host > manage > time & date > NTP Server: pool.ntp.org
* Go to services, find NTP service, ensure it is started and set to start/stop with host

Go to services, find NTP service, ensure it is started and set to start/stop with host: 

<img width="860" height="275" alt="image" src="https://github.com/user-attachments/assets/c6e20702-0db4-475a-b42b-913bb3ee8fac" />

Use the following commands on the dc1 to ensure its synched: 
```
w32tm /config /manualpeerlist:"pool.ntp.org"
w32tm /config /reliable:yes
NET STOP w32time
NET START w32time
```

# Mount the VCSA ISO on MGMT and Prep Installation

Point the CD/DVD Drive One for the MGMT Box to the VSCA ISO. Make sure it's connected: 

<img width="695" height="443" alt="image" src="https://github.com/user-attachments/assets/219d5c79-b259-4806-a875-9308d4b8cc53" />

Navigate to `/media/user/VMWare VCSA/vcsa-ui-installer/lin64`: 

<img width="1012" height="249" alt="image" src="https://github.com/user-attachments/assets/ad0026fe-3446-48e6-9673-1b04793d70d7" />

Run the installer without sandbox: 
```
./installer  --no-sandbox
```

# Install VCenter

<p align="center">
  <img width="194" height="305" alt="image" src="https://github.com/user-attachments/assets/15886ceb-c598-4c40-9f76-d202d6f98fe8" />
</p>
<p align="center">
  1. Install Option
</p>

<p align="center">
  <img width="619" height="380" alt="image" src="https://github.com/user-attachments/assets/0b410039-d785-4128-b34a-9c6833e7d856" />
</p>
<p align="center">
  2. Setting Deployment Target
</p>

<p align="center">
  <img width="647" height="285" alt="image" src="https://github.com/user-attachments/assets/104144d5-417f-4de0-b7f5-b6c38ada7ab1" />
</p>
<p align="center">
  3. Set Password and VM Name to vcenter
</p>

<p align="center">
  <img width="581" height="282" alt="image" src="https://github.com/user-attachments/assets/6d9fb18e-9d8d-486b-bcd1-47253076cd84" />
</p>
<p align="center">
  4. Tiny Deployment Size
</p>


<p align="center">
  <img width="697" height="453" alt="image" src="https://github.com/user-attachments/assets/7be0ba88-3f64-4e52-921c-101b474fc557" />
</p>
<p align="center">
  5. Thin provisioning
</p>

<p align="center">
  <img width="674" height="551" alt="image" src="https://github.com/user-attachments/assets/3b56ac51-4e7f-44cc-a72f-69067337481a" />
</p>
<p align="center">
  6. Network Settings
</p>

<p align="center">
  <img width="676" height="536" alt="image" src="https://github.com/user-attachments/assets/a7aca559-0b82-4a08-9173-4ad30acd47a5" />
</p>
<p align="center">
  7. Stage One Install Details
</p>

<p align="center">
  <img width="663" height="228" alt="image" src="https://github.com/user-attachments/assets/8223ddc5-4287-4aea-971d-ca09a18645cc" />
</p>
<p align="center">
  8. Second Stage. NTP Server
</p>


<p align="center">
  <img width="721" height="400" alt="image" src="https://github.com/user-attachments/assets/0bfb84f7-4dac-4d06-b37c-889fe58c4933" />
</p>
<p align="center">
  9. SSO Configuration
</p>

# Accessing vSphere

Visit `https://vcenter.savannah.local:433` in a browser on the cyber.local network and use `administrator@vsphere.local` to login. 

<img width="980" height="654" alt="image" src="https://github.com/user-attachments/assets/9d47355e-78a0-4fb5-90a5-ddf6000cb016" />

# Video Demo

https://github.com/user-attachments/assets/ca8b16d0-08b0-45ef-865c-831379f17fc9

