# AWS EC2 Docker Deployment

## Project Overview
This project demonstrates how to deploy a sample web application using Docker and Nginx, with AWS EC2 as the planned hosting platform.

## Technologies Used
- AWS EC2
- Docker
- Nginx
- Linux
- Git and GitHub

## Project Structure

```text
aws-ec2-docker-deployment/
├── app/
│   └── index.html
├── Dockerfile
├── .dockerignore
└── README.md
```

## Docker Configuration

The Dockerfile uses Nginx Alpine to host the sample HTML application.

## Deployment Steps

1. Clone the GitHub repository.
2. Build the Docker image.
3. Run the Docker container.
4. Access the application through a browser.
5. Deploy the application on AWS EC2.

## Docker Commands

```bash
docker build -t devops-web-app:v1 .
docker run -d --name devops-web -p 8080:80 devops-web-app:v1
docker ps
```

Open http://localhost:8080 in your browser.

## Learning Objectives
- Docker image creation.
- Container management.
- Nginx web server deployment.
- AWS EC2 deployment concepts.

## Project Status
Local Docker deployment tested.
AWS EC2 deployment completed.
