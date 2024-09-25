
## Return to Demo Menu
 - [Menu of Demos](../README.md)

## Brownfield Resource Modules
This Demo requires acces to the NXOS always on router in Cisco Devnet

Host	              	
sbx-nxos-mgmt.cisco.com	
Username: admin
Password: Admin_1234!
Port: 22
NetConf: 830
NXAPI: 443

## Steps

1. Run the Job-template `network_brownfield_resource_modules` for the brownfield.yml

2. Inspect your new host_vars

3. Make a change to the interfaces (add a description)

4. Push Change to gitea repo

5. Run the Job-template `network_brownfield_diff` Job template for the diff.yml playbook to identify the difference between the SSOT `host_vars` versus the running configuration on the swith. 

6. Run the `network_brownfield_deploy` Job-template for the deploy.yml playbook to add the change

7. Optional `Check Ports` Demo
* In this demo we identify interfaces/l2_interfaces that match specific configurations. This demo uses network resource module facts and selectattr filters.

Step 1: ssh to the Cisco NXOS always on sandbox.

~~~
sbx-nxos-mgmt.cisco.com	
Username: admin
Password: Admin_1234!

ssh admin:'Admin_1234!'@sbx-nxos-mgmt.cisco.com	
~~~

Step 2: Paste in this configuration

~~~
conf t
feature port-security
vlan 199
name vl_199
vlan 101
name vl_101

interface ethernet 1/6 , ethernet 1/8 , ethernet 1/12 , ethernet 1/14 , ethernet 1/24
no sw
sw
sw mode trunk
sw trunk native vlan 199
description trunk port

interface ethernet 1/7, ethernet 1/9, ethernet 1/11 , ethernet 1/15 , ethernet 1/25
no sw
sw
sw mode access
sw access vl 101
description access port
sw port-security violation restrict 
sw port-security mac-address sticky
end


Step 3: Launch the "Network-Brownfield-Config-Ports" job template 
Observe how the ansible_facts with network resource modules and selectattr filters can match on specific keys. 

## Return to Demo Menu
 - [Menu of Demos](../README.md)


 
 