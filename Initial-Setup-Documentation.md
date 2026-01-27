# Network Diagram

<img width="726" height="588" alt="image" src="https://github.com/user-attachments/assets/6245d763-fd92-4aae-92b3-b24d0c2c51d6" />

This network diagram was created by the professor to layout the eventual enterprise goal. This lab focused on setting up the ESXI host with a VMare Hypervisor, the firewall, and the mgmt-wan (10.0.17.100). 

# ESXI and Hypervisor Setup 
This section documents the hardware setup and the preparation of the hypervisor to store VMs. 

## RUFUS

<img width="350" height="440" alt="image" src="https://github.com/user-attachments/assets/a50076fa-a7c5-406f-964a-daa3262edf80" />

* In order to get the ESXI host installed on the server, I used a USB and the Rufus software to save an ESXI ISO image

## Booting to USB

<img width="625" height="428" alt="image" src="https://github.com/user-attachments/assets/5624506c-1efe-4ba2-8bd7-7c7d0f493680" />

* Accessed the settings for the server by going to the assigned IP address 192.168.3.153 in a browser on the same network (cyber.local). 

***
<img width="551" height="322" alt="image" src="https://github.com/user-attachments/assets/fd6bb0e9-12ea-4c3a-ba54-0d7a037dc4ce" />

* Plug the USB drive into the server. In power control, choose the `Reset Server option`

***
<img width="197" height="141" alt="image" src="https://github.com/user-attachments/assets/2eefff1a-955f-439e-8914-285c54759299" />

* Use the Remote Control tab and select "iKVM/HTML5." 

> [!NOTE]
> IKVM refers to “IP-based KVM,” a hardware feature that lets you view and control a server’s keyboard, video output, and mouse remotely over the network, even if the OS is crashed or powered off.

***
<img width="233" height="221" alt="image" src="https://github.com/user-attachments/assets/50d7c8ac-ce29-4ffc-a05f-d3e5c2083ef6" />

* Upon rebooting, press `F11` key to get to the boot screen. This is where the USB can be selected for bootup. 

## ESXI Installation

<img width="485" height="202" alt="image" src="https://github.com/user-attachments/assets/d46b7f6c-025f-4045-82b3-2e2ab4813296" />

<img width="604" height="266" alt="image" src="https://github.com/user-attachments/assets/373f3f17-96b8-455e-9ba6-108e040075ca" />

* Walkthrough the installation steps. 
* The drive with the smaller GiB is selected to store the ESXI installation since the larger one will be used to host the VMs. 

> [!WARNING]
> Make sure that the drive selected does not have an asterik. This is because an asterik denotes that the drive is not fully wiped, which can affect installation. 

***
<img width="401" height="137" alt="image" src="https://github.com/user-attachments/assets/1307a069-841d-49e4-87d8-55d8d5d5a4b8" />

* There will be a prompt to remove the USB before rebooting. 

## ESXI Customization 

<img width="604" height="472" alt="image" src="https://github.com/user-attachments/assets/4e8be83a-692b-41eb-8e34-c3698d5f7881" />

* Once the reboot is complete, the customization page for ESXI will appear. 

***

<img width="606" height="362" alt="image" src="https://github.com/user-attachments/assets/3e092d87-8cb2-411a-ae05-191dfc8f0f35" />

* Make sure that the network adapter that is selected with an [x] is one that is connected. This means that an ethernet cable is plugged into the server and is connecting to the network well. 

***

<img width="598" height="300" alt="image" src="https://github.com/user-attachments/assets/5c6e3b2a-fc4d-4e21-a6ba-7427a9b5a088" />

* Change the IPv4 configuration to `static` and edit the IP addresses appropriately. 

***
<img width="511" height="179" alt="image" src="https://github.com/user-attachments/assets/c856f865-5efe-4374-93bf-3034fd876c11" />

* Change the DNS suffix to `cyber.local`

***
<img width="496" height="213" alt="image" src="https://github.com/user-attachments/assets/0cd3988b-ed19-4c4e-9841-cccf30c859a7" />

* Add static DNS servers and change the hostname 

***
<img width="582" height="195" alt="image" src="https://github.com/user-attachments/assets/67f1a26c-a67d-479e-925c-1424d08b9696" />

* Save the changes
* Test the network connections. It's alright if the hostname is not resolving at this point. 

***
<img width="382" height="271" alt="image" src="https://github.com/user-attachments/assets/569e1227-19ec-4986-9ea0-59428da6103c" />

<img width="549" height="592" alt="image" src="https://github.com/user-attachments/assets/b2474bc3-0b7a-4d0a-a230-bfe222d14222" />

* Once saved and tested, t6he `escp` option can be selected and you can go to the IP address of the server to get to the VMWare page. 