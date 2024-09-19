## Return to Demo Menu
 - [Menu of Demos](../README.md)

# Summary of steps
1. Install gdown
2. Download the c8000v image to `network_upgrade_as_code` and push to gitea
3. Move the image out of the repo when done. (Important!!!)
4. Run the Network-Upgrade-Workflow template and choose image and approve the upgrade
6. Review the Network-Upgrade-Upgrade job-template 

# Network Upgrade as Code

[Table of Contents](#table-of-contents)
- [Step 1 - Install gdown](#step-1-install-gdown)
- [Step 2 - Download Images](#step-2-download-images)
- [Step 3 - Run the staging job template](step-3-run-the-staging-job-template)
- [Step 4 - Move Images](step-3-move-images)
- [Step 5 - Run the Demo](#step-4-run-the-demo)
- [Step 6 - Review the Network-Upgrade-Upgrade](#step-5-review-the-network-upgrade-upgrade)

## Objective
To stage firmware images and upgrade network devices with Ansible. Please note it takes several minutes to both stage files and upgrade.   

## Overview
Software Image Management (SWIM) is a repeatable framework where engineers can produce repeatable, safe outcomes for efficient device software upgrades. This results in a faster response to vulnerability management, more predictable maintenance schedules, and hours of an engineer’s life saved in the middle of the night.

Ansible can scp firmware images to network devices. The workflow includes an approval node to control when an upgrade will be activated based on change control.  

### Step 1 - Install gdown
Install gdown
~~~
pip install gdown
~~~

### Step 2 - Download Images
From the folder `6-network_upgrade_as_code/`

1. gdown
~~~
gdown https://drive.google.com/uc?id=1cPPO1mxIZf4weIi497r3ffGC5g0_S58i
~~~
2. Push to gitea repo
This way the image files will be available for Ansible. Normally we would store these image files on a server instead of the git repo.
Complete the git steps for your change. You must save, commit the file in the VSCode IDE and "sync" push to gitea after fixing the file.
![Save](../images/save_commit.png)

or update from the terminal
~~~
git add --all
git commit -m "deploy"
git push
~~~
### Step 3 - Run the Network-Upgrade-Workflow

This will take a few minutes due to the file size.
1. Run the Network-Upgrade-Workflow template to stage the image.
~~~
17.15.01a
~~~
### Step 4 Move Images
 Move the image file out of the network-demos-repo to the home directory
# It's important to move the image file otherwise, the repo in Gitea could fail on future tasks. 

 mv the file
~~~
mv c8000v-universalk9.17.15.01a.SPA.bin /home/student
~~~
2. Push to gitea repo
This way the image files will no longer be in the repo.
Complete the git steps for your change. You must save, commit the file in the VSCode IDE and "sync" push to gitea after fixing the file.
![Save](../images/save_commit.png)

or update from the terminal
~~~
git add --all
git commit -m "deploy"
git push
~~~
### Step 5 - Return to the Workflow
At this time the Network-Upgrade-Workflow job is waiting for someone to approve the upgrade.

### Step 6 - Review the Network-Upgrade-Upgrade Job-Template output
~~~
TASK [debug] *******************************************************************
ok: [rtr1] => {
    "install_activate_output.stdout_lines": [
        [
            "install_add_activate_commit: START Wed May 29 18:47:28 UTC 2024",
            "install_add_activate_commit: Adding PACKAGE",
            "install_add_activate_commit: Checking whether new add is allowed ....",
            "",
            "--- Starting Add ---",
            "Performing Add on Active/Standby",
            "  [1] Add package(s) on R0",
            "  [1] Finished Add on R0",
            "Checking status of Add on [R0]",
            "Add: Passed on [R0]",
            "Finished Add",
            "",
            "Image added. Version: 17.15.01a.0.1",
            "install_add_activate_commit: Activating PACKAGE",
~~~
~~~
ssh rtr1
sh ver
Cisco IOS XE Software, Version 17.15.01a
~~~
### Step 7 - Review the post upgrade validation



# Key Takeaways
* Ansible can scp firmware images to network devices. `netcommon.net_put` 
* Approval nodes can control when an upgrade will be activated based on change control. 
* Assertions to validate a functioning post upgrade device


## Return to Demo Menu
 - [Menu of Demos](../README.md)