Automated Docker CI/CD Pipeline with GitHub Actions and AWS ECS Fargate

A containerized application delivery project demonstrating automated testing, Docker image publishing, and AWS cloud deployment.

"Docker" (https://img.shields.io/badge/Docker-Containerization-blue)
"GitHub Actions" (https://img.shields.io/badge/GitHub_Actions-CI%2FCD-black)
"AWS" (https://img.shields.io/badge/AWS-ECS%20%7C%20ECR-orange)
"Python" (https://img.shields.io/badge/Python-Flask-yellow)

1. Project Overview

This project involved building and deploying a Python Flask application using Docker, GitHub Actions, Docker Hub, Amazon Elastic Container Registry (ECR), and Amazon Elastic Container Service (ECS) with AWS Fargate.

The project addresses the repetitive manual processes involved in application testing, container image creation, publishing, and deployment.

The objective was to establish a repeatable application delivery workflow that improves consistency, reduces manual intervention, and demonstrates practical DevOps and cloud engineering skills.

Project details

- Application: Python Flask API
- Cloud provider: Amazon Web Services (AWS)
- Deployment platform: Amazon ECS Fargate
- AWS Region: Europe (Stockholm), "eu-north-1"

2. Architecture

The workflow connects source code management, automated testing, containerization, image publishing, and cloud deployment.

CI/CD Workflow

1. Code is pushed to GitHub.
2. GitHub Actions triggers the configured workflow.
3. Pytest executes automated application tests.
4. Docker builds the application image.
5. The image is published to Docker Hub.
6. The deployment image is stored in Amazon ECR.
7. Amazon ECS deploys and runs the container using AWS Fargate.
8. The deployed application is accessed and validated.

Architecture Diagram
![CI/CD Architecture](screenshots/automated-docker-cicd-architecture.png)

3. Technologies and Engineering Decisions

Technology| Purpose and reason for selection
Python and Flask| Develop a lightweight web application and API
Pytest| Automate application functionality tests
Git and GitHub| Version control and source code management
Docker| Package the application and dependencies into a portable container
GitHub Actions| Automate testing, building, and image publishing
Docker Hub| Publish and distribute the container image
Amazon ECR| Store container images for AWS deployment
Amazon ECS| Manage container deployment and services
AWS Fargate| Run containers without managing EC2 servers
AWS IAM| Manage permissions and access to AWS resources

Key engineering decision: Docker was used to ensure consistent application packaging, while GitHub Actions provided workflow automation. Amazon ECS Fargate was selected to run the containerized application without managing underlying servers.

4. Application Development and Containerization

A Python Flask application was developed and packaged using Docker.

Implementation:

- Created the Flask application and application routes.
- Configured the required Python dependencies.
- Created a Dockerfile.
- Built the Docker image.
- Ran the container locally.
![Flask Application Running Locally](screenshots/flask-app-localhost-running.png)

- Tested application accessibility through the browser.
![Flask Application Browser Test](screenshots/flask-app-browser-test.png)

Automated tests were implemented using Pytest to validate the home route and health endpoint.

Validation evidence:


Automated application tests completed successfully.

![Docker Build](screenshots/docker-image-build-success.png)

Successful Docker image build.

"Docker Container" (screenshots/docker-container-running.png)

Application running inside a Docker container.

5. CI/CD Automation with GitHub Actions

GitHub Actions was configured to automate the application validation and container image publishing process.

Workflow stages:

- Trigger workflow on repository changes.
- Set up the Python environment.
- Install application dependencies.
- Run automated tests using Pytest.
- Build the Docker image.
- Authenticate with Docker Hub.
- Publish the container image.

The configured workflow completed successfully after resolving an initial Docker Hub authentication issue.

GitHub Actions evidence:
![Initial GitHub Project Upload](screenshots/github-initial-project-upload.Png)
![GitHub Actions](screenshots/github-actions-ci-success.png)

Successful GitHub Actions workflow execution.

6. Docker Hub Image Publishing

Docker Hub was used to publish the successfully built application image.

- Username: "utobocharity"
- Repository: "Flask-cicd-app"

"View Docker Hub Repository" (https://hub.docker.com/r/utobocharity/flask-cicd-app)

![Docker Hub](screenshots/dockerhub-image-pushed.png)

Published application container image.

7. AWS Deployment: ECR and ECS Fargate

The containerized Flask application was deployed to AWS using Amazon ECS with the Fargate launch type.

AWS services:

- Amazon ECR: Stored the application container image.
- Amazon ECS: Managed the container deployment.
- AWS Fargate: Provided serverless container compute.
- AWS IAM: Managed access permissions.

Deployment configuration:

Configuration| Value
Region| "eu-north-1"
Region name| Europe (Stockholm)
Container platform| Amazon ECS
Launch type| AWS Fargate
Image registry| Amazon ECR

Deployment process:

1. Configured the Amazon ECR repository.
2. Prepared the ECS task definition.
3. Configured the Fargate service.
4. Configured networking and security group settings.
5. Deployed the application container.
6. Verified the running application through its endpoint.

The deployment was successfully completed and validated. AWS resources were subsequently cleaned up to avoid unnecessary ongoing charges.

Deployment evidence:

"Amazon ECR" (screenshots/aws-ecr-repository.png)

Application image stored in Amazon ECR.
![ECS Task Definition Created](screenshots/ecs-task-definition-created.png)

"ECS Fargate Deployment" (screenshots/ecs-service-running.png)

ECS Fargate deployment evidence.

![Application Deployed](screenshots/aws-ecs-flask-app-live.png)

Application successfully accessed through its deployment endpoint.

8. Challenges Encountered and Solutions

Challenge| Root cause| Resolution
Flask application import failure| Application structure and import configuration conflict| Corrected the application structure and imports
Docker build delays| Initial image build process took longer than expected| Used a clean Docker build and validated the resulting image
Docker Hub publishing failure| Incorrect Docker Hub username in workflow configuration| Corrected the username and updated the workflow configuration
ECS deployment configuration| Required correct task definition, image, networking, and service settings| Configured the required AWS resources and validated the deployment

These issues were resolved, and the application was successfully tested, containerized, published, and deployed.

9. Key Skills Demonstrated

- Docker containerization
- CI/CD pipeline implementation
- GitHub Actions automation
- Automated testing with Pytest
- Docker Hub image publishing
- Amazon ECR image management
- Amazon ECS Fargate deployment
- AWS IAM and networking configuration
- Application and deployment troubleshooting

10. Project Outcome

Successfully implemented a containerized Flask application delivery workflow integrating automated testing, Docker image creation, container image publishing, and AWS cloud deployment.

The project demonstrates practical experience connecting application development, CI/CD automation, container management, and cloud infrastructure.

Project Links

- GitHub: "Automated Docker CI/CD Pipeline" (https://github.com/Charity-Utobo/automated-docker-cicd-pipeline)
- Docker Hub: "Flask-cicd-app" (https://hub.docker.com/r/utobocharity/flask-cicd-app)

---

Hands-on Cloud and DevOps Engineering Portfolio Project.
