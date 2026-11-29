# Jenkins CI/CD Pipeline

An automated CI/CD pipeline built with **Jenkins**, **Docker**, and **Nginx** to build and deploy a static HTML/CSS website from GitHub.

## Workflow
`GitHub (main)` -> `Jenkins Pipeline` -> `Docker Build` -> `Nginx Container (Port 8081)`

## Tech Stack
- **CI/CD:** Jenkins (`Jenkinsfile`)
- **Container:** Docker & Nginx (`nginx:alpine`)
- **Frontend:** HTML5, CSS3

## Pipeline Stages
1. **Checkout:** Pulls code from GitHub `main` branch.
2. **Build:** Builds the `jenkins-cicd-app` Docker image.
3. **Deploy:** Runs the Nginx container on port `8081`.
