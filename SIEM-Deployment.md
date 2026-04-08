# Lab Introduction

This milestone focuses on fully automating the deployment of a SIEM environment within the BLUE network using 480‑Utils and Ansible. The goal is to provision both a SIEM server and a SIEM agent—end‑to‑end—without manual intervention. Minimal lab instructions were provided and students had to pick their own SIEM. 

# Wazuh Introduction

We have used [Wazuh](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh) for class before in SEC-350, but that was through CLI installation. The goal for this lab is to automate installation. 

Thankfully, Wazuh has a lot of documentation on the internet -- including Ansible installation scripts. Our main sources for this lab are the following: 
* https://computingforgeeks.com/deploy-wazuh-on-linux-using-ansible/
* https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/guide/index.html

# Deploying and Provisioning the Base Wazuh Server

The first step of the lab is to use 480-Utils module to create a linked clone of a Linux VM to use as our SIEM server, and to then use an Ansible script to post-provision it. 

We already did this in the [previous lab for rocky](https://github.com/savannahc502/SavC-TechJournal-SEC480/wiki/Deploying-and-Post-Provisioning-of-BlueX-Linux-Servers#post-provisioning-rocky-1-3-with-ansible), so we will be using our VM from that lab called `480-Rocky-Clone1-1` with a hostname of `rocky-1` and an IP of `10.0.5.10`

# Ansible Directory Cloning

The documentation 


