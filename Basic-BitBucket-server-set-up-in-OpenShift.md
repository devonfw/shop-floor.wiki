# Basic BitBucket server set up in OpenShift
_[Under construction]_
***
The purpose of the present document is to provide the basic steps carried out to set up a BitBucket server in OpenShift.
## Introduction
BitBucket is the Atlassian tool that extends the Git functionality, by adding integration with JIRA, Confluence, or Trello, as well as incorporates extra features for security or management of user accounts (See [BitBucket](https://www.atlassian.com/software/bitbucket/features)).

BitBucket server is the Atlassian tool that runs the BitBucket services (See [BitBucket server](https://www.atlassian.com/software/bitbucket/server)).

The followed approach has been not using command line, but OpenShift Web Console, by deploying the Docker image **atlassian/bitbucket-server** (available in [Docker Hub](https://hub.docker.com/r/atlassian/bitbucket-server/)) in the existing project **Deployment**.

## Prerequisites
- OpenShift up & running
- Atlassian account (with personal account key). Not required for OpenShift, but for the initial server configuration.

## Procedure
### Step 0: Log into our [OpenShift Web console](https://10.68.26.163:8443/console/logout)

### Step 1: Get into Development project

### Step 2.1: Deploy a new image to the project

### Step 2.2: Introduce the image name (available in [Docker Hub](https://hub.docker.com/r/atlassian/bitbucket-server/)) and search
Image name: **atlassian/bitbucket-server**

### Step 2.3: Leave by the moment the default config. as it is enough for the basic set up. Press Create

### Step 2.4: Copy the oc commands in case is required to work via command line, and Go to overview

### Step 2.5: Wait until OpneShift deploy and starts up the image. All the info will be available.
Please notice that there are no pre-configured routes, hence the application is not accessible from outside the cluster.

### Step 3: Create a route in order for the application to be accessible from outside the cluster. Press Create
Please notice that there are different fields that can be specified (hostname, port). If required, the value of those fields can be modified later.

Leave by the moment the default config. as it is enough for the basic set up.

The route for external traffic is now available.

***
Now the BitBucker server container is up & running in our cluster.

The below steps correspond to the basic configuration of our BitBucket server

***

