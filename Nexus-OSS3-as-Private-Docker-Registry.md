When your application is dockerized, you need to host a private docker registry for your internal docker images.
You can pull and run Docker image of **registry** using docker-compose or you can use the private registry provided by **GitLab**.

In this article we will discuss how we can configure Nexus OSS3 as Private Docker Registry. We assume that Nexus OSS3 is already installed, up and running. We are going to discuss about exposing the URLs via HTTP Only.

Before performing below operations, login to Nexus3 UI as Administrator.

**Important to notice:** The Docker repository requires 2 different ports. We are going to use 8082 for pull from the proxy repository and 8083 for pull and push to the private repository.

# Step #1 create a private (hosted) repository for our private images
## Step # 1.1 Create Blob for private docker repository
Navigate to 

`Server Administration and Configuration >> Repository >> Blob Stores`

Select **Type** as "**File**", Enter a name of your choice - **private-docker-registry**  and create Blob Store. This will ensure that data for every repository will be in a different folder and organized properly.

## Step # 1.2 Configure Private Docker Registry

This will be used as the registry for the docker images that we create through build. 

Navigate to 

`Server Administration and Configuration >> Repository >> Repositories >> Create Repository`

Select "**docker(hosted)**" from the Options listed in the page.

* Enter Name as "**private-docker-repo**"
* Select **Online **
* Under Repository Connectors, enter HTTP port as **8083**
* Select - Under Docker Registry API Support >>  Enable Docker V1 API 
* Select - Under Blob Store >> **private-docker-registry** - Previously created Blob Store
* Select - Deployment Policy - ** Allow Redeploy**

Create Repository after selecting all these options. It will create a new private docker repository.


# Step #2 create a proxy repository pointing to Docker Hub

## Step # 2.1 Create Blob for docker proxy repository
Navigate to 

`Server Administration and Configuration >> Repository >> Blob Stores`

Select **Type** as "**File**", Enter a name of your choice - **docker-hub-proxy**  and create Blob Store. This will ensure that data for every repository will be in a different folder and organized properly.

## Step # 2.2 Configure Docker Hub Proxy

A repository that proxies everything you download from the official registry, Docker Hub. Next time you download the same dependency, it will be cached in your Nexus and docker pull will download the cached image very quickly.

Navigate to 

`Server Administration and Configuration >> Repository >> Repositories >> Create Repository`

Select "**docker(proxy)**" from the Options listed in the page.

* Enter Name as "**docker-hub-proxy**"
* Select **Online **
* Under Proxy >> Remote Storage >> Enter official docker Hub Repository  which is "**https://registry-1.docker.io/**"
* Select  Under Proxy >> Docker Index >> "Use Docker Hub"
* Select "Auto Blocking Enabled" 
* Select - Under Blob Store >> **docker-hub-proxy** - Previously created Blob Store for proxy
* Select - Negative Cache >> Not Found Cache enabled

Create Repository after selecting all these options. It will create a new proxy repository for Docker Hub.

# Step #3 create a group repository to provide all the above configured repositories under a single URL

This is optional step. The group repository will group all the above repositories and provide you a single URL to configure your clients to download docker images.

## Step # 3.1 Create Blob for docker group repository
Navigate to 

`Server Administration and Configuration >> Repository >> Blob Stores`

Select **Type** as "**File**", Enter a name of your choice - **docker-group-repo**  and create Blob Store. This will ensure that data for every repository will be in a different folder and organized properly.

## Step # 3.2 Create docker group repository as conglomeration of previously created repos

Navigate to 

`Server Administration and Configuration >> Repository >> Repositories >> Create Repository`

Select "**docker(group)**" from the Options listed in the page.

* Enter Name as "**docker-group-repo**"
* Select **Online **
* Under Repository Connectors, enter HTTP port as **8082**
* Select - Under Blob Store >> **docker-group-repo** - Previously created Blob Store for proxy
* Under Group >> Member Repositories >> add previously created repositories namely  **private-docker-repo, docker-hub-proxy**

Create repository will create group docker repo. You can create as many repositories as you need and group them all in the group repo. This step is actually optional to use Nexus 3 as a Docker repository, because we can stick to pulling and pushing to the proxy and hosted repositories.

# Client Configuration to use the configured Docker Repositories

References:

***
* https://blog.sonatype.com/using-nexus-3-as-your-repository-part-3-docker-images
