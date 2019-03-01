**Publish Over SSH** is one of the useful plugins to execute commands on Remote Linux Systems.
In this article let us deploy Spring Boot application jar on remote CentOS Linux system.

Task: Assume that Remote System IP where we need to deploy our application is 1.3.2.9 and remote user is "**deploymentuser**" and we need to run sftp/scp/ssh from Jenkins box to Deployment box without the need to enter password.

Publish Over SSH plugin runs something similar to this. privatekey-rsa is supplied in Text Area in Jenkins UI or absolute path to this file on Jenkins box is supplied.

`sftp -i /home/jenkins/.ssh/privatekey-rsa deploymentuser@1.3.2.9 `

# Step 1- Install Plugins - To install **Publish over SSH** plugin & **SSH Credentials** plugin

To add ssh credentials on Jenkins server, we need to have ‘SSH Credentials’ plugin installed on Jenkins server.
Log in to Jenkins and navigate to `System > Manage Jenkins > Manage Plugins `

After this, Select available plug-in tab > type "Publish over SSH" in the search bar and select it for installation.
Check to restart Jenkins when installation is complete, login to Jenkins after successful installation.

# Step 2- Generate the Private and Public key pair

In order to set up communication between Jenkins server and Remote Linux server, we need to generate Private Key (Placed at Jenkins server) and Public key (Placed on Remote Deployment Linux server) pair. 

