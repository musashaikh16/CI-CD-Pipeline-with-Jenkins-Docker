# CI/CD Pipeline with Jenkins & Docker

An automated CI/CD pipeline built using **Jenkins** and **Docker** that pulls source code from GitHub, builds a custom **Nginx** Docker image, and deploys a containerized web application automatically.

## Architecture & Workflow

GitHub Repository --> Jenkins Pipeline --> Docker Build --> Nginx Container (Port 8081)

1. **Checkout:** Jenkins pulls the latest code from the `main` branch of this GitHub repository.
2. **Build Docker Image:** Builds a lightweight `nginx:alpine` based Docker image (`jenkins-cicd-app`).
3. **Deploy Container:** Stops and removes any existing container (`web-app`) and launches a fresh container mapped to host port `8081`.

## Project Structure

- `index.html` / `style.css` — Static frontend web application
- `Dockerfile` — Container build instructions using `nginx:alpine`
- `Jenkinsfile` — Declarative Jenkins pipeline (`Checkout`, `Build Docker Image`, `Deploy Container`)

## Key Troubleshooting Solved (Windows + Docker Desktop)

- **Issue:** Jenkins runs as a Windows `Local System` service and could not locate the user-installed `docker.exe` binary or access the Docker daemon.
- **Resolution:** Configured Docker Desktop to expose the local daemon on `tcp://localhost:2375` (`DOCKER_HOST`) and explicitly mapped the Docker CLI executable path in the `Jenkinsfile` environment block.

## Proof of Execution

### 1. Successful Jenkins Pipeline Build (#5)
![Jenkins Build Success](screenshots/jenkins-build.png)

### 2. Live Web Application Running in Docker Container (`localhost:8081`)
![Live Website](screenshots/live-website.png)
