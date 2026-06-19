# Azure CI/CD and Jenkins Remoting Sample

This repository contains a complete DevOps internship solution for Azure CI/CD and Jenkins remote execution.

It uses:

- Azure Pipelines for CI/CD orchestration
- Azure Container Registry (ACR) for Docker image storage
- Azure App Service for container deployment
- A validation stage to verify successful execution

## Included files

- `azure-pipelines.yml` — multi-stage Azure Pipelines definition
- `Jenkinsfile` — distributed Jenkins declarative pipeline sample
- `Dockerfile` — container image build definition
- `server.js` — simple Node.js HTTP application
- `test.js` — pipeline smoke test script
- `package.json` — project metadata and scripts
- `.gitignore` — development ignore rules

## Azure pipeline workflow

1. Build and test the application
2. Build and Dockerize the app
3. Push the container image to Azure Container Registry
4. Deploy the image to Azure App Service
5. Validate the deployment by checking the app URL

## How to use this solution

### 1. Create Azure resources

Create the required Azure resources with Azure CLI or the portal:

```powershell
az group create --name myResourceGroup --location eastus
az acr create --resource-group myResourceGroup --name myAcrName --sku Basic
az appservice plan create --name myAppPlan --resource-group myResourceGroup --location eastus --is-linux --sku B1
az webapp create --resource-group myResourceGroup --plan myAppPlan --name myWebAppName --deployment-container-image-name "mcr.microsoft.com/azure-app-service/node:20-2024-01-01"
```

> Note: If App Service cannot pull from ACR automatically, configure ACR access using a managed identity or admin user.

### 2. Configure Azure DevOps service connections

In Azure DevOps, create the following service connections:

- `Azure Resource Manager` for App Service deployment
- `Azure Container Registry` or Docker registry connection for ACR push

### 3. Set pipeline variables

Update `azure-pipelines.yml` with your actual resources, or define these values in Azure DevOps pipeline variables:

- `ACR_LOGIN_SERVER` — e.g. `myAcrName.azurecr.io`
- `ACR_IMAGE_NAME` — image repository name
- `WEBAPP_NAME` — App Service name
- `RESOURCE_GROUP` — Azure resource group name
- `AZURE_SERVICE_CONNECTION` — Azure DevOps service connection name for App Service
- `ACR_SERVICE_CONNECTION` — Azure DevOps service connection name for ACR
- `SITE_URL` — deployed app URL for validation

### 4. Create the Azure Pipeline

1. In Azure DevOps, create a new pipeline.
2. Select this repository.
3. Use the existing `azure-pipelines.yml`.
4. Run the pipeline on the `main` branch.

## Task 2: Jenkins Remoting Project

This repository also includes a Jenkins remoting example to help you distribute build workloads securely across remote nodes.

### Included Jenkins assets

- `Jenkinsfile` — Declarative pipeline demonstrating remote node execution
- Remote agent labels: `linux-builder`, `windows-tester`, `linux-tester`
- `stash` and `unstash` usage to move files between agents securely
- `cleanWs()` cleanup to enforce node isolation after execution

### Jenkins remoting workflow

1. Configure Jenkins master and install remote agents on separate machines.
2. Register agents with labels such as `linux-builder`, `windows-tester`, and `linux-tester`.
3. Use the provided `Jenkinsfile` to run checkout on the master, build on Linux, test on Windows, and package artifacts.
4. Keep workspaces isolated per node and clean them at the end of the run.
5. Store secrets in Jenkins Credentials, not in the pipeline script.

### Node isolation and security

- Run build stages only on designated agent labels.
- Restrict node access with Jenkins authorization and label constraints.
- Use the Jenkins remoting protocol securely (JNLP or SSH agents).
- Clean the workspace after every build with `cleanWs()`.

### Monitoring Jenkins execution

- Inspect the Jenkins `Build History` for remote stage status.
- Check the `Nodes` page for agent connectivity and labels.
- Review stage logs to verify remote execution and workload distribution.
- Confirm artifact archives and remote outputs are generated as expected.

## Monitoring and validation

- Review pipeline logs in Azure DevOps for each stage.
- Confirm image push success in Azure Container Registry.
- In the Azure Portal, inspect App Service `Deployment Center` and `Container settings`.
- Use the `Validate` stage to confirm the site returns HTTP 200.

## What this solution demonstrates

- Continuous integration: code builds and tests automatically
- Continuous delivery: image push and App Service deployment
- Container registry usage: storing and versioning Docker images
- Azure App Service deployment for containerized applications
- Runtime validation and monitoring through pipeline stages

## Notes

- Adjust the branch trigger if your repo uses a different default branch.
- Add real unit tests and code quality checks for production readiness.
- For enterprise deployments, add security scanning, secrets management, and release approvals.

## Task 3: Java Application using Gradle

This repository includes a Java Gradle project that demonstrates automated builds, dependency management, and CI/CD integration.

### Included Java Gradle assets

- `java-gradle-sample/build.gradle` — Gradle build script with dependencies and application configuration
- `java-gradle-sample/settings.gradle` — Gradle project settings
- `java-gradle-sample/src/main/java/com/example/App.java` — sample Java application
- `java-gradle-sample/src/test/java/com/example/AppTest.java` — JUnit test coverage
- `azure-pipelines-java.yml` — Azure Pipelines CI configuration for Java Gradle builds

### Gradle and Java DevOps workflow

1. Use Gradle to manage dependencies and compile Java code.
2. Execute unit tests with `gradle test`.
3. Package the application into a JAR with `gradle jar`.
4. Publish build artifacts using Azure Pipelines.
5. Extend this pipeline to deploy the JAR to a Java runtime or a Docker image for delivery.

### How to run locally

From the repository root:

```bash
cd java-gradle-sample
gradle clean test
gradle run
```

### How to use the Java pipeline

1. Create a new Azure DevOps pipeline pointing to `azure-pipelines-java.yml`.
2. Ensure the build agent has access to JDK 17 and Gradle.
3. Run the pipeline to execute build, test, and artifact publish stages.

### DevOps concepts applied

- Build automation with Gradle
- Dependency management via Maven Central
- Continuous integration using Azure Pipelines
- Artifact publishing for continuous delivery
- Separation of build/test stages and reusable Gradle tasks

## Task 4: Web Server using Docker

This repository includes Docker containerization artifacts and best practices for web server deployment.

### Included Docker assets

- `Dockerfile` — builds the Node.js web server container
- `docker-compose.yml` — local development and container lifecycle sample
- `server.js` — web server application served inside the container

### Docker workflow

1. Build the container image using `docker build -t devops-web-server .`.
2. Run the container with `docker run -p 3000:3000 devops-web-server`.
3. Use `docker-compose up` for local orchestration and lifecycle management.
4. Monitor health using Docker `HEALTHCHECK` and inspect container status.
5. Stop and remove containers cleanly with `docker-compose down`.

### Container lifecycle and commands

- Build: `docker build -t devops-web-server .`
- Run: `docker run --name web-server -p 3000:3000 devops-web-server`
- List containers: `docker ps`
- Stop container: `docker stop web-server`
- Remove container: `docker rm web-server`
- View logs: `docker logs web-server`
- Compose up: `docker-compose up --build`
- Compose down: `docker-compose down`

### Monitoring and troubleshooting

- Use `docker ps` to confirm the container is running.
- Use `docker inspect` to verify the container health status.
- Use `docker logs` to view application output and troubleshoot startup issues.
- Use `docker-compose logs` to inspect multi-service output.

### Docker best practices

- Keep the image small by using `node:20-alpine`.
- Add a health check to ensure the web server is reachable.
- Use `docker-compose` for local environment consistency.
- Keep application code and dependency installation separate in the Dockerfile.
- Clean up unused images and containers with `docker system prune` when needed.
