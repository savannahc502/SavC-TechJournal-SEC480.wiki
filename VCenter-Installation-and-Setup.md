# Introduction to Milestone 2.2

In this milestone I deployed the vCenter Server Appliance and integrated it into my existing SEC‑480 environment. The goal was to get vCenter up and running, create my datacenter, and bring my ESXi host under centralized management through vSphere.

vCenter acts as the management plane for VMware environments, letting you control multiple ESXi hosts from one interface, while a datacenter is the top‑level container you build your virtual infrastructure inside. Adding the ESXi host to vCenter is what ties everything together so the host, its VMs, and its resources can all be managed centrally.

# Pre-Lab Steps

<img width="467" height="270" alt="image" src="https://github.com/user-attachments/assets/356df6fb-656f-47a3-8fd5-e0ac4400ed4e" />

Update IPv4 settings so MGMT1 uses your DC as DNS:
* DNS Server: 10.0.17.4
* Search Domain: savannah.local

Now that is done, test by using ssh to log into the domain admin account on the Windows Server: 
```
ssh SAVANNAH/savannah-adm@10.0.17.4
```

Ensure connectivity and nslookup for the super, which can be done by confirming it with `nslookup vcenter.savannah.local` or by adding an entry for it in /etc/hosts: 

<img width="476" height="255" alt="image" src="https://github.com/user-attachments/assets/dac86313-beec-4a6d-b60e-f56c1b08e241" />

Add DNS record for ESXi: 
```
Add-DnsServerResourceRecordA -Name "super-3" -ZoneName "savannah.local" -AllowUpdateAny -IPv4Address "192.168.3.203" -CreatePtr
```

<img width="564" height="412" alt="image" src="https://github.com/user-attachments/assets/e9f68187-59c5-4aa0-9d8c-1b90fa921566" />

