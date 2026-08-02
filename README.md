# Azure Container Apps CI/CD Pipeline

[![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)](https://azure.microsoft.com/services/devops/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen.svg)](https://dev.azure.com/)
[![Deployment](https://img.shields.io/badge/Deployment-Azure_Container_Apps-blue.svg)](https://azure.microsoft.com/services/container-apps/)

---

## Overview

This project implements a fully automated CI/CD pipeline for deploying a containerized .NET Web API to Azure Container Apps. It leverages Azure DevOps, Azure Container Registry, and GitHub to enable continuous deployment with zero downtime.

---

## Architecture
```mermaid
graph LR
    A[GitHub Push] --> B[Azure Pipelines]
    B --> C[Docker Build]
    C --> D[Push to ACR]
    D --> E[Deploy to Container App]
```
### High-Level Workflow
GitHub Push → Azure Pipelines → Docker Build → ACR Push → Container App Deployment

text

### Component Diagram

---

## Technologies Used

| Category | Technology | Purpose |
|----------|------------|---------|
| **Language** | C# / .NET 8 | Web API development |
| **Containerization** | Docker | Container creation and management |
| **Container Registry** | Azure Container Registry (ACR) | Docker image storage |
| **Hosting** | Azure Container Apps | Serverless container execution |
| **Authentication** | Managed Identity (User-Assigned) | Secure service-to-service auth |
| **Messaging** | Azure Service Bus | Asynchronous communication |
| **CI/CD** | Azure DevOps Pipelines | Automated build and deployment |
| **Scaling** | HTTP Scaling | Dynamic replica management |
| **Deployment Strategy** | Blue-Green (Traffic Splitting) | Zero-downtime deployments |

---

## Project Structure
AZ2003/
├── .vscode/ # VS Code configuration
├── .github/ # GitHub workflows (if applicable)
├── Program.cs # Application entry point
├── appsettings.json # Application configuration
├── Dockerfile # Multi-stage Docker build
├── .dockerignore # Docker exclusions
├── .gitignore # Git exclusions
├── AZ2003.csproj # .NET project file
└── README.md # Documentation

text

---

## Azure Resources

| Resource | Name | Description |
|----------|------|-------------|
| **Resource Group** | `RG1` | Container for all Azure resources |
| **Virtual Network** | `VNET1` | Private network for Container Apps |
| **Subnet** | `ACASubnet` | Infrastructure subnet for Container Apps |
| **Container Registry** | `acraz2003rahal` | Docker image storage |
| **Service Bus** | `sb-az2003-0801622` | Messaging service |
| **Container App** | `aca-az2003` | Application hosting |
| **Managed Identity** | `uai-az2003` | Secure authentication identity |
| **Container App Environment** | `my-env` | Managed environment for Container Apps |

---

## CI/CD Pipeline Details

### Pipeline Stages

| Stage | Description | Status |
|-------|-------------|--------|
| **Trigger** | Push to `main` branch | [![Trigger](https://img.shields.io/badge/Trigger-Active-brightgreen.svg)](https://github.com/) |
| **Build** | .NET build and Docker image creation | [![Build](https://img.shields.io/badge/Build-Passing-brightgreen.svg)](https://dev.azure.com/) |
| **Push** | Upload image to Azure Container Registry | [![Push](https://img.shields.io/badge/Push-Successful-brightgreen.svg)](https://azure.microsoft.com/services/container-registry/) |
| **Deploy** | Deploy to Azure Container Apps | [![Deploy](https://img.shields.io/badge/Deploy-Succeeded-brightgreen.svg)](https://azure.microsoft.com/services/container-apps/) |
| **Scale** | Apply HTTP scaling rules | [![Scale](https://img.shields.io/badge/Scale-Configured-blue.svg)](https://learn.microsoft.com/en-us/azure/container-apps/scale-app) |
| **Traffic Split** | 75%/25% split between revisions | [![Traffic Split](https://img.shields.io/badge/Split-75%2F25-blue.svg)](https://learn.microsoft.com/en-us/azure/container-apps/revisions-traffic-splitting) |

### Pipeline Configuration (YAML)

```yaml
trigger:
- main

pool:
  name: default

steps:
- task: AzureContainerApps@1
  inputs:
    azureSubscription: 'Azure for Students(4a5f4cd0-fe69-4dcb-904d-eea7fd370909)'
    imageToDeploy: 'acraz2003rahal.azurecr.io/aspnetcorecontainer:latest'
    containerAppName: 'aca-az2003'
    resourceGroup: 'RG1'
```

## Key Features Implemented

### 1. Containerized Application
- Multi-stage Dockerfile for optimized image size
- Automatic build on code changes

### 2. Secure Authentication
- User-assigned managed identity for authentication
- AcrPull permissions for image access
- Service Bus connection using managed identity

### 3. HTTP Scaling
- Minimum replicas: 0
- Maximum replicas: 2
- Scaling threshold: 10,000 concurrent requests

### 4. Revision Management
- Multiple revision mode enabled
- Revision labels: `en cours` (active) and `mise à jour` (updated)
- Traffic distribution: 75% to `en cours`, 25% to `mise à jour`

### 5. CI/CD Automation
- Automated pipeline triggered by GitHub pushes
- Self-hosted agent for build and deployment
- Automatic revision creation on deployment

---

## Testing Instructions

### 1. Access the API

```bash
curl -X GET https://aca-az2003.nicewave-463b7b6c.italynorth.azurecontainerapps.io/weatherforecast
```

### 2. Expected Response

```json
[
  {
    "date": "2026-08-03",
    "temperatureC": 12,
    "summary": "Cool",
    "temperatureF": 53,
    "version": "v2"
  },
  ...
]
```

### 3. Verify Traffic Splitting

- Send 20 requests to the endpoint
- Approximately 15 should come from the `en cours` revision (75%)
- Approximately 5 should come from the `mise à jour` revision (25%)

---

## Cleanup

To delete all Azure resources and avoid charges:

```bash
az group delete --name RG1 --yes --no-wait
```

---

## Documentation References

- [Azure Container Apps Documentation](https://learn.microsoft.com/en-us/azure/container-apps/)
- [Azure DevOps Pipelines](https://learn.microsoft.com/en-us/azure/devops/pipelines/)
- [Docker Documentation](https://docs.docker.com/)
- [.NET Documentation](https://learn.microsoft.com/en-us/dotnet/)

---

## Author

**Nadjiba Rahal**

- GitHub: [Nadjiba-Rahal](https://github.com/Nadjiba-Rahal)
- Email: rahalnadjiba5@gmail.com

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
```
