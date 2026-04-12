# Introduction

This assignment requires annotating each line of an Ansible inventory file and playbook used for post‑deployment provisioning. The original assignment asked us to decode our inventory file and script from Milestone 7’s rocky post-deployment provisioning. However, my lab environment was lost due to a hard drive failure. To complete the assignment, I am using the Ubuntu post‑provisioning scripts I used on Lily’s environment. She wrote most of the Rocky configuration scripts for Milestone 7, while I originally wrote the Ubuntu version – so substituting Ubuntu here to annotate will give me the best opportunity to demonstrate my understanding of Ansible.

I will be using Google Doc’s comment feature to decode my script. The decoding will include commentary on the modules and code being used.

# Inventory File Annotation ([milestone_7_ubuntu.yml](https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/inventories/milestone_7_ubuntu.yml))

```yaml
all:  # "all" is used to list all the servers in an Ansible inventory file.
  hosts:  # "hosts" lists all of the servers. The next indents will be read as hostnames used in scripts.
    ubuntu1:  # Each of the indents in this column is the name of a host that can be referred to in scripts.
      ansible_host: 10.0.5.81  # The IP address Ansible will connect to.
      hostname: ubuntu1        # The new hostname that we want the VM to be set to. "hostname" is a custom variable.
      lan_ip: 10.0.5.30        # The new IP we want the server to use. "lan_ip" is a custom variable.

    ubuntu2:                   # The second host is "ubuntu2," and it is structured the same as "ubuntu1."
      ansible_host: 10.0.5.78  # The IP address Ansible will connect to.
      hostname: ubuntu2        # The new hostname that we want the VM to be set to.
      lan_ip: 10.0.5.31        # The new IP we want the server to use.

  vars:  # "vars:" is used to let Ansible know the next lines are variables that are shared between all hosts.
    ansible_user: admin  # The user that Ansible will use to log into the hosts over SSH.
    gateway: 10.0.5.2    # Default gateway to be set for the hosts.
    name_server: 10.0.5.5  # DNS server to be set for the hosts in the netplan.
    device: ens34          # The network interface name that the netplan is being applied to.
```

# Playbook Annotation ((ubuntu-blue.yml)[https://github.com/savannahc502/SavC-TechJournal-SEC480/blob/main/ansible/ubuntu-blue.yml])

```yaml
- name: Ubuntu Post-Provisioning  # The name of the playbook that will appear in the CLI when the script is run.
  hosts: all                      # Defines which hosts from the inventory file to run this against. In this case, it's all of them.
  become: yes                     # Escalates the Ansible user over SSH to sudo privileges for all upcoming tasks.
  tasks:                          # This is where we begin to define tasks. Each task is its own "unit" with unique instructions and variables.

  - name: .ssh directory exists   # The name of the task that will appear on the CLI.
    file:                         # The "file" module is used to manage objects in the filesystem.
      path: "/home/{{ ansible_user }}/.ssh"  # This is the directory path the Ansible task targets. "ansible_user" is from the inventory file.
      state: directory            # Checks to make sure the path is a directory.
      mode: 0700                  # Ensures that the user can read/write/execute.
      owner: "{{ ansible_user }}" # The owner of the directory is set to the "ansible_user" variable of "admin."
      group: "{{ ansible_user }}" # The group of the directory is set to the "ansible_user" variable of "admin."

  - name: authorized_keys exists  # This task ensures that the key for SSH login exists.
    file:
      path: "/home/{{ ansible_user }}/.ssh/authorized_keys"  # The path is created using "touch" if it does not already exist.
      state: touch
      mode: 0644                  # Setting permissions accordingly.
      owner: "{{ ansible_user }}"
      group: "{{ ansible_user }}"

  - name: Add admin public key    # This task ensures that the admin user has the public key.
    blockinfile:                  # The blockinfile module inserts a block of text into a file.
      dest: "/home/{{ ansible_user }}/.ssh/authorized_keys"  # "dest" is the file we want to insert text into.
      block: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"     # Looks up the public key on the Ansible controller (management VM).
      owner: "{{ ansible_user }}"  # Checks permissions and changes if needed.
      group: "{{ ansible_user }}"
      mode: 0644

  - name: sudo group              # Ensures that the "admin" user is a part of the sudo group on the target VM.
    user:                         # The "user" module is used to modify user accounts.
      name: "{{ ansible_user }}"  # This adds the variable "ansible_user," aka "admin," to the sudo user group.
      groups: sudo
      append: yes                 # "append" is important because it adds to the specified group rather than overwriting it.

  - name: passwordless sudo for admin  # Ensures that the admin user can escalate to sudo without entering their password again.
    copy:                         # The "copy" module is used to write to the specified file.
      dest: /etc/sudoers.d/admin  # The "dest:" line is the target file.
      content: "admin ALL=(ALL) NOPASSWD:ALL\n"  # The "content" line is what will be written to the file.
      mode: 0440                  # Permissions: read only to the file owner and group; others have no access.

  - name: hostname                # Uses the hostname module to set the system hostname.
    hostname:
      name: "{{ hostname }}"      # Sets the system hostname based on inventory variable "hostname".

  - name: add hostname to /etc/hosts  # Adds the hostname to /etc/hosts.
    lineinfile:                   # The lineinfile module ensures a specific line exists.
      path: /etc/hosts            # This is the file path it is checking.
      line: "127.0.1.1 {{ hostname }}"  # Ensures the line exists. If it does not, it will add it.

  - name: remove default netplan file  # Removes the default autogenerated netplan config.
    file:
      path: "/etc/netplan/00-installer-config.yaml"
      state: absent                # The state "absent" checks that the file is gone -- if it is not, it is deleted.

  - name: create new netplan config  # Creates a new netplan configuration file.
    copy:                           # Using the copy module that we saw in a previous task.
      dest: "/etc/netplan/01-netcfg.yaml"  # The destination path will be for the new netplan that will set the VM's network configurations.
      mode: 0600                    # Read/Write only to the owner.
      content: |                    # "content:" is used to indicate what should be added to the file.
        network:                    # The pipeline is used to indicate that the following text is written in YAML format.
          version: 2
          ethernets:
            {{ device }}:           # This is the configuration for the netplan. It pulls "device" from the inventory file.
              dhcp4: false
              addresses:
                - {{ lan_ip }}/24   # Uses "lan_ip" from the inventory file.
              routes:
                - to: default
                  via: {{ gateway }}  # Uses "gateway" from the inventory file.
              nameservers:
                addresses:
                  - {{ name_server }}  # Uses "name_server" from the inventory file.
                  - {{ gateway }}

  - name: Reboot to apply network changes  # Reboots the VM to apply network changes.
    shell: "sleep 5 && shutdown -r now"    # The "shell" module executes commands like in the CLI; here it reboots after a delay.
    async: 1                               # Runs the command asynchronously so Ansible doesn’t wait for the reboot to finish.
    poll: 0

```

# References

Some of these references were used when I originally wrote my script, and some were used to write the annotations for this assignment.
* General Ansible documentation on how to build an inventory: https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html
* General Ansible documentation on how to build a playbook: https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html
* The “file” module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/file_module.html
* The “copy” module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html
* The “blockinfile” module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/blockinfile_module.html
* The “hostname” module: https://docs.ansible.com/ansible/latest/collections/ansible/builtin/hostname_module.html
* General netplan documentation: https://netplan.readthedocs.io/en/stable/reference/

