# Introduction to Milestone

In this part of Milestone 3, I’m picking up where I left off in Milestone 2 by finishing the vCenter updates and getting SSO fully integrated with my domain. My goal here is to make sure vCenter is synced, joined to my AD environment, and ready for me to log in using my named domain admin account.

# VCenter Server Management Portal

<img width="559" height="554" alt="{F7CF3FEB-DCC0-4A20-9269-0FFC7CB99988}" src="https://github.com/user-attachments/assets/6cdf22dd-0c8f-41e7-87a0-61b2f2d0ea08" />

The management portal for the VCenter server can be accessed with port `5480.` The summary page provides plenty of good information about the server's functionality and settings: 

<img width="885" height="496" alt="{9719344F-73FC-4301-A030-1A3649EB201A}" src="https://github.com/user-attachments/assets/b78cf742-eec9-4b6d-afdf-05f05a45b995" />

# Check the time

Make sure that the time is synced correctly! This was done in the previous milestone via CLI, but this dashboard confirms the change to `pool.ntp.org` in the VCenter Server: 

<img width="1140" height="367" alt="{1C1F63DC-0B79-432C-83F0-86CDB1128385}" src="https://github.com/user-attachments/assets/75d0c322-7d2f-47d9-852d-dd004b532c37" />

Windows AD/DC1 Server [see notes from last Milestone](https://github.com/savannahc502/SavC-TechJournal-SEC480/wiki/VCenter-Installation-and-Setup#time-settings):

<img width="388" height="366" alt="{1DCFFFF8-0389-4084-B97A-F2C8C7EDAD1A}" src="https://github.com/user-attachments/assets/b771f07c-f4a5-4bef-98c2-48249ca23ce5" />

Additional commands run: 
```
w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /update
w32tm /resync
```
> NTP uses port 123, so I also, by recommendation of Lily Pouliot, allowed inbound and outbound for all 123 port traffic.

<img width="382" height="148" alt="{1877136E-608F-403A-9115-DB566FE26116}" src="https://github.com/user-attachments/assets/0a1b3a0d-483d-4d4e-b9bf-8cd0c1f37b85" />

# Datacenter Logical Organization in VCenter

A `Data Center` in VCenter is a logical boundary to organize hosts, clusters, networks, datastores and more. 

<img width="731" height="138" alt="{CC79B06D-9DC4-4EDD-9FAD-64D6E931D304}" src="https://github.com/user-attachments/assets/4369b990-7f4c-4a9d-899f-0084d28b7ff3" />

Upon creating the SEC480 Data Center, the page will appear empty: 

<img width="1092" height="522" alt="{39306185-BCD8-4873-A8EA-895C3CD75936}" src="https://github.com/user-attachments/assets/b07bbe82-143c-40c0-b1ca-a108bb02d80c" />

## Adding a Host (VM) in VCenter 

Since the goal of setting up VCenter is to have a centralized management center for the savannah.local environment, the VMs that have been created already need to be "added" in: 

<img width="645" height="249" alt="{28452B59-BE3B-40D7-823F-C2C4CE405D70}" src="https://github.com/user-attachments/assets/cfa06c21-1858-4521-b1fc-6658810dbdbe" />

After going through the basic settings, a host summary will appear (look, all my children!): 

<img width="1035" height="350" alt="{5A61596F-A872-4BBE-BF02-AA6C23785BCB}" src="https://github.com/user-attachments/assets/edc54ece-faf2-4257-b3f5-8bfab94439ce" />

<img width="433" height="359" alt="{FB643259-F226-43A6-8F6C-06821FCE73E5}" src="https://github.com/user-attachments/assets/b3f64521-ec44-45f8-9fba-77e2433a8951" />

# Joining VCenter to a Domain

Within vCenter, go to: Administration > Single Sign On > Configuration > Identity Sources > Active Directory Domain > Join AD: 

<img width="503" height="279" alt="{BD88D05E-57F4-4440-9E30-AF493B640FAC}" src="https://github.com/user-attachments/assets/d4b5d5e2-3d2a-4329-8d3f-33b9a82a6a39" />

<img width="536" height="229" alt="{1C84394A-D738-458B-8EA8-B7CB99167293}" src="https://github.com/user-attachments/assets/27a9246d-5a00-45ea-b5a6-a4a10e0c3751" />
* Enter Admin creds when requested and then reboot the vcenter node through the management page

After rebooting, go back to Administration > Single Sign On > Configuration > Identity Sources, then ADD

<img width="849" height="444" alt="{DDDFE979-1524-4C1D-8C99-5EDA324F6A82}" src="https://github.com/user-attachments/assets/0e00de19-86b5-4d34-b743-1099fcecdc4f" />

# Add Domain Admins to VCenter 

Within vCenter, go to: Administration > Single Sign On > Users and Groups > Groups > Select "Administrators" from the Group Name list > Edit > in the "Add Members," add the SAVANNAH.LOCAL admins: 

<img width="866" height="484" alt="{4E6C9752-4029-40AD-AD34-EDE97E3B61CF}" src="https://github.com/user-attachments/assets/6135994c-5762-4957-b4b2-d3d04cf4c0c8" />

Domain administrators can now log into VCenter!: 

<img width="442" height="219" alt="{512E0564-164D-4A35-B1A4-BBA20CF5919F}" src="https://github.com/user-attachments/assets/fb4ec2b9-8265-4fb9-ba7b-bf89994dbfe6" />

# Video Demo

https://github.com/user-attachments/assets/b20eb968-006f-45c7-8f05-0074717f008f


