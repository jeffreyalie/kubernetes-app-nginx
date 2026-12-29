# Kubernetes Nginx Application

This repository contains the infrastructure and deployment configuration for a simple Nginx web application deployed to Kubernetes using Helm charts.

## What It Does

This project deploys an Nginx web server that serves a basic HTML page. The application is containerized using Docker and deployed to Kubernetes clusters through Helm charts with environment-specific configurations.

## Folder Architecture

```
.
├── app/                    # Application source code
│   ├── Dockerfile         # Docker build configuration
│   └── index.html         # Web page content
├── helm-chart/            # Helm chart for Kubernetes deployment
│   └── kubernetes-app-nginx/
│       ├── Chart.yaml     # Helm chart metadata
│       ├── values.yaml    # Default values
│       ├── values-dev.yaml # Development environment values
│       ├── values-staging.yaml # Staging environment values
│       ├── values-live.yaml # Live environment values
│       ├── templates/     # Kubernetes manifest templates
│       │   ├── deployment.yaml
│       │   ├── services.yaml
│       │   └── ingress.yaml
├── .gitea/workflows/      # Gitea Actions CI/CD workflows
│   └── deploy_all.yml     # Main deployment workflow
└── Makefile               # Development and linting commands
```

## Current Workflow (Text Diagram)

```
[Workflow Dispatch]
        |
        v
[YAML & Helm Linting] → [Namespace Secrets Creation]
        |                        |
        v                        v
[Docker Image Build/Push] → [Deploy to dev (approval required)]
        |                        |
        v                        v
[Deploy to staging (approval required)] → [Deploy to live (approval required)]
```

## Current GHA Deployment Steps

1. **Linting Jobs**:
   - YAML syntax checking with yamllint
   - Helm chart linting
   - Workflow action linting

2. **Namespace Secrets Creation**:
   - Fetch kubeconfig from Vault/OpenBao
   - Create harbor-pull secret in dev, staging, and live namespaces

3. **Docker Image Build & Push**:
   - Fetch Harbor credentials from Vault
   - Build Docker image from app/ directory
   - Push image to Harbor registry

4. **Environment Deployments** (Sequential):
   - Dev environment deployment (requires manual approval)
   - Staging environment deployment (requires manual approval)
   - Live environment deployment (requires manual approval)

## Manual Deployment Steps

If manual deployment is needed:

1. Build Docker image:
```bash
docker build -t harbor.local/microk8s/kubernetes-app-nginx:v1.0 ./app
```

2. Push to Harbor registry:
```bash
docker push harbor.local/microk8s/kubernetes-app-nginx:v1.0
```

3. Deploy using Helm (example for dev):
```bash
helm upgrade --install kubernetes-app-nginx ./helm-chart/kubernetes-app-nginx \
  --namespace dev \
  --create-namespace \
  --values ./helm-chart/kubernetes-app-nginx/values-dev.yaml \
  --set image.repository="harbor.local/microk8s/kubernetes-app-nginx" \
  --set image.tag="v1.0" \
  --wait --timeout 2m
```

## Secrets Section

This project uses Vault/OpenBao for secrets management:

### Required Secrets:
- `VAULT_ADDR` - Vault server address
- `VAULT_ROLE_ID` - Vault authentication role ID  
- `VAULT_SECRET_ID` - Vault authentication secret ID

### Secret Sources:
- Kubernetes configurations are fetched from Vault during deployments
- Harbor registry credentials are fetched from Vault for image push operations

### Access Requirements:
- Each deployment environment requires manual approval before deployment
- The workflow needs access to the appropriate Vault paths for:
  - `homelab/data/microk8s` (for kubeconfig)
  - `homelab/data/harbor` (for Harbor credentials)

## Application Details

The application is a simple Nginx web server that serves a basic HTML page. The Docker image:
- Uses nginx:latest as base
- Copies the custom index.html file to /usr/share/nginx/html/index.html