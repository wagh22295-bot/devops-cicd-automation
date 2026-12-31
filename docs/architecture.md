# CI/CD Project Architecture

## Overview
This project implements an automated CI/CD pipeline using Jenkins, GitHub, Docker and Linux servers.

## Architecture Flow

Developer
   |
   v
GitHub Repository
   |
   v
Jenkins CI/CD Pipeline
   |
   v
Source Code Checkout
   |
   v
File Validation
   |
   v
Copy Files to Docker Server using SSH
   |
   v
Docker Image Build
   |
   v
Deploy Docker Container
   |
   v
Nginx Web Application

## Server Details

### Jenkins Server
- Operating System: Red Hat Enterprise Linux 10
- Role: CI/CD Pipeline Automation

### Docker Server
- Operating System: Rocky Linux
- Role: Docker Image Build and Container Deployment

## Application
- Web Server: Nginx
- Container Port: 80
- Host Port: 8080

## Automation
Jenkins monitors the GitHub repository using Poll SCM and automatically starts the pipeline when changes are detected.

## Deployment Method
SSH is used to transfer application files and execute Docker commands on the remote Docker server.
## Architecture Diagram

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[Jenkins CI/CD Pipeline]
    C --> D[Checkout Source Code]
    D --> E[Validate Files]
    E --> F[SSH File Transfer]
    F --> G[Remote Docker Server]
    G --> H[Docker Image Build]
    H --> I[Deploy Container]
    I --> J[Nginx Web Application]
    J --> K[Browser Access]
