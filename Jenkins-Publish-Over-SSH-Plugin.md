**Publish Over SSH** is one of the useful plugins to execute commands on Remote Linux Systems.
In this article let us deploy Spring Boot application jar on remote CentOS Linux system.

Task: Assume that Remote System IP where we need to deploy our application is 1.3.2.9 and remote user is "**deploymentuser**" and we need to run sftp/scp/ssh from Jenkins box to Deployment box without the need to enter password.

`sftp -i /home/jenkins/.ssh/privatekey-rsa deploymentuser@1.3.2.9 `

through jenkins Publish Over SSH plugin
