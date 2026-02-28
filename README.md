# Docker Nginx App

Custom Docker image serving static HTML using Nginx.

## Overview

Simple containerized web application using Nginx as the base image.

## Usage

Build:
```bash
docker build -t docker-nginx-app:v1 .
Run:

bash
docker run -d -p 8080:80 --name webapp docker-nginx-app:v1
Access: http://localhost:8080

Cleanup:

bash
docker stop webapp && docker rm webapp
Project Structure
Dockerfile - Image build instructions
index.html - Static webpage
Author
Sagar
