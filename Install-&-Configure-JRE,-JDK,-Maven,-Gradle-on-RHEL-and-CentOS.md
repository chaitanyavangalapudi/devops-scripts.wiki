In this article we will discuss on installing OpenJDK only, not Oracle one.

## Installation of Java8

Make sure you login to the development of Jenkins box as root and run following commands. You can also run as user with sudo privileges (add sudo before the yum command)

### Install OpenJDK 8 JDK
You can install OpenJDK using yum by typing the following command on Development and Jenkins machine:

`sudo yum install java-1.8.0-openjdk-devel`

After this export JAVA_HOME environment variable by adding below lines to your /etc/profile or user specific .bash_profile file.

```
export JAVA_HOME=/usr/java/jdk1.8.0_161
export PATH=$PATH:$JAVA_HOME/bin
```

### Install OpenJDK 8 JRE

You can install OpenJDK 8 JRE using yum by typing the following command on deployment machines:

`sudo yum install java-1.8.0-openjdk`

**References:**

* https://linuxize.com/post/install-java-on-centos-7/
* https://www.digitalocean.com/community/tutorials/how-to-install-java-on-centos-and-fedora


***

