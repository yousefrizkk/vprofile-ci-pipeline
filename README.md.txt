# 📝 Documentation: How to Run the VProfile Project

## ☁️ Cloud Infrastructure
This CI pipeline was deployed on AWS using multiple EC2 instances:
- Jenkins EC2 instance
- SonarQube EC2 instance
- Nexus EC2 instance

All services were configured and connected using private IP communication within the same VPC.

## 1️⃣ Overview

This Jenkins pipeline integrates the following DevOps tools:

- **SonarQube**: code quality analysis and Quality Gates.
- **Maven**: build and package the project.
- **Nexus Repository**: store and share artifacts.
- **Slack**: notifications for build success or failure.

The pipeline includes stages for:

1. Fetch code from GitHub.
2. Build project and archive artifacts.
3. Run unit tests.
4. Checkstyle analysis.
5. SonarQube analysis & Quality Gate.
6. Upload WAR file to Nexus.
7. Send Slack notifications.

---

## 2️⃣ Prerequisites

Before running the pipeline:

1. **Jenkins**
    - Install plugins: `Pipeline`, `Nexus Artifact Uploader`, `Slack Notification`, `SonarQube Scanner`.
    - Add Maven and JDK installations (`maven3.9`, `JDK17`) in `Manage Jenkins → Global Tool Configuration`.
2. **SonarQube**
    - Setup SonarQube server:
        - `Manage Jenkins → SonarQube servers → Add`
        - Server URL: `http://<sonarqube-private-ip>:80`
        - Add authentication token (user token created in SonarQube).
3. **Nexus**
    - Create Maven hosted repository:
        - Repository name: `vprofile-repo`.
    - Add credentials in Jenkins (Username & Password):
        - ID: `nexuslogin`.
4. **Slack**
    - Create workspace `rizktech`.
    - Add **Jenkins CI app** to channel `#social`.
    - Add Jenkins Slack credentials (token) in `Manage Jenkins → Configure System → Slack`.

---

## 3️⃣ How to Run the Pipeline

1. **Create a new Pipeline job** in Jenkins.
2. Paste the provided **Jenkinsfile** into the Pipeline script section.
3. Adjust the following if necessary:
    - `git branch` and `git URL`.
    - `nexusUrl` → your private Nexus IP:Port.
    - `SonarQube` scanner and server names.
4. Build the job (`Build Now`).
5. Jenkins will execute the stages sequentially:
    - Fetch code → Build → Unit Test → Checkstyle → SonarQube → Quality Gate → Upload to Nexus → Slack notification.

---

## 4️⃣ Quality Gate & SonarQube Settings

1. Create **Quality Gate**: `vprofile-QG` in SonarQube.
2. Condition: `Bugs < 10`.
3. Assign the Quality Gate to `vprofile` project.
4. Create **Webhook** for Jenkins:
    
    ```
    Name: jenkins-ci-webhook
    URL: http://<jenkins-private-ip>/sonarqube-webhook
    ```
    

---

## 5️⃣ Slack Notifications

- Notifications are sent to channel `#social` on:
    - **Success:** green (good) message.
    - **Failure:** red (danger) message.
- Uses `COLOR_MAP` variable in Jenkinsfile.

## CI/CD Flow
GitHub → Jenkins → SonarQube → Nexus → Slack

> ⚠️ Note:
> Do not hardcode credentials in Jenkinsfile.
> Always use Jenkins Credentials Manager.
