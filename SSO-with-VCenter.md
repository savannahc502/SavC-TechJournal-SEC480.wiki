# Introduction to Milestone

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

 



