# Automated CI/CD Pipeline Using Jenkins & Docker

## Project Overview
This project demonstrates an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins, GitHub, Docker, and Linux.

Whenever code changes are pushed to the GitHub repository, Jenkins automatically detects the changes, pulls the latest source code, builds a Docker image, and deploys the web application on a separate Linux server.

## Technologies Used
- Red Hat Enterprise Linux (RHEL 10)
- Git & GitHub
- Jenkins
- Docker
- Nginx
- SSH
- Shell Scripting

## Project Architecture

Developer → GitHub → Jenkins → Docker Build → Remote Docker Server → Nginx Web Application

## Key Features
- Automated CI/CD pipeline using Jenkins.
- GitHub integration for source code management.
- Automatic build triggering using Jenkins Poll SCM.
- Docker image creation using Dockerfile.
- Remote deployment using SSH.
- Nginx-based web application hosting.
- Automatic container restart configuration.

## Project Structure

```text
devops-cicd/
├── index.html
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## Application Access

The application is deployed on a remote Docker server and accessed through:

`http://192.168.152.140:8080`

## Deployment Workflow
1. Developer pushes code changes to GitHub.
2. Jenkins detects repository changes.
3. Jenkins checks out the latest code.
4. Pipeline validates project files.
5. Project files are copied to the Docker server using SSH.
6. Docker builds the application image.
7. Existing container is replaced with the new deployment.
8. Nginx serves the updated web application.

## Learning Outcomes
- Practical experience with CI/CD automation.
- Jenkins Pipeline configuration.
- Git and GitHub integration.
- Docker image building and container deployment.
- Linux server administration and SSH-based remote operations.

## Author
**Prashant Wagh**

GitHub: https://github.com/wagh22295-bot
