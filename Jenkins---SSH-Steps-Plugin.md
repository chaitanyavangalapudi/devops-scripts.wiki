Jenkins SSH Steps Plugin is very useful if you want to connect to a remote Linux machine and execute commands.
This requires installation of SSH Credentials, SSH Credentials Binding plugins as prerequisites. We will discuss how to use SSH Steps plugins in Jenkins Declarative pipeline

# Step#1 Install and Configure SSH Credentials Plugins

To add ssh credentials on Jenkins server, we need to have ‘SSH Credentials’ plugin and **Credentials Binding Plugin ** installed on Jenkins server. Log in to Jenkins and navigate to `System > Manage Jenkins > Manage Plugins`. Search for these two plugins in Available Plugins section, Install them and Restart Jenkins to make sure installations come into effect.

# Step#2 Install and Configure SSH Steps Plugin

Follow the above procedure and install **SSH Steps Plugin**, and restart Jenkins.

# Step#3 Generate SSH Key Pair on Jenkins Box



SSH Credentials Plugin no longer supports SSH credentials from files on the Jenkins master file system, neither user-specified file paths nor ~/.ssh. Existing SSH credentials of these kinds are migrated to "directly entered" SSH credentials.

***

References:

* https://support.cloudbees.com/hc/en-us/articles/222838288-SSH-Credentials-Management-with-Jenkins
* https://wiki.jenkins.io/display/JENKINS/SSH+Credentials+Plugin
* https://github.com/jenkinsci/configuration-as-code-plugin/issues/305
* https://wiki.jenkins.io/display/JENKINS/SSH+Steps+Plugin
* https://github.com/jenkinsci/ssh-steps-plugin#pipeline-steps
* https://github.com/jenkinsci/ssh-steps-plugin#examples
* https://github.com/jenkinsci/ssh-steps-plugin#withcredentials
* https://engineering.cerner.com/blog/ssh-steps-for-jenkins-pipeline/
* https://linuxtechlab.com/how-to-easily-add-ssh-credentials-on-jenkins-server/
