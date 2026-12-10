# DevOps Task 1 – CI/CD Pipeline

## Project Overview
This project demonstrates an automated CI/CD pipeline using GitHub Actions and Docker.

## Technologies Used
- Node.js
- GitHub
- GitHub Actions
- Docker
- DockerHub

## Application Features
- Simple Node.js web application.
- Runs on port 3000.
- Automated testing using npm.
- Docker image creation.
- Automated Docker image push to DockerHub.

## CI/CD Workflow
1. Developer pushes code to the GitHub main branch.
2. GitHub Actions automatically starts the workflow.
3. Node.js environment is configured.
4. Dependencies are installed.
5. Application tests are executed.
6. Docker image is built.
7. GitHub Actions logs in to DockerHub using repository secrets.
8. Docker image is pushed to DockerHub.

## DockerHub Repository
`avinashbuchiraju19/devops-task-1`

## Conclusion
Successfully implemented an automated CI/CD pipeline using GitHub Actions and Docker.
