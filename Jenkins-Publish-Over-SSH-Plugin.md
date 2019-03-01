**Publish Over SSH** is one of the useful plugins to execute commands on Remote Linux Systems.
In this article let us deploy Spring Boot application jar on remote CentOS Linux system.

Task: Assume that Remote System IP where we need to deploy our application is 192.34.22.9 and remote user is "**deploymentuser**" and we need to run sftp/scp/ssh from Jenkins box to Deployment box without the need to enter password.

Publish Over SSH plugin runs something similar to this. privatekey-rsa is supplied in Text Area in Jenkins UI or absolute path to this file on Jenkins box is supplied.

`sftp -i /home/jenkins/.ssh/privatekey-rsa deploymentuser@192.34.22.9 `

# Step 1- Install Plugins - To install **Publish over SSH** plugin & **SSH Credentials** plugin

To add ssh credentials on Jenkins server, we need to have ‘SSH Credentials’ plugin installed on Jenkins server.
Log in to Jenkins and navigate to `System > Manage Jenkins > Manage Plugins `

After this, Select available plug-in tab > type "Publish over SSH" in the search bar and select it for installation.
Check to restart Jenkins when installation is complete, login to Jenkins after successful installation.

# Step 2- Generate the Private and Public key pair

In order to set up communication between Jenkins server and Remote Linux server, we need to generate Private Key (Placed at Jenkins server) and Public key (Placed on Remote Deployment Linux server) pair. 

## Step 2.1 - Create Deployment user on Remote Host

SSH to your remote Linux Server 192.34.22.9 as root by ssh root@192.34.22.9
Create user **deploymentuser** by running  `useradd -m -s /bin/bash  deploymentuser`
Change password for deploymentuser by running `passwd deploymentuser`

## Step 2.2 - Login as deploymentuser and Generate keys

Once deploymentuser is created successfully. Generate keys using the following command 
Login as deploymentuser by using `su - deploymentuser`

Let's generate key pair using ssh-keygen command.

`ssh-keygen -f ~/.ssh/deploy-privatekey-rsa -o -t rsa -b 4096 -C "Deployment sshkey"`

Type a strong passphrase and retype, Remember the passphrase for later use. Let us assume passphrase is "**passphrase2019**"

This will generate two files in ~/.ssh directory : _deploy-privatekey-rsa & deploy-privatekey-rsa.pub_

> <br> deploymentuser@remote:~$ ls -lah .ssh/

> <br> -rw------- 1 deploymentuser deploymentuser 1.7K Oct 19 11:56 deploy-privatekey_rsa
> <br> -rw-r--r-- 1 deploymentuser deploymentuser  400 Oct 19 11:56 deploy-privatekey_rsa.pub


Copy the public key to authorized_keys by running `cat ~/.ssh/test-privatekey-rsa.pub  >> ~/.ssh/authorized_keys`

Run below commands

* chmod go-w ~/
* chmod 700 ~/.ssh
* chmod 600 ~/.ssh/authorized_keys

By these commands we:

1. deny all, except the owner, to write in home directory;
1. reading, login and writes are available only for the owner with .ssh settings;
1. only the owner can read and save changes to file.ssh / authorized _ keys.

Step 2.3 - copy generated private key to Jenkins box

`scp ~/.ssh/deploy-privatekey-rsa  jenkins@jenkins.host.com:/home/jenkins/sshkeys/deploy-privatekey-rsa`

For the first time we’re going to login by ssh directly from CI-server’s console. Ssh always asks, whether we trust the key or not. If the answer is no, connection will be closed. If yes — key will be saved in file ~/.ssh/known_hosts.

After this setup, we will be able to run commands on remote deployment server without the need to type password.
If you have entered passphrase, it will ask for passphrase.

To check it from the console, run the command:

ssh deploymentuser@192.34.22.9 ls /var/www/

Enter the passphrase:  **passphrase2019**

Step 3 - Setup Private Key on Jenkins Server UI

Now, Login to Jenkins server and follow the below steps to complete setup private key configuration.

Manage Jenkins > Configure System

Now go to option Publish Over SSH - and paste Private keys here. You have successfully added Linux host to Jenkins Server. Now, you can execute commands using Publish over SSH plugin. 

Select "Use password authentication, or use a different key" , Enter Server Name, Username, passphrase, Path to private key on Jenkins host

Step 4 - Execute SSH commands using Declarative pipeline

Use below snippet to run commands remotely

```
stage('SSH transfer') {
 script {
  sshPublisher(
   continueOnError: false, failOnError: true,
   publishers: [
    sshPublisherDesc(
     configName: "${env.SSH_CONFIG_NAME}",
     verbose: true,
     transfers: [
      sshTransfer(
       sourceFiles: "${path_to_file}/${file_name}, ${path_to_file}/${file_name}",
       removePrefix: "${path_to_file}",
       remoteDirectory: "${remote_dir_path}",
       execCommand: "run commands after copy?"
      )
     ])
   ])
 }
}
```

By default, the plugin makes the build "UNSTABLE" if there are errors. You can change this behavior by adding FailOnError: true, which tells it to fail the job if there are any problems. 

If you want to have more transfers or commands to run, the sshTransfer block can be repeatedly used as:

```
transfers:[
  sshTransfer(
    execCommand: "Run commands before copy?"
   ),
  sshTransfer(
    sourceFiles:"${path_to_file}/${file_name}, ${path_to_file}/${file_name}",
    removePrefix: "${path_to_file}",
    remoteDirectory: "${remote_dir_path}",
    execCommand: "run commands after copy?"
  )
])

```
### References:

* https://wiki.jenkins.io/display/JENKINS/Publish+Over+SSH+Plugin
* https://github.com/jenkinsci/publish-over-ssh-plugin
* http://www.linuxproblem.org/art_9.html


