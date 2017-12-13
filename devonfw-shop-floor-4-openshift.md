The **devonfw-shop-floor 4 OpenShift** is a solution based on the experience of priming Devonfw for OpenShift by RedHat.

![](./images/dsf4openshift/primed.jpg)

# Description

The complete OpenShift part of the **devonfw-shop-floor** involves several assets that will serve both from the point of view of creating the cluster and for the point of view of using it in **devonfw** projects.

![](./images/dsf4openshift/assets.png)

## 1. Documentation

These docs will serve as a user guide both for cluster admins and developers that actively use the environment.

### 1.1 Cluster Admins

How to set up the OpenShift Origin Cluster:
- Prerequisitesn (tools installed in remote machine)
- Execute `cluster-initial-setup.sh` script
- Install all CICD services in the cluster

### 1.2 Developers

How to use the complete environment during development, for example, by using the **Team Portal**.

## 2. OpenShift scripts

Both 2 will create the complete environment by creating the cluster, the Devonfw project and add the Team Portal to it and by installing every needed CICD service.

## 3. Team Portal

The **Team Portal** is an application that it's installed in the cluster with previous scripts that is intended to be use by every user. It contains options of quick-access to all services and an acceleration of the deployment by using this app instead of entering to the OpenShift dashboard and do it by yourself.

## 4. s2i Assets

Those assets will image streams in the cluster to easily and quickly deploy apps on it. Those are used by the **Team Portal** application.

## 5. openshift.json

This is the file that must be included in the root directory of the project you're going to deploy in the OpenShift cluster. It contains parameters that will be used by the **Team Portal** at the time of deployment (usually filled by someone with high role in the team i.e. a Team Leader).

# Architecture

![](./images/dsf4openshift/arch.png)

--

# Continue reading...

- [First setps](devonfw-shop-floor-4-openshift-firststeps)
- [Team Portal](devonfw-shop-floor-4-openshift-teamportal)
- Custom Services
    - BitBucket
        - [Server setup in OpenShift](BitBucket-Basic-server-setup-in-OpenShift)
        - [Extra configuration](BitBucket-Extra-server-configuration)
    - [Selenium Basic Grid](Selenium-Basic-Grid-setup-in-OpenShift)