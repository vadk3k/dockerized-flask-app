# Dockerized Flask Application Deployment

## Project Overview

This project demonstrates how to build and containerize a simple Python Flask web application using Docker.

The application was packaged into a Docker image and run as a Docker container locally.

## Technologies Used

- Python
- Flask
- Linux
- Docker
- Git
- GitHub
- Docker Hub

## Project Structure

```text
dockerized-flask-app/
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
````

## How It Works

The Flask application is packaged into a Docker image using a Dockerfile.

The Docker image contains the application code, Python environment, and required dependencies.

The image is then used to create and run a Docker container.

```text
Flask Application
       ↓
   Dockerfile
       ↓
  Docker Image
       ↓
Docker Container
       ↓
 Flask Web App
```

## Build the Docker Image

```bash
docker build -t dockerized-flask-app .
```

## Run the Container

```bash
docker run -d -p 5000:5000 --name flask-app dockerized-flask-app
```

The application can then be accessed at:

```text
http://localhost:5000
```

## Useful Docker Commands

Check running containers:

```bash
docker ps
```

View container logs:

```bash
docker logs flask-app
```

Stop the container:

```bash
docker stop flask-app
```

Start an existing container:

```bash
docker start flask-app
```

List Docker images:

```bash
docker images
```

## Git and GitHub

Git was used for version control, and GitHub was used to store and manage the project source code.

The `.gitignore` file was used to prevent unnecessary local files such as the Python virtual environment from being uploaded.

## Docker Hub

The Docker image for this project is published on Docker Hub.

[View Docker Image on Docker Hub](https://hub.docker.com/repository/docker/angineh/dockerized-flask-app)

## What I Learned

* Creating a Python Flask application
* Managing Python dependencies with `requirements.txt`
* Creating a Dockerfile
* Building Docker images
* Running Docker containers
* Mapping container ports
* Managing Docker containers and images
* Using Git for version control
* Using GitHub for source code management
