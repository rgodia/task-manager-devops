
# Task Manager – DevOps Portfolio Project

A Flask-based task management application built to demonstrate an end-to-end DevOps lifecycle, from application development to automated CI/CD, containerization, Kubernetes deployment, and monitoring.

This project is being developed incrementally on an Ubuntu virtual machine.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development and CI build environment |
| Flask | Web application framework |
| SQLite | Database |
| pytest | Automated testing |
| Git | Version control |
| GitHub | Source code repository |
| Docker | Application and CI containerization |
| Docker Compose | Container management |
| Jenkins | Continuous Integration / Continuous Deployment |
| Java 21 | Jenkins runtime |
| GitHub Container Registry (GHCR) | Private Docker image storage |
| Minikube | Local Kubernetes environment |
| kubectl | Kubernetes command-line management |
| Prometheus | Planned monitoring and metrics |
| Grafana | Planned monitoring dashboards |

## Application Features

- Create tasks
- View tasks
- Mark tasks as completed
- Delete tasks
- SQLite database integration
- Configurable database location
- Application health endpoint
- Persistent database storage with Docker volumes
- Kubernetes persistent storage using a PersistentVolumeClaim

## Project Architecture

Current architecture:

    Ubuntu VM
    |
    +-- Git / GitHub
    |      |
    |      +-- Application source code
    |      +-- Jenkinsfile
    |      +-- Docker configuration
    |      +-- Kubernetes manifests
    |
    +-- Docker
    |      |
    |      +-- Task Manager container
    |      |      |
    |      |      +-- Flask application
    |      |      +-- SQLite database
    |      |      +-- Persistent Docker volume
    |      |
    |      +-- Jenkins infrastructure (Docker Compose)
    |             |
    |             +-- Jenkins controller
    |             |      |
    |             |      +-- Jenkins LTS / Java 21
    |             |      +-- Jenkins jobs
    |             |      +-- Pipeline configuration
    |             |      +-- Persistent Jenkins home
    |             |
    |             +-- Python inbound agent
    |                    |
    |                    +-- Python
    |                    +-- Git
    |                    +-- Java 21
    |                    +-- Docker CLI
    |                    +-- Docker Buildx
    |                    +-- kubectl
    |
    +-- Minikube Kubernetes cluster
           |
           +-- Task Manager Deployment
           |      |
           |      +-- Flask application Pod
           |      +-- Private GHCR container image
           |      +-- PersistentVolumeClaim
           |
           +-- Task Manager NodePort Service

## Run Locally

Clone the repository:

    git clone git@github.com:rgodia/task-manager-devops.git
    cd task-manager-devops

Create a virtual environment:

    python3 -m venv venv
    source venv/bin/activate

Install dependencies:

    pip install -r requirements.txt

Run the application:

    flask --app app.routes run --host=0.0.0.0 --port=5000

Access the application:

    http://localhost:5000

## Run Automated Tests

Activate the virtual environment:

    source venv/bin/activate

Run pytest:

    python -m pytest -v

## Run with Docker

Build the Docker image:

    docker build -t task-manager:1.1 .

Run the container:

    docker run -d \
      --name task-manager \
      -p 5000:5000 \
      -e DATABASE_PATH=/data/tasks.db \
      -v task-manager-data:/data \
      task-manager:1.1

Check running containers:

    docker ps

View container logs:

    docker logs task-manager

## Run with Docker Compose

Start the application:

    docker compose up -d --build

Check container status:

    docker compose ps

View logs:

    docker compose logs -f

Check application health:

    curl http://localhost:5000/health

Stop the application:

    docker compose down

Note: Docker named volumes are used to persist SQLite data independently of the application container.

## Jenkins CI Infrastructure

Jenkins is used to automate the application's continuous integration and continuous deployment processes.

The infrastructure is defined using Docker Compose and consists of a Jenkins controller and a separate Python inbound build agent.

### Jenkins Architecture

- Jenkins controller runs inside Docker using the official Jenkins LTS image with Java 21.
- A custom Python inbound agent runs separately from the controller.
- The agent connects to the controller using the Jenkins WebSocket protocol.
- GitHub provides the source code.
- Jenkins uses a Jenkinsfile stored in the repository.
- Docker Compose manages both Jenkins services.
- Named Docker volumes preserve Jenkins controller data and agent workspace data.

### Jenkins Controller

The controller is built using:

    jenkins/controller/Dockerfile

It uses the Jenkins LTS Java 21 image and exposes the web interface on port 8080.

### Python Inbound Agent

The agent image is built using:

    jenkins/python-agent/Dockerfile

The custom agent image includes:

- Python
- Git
- Java 21
- Docker CLI
- Docker Buildx
- kubectl

The agent is configured with the Jenkins label:

    python

The Jenkins pipeline uses this label to execute CI/CD jobs on the Python agent rather than the controller.

The agent has access to the host Docker socket to build and inspect Docker images.

**Security consideration:** Docker socket access is highly privileged and can provide effective control over the Docker host. Only trusted pipeline code should execute on this agent.

### Jenkins Docker Compose Configuration

The infrastructure is defined in:

    jenkins/docker-compose.yaml

It defines two services:

- `jenkins` — Jenkins controller.
- `python-agent` — Python inbound build agent.

Persistent Docker volumes are used for:

- Jenkins controller data and configuration.
- Agent Jenkins data.
- Agent workspace.

The Compose configuration uses external Docker networks and existing external volumes to preserve infrastructure data across container recreation.

The Python agent is also connected to the Minikube Docker network so it can communicate with the Kubernetes API server and application NodePort.

The Minikube CA certificate is mounted into the agent as a read-only file for TLS verification.

### Jenkins Environment Configuration

An example environment file is provided:

    jenkins/.env.example

Create a local environment file:

    cd jenkins
    cp .env.example .env

Configure the Jenkins inbound agent secret in `.env`.

Start the Jenkins infrastructure:

    docker compose up -d --build

Check service status:

    docker compose ps

View logs:

    docker compose logs -f

The actual `.env` file contains a Jenkins agent secret and must never be committed to GitHub. It is excluded through `.gitignore`.

## Jenkins CI/CD Pipeline

Jenkins automates application testing, Docker image creation, image publishing, and Kubernetes deployment using the Jenkinsfile in the repository root.

### Pipeline Stages

The pipeline executes on the Python agent using the `python` label.

1. **Checkout** — retrieves source code from GitHub.
2. **Install Dependencies** — creates a Python virtual environment and installs dependencies from `requirements.txt`.
3. **Run Tests** — executes automated tests using pytest.
4. **Build Docker Image** — builds the Task Manager Docker image.
5. **Verify Docker Image** — inspects both generated image tags to confirm that the images exist.
6. **Publish Docker Image to GHCR** — authenticates to GitHub Container Registry and publishes the images.
7. **Test Kubernetes Authentication** — verifies authenticated access to the Kubernetes API.
8. **Deploy to Kubernetes** — updates the Kubernetes Deployment to use the image built from the current Git commit.
9. **Verify Deployment** — waits for the Kubernetes rollout and checks the application's health endpoint.

### Docker Image Tagging

The pipeline creates two image tags:

    ghcr.io/rgodia/task-manager:latest

    ghcr.io/rgodia/task-manager:<12-character Git commit hash>

The commit-specific tag makes it possible to identify which source revision produced a particular Docker image.

The `latest` tag provides a convenient reference to the most recently published image, while the commit-specific tag provides a traceable deployment reference.

### GitHub Container Registry

Docker images are published to GitHub Container Registry (GHCR).

The package is private.

Jenkins uses a stored credential to authenticate and publish images. Kubernetes uses a separate read-only registry credential to pull the private image.

The Kubernetes image pull secret is:

    ghcr-pull-secret

The secret is referenced by the Task Manager Deployment through `imagePullSecrets`.

Registry credentials are stored in Jenkins Credentials and Kubernetes Secrets. They must never be committed to the repository or exposed in pipeline logs.

### Kubernetes Deployment from Jenkins

Jenkins authenticates to the Kubernetes API using a dedicated Kubernetes ServiceAccount:

    jenkins-deployer

The ServiceAccount is configured with namespace-scoped RBAC permissions.

Its permissions are restricted to the Task Manager Deployment rather than granting unrestricted cluster access.

The Jenkins agent uses:

- A Kubernetes API endpoint reachable through the Minikube Docker network.
- The Minikube CA certificate for TLS verification.
- A Kubernetes ServiceAccount token stored in Jenkins Credentials.
- A temporary kubeconfig generated during the deployment stage.

The temporary kubeconfig is protected with restrictive file permissions and removed when the pipeline finishes.

Jenkins updates the Deployment image to the current commit-specific GHCR tag and waits for the rollout to complete.

The pipeline then checks:

    http://192.168.49.2:30080/health

A successful HTTP 200 response confirms that the application health endpoint is responding after deployment.

### Pipeline Configuration

The pipeline definition is stored in:

    Jenkinsfile

The pipeline uses:

    agent {
        label 'python'
    }

Docker image building is performed by the Python agent through its Docker CLI access to the host Docker socket.

The pipeline includes post-build success, failure, and completion messages.

**Current status:** The complete Jenkins CI/CD pipeline has successfully built, tested, published, and deployed the Task Manager application to Kubernetes using a commit-specific image tag.

## Kubernetes Infrastructure

The application is deployed to a local Kubernetes cluster running on Minikube.

### Minikube

Minikube provides the local Kubernetes environment used for deployment and testing.

The cluster uses the Docker driver.

### Kubernetes Manifests

Kubernetes configuration files are stored in:

    k8s/

The directory contains:

- `deployment.yaml` — Task Manager application Deployment.
- `service.yaml` — NodePort Service for application access.
- `pvc.yaml` — PersistentVolumeClaim for SQLite database storage.
- `jenkins-rbac.yaml` — ServiceAccount, Role, and RoleBinding for Jenkins deployment access.

### Application Deployment

The Task Manager application runs in a Kubernetes Deployment named:

    task-manager

The Deployment currently uses one replica.

The application listens on container port:

    5000

The Deployment includes readiness and liveness probes that use:

    /health

The Deployment uses a `Recreate` update strategy because SQLite storage is backed by a single ReadWriteOnce PersistentVolumeClaim.

This avoids overlapping application Pods attempting to use the same SQLite database during a deployment. A short period of application downtime may occur during an update.

### Persistent Storage

The application stores its SQLite database at:

    /data/tasks.db

The database directory is mounted from:

    task-manager-pvc

The PersistentVolumeClaim requests 1 GiB of storage and uses ReadWriteOnce access.

The PVC allows database data to persist independently of the application Pod lifecycle.

### Application Networking

The Kubernetes Service is named:

    task-manager-service

It exposes the application through NodePort:

    30080

The application health endpoint can be checked from the Ubuntu VM using:

    curl http://$(minikube ip):30080/health

The expected response is:

    {"status":"healthy"}

### Accessing the Application from the Host Browser

To access the application from the host computer's browser, run the following command in the Ubuntu VM:

    kubectl port-forward --address 0.0.0.0 deployment/task-manager 5000:5000

Then open the following address from the host computer:

    http://<VM_IP>:5000

Replace `<VM_IP>` with the Ubuntu VM's IP address.

Stop port forwarding with `Ctrl+C`.

No Kubernetes Ingress controller is currently configured.

## Project Roadmap

### Completed

- [x] Ubuntu development environment
- [x] Flask application development
- [x] SQLite database integration
- [x] CRUD functionality
- [x] Automated tests with pytest
- [x] GitHub repository
- [x] Git version control
- [x] Dockerfile
- [x] Docker image creation
- [x] Docker persistent volumes
- [x] Docker Compose
- [x] Jenkins controller installation
- [x] Jenkins Python build agent
- [x] Jenkinsfile
- [x] GitHub source code checkout through Jenkins
- [x] Automated pytest execution through Jenkins
- [x] Custom Jenkins controller Docker image
- [x] Custom Python inbound agent Docker image
- [x] Jenkins infrastructure Docker Compose configuration
- [x] Persistent Jenkins controller and agent volumes
- [x] Jenkins agent WebSocket connectivity
- [x] Jenkins Docker image build stage implemented
- [x] Docker image verification stage implemented
- [x] Validate the complete Jenkins pipeline end to end
- [x] Publish Docker images to GitHub Container Registry (GHCR)
- [x] Configure GitHub webhook for automatic Jenkins pipeline triggers
- [x] Install and configure Minikube
- [x] Deploy application to Kubernetes
- [x] Configure Kubernetes Services and Deployments
- [x] Configure Kubernetes PersistentVolumeClaims
- [x] Configure private GHCR image pulls from Kubernetes
- [x] Configure Kubernetes ServiceAccount and least-privilege RBAC for Jenkins
- [x] Configure Jenkins Kubernetes API authentication
- [x] Automate Kubernetes deployments through Jenkins
- [x] Verify Kubernetes deployment rollouts
- [x] Verify application health after deployment
- [x] Access the Kubernetes application from the host browser

### Upcoming

- [ ] Configure application replicas and scaling
- [ ] Implement development and production environments
- [ ] Test Kubernetes deployment rollback
- [ ] Implement Prometheus monitoring
- [ ] Create Grafana dashboards
- [ ] Configure centralized logging
- [ ] Implement alerting
- [ ] Explore high availability and resilience

## Learning Objectives

This project is intended to demonstrate practical experience with:

- Linux administration
- Python application development
- Git and GitHub
- Automated testing
- CI/CD pipelines
- Docker and containerization
- Docker Compose
- Jenkins controller and agent architecture
- Container registries
- Kubernetes orchestration
- Kubernetes persistent storage
- Kubernetes RBAC and access control
- Automated deployment and rollout verification
- Infrastructure monitoring
- Logging and alerting
- Application reliability and scalability

## Author

DevOps learning and portfolio project.

GitHub:

https://github.com/rgodia/task-manager-devops
