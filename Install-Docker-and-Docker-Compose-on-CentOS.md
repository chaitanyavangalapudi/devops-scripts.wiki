# Install Docker

If your machine is behind corporate firewall, run below commands to export proxy environment variable
This is for user: username, password: passwd123$

```
export http_proxy=http://username:passwd123\$@192.168.2.23:8080
export https_proxy=http://username:passwd123\$@192.168.2.23:8080
```

Run below commands to install docker:

```
yum install -y yum-utils device-mapper-persistent-data lvm2
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum-config-manager --enable docker-ce-edge
yum-config-manager --enable docker-ce-testing
yum makecache fast
yum install docker-ce docker-ce-cli containerd.io -y
systemctl start docker
systemctl enable docker
docker --version
systemctl statu docker
```

# Install Docker-Compose

```
curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)"  > /usr/bin/docker-compose
chmod +x /usr/bin/docker-compose
```

Follow the matrix specified at [https://github.com/docker/compose/releases](https://github.com/docker/compose/releases)
to install docker-CE version and corresponding docker-compose version accordingly. 

Change the version of Docker-Compose specified above (1.24.0) as required.

***

**References:**

* https://docs.docker.com/install/linux/docker-ce/centos/
* https://github.com/docker/compose/releases
* https://docs.docker.com/compose/install/