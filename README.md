# QuakeWatch

QuakeWatch is a Python Flask application that retrieves earthquake data from the USGS Earthquake API and provides earthquake monitoring and visualization.

This repository contains the containerized version of QuakeWatch, developed as part of the DevOps Experts final project.

## Technologies

- Python 3.11
- Flask
- Docker
- Docker Compose
- USGS Earthquake API

## Prerequisites

- Docker Engine
- Docker Compose V2
- Git
- Internet connection for retrieving earthquake data

## Clone the Repository

```bash
git clone https://github.com/alexxtsi/QuakeWatch.git
cd QuakeWatch
```

## Build the Docker Image

```bash
docker build -t quakewatch_app:v1.0.1 .
```

## Run Using Docker

```bash
docker run -d \
  --name quakewatch \
  -p 8080:5000 \
  -v quakewatch-logs:/app/logs \
  quakewatch_app:v1.0.1
```

The application will be available at:

http://localhost:8080

## Run Using Docker Compose

Build and start the application:

```bash
docker compose up -d --build
```

Check the container status:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

Stop the application:

```bash
docker compose down
```

## Run Using Docker Hub

Pull the published image:

```bash
docker pull DOCKERHUB_USERNAME/quakewatch:v1.0.1
```

Run the container:

```bash
docker run -d \
  --name quakewatch \
  -p 8080:5000 \
  -v quakewatch-logs:/app/logs \
  DOCKERHUB_USERNAME/quakewatch:v1.0.1
```

## Container Configuration

| Property | Value |
|---|---|
| Base image | python:3.11-slim |
| Application directory | /app |
| Container port | 5000 |
| Host port | 8080 |
| Container user | quakeapp |
| UID/GID | 10001 |
| Log directory | /app/logs |
| Image version | v1.0.1 |

## Docker Compose Features

- Automatic container restart using `unless-stopped`.
- Persistent application logs using a named Docker volume.
- Application health monitoring using Docker health checks.
- Non-root container execution.
- Automatic creation of a dedicated Docker network.

## Health Check

The application exposes a health endpoint at:

http://localhost:8080/health

To verify application availability:

```bash
curl -fsS http://localhost:8080/health
```

Docker Compose health check configuration:

| Parameter | Value |
|---|---|
| Interval | 30 seconds |
| Timeout | 5 seconds |
| Retries | 3 |
| Start period | 10 seconds |

The health check verifies application responsiveness. It does not verify external USGS API availability.

## Persistent Logs

Application logs are stored in a named Docker volume mounted at `/app/logs`.

List Docker volumes:

```bash
docker volume ls
```

Logs are preserved when the container is stopped, removed or recreated, provided the volume is retained.

## Build, Tag and Publish

Authenticate with Docker Hub:

```bash
docker login
```

Tag the local image:

```bash
docker tag quakewatch_app:v1.0.1 \
  DOCKERHUB_USERNAME/quakewatch:v1.0.1
```

Push the image to Docker Hub:

```bash
docker push DOCKERHUB_USERNAME/quakewatch:v1.0.1
```

## Project Scope

Phase 1 of the DevOps Experts final project focuses on containerizing the QuakeWatch application using Docker and Docker Compose.

The application currently uses Flask's development server and is intended for educational and local testing purposes, not production deployment.

## Acknowledgments

Original QuakeWatch application:

https://github.com/EduardUsatchev/QuakeWatch

Earthquake data provided by the United States Geological Survey (USGS):

https://earthquake.usgs.gov/

Containerization and DevOps implementation by Alexander Tsiganenko.