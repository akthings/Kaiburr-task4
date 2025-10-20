# 🚀 Task 4: CI/CD Pipeline Implementation (Java Backend)
## Project Orbit: Automated Deployment with GitHub Actions

This document details the successful implementation of a Continuous Integration/Continuous Deployment (CI/CD) pipeline for the Java Backend application (Task 1/2) using GitHub Actions.

The pipeline automates the entire deployment process, ensuring that every validated push to the `main` branch results in a newly compiled, containerized, and published Docker image.

---

## 1. Pipeline Overview and Requirements

The primary goal of this CI/CD 
pipeline is to ensure rapid and repeatable deployment. The following table confirms the fulfilled requirements:

| Requirement | Status | Implementation Details |
| :--- | :---: | :--- |
| CI Tooling | ✅ | GitHub Actions (`.github/workflows/ci-build.yml`) |
| Code Compilation | ✅ | Uses Maven (`mvn package`) to build the executable JAR. |
| Containerization | ✅ | Utilizes the multi-stage `Dockerfile` and `docker/build-push-action`. |
| Secure Registry Push | ✅ | Authenticates with Docker Hub using encrypted Repository Secrets. |

---

## 2. GitHub Actions Workflow

The workflow, defined in `.github/workflows/ci-build.yml`, is triggered automatically on pushes to the `main` branch or manually via `workflow_dispatch`.

### 2.1 Workflow Steps

| Step | Action/Command | Purpose |
| :--- | :--- | :--- |
| 1. Checkout Code | `actions/checkout@v4` | Fetches the source code. |
| 2. Set up JDK 21 | `actions/setup-java@v4` | Configures the build environment with Java 21 and Maven caching. |
| **3. Code Build** | `mvn -B package -DskipTests` | Compiles the Java source code and creates the necessary JAR file. |
| 4. Docker Login | `docker/login-action@v3` | Authenticates securely with Docker Hub using stored secrets. |
| **5. Docker Build and Push**| `docker/build-push-action@v5` | Executes the Dockerfile build process and pushes the final image to the repository. |

### 2.2 Workflow YAML (`.github/workflows/ci-build.yml`)

```yaml
name: CI/CD Pipeline - Java Backend

on:
  push:
    branches:
      - main # Trigger on pushes to the main branch
  workflow_dispatch: # Allows manual re-running

jobs:
  build_and_publish:
    runs-on: ubuntu-latest
    
    # Define environment variables for Docker Hub authentication
    env:
      DOCKER_USERNAME: ${{ secrets.DOCKER_USERNAME }}
      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
      IMAGE_NAME: task-executor-backend
      IMAGE_TAG: latest

    steps:
      - name: 1. Checkout Code
        uses: actions/checkout@v4

      - name: 2. Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: 'maven'

      - name: 3. Code Build (Maven Package)
        # Fulfills the "Code Build" requirement
        run: mvn -B package -DskipTests 

      - name: 4. Docker Login
        uses: docker/login-action@v3
        with:
          username: ${{ env.DOCKER_USERNAME }}
          password: ${{ env.DOCKER_PASSWORD }}

      - name: 5. Docker Build and Push
        # Fulfills the "Docker Build" requirement
        uses: docker/build-push-action@v5
        with:
          context: . 
          push: true
          # Note: The username prefix (e.g., abhinavkolamulli) is added automatically by the action
          tags: ${{ env.DOCKER_USERNAME }}/${{ env.IMAGE_NAME }}:${{ env.IMAGE_TAG }}
          file: ./Dockerfile 
```

---

## 3. Setup and Prerequisites

To successfully execute this CI/CD pipeline, the following configuration is mandatory within the GitHub repository settings:

### Repository Secrets

Two repository secrets must be defined under **Settings > Secrets and variables > Actions**:

1.  **`DOCKER_USERNAME`**: Your personal Docker Hub username.
2.  **`DOCKER_PASSWORD`**: Your Docker Hub Access Token (preferred over the actual password for secure automation).

### Trigger Mechanism

The pipeline automatically starts upon any commit pushed to the `main` branch.

---

## 4. Execution Proof (Mandatory Screenshot)

The following screenshot confirms the successful end-to-end execution of the pipeline, verifying that both the Java application was compiled (Step 3) and the resulting container image was pushed to Docker Hub (Step 5).

---
*\[Insert Screenshot of Successful GitHub Actions Run Here, highlighting green checks for all steps, especially "3. Code Build" and "5. Docker Build and Push"]*
---
