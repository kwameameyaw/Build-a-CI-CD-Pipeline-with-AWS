<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a CI/CD Pipeline with AWS

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-codepipeline-updated)

**Author:** Kwame Ameyaw  
**Email:** kwameameyaw@aol.com

---

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codepipeline-updated_fbdetger)

---

## Introducing Today's Project!

In this project, I will demonstrate how to design, configure, and connect all stages of a CI/CD pipeline using AWS managed services, showing how code flows automatically from a GitHub repository through build and deployment. I’m doing this project to learn how real-world DevOps pipelines are structured, gain hands-on experience with AWS CI/CD services, and understand how automation improves reliability and deployment speed.

### Key tools and concepts

The services I used were AWS CodePipeline for orchestrating the CI/CD workflow, AWS CodeBuild for building and packaging the application, AWS CodeDeploy for deploying the application to EC2 instances and managing rollbacks, and GitHub as the source repository. Key concepts I learnt include how artifacts move between stages in a pipeline, how webhooks trigger automatic pipeline executions, the importance of automatic rollbacks for production stability, and how to trace commits and builds to ensure reliable, auditable deployments.

### Project reflection

This project took me approximately two and half hours, depending on setting up each service and troubleshooting configuration issues. The most challenging part was configuring CodeDeploy with the correct lifecycle hooks and ensuring the rollback mechanism worked as expected, because even small misconfigurations could prevent deployments or cause downtime. It was most rewarding to see a code change pushed to GitHub automatically flow through the pipeline and appear live in my web application, knowing that the CI/CD process I built was fully automated, reliable, and production-ready.

---

## Starting a CI/CD Pipeline

AWS CodePipeline is a fully managed continuous integration and continuous delivery (CI/CD) service that automates the build, test, and deployment phases of an application by orchestrating workflows across services like GitHub, CodeBuild, and CodeDeploy whenever code changes are detected.

CodePipeline offers different execution modes based on how pipeline executions are handled when multiple changes are detected at the same time. I chose the superseded execution mode so that when a new change is pushed, any in-progress pipeline execution is automatically stopped and replaced with the latest one. This ensures only the most recent code is built and deployed. Other options include Queued mode, which allows all executions to complete in order without canceling earlier runs.

A service role gets created automatically during setup so AWS CodePipeline has the permissions it needs to interact with other AWS services, such as pulling source code, triggering CodeBuild projects, deploying with CodeDeploy, and passing IAM roles securely during pipeline execution.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codepipeline-updated_gdnhtm)

---

## CI/CD Stages

The three stages I’ve set up in my CI/CD pipeline are Source, Build, and Deploy. While setting up each part, I learnt about how the source code is pulled from GitHub, how CodeBuild uses buildspec.yml to define repeatable build steps, and how CodeDeploy manages application lifecycle events using appspec.yml, deployment groups, and rollback strategies.

CodePipeline organizes the three stages into a single visual pipeline workflow, displayed as connected stages that execute from left to right. In each stage, you can see more details on the specific actions being performed, the input and output artifacts, execution status (success, failure, or in progress), and logs or links to the underlying services, such as GitHub commits in the Source stage, build logs in CodeBuild, and deployment details and lifecycle events in CodeDeploy.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codepipeline-updated_fbdetger)

---

## Source Stage

In the Source stage of AWS CodePipeline, the default branch tells CodePipeline which branch of your source repository to monitor for changes.

The Source stage is also where you enable webhook events, which allow CodePipeline to automatically start whenever a change occurs in your source repository.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codepipeline-updated_sergt)

---

## Build Stage

The Build stage sets up the environment where your source code is compiled, tested, and packaged into a deployable artifact using AWS CodeBuild.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codepipeline-updated_j1k2l3m4)

---

## Deploy Stage

The Deploy stage is where the built application is released to the target environment, turning a successful build into a running service.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codepipeline-updated_m4n5o6p7)

---

## Success!

Since my CI/CD pipeline gets triggered by code changes pushed to the configured GitHub branch via webhook events, I tested my pipeline by making a small code update, committing it, and pushing it to GitHub, then watching CodePipeline automatically pull the change, run the build in CodeBuild, and deploy the updated application through CodeDeploy.

The moment I pushed the code change, the pipeline automatically started running, showing each stage activating in sequence. The commit message under each stage reflects the exact GitHub commit that triggered that stage, making it easy to trace which version of the code is being sourced, built, and deployed as it moves through the pipeline.

Once my pipeline executed successfully, I checked my web application in a browser to verify that the latest code changes were live and functioning correctly, confirming that the pipeline had successfully moved the update from GitHub, through CodeBuild, and into deployment via CodeDeploy.

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codepipeline-updated_e1f2g3h4)

---

## Testing the Pipeline

In a project extension, I initiated a rollback on my deployment when I detected an issue with the latest release. Automatic rollback is important for quickly restoring the previous stable version of an application without manual intervention, minimizing downtime, preventing user-facing errors, and ensuring that production environments remain reliable and consistent even when a deployment fails.

During the rollback, the Source and Build stages are not re-executed because CodeDeploy only needs to revert the deployed application to the last known good version; it doesn’t need to rebuild or fetch the source again. I could verify this by checking the deploy stage in the pipeline, noticing that the input artifact for the Deploy stage reverted to the previous version while the Source and Build stages remained unchanged.

After rollback, the live web app reverted to the previous stable version that was running before the failed deployment, confirming that CodeDeploy successfully restored the last known good release. Also, the new line I added (<p>If you see this line, that means your latest changes are automatically deployed into production by CodePipeline!</p>) is now gone!

![Image](http://learn.nextwork.org/amused_green_smart_grape/uploads/aws-devops-codepipeline-updated_sdfgsdfgdf)

---

---
