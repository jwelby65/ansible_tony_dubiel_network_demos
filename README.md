# network_demos
This repository includes several "ready to go" Ansible automation demos for multi-vendor networking. Please note, these demos are intended for Red Hat employees and require a RHDP reservation for an aap2-workshop-networking-automation POD https://demo.redhat.com/catalog?search=network&item=babylon-catalog-prod%2Fansiblebu.aap2-workshop-networking-automation.prod

For interested customers, please contact your Red Hat account team for a live demo. Alternatively, youtube video links of the demos are included in each demo README file.

Upon receiving a POD environment, please scroll down directly to the `Getting Started` steps or click below.
- [Getting Started](#getting-started)

## Menu of Demos
For the below demos insure you are always using files from /home/student/network-demos-repo/
- [Network Basic Workflow ](network_basic_workflow/README.md)
   * DEMO NAME: network_basic_workflow
   * [Demo Video](https://www.youtube.com/watch?v=XYv9OkHwO8s)
   * Is similar to Network Workshop 101 AAP Exercises
   * Network Backups and Restore to a server
   * Network User
   * Network Banner
   * Workflow
   * Self Service Survey
- [Network Backups GIT](network_backups_git/README.md)
   * DEMO NAME: network_backups_git
   * Validated Content: network.backup 
   * Self Service Survey
   * Intended config "configuration drift"
   * Restore Configs
- [Network Compliance Dashboard](network_compliance_dashboard/README.md)
   * DEMO NAME: network_compliance_dashboard
   * [Demo Video](https://youtu.be/QQeu1Gki0sI?si=n5CvWdYrbH3sBO-P)
   * Network Facts
   * JINJA2 HTML template
- [Network Compliance Checks Remediations](network_compliance_checks_remediations/README.md)
   * DEMO NAME: network_compliance_checks_remediations
   * [Demo Video](https://youtu.be/S1k41RMfieo?feature=shared)
   * Network Resource Modules
   * Workflows
   * Self Service Survey
   * Check Mode/Run Mode (ntp,snmp,logging,and acls)
   * Handlers
   * Cisco STIG
- [Scoped Configuration Management (Validated)](scoped_configuration_management/README.md)
   * DEMO NAME: scoped_configuration_management
   * [Demo Video](https://youtu.be/1z7NuObWhPE?si=vqB1QCBrMmY2cpor)
   * Validated Content: `network.base` 
   * Operations: Persist, Deploy, Detect, Remediate
   * network.bgp
- [Network Access List](network_access_list/README.md)
   * DEMO NAME: network_access_list
   * Deploy ACLS with Validated Content
   * Detect incorrect ACL Entries
   * Remdiate ACL entries
   * Make changes to existing ACLs and Entries
- [Network SNOW](network_snow/README.md)
   * DEMO NAME: network_snow
   * Compliance Checks 
   * Automatically Open SNOW Inicidents (tickets)
   * Resolve Issues
   * Close Tickets 
   * Dynamic Inventory from CMDB
   * Get Facts
- [Network Brownfield Resource Modules](network-brownfield-resource-modules)
   * DEMO NAME: network_brownfield_resource_modules
   * Ingest the device configurations
   * Make changed to the SSOT (host_vars)
   * Detect differences (drift) between the SSOT and Running Confurations
   * Deploy changes using netcommon + resource modules 
- [Network Upgrade as Code](network_upgrade_as_code)
   * DEMO NAME: network_upgrade_as_code
   * Stage ios images to Cisco router
   * Upgrade or Downgrade the Cisco router as code
- [Cisco ACI](cisco_aci)
   * DEMO NAME: cisco_aci
   * Deploy ACI fabrics as Code with csv files
   * Make Health Checks from Ansible to Validate ACI State
   * Brownfield ACI fabric to YAML 
   * Deploy new configs and change existing configs 
   * Perform Diff (Config Drift Checks)
- [Cisco DNAC](cisco_dnac)
   * DEMO NAME: cisco_dnac
   * Dynamic Ansible Inventory
   * Backup DNAC configs to Git Repo
   * Use Ansible collection to make compliance checks against DNAC device configs
- [Cisco ISE](cisco_ise)
   * DEMO NAME: cisco_ise
   * Get Config Info
   * Get Device Info
   * Get Endpoint Info
- [Cisco Meraki](cisco_meraki)
   * tdub wip
- [Cisco SDWAN](cisco_sdwan)
   * tdub wip
- [Cisco Thousand Eyes](cisco_thusand_eyes)
   * tdub wip
- [Arista AVD](arista_avd)
   * tdub wip
- [NetBox](netbox)
   * DEMO NAME: netbox
   * Ansible + Netbox SSOT 
   * Dynamic Inventory
   * Config Drift Checks
- [Network Netcommon Playground](network_netcommon_playground)
   * DEMO NAME: network_netcommon_playground
   * tdub wip
- [Network Troubleshooting](network_troubleshooting)
   * tdub wip
- [NetDevOps](netdevops)
   * tdub wip
- [Network Routing Protocol Migration](routing_protocol_migration)
   * tdub wip
- [Network Config Push](network_config_push)
   * tdub wip
   
# Getting Started

## Setting up the Gitea Repo and VSCode

## Table of Contents

- [Exercise 0 - Setting up the Gitea Repo and VSCode](#exercise-0---seting-up-the-gitea-repo-and-vscode)
  - [Table of Contents](#table-of-contents)
  - [Objective](#objective)
  - [Diagram](#diagram)
  - [Guide](#guide)
    - [Step 1 - Connecting via VS Code](#step-1---connecting-via-vs-code)
    - [Step 2 - Using the Terminal](#step-2---using-the-terminal)
    - [Step 3 - Deploy Gitea on the Control Node](#step-3---deploy-gitea-on-the-control-node)
    - [Step 4 - Open the project directory in Visual Studio Code](#step-4---open-the-project-directory-in-visual-studio-code)
    - [Step 5 - Create and check in to your repo](#step-5---create-and-check-in-to-your-repo)

## Objective

This exercise will set up your environment for the remaining demos included in this repository. This exercise includes steps to set up a version control system, which is used to track and provide control over changes made to the automation code. Version control (sometimes called source control) plays an important role in any development project, including automation development. This repository will be used with both the command line utilities and when we use the Ansible Automation Platform.

## Diagram

![Red Hat Ansible Automation](https://github.com/ansible/workshops/raw/devel/images/ansible_network_diagram.png)

## Guide

### Step 1 - Connecting via VS Code

<table>
<thead>
  <tr>
    <th>You must use Visual Studio Code to setup the demos. Visual Studio Code provides:
    <ul>
    <li>A file browser</li>
    <li>A text editor with syntax highlighting</li>
    <li>A in-browser terminal</li>
    </ul>
    Direct SSH access is available as a backup, or if Visual Studio Code is not sufficient to the student.  There is a short YouTube video provided if you need additional clarity: <a href="https://youtu.be/Y_Gx4ZBfcuk">Ansible Workshops - Accessing your workbench environment</a>.
</th>
</tr>
</thead>
</table>

- Connect to Visual Studio Code from the Workshop launch page (provided by Red Hat RHDP).  The password is provided below the WebUI link.

  ![launch page](images/launch_page.png)

- Type in the provided password to connect.

  ![login vs code](images/vscode_login.png)


### Step 2 - Using the Terminal

- Open a terminal in Visual Studio Code (VSC):

  ![picture of new terminal](images/vscode-new-terminal.png)

### Step 3 - Deploy Gitea on the Control Node

We are going to run our first playbook here, which will deploy a Gitea server in a container on the control node (ansible-1).

In the VSC terminal, use wget to download the gitea.yml file, and then use `ansible-navigator` to run the playbook.
```
wget https://gitlab.com/redhatautomation/network_demos/-/raw/main/gitea/gitea.yml
```
You can run the ansible-navigator command with low verbosity, or if you want to see more of what Ansible is doing, you can add `-v` (up to 4 v's) to the ansible-navigator command.
```bash
ansible-navigator run -m stdout gitea.yml
```
Running the gitea.yml playbook will output to the terminal all of the tasks that are done to deploy the Gitea container, configure it for use in the environment, and setup the network-demos-repo that we will be working out of.

### Step 4 - Open the project directory in Visual Studio Code

Click on the files icon in the upper right corner of your Visual Studio Code window, and click `Open Folder`.

![picture of open folder](images/open_folder.png)

In the pop-up window, choose the `/home/student/network-demos-repo` folder, and select `OK`.

- Connect to Visual Studio Code from the Workshop launch page (provided by your instructor).  The password is provided below the WebUI link.

  ![launch page](images/launch_page.png)

- Type in the provided password to connect.

  ![login vs code](images/vscode_login.png)

1. Open the `network-demos-repo` directory in the browser tab for Visual Studio Code and navigate to open setup.yml:
2. File Explorer - Open folder -> /network-demos-repo/
3. Locate and review the /controller-as-code/setup.yml
4. Examine the playbook tasks

### Step 5 - Create a Setup Project and Job-Template

1. Access the Ansible Autmation GUI from the https://xxxxx.example.opentlc.com/ link. 
- Your link is in the RHDP pod information.

2. Create a new project with the folowing parameters:
* name: startup
* organization: Default
* source control type: Git
* source control URL: https://gitlab.com/redhatautomation/network_demos.git
* Execution environment: Control Plane Execution Environment
* Check update on launch

* save and validate that the repo synchronizes

 ![startup project](images/startup_project.png)


3. Create a new job template with the folowing parameters:
### Note,  `password` is the same password assigned to your RHDP student POD for the Ansible Controller

* name: startup
* Organization: Default
* Inventory: Workshop Inventory
* project: startup
* Execution environment: Control Plane Execution Environment
* Extra variables
~~~
username: gitea
git_password: gitea
password: 'change'
~~~
`password` is the same password assigned to your RHDP student POD for the Ansible Controller

![startup job template](images/startup_job_template.png)

### Step 6 - Run the startup Job-Template  
The setup.yml playbook uses extra variables that were provided to the Setup Job-Template. Most likely a failure in the job template indicates a parameter or extra variable missmatch. The playbook typically takes up to 4 minutes to build all of the demos.

![startup job launch](images/startup_launch.png)
  ~~~

#### Output "truncated"

```
TASK [Create a job-template - Network-Netcommon-Commands] **********************
392
ok: [localhost]
393
394
TASK [Create a job-template - Network-Access-List-Deploy] **********************
395
ok: [localhost]
396
397
TASK [Create a job-template - Network-Access-List-Detect] **********************
398
ok: [localhost]
399
400
TASK [Create a job-template - Network-Access-List-Remediate] *******************
401
ok: [localhost]
402
403
TASK [Create a job-template - Network-Access-List-Getfacts] ********************
404
ok: [localhost]
405
406
PLAY RECAP *********************************************************************
407
localhost                  : ok=133  changed=7    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
~~~

### Step 7 Access the AAP Controller to complete the demos

Access your AAP from the https://xxxxx.example.opentlc.com/ link. 
- Your link is int RHDP pod information.

Your AAP Controller should now include the job-templates etc for the menu of demos. You can now select a demo from the Menu of Demos and follow the specific directions in the README.md.

## Return to Demo Menu
 - [Menu of Demos](#menu-of-demos)

