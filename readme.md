# DevOps GitOps Project - EKS, Terraform, Jenkins & ArgoCD

## Overview

This project demonstrates a complete **GitOps-based CI/CD platform** using:

* Terraform for Infrastructure as Code (IaC)
* AWS EKS as the Kubernetes platform
* Jenkins for Continuous Integration (CI)
* Docker for containerization
* ArgoCD for Continuous Deployment (CD)
* GitHub as the source of truth

---

# Architecture

![Architecture Diagram](diagram.png)

## 1. Infrastructure Repository

Repository: `infrastructure-tf`

Contains:

* Terraform code
* Jenkinsfile for infrastructure deployment

Responsibilities:

* Create AWS infrastructure
* Create VPC
* Create EKS Cluster
* Install Jenkins
* Install ArgoCD

Flow:

```text
GitHub
    ↓
Jenkins Pipeline
    ↓
Terraform Plan
    ↓
Terraform Apply
    ↓
AWS EKS Cluster
```

---

## 2. Application Repository

Repository: `application`

Contains:

* Application source code
* Dockerfile
* Jenkinsfile

Responsibilities:

* Build application
* Run tests
* Build Docker image
* Push image to DockerHub
* Update Kubernetes manifests repository

Flow:

```text
GitHub
    ↓
Jenkins Pipeline
    ↓
Build
    ↓
Test
    ↓
Docker Build
    ↓
Push Docker Image
    ↓
Update Image Tag
```

---

## 3. GitOps Repository

Repository: `k8s-manifests`

Contains:

* Kubernetes manifests
* ArgoCD Applications

Responsibilities:

* Store deployment manifests
* Store image versions
* Act as the single source of truth

Example structure:

```text
k8s-manifests/
├── apps/
│   └── myapp/
│       ├── deployment.yaml
│       ├── service.yaml
│
└── argocd/
    └── myapp.yaml
```

Flow:

```text
Jenkins
    ↓
Update deployment.yaml image tag
    ↓
Push changes to GitHub
    ↓
ArgoCD detects change
    ↓
ArgoCD Sync
    ↓
Deployment updated in EKS
```

---

# Complete Deployment Flow

```text
Infrastructure Repository
        │
        ▼
Terraform creates AWS resources
        │
        ▼
EKS Cluster
        │
        ├── Jenkins
        └── ArgoCD

Application Repository
        │
        ▼
Jenkins Pipeline
        │
        ▼
Build Docker Image
        │
        ▼
Push to DockerHub
        │
        ▼
Update image tag in k8s-manifests repo
        │
        ▼
Git Push
        │
        ▼
ArgoCD detects change
        │
        ▼
Sync deployment
        │
        ▼
Application deployed to EKS
```

---

# Required Accounts

## GitHub Account

Used for:

* Infrastructure repository
* Application repository
* Kubernetes manifests repository

## AWS Account

Used for:

* EKS Cluster
* VPC
* IAM Resources
* ...

## DockerHub Account

Used for:

* Storing application images

---

# Repositories Required

## Repository 1: Infrastructure

```text
infrastructure-tf
```

Contents:

```text
terraform/
Jenkinsfile
README.md
```

---

## Repository 2: Application (Maven)

```text
https://github.com/minasaeedbasta/mvn-test
```

Contents:

```text
src/
Dockerfile
Jenkinsfile
README.md
```

---

## Repository 3: GitOps (ArgoCD)

```text
https://github.com/minasaeedbasta/eyouth-argocd
```

Contents:

```text
apps/
argocd/
README.md
```

---

# Way of Delivery

- **3 Private Repositories**: `infrastructure-tf`, `application`, and `k8s-manifests` — each serving a distinct role in the GitOps pipeline.
- **Application Access**: Once deployed, the application is exposed via a Kubernetes `Service` of type `LoadBalancer`. Retrieve the external URL with:
  ```bash
  kubectl get svc -n <namespace>
  ```
  The `EXTERNAL-IP` or hostname of the application's service provides the public endpoint.

---

# Key Takeaway

**Developers do not deploy directly to Kubernetes.**

Instead:

```text
Code Change
    ↓
Jenkins CI
    ↓
Docker Image
    ↓
Update Git Repository
    ↓
ArgoCD Sync
    ↓
Kubernetes Deployment
```

Git remains the **single source of truth**, and ArgoCD continuously ensures that the Kubernetes cluster matches the desired state stored in Git.
