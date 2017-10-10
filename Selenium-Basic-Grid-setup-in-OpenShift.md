# Basic Selenium Grid setup in OpenShift
_[Under construction]_
***
The purpose of the present document is to provide the basic steps carried out to setup a Selenium Grid (Hub + Nodes) in OpenShift.
## Introduction
Selenium is a tool to automate web browser across many platforms. It allows the automation of the testing in many different browsers, operating systems, programing laguages, or testing frameworks. (for further information pelase see [Selenium](http://www.seleniumhq.org/))

Selenium Grid is the platform provided by Selenium in order to perform the execution of tests in parallel and in a distributed way.

It basically consists on a Selenium Server (also known as hub or simply server) which redirects the requests it receives to the appropriate node (Firefox node, Chrome node, ...) depending on how the Selenium WebDriver is configured or implemented (See [Selenium Doc.](http://www.seleniumhq.org/docs/))

### Additional documentacion:
- [https://www.tutorialspoint.com/selenium/selenium_grids.htm](https://www.tutorialspoint.com/selenium/selenium_grids.htm) 
- [http://www.softwaretestinghelp.com/selenium-ide-download-and-installation-selenium-tutorial-2/](http://www.softwaretestinghelp.com/selenium-ide-download-and-installation-selenium-tutorial-2)
- [https://examples.javacodegeeks.com/enterprise-java/selenium/selenium-standalone-server-example/](https://examples.javacodegeeks.com/enterprise-java/selenium/selenium-standalone-server-example)
- [https://tripleqa.com/2016/09/26/hello-world-selenium/](https://tripleqa.com/2016/09/26/hello-world-selenium)
- [http://queirozf.com/entries/selenium-hello-world-style-tutorial](http://queirozf.com/entries/selenium-hello-world-style-tutorial)

## Prerequisites
- OpenShift up & running

## Procedure
The present procedure is divided into two different main parts:
- First part: Selenium Hub (server) installation
- Second part: Selenium node installation (Firefox & Chrome)

### Selenium Hub installation
The followed approach consists on deploying new image from the OpenShift WenConsole.

The image as well as its documentation and details can be found at [Selenium Hub Docker Image](https://hub.docker.com/r/selenium/hub/)

#### Step 1: Deploy Image
![](./images/selenium/hub/step1.png)

#### Step 2: Image Name
As it is specified in the [documentation](https://hub.docker.com/r/selenium/hub/) _(selenium/hub)_

_(Please notice that, as it is described in the additional documentation of the above links, the server will run by default on **4444** port)_
![](./images/selenium/hub/step2.png)

#### Step 3: Introduce the appropriate resource name
_(selenium_hub in this case)_

_(No additional config. is required by the moment)_
![](./images/selenium/hub/step3a.png)


Once the image is deployed, you will be able to check & review the config. of the container. Please notice by, by default, **no route is created for external traffic**, hence the application (the selenium server or hub) is not reachable from outside the cluster
![](./images/selenium/hub/step3b.png)

#### Step 4: Create a route for external traffic
![](./images/selenium/hub/step4.png)

#### Step 5: Change the default config. if necessary
![](./images/selenium/hub/step5.png)

#### DONE !!
The Selenium Server is now accesible from outside the cluster. Click on the link of the route and you will be able to see the server home page.
![](./images/selenium/hub/done1.png)

#### console/view config to see the default server config.
Please notice that the server is not detecting any node up & running, since we have not yet installed none of them.
![](./images/selenium/hub/done2.png)

### Selenium Node Firefox installation
_(Same steps apply for Selenium Node Chrome with the selenium/node-chrome Docker image)_

The key point of the nodes installation is to specify the host name and port of the hub. If this step is not correctly done, the container will be setup but the application will not run.