# Note on ESXi Host Trial License

If the trial license for the host trial has expired, use the instructions [here](https://github.com/seraphimgerber/SEC-480-Advanced-Topics-in-Cyber-Security/wiki/Extending-ESXi-Host-Trial-License) to reset the expiration date. 

# Lab Introduction 

This lab uses Ansible to provision a new VyOS firewall for the blue network. This milestone focuses on generating a full configuration from a Jinja2 template, applying it through an Ansible playbook, and validating the results before and after deployment. 

# Hard Drive Failure

Soooo... how did we get here? Well, sometimes hardware just does not like to work, unfortunately. At this point in the semester my hard drive decided to fail on my ESXI host. Working alongside my professor, he came up with a plan -- get adopted by my friend and classmate @lpouliot and work in her environment. This will require some work-arounds and unique setups, but we will get through this together. 

# 480-MGMT-Sav and Purple Network 

In order to complete the lab in Lily's environment, I need my own management box named 480-MGMT-Sav and create a "purple" network similar to the blue network. 

We used her [utils module](https://github.com/LPouliot/Senior-Spring-SEC-480-01-Advanced-Topics-in-Cyber-Security/blob/main/Modules/480-Utils/480-Utils.psm1) to create a clone of her already existing management VM to issue the new one. 

<img width="1689" height="614" alt="image" src="https://github.com/user-attachments/assets/009bfa83-9075-4a4b-9523-4324e7899928" />

* The clone needed to have the adapter changed to 480-internal 
* IP Address automatically assigned to 192.168.3.53