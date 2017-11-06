# Jenkins - Sonarqube integration

First thing is installing both tools by, for example, Docker or Docker Compose. Then, we have to think about how both tools should collaborate to create a more efficient Continuous Integration process.

Once our project's pipeline is triggered (it could also be triggered in a fancy way, such as when a merge to the `develop` branch is done).

## 1. Jenkins SonarQube plugin

Typically in those integration cases, Jenkins plug-in installations become a **must**. Let's look for some available SonarQube plug-in(s) for Jenkins:

![./images/jenkins-sonarqube/jenkins-sonarqube-plugin.png](./images/jenkins-sonarqube/jenkins-sonarqube-plugin.png)

## 2. SonarQube token

Once installed let's create a **token** in SonarQube so that Jenkins can communicate with it to trigger their Jobs. Once we install SonarQube in our CI/CD machine (ideally a remote machine) let's login with `admin/admin` credentials:

![./images/jenkins-sonarqube/sonarqube-login.png](./images/jenkins-sonarqube/sonarqube-login.png)

Afterwards, SonarQube itself asks you to create this token we talked about (the name is up to you):

![](./images/jenkins-sonarqube/sonarqube-token-name.png)

Then a token is generated:

![](./images/jenkins-sonarqube/sonarqube-token-generation.png)

You click in "continue" and the token's generation is completed:

![](./images/jenkins-sonarqube/sonarqube-token-done.png)

## 3. Jenkins SonarQube Server setup

Now we need to tell Jenkins where is SonarQube and how to communicate with it. In `Manage Jenkins >  Configure Settings`. We add a name for the server (up to you), where it is located (URL), version and the Server authentication token created in point 2.

![](./images/jenkins-sonarqube/jenkins-sonarqube-server-setup.png)

## 4. Jenkins SonarQube Scanner

Install a SonarQube Scanner as a Global tool in Jenkins to be used in the project's pipeline.

![](./images/jenkins-sonarqube/jenkins-sonarqube-scanner.png)

## 5. Pipeline code

Last step is to add the SonarQube process in our project's Jenkins pipeline. The following code will trigger a SonarQube process that will evaluate our code's quality looking for bugs, duplications, and so on.

```
    stage 'SonarQube Analysis'
        def scannerHome = tool 'SonarQube scanner';
        sh "${scannerHome}/bin/sonar-scanner \
             -Dsonar.host.url=http://url-to-your-sq-server:9000/ \
             -Dsonar.login=[SONAR_USER] -Dsonar.password=[SONAR_PASS] \
             -Dsonar.projectKey=[PROJECT_KEY] \
             -Dsonar.projectName=[PROJECT_NAME] -Dsonar.projectVersion=[PROJECT_VERSION] \
             -Dsonar.sources=. -Dsonar.java.binaries=. \
             -Dsonar.java.source=1.8 -Dsonar.language=java"
    
```

## 6. Results

After all this, you should end up having something like this in Jenkins:

![](./images/jenkins-sonarqube/jenkins-sonarqube-feedback.png)

And in SonarQube:

![](./images/jenkins-sonarqube/sonarqube-project-result.png)