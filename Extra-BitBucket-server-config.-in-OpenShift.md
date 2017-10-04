# Additional bitBucket server configuration in OpenShift
_[Under construction]_
***
The purpose of the present document is to provide the basic steps carried out to improve the configuration of BitBucket server in OpenShift.

The improved configuration consists on:
- Persisten Volume Claims
- Health Checks

## Persisten Volume Claims.
Please notice that the BitBucket server container does not use persistent volume claims by default, which means that the data (e.g.: BitBucket server config.) will be lost from one deployment to another.
![](./images/bitbucket/xtraconfig/pvc0.png)
**It is very important to create a persisten volume claim in order to prevent the mentioned loss of data.**

### Step 1: Add storage
![](./images/bitbucket/xtraconfig/pvc1.png)

### Step 2: Select the appropriate storage, or create it from scratch in necessary
![](./images/bitbucket/xtraconfig/pvc2.png)

### Step 3: Introduce the required information
- **Path** as it is specified in the [BitBucket server Docker image](https://hub.docker.com/r/atlassian/bitbucket-server/) (/var/atlassian/application-data/bitbucket)
- **Volume name** with a unique name to clearly identify the volume
![](./images/bitbucket/xtraconfig/pvc3.png)

### The change will be inmediately applied
![](./images/bitbucket/xtraconfig/done.png)