
# Argo CD React Demo

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white)

## Overview

A simple React application created to demonstrate a GitOps-based CI/CD workflow using GitHub Actions, Docker, Kubernetes, and Argo CD.

This project is part of my Argo CD learning series, where I explore how application source code changes can be delivered to a Kubernetes cluster using GitOps principles.

The project separates application source code from deployment configurations to demonstrate a common GitOps architecture.

## Related Repository

The Kubernetes deployment configurations are maintained in a separate repository:

[Argo CD GitOps Repository](https://github.com/CloudDevOpsHub/argocd-gitops)

## Architecture

```mermaid
flowchart TD
    A[Developer] -->|Push code| B[Application Repository]
    B --> C[GitHub Actions]
    C -->|Build and publish image| D[Container Registry]
    C -.->|Deployment configuration update| E[GitOps Repository]
    E -->|Desired state| F[Argo CD]
    F -->|Reconcile| G[Kubernetes Cluster]
    D -->|Container image| G
```

The diagram illustrates the intended end-to-end GitOps workflow.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend application |
| Vite | Development and build tooling |
| Node.js | Application build environment |
| Nginx | Serving the compiled frontend |
| Docker | Application containerization |
| GitHub Actions | CI automation |
| Kubernetes | Container orchestration |
| Argo CD | GitOps continuous delivery |

## Repository Structure

```text
argocd-react-demo/
├── .github/
│   └── workflows/       # GitHub Actions workflows
├── public/              # Static assets
├── src/                 # React application source
├── Dockerfile           # Container build configuration
├── package.json         # Dependencies and scripts
├── package-lock.json
├── eslint.config.js
├── vite.config.js
├── index.html
└── README.md
```

## Getting Started

### Prerequisites

- Git
- Node.js compatible with the project's Vite version
- npm
- Docker (for containerized execution)

### Clone the Repository

```bash
git clone https://github.com/clouddevopshub/argocd-react-demo.git
cd argocd-react-demo
```

### Install Dependencies

```bash
npm ci
```

### Run Locally

```bash
npm run dev
```

Open the URL displayed in the terminal.

### Run Lint Checks

```bash
npm run lint
```

### Build the Application

```bash
npm run build
```

The production build is generated in the `dist` directory.

## Running with Docker

The application uses a multi-stage Docker build.

- The Node.js build stage installs dependencies and builds the React application.
- The Nginx runtime stage serves the generated static files.

### Build the Container Image

```bash
docker build -t argocd-react-demo:local .
```

### Run the Container

```bash
docker run --rm -p 8080:80 argocd-react-demo:local
```

Access the application at:

http://localhost:8080

## CI/CD Workflow

The intended workflow consists of the following steps:

1. A developer pushes application changes to GitHub.
2. GitHub Actions executes the configured CI workflow.
3. A container image is built and published to a container registry.
4. The desired image version is updated in the GitOps repository.
5. Argo CD detects changes to the desired deployment state.
6. Kubernetes runs the updated application following synchronization.

Argo CD does not build application images. Its responsibility is to reconcile the Kubernetes cluster with the desired state defined in Git.

## Kubernetes Deployment

Deployment configurations are maintained separately in the GitOps repository.

For Kubernetes and Argo CD setup, refer to:

[GitOps Deployment Repository](https://github.com/CloudDevOpsHub/argocd-gitops)

## Learning Objectives

- Understand CI/CD and GitOps workflows.
- Containerize a frontend application.
- Explore GitHub Actions automation.
- Separate application code from deployment configurations.
- Understand how Argo CD manages Kubernetes deployments.

## References

- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vite.dev/)
- [Docker Documentation](https://docs.docker.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)

## Author

**Vikas**

Software Developer exploring cloud-native engineering,
GitOps, Kubernetes, and DevOps.

[GitHub Profile](https://github.com/CloudDevOpsHub)

---

This repository is intended for educational and demonstration purposes.
