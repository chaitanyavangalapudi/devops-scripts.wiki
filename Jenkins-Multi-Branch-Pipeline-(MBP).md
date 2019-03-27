The Multi Branch Pipeline (MBP) allows you to automatically create a pipeline for all branches on SCM repository. MBP works using a Jenkinsfile that is checked-in along with your source code. A Jenkinsfile is nothing but a pipeline script that defines your CI/CD pipeline. Also the MBP is designed to trigger a build whenever there is a code push on any of the branches on your Git repository.

Install below plugins which will be useful in executing Jenkins Declarative pipeline script for MBP.

* **Pipeline: SCM Step**
* **Pipeline: Declarative**
* **Pipeline: Multibranch**
* **Pipeline: Multibranch with defaults**
* **Multibranch Job Tear Down Plugin**




Follow the instructions specified at [https://jenkins.io/doc/book/pipeline/multibranch/](https://jenkins.io/doc/book/pipeline/multibranch/) to create Multi Branch Pipeline for your project.




***

**References:**

* https://jenkins.io/doc/book/pipeline/multibranch/
* https://jenkins.io/doc/tutorials/build-a-multibranch-pipeline-project/

