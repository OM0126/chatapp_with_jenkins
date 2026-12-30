# ChatOps – A Django Chat Application with Jenkins CI/CD and AWS EKS

## How this project started

One day, my mom saw a WhatsApp conversation between me and my friend.

It was nothing serious, but that incident gave me a random idea. What if I could build my own chat application where my friends and I could simply enter a room and start chatting without installing anything?

At that time, I was learning Django and wanted to build something that I could actually use.

So I started with a simple chat application using Python, Django, HTML, CSS and JavaScript.

Initially, everything was running on my laptop using SQLite. I could create a room, enter a username and exchange messages.

Then I started thinking about a few questions.

- What if my friend wants to access the application from another city?
- What happens when I turn off my laptop?
- What happens if the application crashes?
- How can I update the application without manually deploying it every time?
- What happens when multiple copies of the application are running?
- Where should the messages be stored?

These questions slowly turned a small Django project into a complete DevOps project.

I containerized the application using Docker, automated the build process using Jenkins, integrated SonarQube and Trivy, deployed the application on AWS EKS using Argo CD and configured PostgreSQL with persistent storage.

Finally, I connected the application to a custom domain.

This project became my way of understanding how an application travels from a developer's laptop to a running environment on the cloud.

## About the Application

ChatOps is a browser-based, room-based chat application built using Django.

Users can enter a room name and a username to start a conversation. Multiple users can join the same room and exchange messages.

The application stores messages in PostgreSQL and retrieves new messages using AJAX polling.

No additional application installation is required.

### Application Features

- Create and join chat rooms
- Username-based entry
- Multiple users in a room
- Automatic message updates
- Message timestamps
- Persistent message storage
- Browser-based access
- Multiple application replicas
- Custom domain integration

### Application Access

Configured domain:

http://www.chatops.publicvm.com

The application is hosted on AWS EKS. Availability depends on whether the cloud infrastructure is running.

This is a learning project. Authentication, private room access and end-to-end encryption are not implemented. It should not be used for sensitive conversations.

## What Problem Does This Project Solve?

The application provides a simple way for people to communicate through a web browser.

From a DevOps perspective, I wanted to solve several problems that I experienced while developing and deploying applications manually.

| Problem | Solution |
|---|---|
| Application works only on my laptop | Docker containerization |
| Manual application deployment | Jenkins CI/CD |
| Different development and deployment environments | Docker images |
| Code quality issues | SonarQube |
| Container vulnerabilities | Trivy |
| Application crashes | Kubernetes pod management |
| Different data in different application replicas | Shared PostgreSQL database |
| Database data loss during pod replacement | AWS EBS persistent storage |
| Manual Kubernetes deployment updates | Argo CD |
| Difficult-to-remember AWS URLs | Custom domain and DNS |
| Tracking application versions | Versioned Docker image tags |

## Project Repositories

I separated this project into two GitHub repositories to keep application development and infrastructure deployment independent.

| Repository | Responsibility |
|---|---|
| [CI Repository](https://github.com/OM0126/chatapp_with_jenkins) | Application source code, testing, Docker image creation and CI pipeline |
| [CD Repository](https://github.com/OM0126/chatapp_with_jenkins-CD-) | Kubernetes manifests, Docker image tag updates and deployment automation |

This repository contains the application source code and the Continuous Integration pipeline.

The CD repository manages the deployment configuration used by Argo CD.

## Complete Project Architecture

```mermaid
flowchart TD
    DEV["Developer"]
    GIT["GitHub CI Repository"]
    JEN["Jenkins Controller"]
    AGENT["Jenkins Agent"]

    DEV -->|"Git Push"| GIT
    GIT -->|"SCM Change"| JEN
    JEN --> AGENT

    subgraph CI["Continuous Integration"]
        BUILD["Build Django Application"]
        TEST["Django Tests"]
        SONAR["SonarQube Analysis"]
        QUALITY["Quality Gate"]
        DOCKER["Docker Image Build"]
        HUB["Docker Hub"]
        TRIVY["Trivy Image Scan"]

        BUILD --> TEST
        TEST --> SONAR
        SONAR --> QUALITY
        QUALITY --> DOCKER
        DOCKER --> HUB
        HUB --> TRIVY
    end

    AGENT --> BUILD

    subgraph CD["Continuous Deployment"]
        CDJOB["Jenkins CD Pipeline"]
        UPDATE["Update deployment.yaml"]
        CDGIT["GitHub CD Repository"]
        ARGO["Argo CD"]

        CDJOB --> UPDATE
        UPDATE --> CDGIT
        CDGIT --> ARGO
    end

    TRIVY -->|"Pass IMAGE_TAG"| CDJOB

    subgraph AWS["AWS EKS Cluster"]
        DEPLOY["Kubernetes Deployment"]
        POD1["Django Pod 1"]
        POD2["Django Pod 2"]
        PG["PostgreSQL"]
        PVC["Persistent Volume Claim"]
        EBS["AWS EBS gp3"]

        DEPLOY --> POD1
        DEPLOY --> POD2
        POD1 --> PG
        POD2 --> PG
        PG --> PVC
        PVC --> EBS
    end

    ARGO --> DEPLOY
    HUB -.->|"Pull Image"| DEPLOY
```

## Application Traffic Architecture

Once the application is deployed, this is how a user request reaches the application.

```mermaid
flowchart TD
    USER["User Browser"]
    DNS["DNS Resolution"]
    LB["AWS Elastic Load Balancer"]
    SVC["Kubernetes LoadBalancer Service"]

    USER --> DNS
    DNS --> LB
    LB -->|"HTTP Port 80"| SVC

    subgraph EKS["AWS EKS Cluster"]
        P1["Gunicorn and Django Pod 1"]
        P2["Gunicorn and Django Pod 2"]
        DBSVC["PostgreSQL Service"]
        DB["PostgreSQL Pod"]
        VOL["AWS EBS Persistent Volume"]

        P1 --> DBSVC
        P2 --> DBSVC
        DBSVC -->|"Port 5432"| DB
        DB --> VOL
    end

    SVC -->|"Port 8000"| P1
    SVC -->|"Port 8000"| P2
```

When a user opens the application, DNS resolves the domain to the AWS LoadBalancer.

The LoadBalancer forwards incoming traffic through the Kubernetes Service to the application pods.

Gunicorn receives the HTTP request and passes it to Django. Django processes the request and communicates with PostgreSQL whenever database access is required.

Both application pods use the same PostgreSQL database.

## Technologies Used

### Application Development

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web application framework |
| HTML | Application structure |
| CSS | User interface styling |
| JavaScript | Client-side functionality |
| AJAX | Automatic message retrieval |
| Gunicorn | WSGI application server |
| PostgreSQL | Database |
| Psycopg | PostgreSQL database driver |

### DevOps and Cloud

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code management |
| Jenkins | Pipeline automation |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| SonarQube | Static code analysis |
| Trivy | Container vulnerability scanning |
| Kubernetes | Container orchestration |
| AWS EKS | Managed Kubernetes cluster |
| AWS EC2 | Compute infrastructure |
| AWS EBS | Persistent database storage |
| AWS IAM | Access management |
| Argo CD | GitOps deployment |
| DNSExit | Custom domain management |
| kubectl | Kubernetes management |
| eksctl | EKS cluster management |
| AWS CLI | AWS resource management |

## Continuous Integration Pipeline

The CI pipeline is responsible for preparing, testing and packaging the application.

Whenever a configured source code change is detected in the main branch, Jenkins starts the pipeline.

### Jenkins CI Pipeline

Jenkins CI Pipeline
<img width="1834" height="923" alt="Screenshot from 2026-12-27 23-45-57" src="https://github.com/user-attachments/assets/521a529e-52d3-48cd-b793-12ba3f1b6182" />


The screenshot shows a successful Jenkins pipeline execution, including application testing, SonarQube analysis, Docker image creation, Trivy scanning and the CD trigger stage.

### Pipeline Stages

| Stage | Description |
|---|---|
| Cleanup Workspace | Removes files from previous builds |
| Checkout from SCM | Downloads the latest source code |
| Build Application | Creates a Python virtual environment and installs dependencies |
| Test Application | Runs Django tests |
| SonarQube Analysis | Analyzes application source code |
| Quality Gate | Retrieves the SonarQube quality gate result |
| Build and Push Docker Image | Builds and publishes the Docker image |
| Trivy Scan | Scans the container image for vulnerabilities |
| Cleanup Artifacts | Removes local Docker images from the Jenkins agent |
| Trigger CD Pipeline | Sends the generated image tag to the CD pipeline |

## How the CI Pipeline Works

### 1. Source Code Management

The application source code is maintained in GitHub.

```bash
git add .
git commit -m "Update application"
git push origin main
```

Jenkins detects the configured SCM change and starts a new build.

The pipeline runs on a Jenkins agent configured with the required development and container tools.

### 2. Application Build

Jenkins creates an isolated Python virtual environment and installs the application dependencies.

```bash
python3 -m venv venv

. venv/bin/activate

pip install --upgrade pip

pip install -r requirements.txt
```

Using a virtual environment helps keep Python dependencies separate from other applications running on the Jenkins agent.

### 3. Application Testing

Django tests are executed before building the Docker image.

```bash
python manage.py test
```

During the PostgreSQL migration, I also introduced a temporary PostgreSQL container for database-dependent CI checks.

This allows the application to be tested against PostgreSQL without connecting Jenkins to the deployed application database.

The temporary database can be removed after testing.

### 4. SonarQube Analysis

SonarQube is integrated with Jenkins to analyze the application source code.

It helps identify issues such as:

- Bugs
- Code smells
- Duplicate code
- Potential security issues
- Maintainability problems

The pipeline also retrieves the SonarQube Quality Gate result.

The current pipeline configuration allows the pipeline to continue when the quality gate fails. Making this a mandatory release requirement is a planned improvement.

### 5. Docker Image Creation

After the application build and test stages, Jenkins builds a Docker image using the Dockerfile.

The application runs inside the container using Gunicorn.

```bash
gunicorn --bind 0.0.0.0:8000 djangochat.wsgi:application
```

The container includes the application code and its required Python dependencies.

### 6. Docker Image Versioning

I used Jenkins build numbers to generate unique Docker image tags.

```groovy
RELEASE = "1.0.0"
IMAGE_TAG = "${RELEASE}-${BUILD_NUMBER}"
```

For example:

```text
om0126/chat-app-pipeline:1.0.0-17
om0126/chat-app-pipeline:1.0.0-18
om0126/chat-app-pipeline:1.0.0-19
```

The pipeline also publishes a latest tag.

The Kubernetes deployment uses a specific versioned image tag so that each deployment can be tracked.

Docker Hub repository:

https://hub.docker.com/r/om0126/chat-app-pipeline

### 7. Container Vulnerability Scanning

Trivy scans the Docker image for known vulnerabilities.

```bash
trivy image \
  --severity HIGH,CRITICAL \
  --scanners vuln \
  om0126/chat-app-pipeline:latest
```

This helps identify security issues in the operating system packages and application dependencies inside the container.

The current pipeline reports vulnerabilities without automatically blocking deployment.

### 8. Triggering the CD Pipeline

After the image is published, Jenkins triggers a separate CD pipeline.

The generated image tag is passed as a parameter.

```text
IMAGE_TAG=1.0.0-19
```

The CD pipeline uses this value to update the Kubernetes deployment manifest.

This connects the application build process with the deployment process.

## Why I Used Two Jenkins Pipelines

Initially, I wanted to manage everything inside a single pipeline.

As the project grew, I realized that application builds and Kubernetes deployments have different responsibilities.

The CI pipeline answers the question:

> Is the application ready to be packaged?

The CD pipeline answers the question:

> Which application version should run in Kubernetes?

Separating these responsibilities makes it easier to troubleshoot failures.

For example, if the Docker image is successfully created but the deployment pipeline fails, I can fix and rerun the CD pipeline using the existing image tag.

I do not need to rebuild the application every time.

## Moving from SQLite to PostgreSQL

This was one of the most important learning experiences in this project.

Initially, I used SQLite because it was simple to configure and worked correctly during local development.

The problem appeared when I deployed two application replicas on Kubernetes.

Each pod had its own SQLite database file.

A room created through one pod could be missing from the other pod.

### Initial Architecture

```mermaid
flowchart TD
    LB["LoadBalancer"]
    P1["Django Pod 1"]
    P2["Django Pod 2"]
    DB1["SQLite Database 1"]
    DB2["SQLite Database 2"]

    LB --> P1
    LB --> P2
    P1 --> DB1
    P2 --> DB2
```

Since the application requests could reach different pods, the users sometimes received different data.

I verified this by connecting to individual pods and checking the room records stored inside each database.

The solution was to move the application to a shared PostgreSQL database.

### Updated Architecture

```mermaid
flowchart TD
    LB["LoadBalancer"]
    P1["Django Pod 1"]
    P2["Django Pod 2"]
    PG["Shared PostgreSQL Database"]
    EBS["Persistent EBS Storage"]

    LB --> P1
    LB --> P2
    P1 --> PG
    P2 --> PG
    PG --> EBS
```

Now both application replicas connect to the same database.

Application pods can be replaced without storing chat history inside their individual container filesystems.

I also removed the SQLite database file from Git tracking.

## Database Configuration

The application receives its PostgreSQL connection details through environment variables.

| Variable | Purpose |
|---|---|
| DB_NAME | Database name |
| DB_USER | Database username |
| DB_PASSWORD | Database password |
| DB_HOST | PostgreSQL hostname |
| DB_PORT | PostgreSQL port |

The deployed application receives these values through a Kubernetes Secret named:

```text
django-db-secret
```

The database credentials are managed separately from the application source code.

## Running the Application Locally

### Prerequisites

- Python 3.12 or a compatible version
- Git
- PostgreSQL
- Docker, if using a containerized database

### Clone the Repository

```bash
git clone https://github.com/OM0126/chatapp_with_jenkins.git

cd chatapp_with_jenkins
```

### Create a Virtual Environment

```bash
python3 -m venv venv

source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Start a Local PostgreSQL Database

```bash
export DB_NAME=chatapp
export DB_USER=chatapp_user
export DB_PASSWORD="$(python -c 'import secrets; print(secrets.token_hex(24))')"
export DB_HOST=127.0.0.1
export DB_PORT=5432

docker run -d \
  --name chatops-postgres \
  -e POSTGRES_DB="$DB_NAME" \
  -e POSTGRES_USER="$DB_USER" \
  -e POSTGRES_PASSWORD="$DB_PASSWORD" \
  -p 127.0.0.1:5432:5432 \
  postgres:16
```

Keep using the same terminal session so that the environment variables remain available.

Wait for PostgreSQL to become ready.

```bash
docker exec chatops-postgres pg_isready -U chatapp_user -d chatapp
```

### Apply Database Migrations

```bash
python manage.py migrate
```

### Run the Application

```bash
python manage.py runserver
```

Open the application in your browser.

```text
http://127.0.0.1:8000
```

Open two browser windows, enter the same room name and use different usernames to test the chat functionality.

## Problems I Faced During Development

### 1. Docker Image Was Not Updating

At one point, Jenkins was building images using an incorrect application name.

The Kubernetes deployment continued using an older image.

I corrected the Docker repository name, Jenkins credential ID and image tag configuration.

### 2. Jenkins CD Pipeline Was Not Triggering

The CI pipeline completed successfully, but the CD pipeline was never started.

After checking the Jenkins console output, I found the following error.

```text
HTTP 401 Unauthorized
```

The API token was being used with an incorrect Jenkins username.

I corrected the authentication configuration and added HTTP response checking to the trigger stage.

This taught me that a green Jenkins stage does not always mean an external HTTP request succeeded.

### 3. Application Was Still Using SQLite

Even after configuring PostgreSQL inside Kubernetes, Django continued using SQLite.

I checked the running container and discovered that Kubernetes was still running an older Docker image.

That image did not contain the updated PostgreSQL configuration and database driver.

This taught me to verify the actual running image instead of assuming that the latest source code is deployed.

### 4. PostgreSQL Migration Errors

Some database field definitions that worked during SQLite development caused problems after moving to PostgreSQL.

I updated the model definitions and migration configuration to make them compatible with PostgreSQL.

This experience showed me why testing against the same database engine used in deployment is important.

### 5. Git Push Rejections

I encountered Git conflicts because changes were being made both locally and directly through GitHub.

I learned how to inspect changes, use Git stash and rebase local commits.

```bash
git status

git stash

git pull --rebase origin main

git stash pop
```

This helped me understand how to manage changes without overwriting remote commits.

## What I Learned

Before starting this project, I could follow deployment commands, but I did not completely understand how all the tools worked together.

During this project, I learned how to:

- Develop and deploy a Django application.
- Package an application using Docker.
- Configure Jenkins controllers and agents.
- Build automated CI/CD pipelines.
- Integrate SonarQube with Jenkins.
- Scan container images using Trivy.
- Manage Docker image versions.
- Deploy applications on AWS EKS.
- Understand Kubernetes Services and application ports.
- Configure shared databases for multiple replicas.
- Manage persistent storage using AWS EBS.
- Store configuration using Kubernetes Secrets.
- Implement GitOps using Argo CD.
- Configure a custom domain.
- Troubleshoot application and infrastructure failures.

The most valuable part of this project was debugging the failures.

Every time something broke, I had to understand another part of the system.


## Related Repository

The Kubernetes deployment and GitOps configuration are maintained in a separate repository.

[ChatOps Continuous Deployment Repository](https://github.com/OM0126/chatapp_with_jenkins-CD-)


This project started because I wanted to build a small chat application for my friends.

It eventually helped me understand how software is built, tested, packaged, deployed and managed on cloud infrastructure.
