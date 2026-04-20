# Lab Introduction 

Milestone 8 focuses on fully automating the deployment of a SIEM environment inside the BLUE network using Ansible and the 480‑Utils provisioning workflow. Lily Pouliot and I chose to automate [Wazuh](https://wazuh.com/) for this lab, as we have done it manually before for [SEC-350](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh). 

# Server VM Deployment

While the original lab instructions ask that we use the 480-Utils module to clone a base VM for the SIEM server, we could not do that for our deployment. This is because: 
* Our environment, since shared, already had a lot of VMs consuming resources
* We needed a OS system that supported Wazuh (previous tries of this lab on our Rocky Base and Ubuntu Base failed) 
* We needed a VM that enough RAM, CPUs, and storage to support the deployment (our bases were too small) 
 
Our first couple of tries of this lab failed because we were going for complex deployments (ex. we tried using the official [Wazuh Ansible deployment scripts](https://documentation.wazuh.com/current/deployment-options/deploying-with-ansible/index.html) on VMs and OS configurations that were just not compatible). Once we went more simple, everything worked. 

After researching and learning that Ubuntu 22.04 would work with Wazuh 4.7, we downloaded the [server install image](https://releases.ubuntu.com/22.04/) and uploaded that to our datastore2. After creating the VM with 4 CPUs, 8GB of RAM, and 40GB of thin provisioned hard disk space, we were able to turn the VM on and install the OS. 

> [!WARNING]
> Remember to change the CD/DVD drive back to the host after installing the OS from the ISO

## Preparing the Server VM (wazuh-ubuntu)

On the Server VM, we installed the necessary packages: 
```bash
sudo apt update
sudo apt install -y python3 python3-apt openssh-server
```

From MGMT-Sav (the Ansible controller): 
```
ssh-copy-id luser@10.0.5.87
```

> [!NOTE]
> The copying of the SSH public key only worked because the wazuh-ubuntu VM's network adapter was set to the bluex network so it picked up the IP address of 10.0.5.87. In a traditional environment, the IP should be static rather than assigned by DHCP. Additionally, upon installing the OS, we setup the privledged luser account. 

## Test Ansible Ping 

We created the inventory file [ansible/inventories/milestone_8_wazuh.ini](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/inventories/milestone_8_wazuh.ini):
```ini
[wazuh_server]
10.0.5.87 ansible_ssh_user=luser

[wazuh_agents]
10.0.5.84 ansible_ssh_user=admin
```

Test the connectivity: 
```
ansible wazuh_server -i inventories/milestone_8_wazuh.ini -m ping
```

# Wazuh Server Installation Playbook 
The playbook we wrote is based on a lab from a previous lab where we [manually installed Wazuh](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh). 

We wrote [install-wazuh-server-ubuntu.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/install-wazuh-server-ubuntu.yml): 

```yaml
- name: Install Wazuh Server (Manager + Indexer + Dashboard) on Ubuntu
  hosts: wazuh_server
  become: yes

  tasks:
    - name: Install dependencies
      apt:
        name:
          - curl
          - wget
          - apt-transport-https
          - gnupg
        state: present
        update_cache: yes

    - name: Download Wazuh installer script
      get_url:
        url: https://packages.wazuh.com/4.7/wazuh-install.sh
        dest: /tmp/wazuh-install.sh
        mode: '0755'

    - name: Run Wazuh pre-install (auto mode)
      command: bash /tmp/wazuh-install.sh -a

    - name: Run full Wazuh install (indexer + manager + dashboard)
      command: bash /tmp/wazuh-install.sh -i -o -a
```

The command `bash wazuh-install.sh -a` runs the preinstall, whereas `bash /tmp/wazuh-install.sh -i -o -a` installs the indexer and manager/dashboard. 

We used basic Ansible modules like `command` to run plaintext commands in the shell, `get_url` to download the script from the web, and `apt` to install packages (similar to running `sudo apt install` manually). 

Running the playbook: 
```bash
ansible-playbook -i inventories/milestone_8_wazuh.ini install-wazuh-server.yml --ask-pass
```

# Troubleshoot Dashboard Login 

After installation, the dashboard was reachable, but the admin password was not displayed in the Ansible output. We found a [YouTube Video](https://www.youtube.com/watch?v=w3li21_79uE) that walked through how to reset the default `admin` password. After doing so, login to the dashboard was successful. 

# Deliverable 1 Demo Video

Here is proof of the Ansible playbook run, us logging into the Wazuh Dashboard, and a walkthrough of the playbook tasks: 

https://github.com/user-attachments/assets/15c7f487-0f71-44f7-b984-709ed021eb7f

# Wazuh Agent Deployment Ansible Playbook 

Since we are using an older version of Wazuh, we had to download an older OS version again to support the agent. We went with [Rocky Linux minimal ISO](https://rockylinux.org/download). This VM had: 
* 2 CPUS
* 2 GB Ram
* 20 GB HD Thin 

We updated [milestone_8_wazuh.ini](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/inventories/milestone_8_wazuh.ini): 
```ini
[wazuh_server]
10.0.5.87 ansible_ssh_user=luser

[wazuh_agents]
10.0.5.89 ansible_ssh_user=luser
```
 
Then on the Rocky Server, we started to make sure that it was set up for Ansible deployment: 
```
sudo hostnamectl set-hostname rocky-wazuh
sudo dnf update -y
sudo dnf install -y python3
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
sudo dnf install -y python3-dnf
```

We then made the "luser" account with sudo privileges on `rocky-wazuh`. From MGMT-Sav (the Ansible controller):
```bash
ssh-copy-id luser@10.0.5.89
```

Test Ansible connectivity: 
```
ansible wazuh_agents -i inventories/milestone_8_wazuh.ini -m ping
```

We wrote [install-wazuh-agent.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/install-wazuh-agent.yml) by referencing [old lab material](https://github.com/savannahc502/SavC-TechJournal-SEC350/wiki/Lab-3.2-Wazuh#wazuhossec-agent-on-web01-savannah):

```yaml
- name: install and configure wazuh agent rocky
  hosts: wazuh_agents
  become: yes

  vars:
    wazuh_manager_ip: "10.0.5.87"

  tasks:
    - name: dependencies
      dnf:
        name:
          - curl
        state: present

    - name: download wazuh agent rpm with curl
      command: >
        curl -o /tmp/wazuh-agent-4.7.5-1.x86_64.rpm
        https://packages.wazuh.com/4.x/yum/wazuh-agent-4.7.5-1.x86_64.rpm

    - name: install wazuh agent with manager IP
      command: >
        bash -c "WAZUH_MANAGER='{{ wazuh_manager_ip }}'
        rpm -ihv /tmp/wazuh-agent-4.7.5-1.x86_64.rpm"

    - name: manager IP
      lineinfile:
        path: /var/ossec/etc/ossec.conf
        regexp: '<address>.*</address>'
        line: '<address>{{ wazuh_manager_ip }}</address>'

    - name: pause before enabling service
      pause:
        seconds: 5

    - name: reload systemd daemon
      command: systemctl daemon-reload

    - name: enable wazuh-agent
      command: systemctl enable wazuh-agent

    - name: start wazuh-agent
      command: systemctl start wazuh-agent
```

Run the playbook: 
```
ansible-playbook -i inventories/milestone_8_wazuh.ini install-wazuh-agent.yml --ask-pass --ask-become-pass
```

# Deliverable 2 Demo Video

https://github.com/user-attachments/assets/b71f8545-db34-42cc-84d5-1083b36300fd


