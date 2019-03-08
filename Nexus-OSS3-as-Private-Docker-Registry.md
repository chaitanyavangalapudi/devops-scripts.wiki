When your application is dockerized, you need to host a private docker registry for your internal docker images.
You can pull and run image of registry using docker-compose or you can use the private registry provided by GitLab.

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

## Step # 1.3
# Step #2 create a proxy repository pointing to Docker Hub


# Step #3 create a group repository to provide all the above configured repositories under a single URL




References:

***
* https://blog.sonatype.com/using-nexus-3-as-your-repository-part-3-docker-images
