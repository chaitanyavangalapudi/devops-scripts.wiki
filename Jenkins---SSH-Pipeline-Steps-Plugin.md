Jenkins **SSH Pipeline Steps plugin** is very useful if you want to connect to a remote Linux machine and execute commands via Jenkins. This requires installation of two SSH related jenkins plugins **Credentials Plugin**, **Credentials Binding Plugin** plugins as prerequisites. We will discuss how to use **SSH Pipeline Steps Plugin** in Jenkins Declarative pipeline to deploy binaries to remote Deployment Box.

## Step#1 Install and Configure SSH Credentials Plugins

To add ssh credentials on Jenkins server UI, we need to have **Credentials Plugin** and **Credentials Binding Plugin** installed on Jenkins server. Log in to Jenkins and navigate to `System > Manage Jenkins > Manage Plugins`. Search for these two plugins in Available Plugins section, Install them and Restart Jenkins to make sure installations come into effect.

## Step#2 Install SSH Steps Plugin

Follow the above procedure and install **SSH Pipeline Steps plugin**, and restart Jenkins.

## Step#3  Setup communication with remote host via SSH

You need to create a public/private key pair as the Jenkins user on your Jenkins server, then copy the public key to the user you want to do the deployment with on your target server. The private key needs to be pasted in the Jenkins UI.

### Step#3.1 Generate SSH Public and Private Key Pair on Jenkins machine

Login to Jenkins box as Jenkins user using putty and run following command.

`ssh-keygen -f ~/.ssh/jenkins-privatekey-rsa -o -t rsa -b 4096 -C "Jenkins SSHkey"`

Type a strong passphrase and retype, Remember the passphrase for later use. Let us assume passphrase is "**passphrase2019**".

This will generate two files  jenkins-privatekey-rsa (Private Key), jenkins-privatekey-rsa.pub (Public Key)

### Step#3.2 Copy SSH Public Key file contents to Remote (Deployment) Box

Login to Remote machine as **deployment** user, and go to ** ~/.ssh** directory, open/create **authorized_keys** file and append the contents of **jenkins-privatekey-rsa.pub** file on the Jenkins box.

```
scp ~/.ssh/jenkins-privatekey-rsa.pub deployment@remotehost:~/
ssh deployment@remotehost
cd .ssh
cat ~/jenkins-privatekey-rsa.pub >> ~/.ssh/authorized_keys
```

### Step#3.3 Change permissions of authorized_keys on remote box

Make sure your .ssh directory has permissions **700** and your **authorized_keys** file has permissions **600** by Running below commands

```
chmod go-w ~/
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

## Step#4  Configure Credentials on Jenkins UI

Goto `Credentials >> Add Credentials >> SSH Username with private key` on Jenkins UI and add below configuration

* Select Scope as **Global** - so that this can be used by jobs
* Enter ID - **JenkinsDeploymentKey**
* Description - Deployment Private Key for Jenkins User
* Username - **Jenkins**
* Private Key - Enter Directly - Copy paste the contents of Jenkins **Private key** (/home/Jenkins/.ssh/jenkins-privatekey-rsa) into the Text Area
* Passphrase - Enter **passphrase2019**

**Note**: **SSH Credentials Plugin** no longer supports SSH credentials from files on the Jenkins master file system, neither user-specified file paths nor ~/.ssh. Existing SSH credentials of these kinds are migrated to "directly entered" SSH credentials. Refer link [https://jenkins.io/security/advisory/2018-06-25/#SECURITY-440](https://jenkins.io/security/advisory/2018-06-25/#SECURITY-440) for more details.

## Step#5  Configure SSH Server on Jenkins UI

Go to `Manage Jenkins >> Configure System >> SSH Servers` and Add Remote server details

* Name - deploy.mycompany.com
* HostName - deploy.mycompany.com
* UserName - **deployment**
* Remote Directory - /

Under "**Advanced**" Configuration Enter below information

Select **Use password authentication, or use a different key**

* Enter Passphrase / Password:  **passphrase2019**
* Key - Paste the contents of Jenkins **Private key** (/home/Jenkins/.ssh/jenkins-privatekey-rsa) into the Text Area

# Using SSH Pipeline Steps Plugin in Jenkins Declarative Pipeline



***

References:

* https://support.cloudbees.com/hc/en-us/articles/222838288-SSH-Credentials-Management-with-Jenkins
* https://wiki.jenkins.io/display/JENKINS/SSH+Credentials+Plugin
* https://jenkins.io/doc/book/using/using-credentials/
* https://github.com/jenkinsci/configuration-as-code-plugin/issues/305
* https://wiki.jenkins.io/display/JENKINS/SSH+Steps+Plugin
* https://github.com/jenkinsci/ssh-steps-plugin#pipeline-steps
* https://github.com/jenkinsci/ssh-steps-plugin#examples
* https://github.com/jenkinsci/ssh-steps-plugin#withcredentials
* https://engineering.cerner.com/blog/ssh-steps-for-jenkins-pipeline/
* https://linuxtechlab.com/how-to-easily-add-ssh-credentials-on-jenkins-server/
