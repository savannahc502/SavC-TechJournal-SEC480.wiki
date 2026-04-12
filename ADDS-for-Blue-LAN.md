# Lab Introduction 

For Milestone 9, we set up a new Windows Server on the BLUE1 network and turned it into a domain controller. We used our 480‑Utils PowerCLI functions to clone a Windows Server 2019 VM, place it on the BLUE‑LAN, and configure a static IP address. After the server was ready, we used Ansible to automate the rest of the setup — setting the local admin password, changing the hostname, creating the BLUE.local domain, adding DNS forwarders, and building the OU structure. 

