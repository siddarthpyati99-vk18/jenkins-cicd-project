# Jenkins + Docker CI/CD Pipeline on AWS EC2

## Project Overview

This project demonstrates an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins, Docker, GitHub, and AWS EC2.

Whenever new code is pushed to GitHub, Jenkins detects the changes, builds a Docker image, verifies the image, and deploys the application inside a Docker container.

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Jenkins
- Docker
- Git and GitHub
- Nginx
- HTML

## Project Architecture

GitHub → Jenkins → Docker Image Build → Image Testing → Container Deployment on EC2

## Pipeline Stages

1. **Checkout:** Retrieves source code from GitHub.
2. **Build:** Builds a Docker image using the Dockerfile.
3. **Test:** Verifies that the Docker image was successfully created.
4. **Deploy:** Runs the application inside a Docker container.

## Docker Configuration

The application uses Nginx as its web server.

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## Run the Application

Build the Docker image:

```bash
docker build -t my-web-app .
```

Run the container:

```bash
docker run -d -p 8080:80 --name my-web-app my-web-app
```

Open `http://localhost:8080` in your browser.

## Jenkins Automation

Jenkins uses a declarative Jenkinsfile to automate the CI/CD workflow.

Poll SCM is configured to check GitHub for changes every five minutes.

## Project Outcome

Successfully implemented an automated pipeline that builds, tests, and deploys a Dockerized web application on AWS EC2.

## Project Screenshots

### Jenkins Pipeline
![Jenkins Pipeline](screenshots/jenkins-console-output.png)

### Jenkins Pipeline Stages
![Jenkins Pipeline Stages](screenshots/cid-cd-project-steps(stages).png)

### Docker Container
![Docker Container](screenshots/docker-container.png)

### Deployed Application
![Deployed Website](screenshots/deployed-website.png)

## Author

Siddarth Pyati

GitHub: https://github.com/siddarthpyati99-vk18
