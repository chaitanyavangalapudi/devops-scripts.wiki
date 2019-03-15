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
