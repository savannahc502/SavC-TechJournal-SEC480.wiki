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

# Ansible VM vs. Wazuh VM 

The [documentation](https://github.com/savannahc502/SavC-TechJournal-SEC480/wiki/SIEM-Deployment#wazuh-introduction) we are referencing walks the reader through Ansible and GiT installation as if its occuring on the same server as the Wazuh installation. We have to adapt this documentation to our own environment. 

We will setup the Ansible scripts on our management VM (480-MGMT-Sav) and then run the Ansible deployment against the target VM. 

# Configure SSH Key-Pairing

On the 480-MGMT-Sav VM, edit the Ansible hosts file:
```
$ sudo nano /etc/ansible/hosts
[wazuh_server]
10.0.5.10 ansible_ssh_user=luser

[wazuh_agents]
10.0.5.31 ansible_ssh_user=admin
```
* Make sure these users have sudo access on the target VMs 

Copy SSH Keys:
```
ssh-copy-id -i ~/.ssh/id_rsa.pub luser@10.0.5.10
ssh-copy-id -i ~/.ssh/id_rsa.pub admin@10.0.5.31
```

Ensure success with Ansible ping:
```
ansible all -m ping
```

# Git Clone the Wazuh Ansible Repository 

Now, we are going to clone Wazuh's official Ansible repository: 
```
cd /etc/ansible/roles/
sudo git clone --branch v4.14.4 https://github.com/wazuh/wazuh-ansible.git
```

Check that all the files copied over: 
```
cd /etc/ansible/roles/wazuh-ansible/
tree roles 
```

# Ansible Playbook creation

Create the Wazuh indexer and dashboard installation playbook in `/etc/ansible/roles/wazuh-ansible/playbooks`:
```
touch playbooks/wazuh-indexer-and-dashboard.yml
```

Based on the Wazuh Documentation [here](https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/guide/index.html#prepare-the-playbook), add these contents into the new playbook: 

```
- hosts: wazuh_server
  roles:
    - role: ../roles/wazuh/wazuh-indexer
      perform_installation: false
  become: yes
  become_user: root
  vars:
    indexer_node_master: true
    instances:
      node1:
        name: rocky-1      # Important: must be equal to indexer_node_name.
        ip: 10.0.5.10
        role: indexer
  tags:
    - generate-certs

- hosts: wazuh_server
  become: yes
  become_user: root
  roles:
    - role: ../roles/wazuh/wazuh-indexer
    - role: ../roles/wazuh/wazuh-dashboard
  vars:
    single_node: true
    indexer_network_host: 10.0.5.10
    ansible_shell_allow_world_readable_temp: true
    instances:
          # A certificate will be generated for every node using the name as CN.
      node1:
        name: rocky-1
        ip: 10.0.5.10
        role: indexer
    indexer_custom_user: false
```

Run the playbook using: 
```
ansible-playbook wazuh-indexer-and-dashboard.yml -b -K
```