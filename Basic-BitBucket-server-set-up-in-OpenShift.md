# Basic BitBucket server set up in OpenShift
_[Under construction]_
***
The purpose of the present document is to provide the basic steps carried out to set up a BitBucket server in OpenShift.
## Introduction
BitBucket is the Atlassian tool that extends the Git functionality, by adding integration with JIRA, Confluence, or Trello, as well as incorporates extra features for security or management of user accounts (See [BitBucket](https://www.atlassian.com/software/bitbucket/features)).

BitBucket server is the Atlassian tool that runs the BitBucket services (See [BitBucket server](https://www.atlassian.com/software/bitbucket/server)).

The followed approach has been not using command line, but OpenShift Web Console, by deploying the Docker image atlassian/bitbucket-server (available in [Docker Hub](https://hub.docker.com/r/atlassian/bitbucket-server/)) in the existing project Deployment.

## Prerequisites
- OpenShift up & running
- Atlassian account (with personal account key)

## Procedure
### Step 0: Log into our [OpenShift Web console](https://10.68.26.163:8443/console/logout)

### Step 1: Get into Development project

### Step 2: Deploy a new image to the project
