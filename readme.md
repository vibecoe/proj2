# Project Plan: Local Container Orchestration Learning

**Objective:** Learn to containerize a web application with Docker and deploy it locally using Kubernetes, integrating a basic CI/CD pipeline.

**Application:** A web application (you'll need to choose or create a simple one, e.g., Node.js, Python Flask, etc.).

**Environment:** Local Machine

---

### Phase 1: Setup & Foundation

1.  **Choose/Create Web Application:**
    *   Select a simple web application (e.g., a "Hello World" Node.js Express app, Python Flask app, or a static HTML site served by Nginx).
    *   Ensure it runs correctly on your local machine without Docker/Kubernetes.
2.  **Install Prerequisites:**
    *   **Docker Desktop:** Install Docker Desktop (includes Docker Engine, Docker CLI, and optionally Kubernetes).
    *   **Kubernetes Environment:** Enable Kubernetes within Docker Desktop settings, or install Minikube if you prefer a separate local cluster.
    *   **`kubectl`:** Install the Kubernetes command-line tool.
    *   **Git:** Ensure Git is installed for version control.

### Phase 2: Containerization with Docker

1.  **Create `Dockerfile`:**
    *   In your web application's root directory, create a `Dockerfile`.
    *   Define the base image (e.g., `node:18-alpine`, `python:3.9-slim`, `nginx:alpine`).
    *   Copy your application code into the image.
    *   Install any application dependencies.
    *   Expose the port your application listens on (e.g., `EXPOSE 3000`).
    *   Define the command to run your application when the container starts.
2.  **Build Docker Image:**
    *   Navigate to your application's root directory in the terminal.
    *   Run `docker build -t <your-image-name>:<tag> .` (e.g., `docker build -t my-web-app:v1.0 .`).
3.  **Test Docker Container Locally:**
    *   Run your newly built image: `docker run -p <host-port>:<container-port> <your-image-name>:<tag>` (e.g., `docker run -p 8080:3000 my-web-app:v1.0`).
    *   Access your application in a web browser (e.g., `http://localhost:8080`) to confirm it works.

### Phase 3: Local Kubernetes Deployment

1.  **Create Kubernetes Manifests (YAML files):**
    *   **`deployment.yaml`:**
        *   Define a `Deployment` resource.
        *   Specify the Docker image you built (`my-web-app:v1.0`).
        *   Set the number of replicas (e.g., `replicas: 1`).
        *   Define container ports.
    *   **`service.yaml`:**
        *   Define a `Service` resource (e.g., `NodePort` for easy local access, or `ClusterIP` if you'll use Ingress).
        *   Map the service port to the container port.
2.  **Deploy to Kubernetes:**
    *   Ensure your local Kubernetes cluster (Docker Desktop K8s or Minikube) is running.
    *   Apply the manifests: `kubectl apply -f deployment.yaml -f service.yaml`.
3.  **Verify Deployment:**
    *   Check pods: `kubectl get pods`.
    *   Check deployments: `kubectl get deployments`.
    *   Check services: `kubectl get services`.
    *   Access the application:
        *   If using `NodePort`, find the port using `kubectl get services` and access via `localhost:<node-port>`.
        *   If using Minikube, use `minikube service <your-service-name> --url`.

### Phase 4: Basic CI/CD Setup with GitHub Actions

1.  **Initialize Git Repository & Push to GitHub:**
    *   Ensure your project is a Git repository.
    *   Create a new repository on GitHub and push your local code to it.
2.  **Create Docker Hub Account (or similar registry):**
    *   You'll need a place for GitHub Actions to push your Docker images. Docker Hub is a popular free option. Create an account if you don't have one.
3.  **Configure GitHub Secrets:**
    *   In your GitHub repository settings, go to `Settings > Secrets and variables > Actions`.
    *   Add two new repository secrets:
        *   `DOCKER_USERNAME`: Your Docker Hub username.
        *   `DOCKER_PASSWORD`: Your Docker Hub password (or an access token for better security).
4.  **Create GitHub Actions Workflow File:**
    *   In your project's root directory, create the following directory structure: `.github/workflows/`.
    *   Inside `workflows`, create a new YAML file, e.g., `build-and-deploy.yaml`. This file will define your CI/CD pipeline.
5.  **Define the Workflow:**
    *   The workflow will trigger on `push` to your `main` branch.
    *   It will:
        *   Checkout your code.
        *   Log in to Docker Hub using the secrets.
        *   Build your Docker image.
        *   Tag the image with `latest` and the commit SHA (for versioning).
        *   Push the tagged images to Docker Hub.
6.  **Manual Local Deployment Update:**
    *   After the GitHub Action successfully pushes the new image to Docker Hub, you will manually update your local Kubernetes deployment. This involves changing the image tag in your `deployment.yaml` file (or using `kubectl set image`) and reapplying it to your local cluster.

### Phase 5: Monitoring & Learning

1.  **Kubernetes Dashboard/CLI:**
    *   Explore the Kubernetes Dashboard (if enabled/installed) for a visual overview.
    *   Practice `kubectl` commands: `logs`, `describe`, `exec`, `scale`.
2.  **Basic Logging:**
    *   Understand how to view application logs from pods: `kubectl logs <pod-name>`.
3.  **Scaling:**
    *   Experiment with scaling your deployment up and down: `kubectl scale deployment <your-deployment-name> --replicas=3`.
