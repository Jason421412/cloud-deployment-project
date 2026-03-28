# 🚀 Cloud Deployment Project (Flask + Docker)

## Overview
This project demonstrates how to build, containerize, and run a simple web application using Flask and Docker.

It represents a basic backend service that can be deployed in a cloud environment, showcasing essential backend and deployment skills.

## Tech Stack
- Python
- Flask
- Docker
- Linux (WSL)
- Git
- GitHub

## Project Structure
```text
.
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md
```

## Features
- Lightweight Flask web server
- Simple endpoint returning a response
- Dockerized for portability
- Ready for future cloud deployment

## How to Run Locally

### Without Docker
```bash
pip install -r requirements.txt
python app.py
```

Then open:

```text
http://localhost:5000
```

## Run with Docker

### Build Docker image
```bash
docker build -t flask-app .
```

### Run container
```bash
docker run -p 5000:5000 flask-app
```

Then open:

```text
http://localhost:5000
```

## Expected Output
```text
Hello Cloud Engineer!
```

## What I Learned
- How to build a simple backend service with Flask
- How to containerize an application using Docker
- Basic Linux command-line workflow
- Basic Git and GitHub version control workflow
- How to prepare an application for deployment

## Future Improvements
- Add database integration such as PostgreSQL
- Use Docker Compose for multi-service setup
- Deploy the app to a cloud platform
- Add CI/CD with GitHub Actions

## Author
Jason421412
