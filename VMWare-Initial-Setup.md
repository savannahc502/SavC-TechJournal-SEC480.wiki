# Datastore Setup 

Now that the VMWare ESXi Host Client can be accessed via `192.168.3.203` in a browser while on the cyber.local network, setup can begin. 

<img width="619" height="168" alt="image" src="https://github.com/user-attachments/assets/89663573-1b46-48d6-a2ad-16e44a57802b" />

First, go through these menus and name the new datastore "datastore2" -- this is where the VMs will live. 

> [!NOTE]
> A VMFS datastore is a high‑performance, cluster‑aware file system in VMware that stores virtual machine files on shared storage so multiple hosts can access them simultaneously.

***

<img width="621" height="78" alt="image" src="https://github.com/user-attachments/assets/170583bc-435d-4ea2-b34a-03301327a1e3" />

This is what the menu should look like. 

# Default Settings

<img width="473" height="247" alt="image" src="https://github.com/user-attachments/assets/c0a10d02-3872-40ae-bdaa-38bbb79c2420" />

<img width="419" height="202" alt="image" src="https://github.com/user-attachments/assets/f4b296e9-ff1a-4eda-85dc-37da6463228b" />

<img width="621" height="171" alt="image" src="https://github.com/user-attachments/assets/ee4d88d8-d8a5-4ca1-923f-0587d06df509" />

These are what the default settings look like. 


# Virtual Switch and Port Groups

> [!NOTE]
> You need a standard virtual switch and port groups because ESXi won’t give your VMs any network access until you create them — the vSwitch provides the virtual “wiring,” and the port groups define the specific networks your VMs can join.

***
<img width="613" height="277" alt="image" src="https://github.com/user-attachments/assets/8681999a-0f03-4a35-b5b4-24287b93819c" />

> [!WARNING]
> Setup the new virtual switch -- make sure to REMOVE the physical uplink. 

***
<img width="476" height="472" alt="image" src="https://github.com/user-attachments/assets/4c17f80b-e05b-4994-af40-aff1bcea5626" />

Add a new port group to the virtual switch 

***
<img width="675" height="109" alt="image" src="https://github.com/user-attachments/assets/1cfc4394-bfb1-495d-8bda-487e355549b8" />

This is what the port groups should look like now. 

# ISO Upload 

<img width="805" height="149" alt="image" src="https://github.com/user-attachments/assets/76457363-6d79-4a0a-a2d0-e02d2ba17f27" />
* Using datastore 2 now to upload ISOs for our VMs
* Data store browser gives file view > create directory 

***
<img width="308" height="179" alt="image" src="https://github.com/user-attachments/assets/3abff8b7-c91c-40c5-a4de-71c648545322" />

Upload the appropriate ISO images that will be used to setup the VMs

# Create VMS: Management Ubuntu 

<img width="618" height="366" alt="image" src="https://github.com/user-attachments/assets/806d5603-d481-49dd-9fa4-6154860829c8" />

***
<img width="873" height="351" alt="image" src="https://github.com/user-attachments/assets/2c01a7c9-ee19-4e27-8e14-a5f564a4c7cd" />

***
<img width="865" height="603" alt="image" src="https://github.com/user-attachments/assets/90e138d1-476a-4baa-9474-0cf6a9ce8bda" />

<img width="865" height="595" alt="image" src="https://github.com/user-attachments/assets/5addc3f8-b489-413c-95d6-fd709ee9ffd4" />

> [!IMPORTANT]
> Switch the network adapter to `VM Network`, because that port group is connected to the host’s external network, which makes installing the OS much easier. After the OS is installed and the VM is configured, you’ll switch it to the internal port group instead.

> [!WARNING]
> Make sure to select the `thin provisioned` option 

> [!NOTE] 
> `Thin provisioning` is important because it lets a VM use only the storage it actually needs, instead of reserving the full disk size on day one (thick provisioning), which saves space and lets you fit more VMs on the same datastore.

# Create VMS: Firewall

<img width="883" height="589" alt="image" src="https://github.com/user-attachments/assets/b095bfb7-60a4-4840-a431-3a570534be88" />

<img width="817" height="381" alt="image" src="https://github.com/user-attachments/assets/fe5f5208-0d6c-409c-afd3-e0ace53fb31a" />


