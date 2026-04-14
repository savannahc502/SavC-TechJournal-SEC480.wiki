# Lab Introduction 

Milestone 8 focuses on fully automating the deployment of a SIEM environment inside the BLUE network using Ansible and the 480‑Utils provisioning workflow. Lily Pouliot and I chose to automate [Wazuh](https://wazuh.com/) for this lab, as we have done it manually before for [SEC-350](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh). 

# Server VM Deployment

While the original lab instructions ask that we use the 480-Utils module to clone a base VM for the SIEM server, we could not do that for our deployment. This is because: 
* Our environment, since shared, already had a lot of VMs consuming resources
* We needed a OS system that supported Wazuh (previous tries of this lab on our Rocky Base and Ubuntu Base failed) 
* We needed a VM that enough RAM, CPUs, and storage to support the deployment (our bases were too small) 
 
Our first couple of tries of this lab failed because we were going for complex deployments (ex. we tried using the official [Wazuh Ansible deployment scripts](https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/index.html) on VMs and OS configurations that were just not compatible. Once we went more simple, everything worked. 

After researching and learning that Ubuntu 22.04 would work with Wazuh 4.7, we downloaded the [server install image](https://releases.ubuntu.com/22.04/) and uploaded that to our datastore2. After creating the VM with 4 CPUs, 8GB of RAM, and 40GB of thin provisioned hard disk space, we were able to turn the VM on and install the OS. 

> [!WARNING]
> Remember to change the CD/DVD drive back to the host after installing the OS from the ISO