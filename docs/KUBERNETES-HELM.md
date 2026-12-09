# HackHub — Complete Kubernetes, Helm & GitOps Deployment Guide

> A comprehensive guide to deploying, configuring, managing, and updating HackHub using Kubernetes (k3s), Helm, Docker, GitHub Container Registry (GHCR), GitHub Actions, and Argo CD.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Deployment Architecture](#2-deployment-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Repository Structure](#4-repository-structure)
5. [Prerequisites](#5-prerequisites)
6. [Understanding the Helm Chart](#6-understanding-the-helm-chart)
7. [Container Images and GHCR](#7-container-images-and-ghcr)
8. [Kubernetes Cluster Setup](#8-kubernetes-cluster-setup)
9. [Namespace and Secrets](#9-namespace-and-secrets)
10. [Environment Configuration](#10-environment-configuration)
11. [PostgreSQL and Redis](#11-postgresql-and-redis)
12. [Database Migrations](#12-database-migrations)
13. [Services, Ingress and Networking](#13-services-ingress-and-networking)
14. [Resources, Autoscaling and Availability](#14-resources-autoscaling-and-availability)
15. [Deploying with Helm](#15-deploying-with-helm)
16. [GitHub Actions CI/CD](#16-github-actions-cicd)
17. [GitOps with Argo CD](#17-gitops-with-argo-cd)
18. [Automatic Versioning and Image Updates](#18-automatic-versioning-and-image-updates)
19. [Monitoring and Logs](#19-monitoring-and-logs)
20. [Updating the Deployment](#20-updating-the-deployment)
21. [Rollback and Recovery](#21-rollback-and-recovery)
22. [Troubleshooting](#22-troubleshooting)
23. [Security Recommendations](#23-security-recommendations)
24. [Deployment Checklist](#24-deployment-checklist)
25. [Useful Commands](#25-useful-commands)

---

# 1. Introduction

HackHub uses Kubernetes to deploy and manage its application services and supporting infrastructure.

The deployment architecture combines several technologies:

| Technology       | Responsibility                      |
| ---------------- | ----------------------------------- |
| Kubernetes       | Container orchestration             |
| k3s              | Lightweight Kubernetes distribution |
| Helm             | Kubernetes package management       |
| Docker           | Application containerization        |
| GHCR             | Container image storage             |
| GitHub Actions   | CI/CD automation                    |
| Semantic Release | Automated application versioning    |
| Argo CD          | GitOps-based continuous deployment  |
| PostgreSQL       | Persistent relational database      |
| Redis            | Cache and supporting infrastructure |

The main goal is to make HackHub deployment:

- Repeatable.
- Version-controlled.
- Automated.
- Easy to maintain.
- Consistent across environments.
- Recoverable through Git and deployment history.

## 1.1 What happens during deployment?

The deployment process has two main stages.

**Stage 1 — Application release**

GitHub Actions validates the code, calculates the release version, builds Docker images, and publishes them to GHCR.

**Stage 2 — Kubernetes deployment**

The GitOps workflow updates the production Helm configuration. Argo CD detects the change and synchronizes the Kubernetes cluster.

This separates application development from production infrastructure management.

---

# 2. Deployment Architecture

## 2.1 High-level architecture

```text
                         Internet
                            |
                     Ingress Controller
                            |
          +-----------------+-----------------+
          |                 |                 |
      Web Domain        Admin Domain       Judge Domain
          |                 |                 |
       Web App          Admin App          Judge App
          |
      API Gateway
          |
   +------+------+------+------+------+------+
   |      |      |      |      |      |      |
  Auth  Project Judge Showcase Chat   Admin
 Service Service Service Service Service Service
   |      |      |      |      |      |
   +------+------+------+------+------+------+
                  |
          +-------+-------+
          |               |
      PostgreSQL         Redis
          |
     Persistent Volume
```

## 2.2 CI/CD and GitOps architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Pull Request
    |
    v
GitHub Actions CI
    |
    +---- Format / Lint
    |
    +---- Type Check
    |
    +---- Tests
    |
    v
Merge into main
    |
    v
Semantic Release
    |
    v
Docker Image Build
    |
    v
GitHub Container Registry
    |
    v
Update Helm Production Values
    |
    v
GitOps Commit to main
    |
    v
Argo CD Detects Git Changes
    |
    v
Kubernetes Synchronization
    |
    v
HackHub Updated
```

## 2.3 Application services

HackHub contains ten application workloads.

| Service          | Responsibility                      |
| ---------------- | ----------------------------------- |
| Auth Service     | Authentication and user identity    |
| Admin Service    | Administrative operations           |
| API Gateway      | API entry point and request routing |
| Project Service  | Project-related operations          |
| Judge Service    | Evaluation and judging operations   |
| Showcase Service | Project showcase functionality      |
| Chat Service     | Communication functionality         |
| Web              | Main frontend                       |
| Admin            | Administrative frontend             |
| Judge            | Judge-facing frontend               |

## 2.4 Infrastructure components

| Component             | Responsibility                    |
| --------------------- | --------------------------------- |
| PostgreSQL            | Persistent relational data        |
| Redis                 | Cache and supporting data         |
| ConfigMap             | Non-sensitive configuration       |
| Secret                | Sensitive configuration           |
| Deployment            | Application workload management   |
| Service               | Internal service discovery        |
| StatefulSet           | Stateful infrastructure workloads |
| PersistentVolumeClaim | Persistent storage requests       |
| Ingress               | External HTTP/HTTPS routing       |
| Job                   | Database migration execution      |
| HPA                   | Horizontal Pod Autoscaling        |
| PDB                   | Pod Disruption Budget             |

Actual service names, ports, dependencies, environment variables, and database configuration must match the application and Helm templates.

---

# 3. Technology Stack

| Technology       | Purpose                             |
| ---------------- | ----------------------------------- |
| Kubernetes       | Container orchestration             |
| k3s              | Lightweight Kubernetes distribution |
| Helm 3           | Kubernetes deployment packaging     |
| Docker           | Containerization                    |
| GHCR             | Container image registry            |
| GitHub Actions   | CI/CD workflows                     |
| Semantic Release | Semantic version management         |
| Argo CD          | GitOps continuous delivery          |
| PostgreSQL       | Persistent database                 |
| Redis            | Cache and supporting data           |

### Why use Helm?

Without Helm, Kubernetes resources would need to be maintained as separate YAML files.

Helm groups these resources into one reusable chart.

It provides:

- Reusable templates.
- Centralized configuration.
- Environment-specific values.
- Release history.
- Upgrade and rollback support.
- Easier resource management.

### Why use Argo CD?

Argo CD follows the GitOps model.

Instead of manually applying every production change, Argo CD continuously compares the configuration in Git with the resources running in Kubernetes.

Git becomes the source of truth for the desired deployment configuration.

---

# 4. Repository Structure

The deployment-related repository structure is:

```text
HackHub/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── release.yml
│       ├── docker-publish.yml
│       └── update-gitops.yml
│
├── apps/
│   ├── auth-service/
│   ├── admin-service/
│   ├── api-gateway/
│   ├── project-service/
│   ├── judge-service/
│   ├── showcase-service/
│   ├── chat-service/
│   ├── web/
│   ├── admin/
│   └── judge/
│
├── helm/
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── values-dev.yaml
│   ├── values-prod.yaml
│   ├── .helmignore
│   │
│   └── templates/
│       ├── _helpers.tpl
│       ├── configmap.yaml
│       ├── serviceaccount.yaml
│       ├── apps.yaml
│       ├── migration.yaml
│       ├── postgres.yaml
│       ├── redis.yaml
│       ├── ingress.yaml
│       ├── autoscaling.yaml
│       └── pdb.yaml
│
├── gitops/
│   └── argocd/
│       └── application.yaml
│
└── docs/
    └── KUBERNETES-HELM.md
```

**Important:** The Helm chart is directly inside `helm/`. There is no additional `helm/hackhub/` directory in this layout.

## 4.1 GitHub Actions workflows

| Workflow             | Responsibility                              |
| -------------------- | ------------------------------------------- |
| `ci.yml`             | Code quality, testing, and build validation |
| `release.yml`        | Release version calculation                 |
| `docker-publish.yml` | Build and publish Docker images             |
| `update-gitops.yml`  | Update production Helm configuration        |

The exact triggers and dependencies must be configured in the corresponding workflow files.

## 4.2 Helm chart files

| File                  | Responsibility                               |
| --------------------- | -------------------------------------------- |
| `Chart.yaml`          | Chart name, version, and application version |
| `values.yaml`         | Default configuration                        |
| `values-dev.yaml`     | Development overrides                        |
| `values-prod.yaml`    | Production overrides                         |
| `_helpers.tpl`        | Reusable template helpers                    |
| `apps.yaml`           | Application Deployments and Services         |
| `configmap.yaml`      | Shared non-sensitive configuration           |
| `serviceaccount.yaml` | Service account                              |
| `migration.yaml`      | Database migration Job                       |
| `postgres.yaml`       | PostgreSQL resources                         |
| `redis.yaml`          | Redis resources                              |
| `ingress.yaml`        | External routing                             |
| `autoscaling.yaml`    | Horizontal Pod Autoscalers                   |
| `pdb.yaml`            | Pod Disruption Budgets                       |

---

# 5. Prerequisites

Install these tools before deploying HackHub.

| Tool        | Purpose                            |
| ----------- | ---------------------------------- |
| Docker      | Build and inspect container images |
| kubectl     | Manage Kubernetes resources        |
| Helm 3      | Install and upgrade Helm charts    |
| Git         | Version control                    |
| GitHub CLI  | Optional GitHub management         |
| Argo CD CLI | Optional Argo CD management        |

Verify installations:

```bash
docker --version
kubectl version --client
helm version
git --version
argocd version --client
```

The Argo CD CLI is optional if you manage Argo CD through its web interface or Kubernetes manifests.

## 5.1 Kubernetes cluster requirements

This project targets a lightweight k3s cluster.

The initial deployment target is:

| Component               | Target                 |
| ----------------------- | ---------------------- |
| Kubernetes distribution | k3s                    |
| Nodes                   | 1                      |
| Architecture            | amd64                  |
| Container runtime       | Containerd through k3s |
| Package manager         | Helm                   |
| Registry                | GHCR                   |

Check cluster connectivity:

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

Check node readiness:

```bash
kubectl get nodes
```

A node should report `Ready`.

## 5.2 Important single-node considerations

A single-node cluster is suitable for learning, testing, and smaller deployments.

However:

- It has no node-level high availability.
- Node failure makes the workloads unavailable.
- CPU and memory are limited.
- HPA cannot create more physical capacity.
- Database backups are essential.
- Storage capacity must be monitored.

Do not assume that multiple replicas provide high availability when all replicas run on the same node.

---

# 6. Understanding the Helm Chart

The chart is located at:

```text
helm/
```

## 6.1 Chart.yaml

`Chart.yaml` contains Helm chart metadata.

Example:

```yaml
apiVersion: v2
name: hackhub
description: HackHub Kubernetes deployment chart
type: application
version: 0.2.0
appVersion: "1.0.0"
```

Important fields:

| Field         | Meaning                |
| ------------- | ---------------------- |
| `apiVersion`  | Helm chart API version |
| `name`        | Chart name             |
| `description` | Chart description      |
| `type`        | Chart type             |
| `version`     | Helm chart version     |
| `appVersion`  | Application version    |

The GitOps workflow updates the chart version and application version when a new release is deployed.

## 6.2 values.yaml

This file contains the default deployment configuration.

It controls settings such as:

- Container registry.
- Image organization.
- Image tag.
- Application ports.
- Replicas.
- Resource requests and limits.
- PostgreSQL configuration.
- Redis configuration.
- Ingress settings.
- Shared application configuration.
- Autoscaling settings.
- Pod Disruption Budget settings.

Example:

```yaml
image:
  registry: ghcr.io
  organization: chandrakantamandal/hackhub
  tag: latest
  pullPolicy: IfNotPresent
  pullSecrets: []

postgres:
  enabled: true

redis:
  enabled: true

ingress:
  enabled: false
```

The actual chart may contain additional settings.

## 6.3 values-dev.yaml

Development-specific overrides belong here.

Typical settings include:

- Local or development hostnames.
- Lower resource requirements.
- One application replica.
- Development configuration.
- Disabled public Ingress.

## 6.4 values-prod.yaml

Production-specific overrides belong here.

Typical settings include:

- Production hostnames.
- Higher storage capacity.
- Production replica counts.
- Production CORS configuration.
- Enabled Ingress.
- Production image tag.

The production image tag is updated by the GitOps workflow.

## 6.5 How Helm merges values

Helm applies values in order.

For example:

```bash
helm template hackhub ./helm \
  -f ./helm/values.yaml \
  -f ./helm/values-prod.yaml
```

The second file overrides matching values in the first file.

Command-line `--set` values can override values from files.

## 6.6 Template responsibilities

Helm templates convert configuration into Kubernetes manifests.

For example:

```text
values.yaml
    |
    v
Helm Template Engine
    |
    +---- apps.yaml
    |
    +---- postgres.yaml
    |
    +---- redis.yaml
    |
    +---- ingress.yaml
    |
    +---- migration.yaml
    |
    v
Kubernetes YAML Manifests
```

Templates use Helm functions such as:

- `include`
- `range`
- `if`
- `default`
- `toYaml`
- `nindent`
- `quote`

These allow the chart to generate resources dynamically from values files.

## 6.7 Validate the chart

Run:

```bash
helm lint ./helm
```

Render development configuration:

```bash
helm template hackhub ./helm \
  --namespace hackhub \
  -f ./helm/values-dev.yaml
```

Render production configuration:

```bash
helm template hackhub ./helm \
  --namespace hackhub \
  -f ./helm/values-prod.yaml
```

Render the production configuration with an explicit image tag:

```bash
helm template hackhub ./helm \
  --namespace hackhub \
  -f ./helm/values-prod.yaml \
  --set image.tag=1.2.3
```

Review the generated resources before deployment.

---

# 7. Container Images and GHCR

HackHub uses GitHub Container Registry to store its Docker images.

Registry:

```text
ghcr.io
```

Expected image naming pattern:

```text
ghcr.io/chandrakantamandal/hackhub/hackhub-<service>:<version>
```

Example:

```text
ghcr.io/chandrakantamandal/hackhub/hackhub-auth-service:1.0.0
```

## 7.1 Application images

The expected application image mapping is:

| Image                      | Dockerfile                         |
| -------------------------- | ---------------------------------- |
| `hackhub-auth-service`     | `apps/auth-service/Dockerfile`     |
| `hackhub-admin-service`    | `apps/admin-service/Dockerfile`    |
| `hackhub-api-gateway`      | `apps/api-gateway/Dockerfile`      |
| `hackhub-project-service`  | `apps/project-service/Dockerfile`  |
| `hackhub-judge-service`    | `apps/judge-service/Dockerfile`    |
| `hackhub-showcase-service` | `apps/showcase-service/Dockerfile` |
| `hackhub-chat-service`     | `apps/chat-service/Dockerfile`     |
| `hackhub-web`              | `apps/web/Dockerfile`              |
| `hackhub-admin`            | `apps/admin/Dockerfile`            |
| `hackhub-judge`            | `apps/judge/Dockerfile`            |

These names must match the image naming logic in `helm/templates/apps.yaml`.

## 7.2 How images are published

The Docker publishing workflow is responsible for:

1. Checking out the repository.
2. Authenticating with GHCR.
3. Building the application images.
4. Tagging the images.
5. Publishing the images.

The workflow should publish all required images for the same release version.

## 7.3 Example Docker image tags

```text
latest
sha-<short-commit>
1.2.3
```

For production deployments, prefer immutable semantic version tags.

Do not use `latest` as the production release reference.

## 7.4 Private GHCR packages

If the images are private, create an image pull secret:

```bash
kubectl create secret docker-registry ghcr-secret \
  --namespace hackhub \
  --docker-server=ghcr.io \
  --docker-username=YOUR_GITHUB_USERNAME \
  --docker-password=YOUR_GITHUB_TOKEN
```

Configure the chart:

```yaml
image:
  pullSecrets:
    - name: ghcr-secret
```

The token should have only the permissions required to pull the packages.

For public packages, this secret is generally unnecessary.

---

# 8. Kubernetes Cluster Setup

Before deploying HackHub, confirm that Kubernetes is running.

## 8.1 Check cluster information

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

## 8.2 Check available storage

```bash
kubectl get storageclass
kubectl get pv
kubectl get pvc -A
```

The cluster needs a working StorageClass or another suitable persistent volume provisioning method for PostgreSQL and Redis storage.

## 8.3 Check available resources

```bash
kubectl top nodes
kubectl top pods -A
```

Metrics Server must be available for `kubectl top` and resource-based HPA metrics.

## 8.4 Check Ingress classes

```bash
kubectl get ingressclass
```

k3s commonly installs Traefik by default. The current HackHub production configuration expects an NGINX class.

Choose one approach:

- Install NGINX Ingress Controller.
- Configure the chart to use the existing Traefik controller.

Do not configure an Ingress class that is not installed in the cluster.

---

# 9. Namespace and Secrets

## 9.1 Create the namespace

HackHub uses:

```text
hackhub
```

Create it:

```bash
kubectl create namespace hackhub
```

Verify:

```bash
kubectl get namespace hackhub
```

When using the provided Argo CD Application, namespace creation can also be handled by its Helm synchronization settings.

## 9.2 Kubernetes Secrets

Passwords, authentication secrets, and credentials should be stored in Kubernetes Secrets.

The chart references:

```text
hackhub-secrets
```

The expected Secret name and keys must match the actual Helm templates and application configuration.

## 9.3 Example environment configuration

The following is illustrative:

```env
DATABASE_URL=postgresql://username:password@hackhub-postgres:5432/hackhub
REDIS_URL=redis://:password@hackhub-redis:6379
BETTER_AUTH_SECRET=replace-with-a-secure-secret
JWT_SECRET=replace-with-a-secure-secret
```

Add any other variables required by the individual services.

Do not assume that these example values represent the complete application environment schema.

## 9.4 Create secrets using helper scripts

If the repository includes the helper scripts, use the PowerShell version on Windows:

```powershell
.\scripts\create-k8s-secret.ps1
```

Or use Bash:

```bash
chmod +x scripts/create-k8s-secret.sh
./scripts/create-k8s-secret.sh
```

These commands assume that the scripts exist in the repository and implement the required Secret creation logic.

## 9.5 Verify Secrets

```bash
kubectl get secrets -n hackhub
```

Inspect Secret metadata:

```bash
kubectl describe secret hackhub-secrets -n hackhub
```

Avoid commands that print Secret data in shared terminals or CI logs.

## 9.6 Ignore local secret files

Add local secret configuration files to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
.env.k8s
```

Review your existing ignore rules before adding patterns.

Never commit production credentials.

---

# 10. Environment Configuration

HackHub maintains separate environment-specific values files.

```text
helm/
├── values.yaml
├── values-dev.yaml
└── values-prod.yaml
```

## 10.1 Configuration responsibilities

| Configuration                      | Recommended location |
| ---------------------------------- | -------------------- |
| Application replicas               | Helm values          |
| CPU and memory                     | Helm values          |
| Image registry                     | Helm values          |
| Image tag                          | Helm values          |
| Ingress hostname                   | Helm values          |
| Non-sensitive application settings | ConfigMap            |
| Database passwords                 | Secret               |
| Redis password                     | Secret               |
| Authentication secrets             | Secret               |
| API tokens                         | Secret               |

## 10.2 Development deployment

Use:

```bash
helm upgrade --install hackhub ./helm \
  --namespace hackhub \
  --create-namespace \
  -f ./helm/values-dev.yaml
```

## 10.3 Production configuration

Use:

```bash
helm template hackhub ./helm \
  --namespace hackhub \
  -f ./helm/values-prod.yaml
```

Production values should be reviewed before deployment.

Do not store passwords, API keys, or tokens in committed values files.

---

# 11. PostgreSQL and Redis

HackHub uses PostgreSQL and Redis as supporting infrastructure.

## 11.1 PostgreSQL

PostgreSQL stores persistent application data.

The Helm chart defines the PostgreSQL workload, service, and persistent storage configuration.

Example configuration:

```yaml
postgres:
  enabled: true
  image:
    repository: postgres
    tag: "16-alpine"
  persistence:
    size: 8Gi
```

This is illustrative. Use the exact field structure in the chart's actual `values.yaml`.

Check PostgreSQL resources:

```bash
kubectl get pods -n hackhub
kubectl get pvc -n hackhub
kubectl get services -n hackhub
```

Inspect logs:

```bash
kubectl logs -n hackhub statefulset/hackhub-postgres
```

The StatefulSet name must match the rendered resource name.

## 11.2 Redis

Redis provides caching and other supporting infrastructure.

Example configuration:

```yaml
redis:
  enabled: true
  image:
    repository: redis
    tag: "7-alpine"
  persistence:
    size: 2Gi
```

Check Redis:

```bash
kubectl get pods -n hackhub
kubectl get services -n hackhub
```

Inspect logs:

```bash
kubectl logs -n hackhub statefulset/hackhub-redis
```

The StatefulSet name must match the rendered resource name.

## 11.3 Persistent storage

Verify storage:

```bash
kubectl get pv
kubectl get pvc -n hackhub
```

PostgreSQL data must use persistent storage.

Important considerations:

- Confirm the StorageClass.
- Monitor disk capacity.
- Configure backups.
- Test restoration.
- Review the PVC reclaim policy.
- Avoid accidental volume deletion.

Persistent volumes are not a replacement for database backups.

---

# 12. Database Migrations

HackHub includes a Kubernetes Job for database migrations.

The migration Job is defined in:

```text
helm/templates/migration.yaml
```

## 12.1 Migration purpose

A migration Job updates the database schema to match the application version being deployed.

The expected lifecycle is:

```text
New Application Release
          |
          v
New Container Image
          |
          v
Migration Job
          |
          v
Database Schema Update
          |
          v
Application Deployment
```

## 12.2 Migration requirements

The migration image must contain:

- The required migration files.
- The database schema.
- The necessary workspace packages.
- The correct runtime.
- All dependencies.
- The configured migration command.

The chart's migration template must also correctly configure:

- Database credentials.
- Database hostname.
- Job retry behavior.
- Job timeout.
- Migration image tag.
- Required dependencies.

## 12.3 Inspect migration Jobs

```bash
kubectl get jobs -n hackhub
```

Describe a Job:

```bash
kubectl describe job JOB_NAME -n hackhub
```

Read logs:

```bash
kubectl logs job/JOB_NAME -n hackhub
```

Database migrations should be tested before production releases.

Also consider migration compatibility with currently running application replicas. A failed migration can prevent a successful rollout, and not every database migration can safely be reversed.

---

# 13. Services, Ingress and Networking

## 13.1 Kubernetes Services

Services provide stable internal network endpoints for application workloads.

Check services:

```bash
kubectl get services -n hackhub
```

Describe a service:

```bash
kubectl describe service SERVICE_NAME -n hackhub
```

## 13.2 Internal communication

Application services communicate using Kubernetes DNS.

A typical internal hostname follows this pattern:

```text
SERVICE_NAME.NAMESPACE.svc.cluster.local
```

For example:

```text
hackhub-postgres.hackhub.svc.cluster.local
```

Use the actual Service names generated by the chart.

## 13.3 Ingress routing

Ingress exposes selected HTTP/HTTPS application endpoints.

Example domain structure:

```text
hackhub.example.com
admin.hackhub.example.com
judge.hackhub.example.com
```

The chart configuration defines the hosts and paths.

Check Ingress resources:

```bash
kubectl get ingress -n hackhub
kubectl describe ingress -n hackhub
```

## 13.4 Ingress Controller

Check available Ingress classes:

```bash
kubectl get ingressclass
```

If the cluster uses NGINX:

```yaml
ingress:
  enabled: true
  className: nginx
```

If the cluster uses Traefik, configure the chart for the installed Traefik class instead.

## 13.5 DNS

Configure DNS records to point the application domains to the public IP or load balancer serving the Ingress Controller.

## 13.6 TLS

Production deployments should use HTTPS.

Configure the TLS Secret referenced by the chart.

Verify:

```bash
kubectl get secrets -n hackhub
kubectl get ingress -n hackhub
```

Never expose PostgreSQL or Redis directly to the public internet.

---

# 14. Resources, Autoscaling and Availability

The Helm chart supports resource configuration, health checks, autoscaling, and disruption budgets.

## 14.1 Resource requests and limits

Requests tell Kubernetes the resources a container needs for scheduling.

Limits restrict resource consumption.

Example:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

The actual values should be based on measured application requirements.

## 14.2 Horizontal Pod Autoscaler

HPA adjusts the replica count according to configured metrics.

Check HPA:

```bash
kubectl get hpa -n hackhub
```

Describe HPA:

```bash
kubectl describe hpa -n hackhub
```

CPU-based HPA requires Metrics Server.

The chart's autoscaling configuration must be enabled before HPA resources are rendered.

## 14.3 Pod Disruption Budget

PDB helps control voluntary disruptions.

Check:

```bash
kubectl get pdb -n hackhub
```

For a single-node cluster, remember that a PDB cannot provide node-level availability.

A PDB with `minAvailable: 1` can also block voluntary eviction when only one replica exists.

## 14.4 Resource monitoring

```bash
kubectl top nodes
kubectl top pods -n hackhub
```

Use this information to tune resource requests and limits.

---

# 15. Deploying with Helm

Helm can deploy HackHub directly without Argo CD.

Use this approach for initial testing, development, and manually managed deployments.

**Do not use independent Helm CLI management for production resources already managed by Argo CD.**

## 15.1 Validate the chart

```bash
helm lint ./helm
```

Validate production values:

```bash
helm lint ./helm -f ./helm/values-prod.yaml
```

## 15.2 Render development manifests

```bash
helm template hackhub ./helm \
  --namespace hackhub \
  -f ./helm/values-dev.yaml
```

## 15.3 Render production manifests

```bash
helm template hackhub ./helm \
  --namespace hackhub \
  -f ./helm/values-prod.yaml
```

## 15.4 Install development deployment

```bash
helm upgrade --install hackhub ./helm \
  --namespace hackhub \
  --create-namespace \
  -f ./helm/values-dev.yaml \
  --wait \
  --timeout 10m
```

## 15.5 Install production deployment

For a manually managed production installation:

```bash
helm upgrade --install hackhub ./helm \
  --namespace hackhub \
  --create-namespace \
  -f ./helm/values-prod.yaml \
  --wait \
  --timeout 15m
```

## 15.6 Verify the release

```bash
helm list -n hackhub
helm status hackhub -n hackhub
```

## 15.7 Verify resources

```bash
kubectl get all -n hackhub
kubectl get pvc -n hackhub
kubectl get ingress -n hackhub
kubectl get jobs -n hackhub
```

The required Kubernetes Secrets and private registry credentials must exist before workloads start.

---

# 16. GitHub Actions CI/CD

GitHub Actions automates the application release process.

The project uses separate workflow responsibilities.

## 16.1 CI workflow

File:

```text
.github/workflows/ci.yml
```

Responsibilities:

- Check out the repository.
- Install dependencies.
- Validate formatting and linting.
- Run type checks.
- Run tests.
- Validate application builds.

Pull requests should run validation before code is merged.

A pull request must not update the production image tag.

## 16.2 Release workflow

File:

```text
.github/workflows/release.yml
```

Responsibilities:

- Run the release process after the appropriate branch event.
- Determine the next semantic version.
- Generate release metadata.
- Make the released version available to downstream jobs.

The release process must be configured to ignore GitOps-only commits if those commits should not generate new application releases.

## 16.3 Docker publishing workflow

File:

```text
.github/workflows/docker-publish.yml
```

Responsibilities:

- Authenticate with GHCR.
- Build the ten application images.
- Apply the release version.
- Publish images.
- Report publishing success or failure.

The image tag must be consistent across the application workloads if the Helm chart uses one shared image tag.

## 16.4 GitOps update workflow

File:

```text
.github/workflows/update-gitops.yml
```

Responsibilities:

- Receive the released application version.
- Check out the `main` branch.
- Update `helm/Chart.yaml`.
- Update `helm/values-prod.yaml`.
- Validate the chart.
- Commit and push the configuration change.

The workflow uses inline `yq` commands. A separate custom image-update shell script is not required.

## 16.5 Permissions

The GitOps update workflow needs permission to write repository contents.

Example:

```yaml
permissions:
  contents: write
```

Branch protection and repository rules must permit the intended GitHub Actions update mechanism.

---

# 17. GitOps with Argo CD

Argo CD continuously monitors Git and reconciles the cluster with the desired deployment configuration.

HackHub stores its Argo CD Application manifest at:

```text
gitops/argocd/application.yaml
```

## 17.1 Install Argo CD

Create the namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for the components:

```bash
kubectl get pods -n argocd -w
```

## 17.2 Access the Argo CD UI

Forward the service port:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

Retrieve the initial administrator password:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

Change the initial password after logging in.

## 17.3 Argo CD Application configuration

The HackHub Application should use these settings:

| Setting      | Value                                               |
| ------------ | --------------------------------------------------- |
| Repository   | `https://github.com/ChandrakantaMandal/HackHub.git` |
| Branch       | `main`                                              |
| Path         | `helm`                                              |
| Release name | `hackhub`                                           |
| Namespace    | `hackhub`                                           |
| Values       | `values.yaml`, `values-prod.yaml`                   |
| Sync policy  | Automated                                           |

The chart path is `helm`, not `helm/hackhub`.

## 17.4 Register the application

Apply:

```bash
kubectl apply -f gitops/argocd/application.yaml
```

Check:

```bash
kubectl get applications -n argocd
```

Inspect:

```bash
kubectl describe application hackhub -n argocd
```

For private repositories, configure repository credentials in Argo CD.

## 17.5 Automated synchronization

With automated synchronization enabled, Argo CD can:

- Detect Git changes.
- Render Helm templates.
- Apply updated resources.
- Reconcile configuration drift.
- Remove resources deleted from desired configuration when pruning is enabled.
- Restore Git-defined configuration when self-healing is enabled.

Review pruning carefully before using it with persistent resources.

## 17.6 Source of truth

The production deployment configuration is stored in Git.

Avoid making routine manual changes directly to Kubernetes resources managed by Argo CD.

Instead:

1. Update the Helm values or templates.
2. Commit the change.
3. Push it to the tracked branch.
4. Allow Argo CD to synchronize.

---

# 18. Automatic Versioning and Image Updates

HackHub uses Semantic Release and GitHub Actions to automate application releases.

## 18.1 Release flow

```text
Pull Request
     |
     v
CI Validation
     |
     v
Merge into main
     |
     v
Semantic Release
     |
     v
Release Version
     |
     v
Build Application Images
     |
     v
Publish Images to GHCR
     |
     v
Update Helm Chart Version
     |
     v
Update Production Image Tag
     |
     v
Commit GitOps Changes
     |
     v
Argo CD Detects Changes
     |
     v
Kubernetes Deployment
```

## 18.2 Version example

Suppose the release workflow calculates:

```text
1.2.3
```

The Docker workflow publishes images such as:

```text
ghcr.io/chandrakantamandal/hackhub/hackhub-web:1.2.3
ghcr.io/chandrakantamandal/hackhub/hackhub-auth-service:1.2.3
ghcr.io/chandrakantamandal/hackhub/hackhub-api-gateway:1.2.3
```

All required application images should be published successfully before production is updated.

## 18.3 Helm metadata update

The GitOps workflow updates:

```text
helm/Chart.yaml
```

Example:

```yaml
version: 1.2.3
appVersion: "1.2.3"
```

## 18.4 Production image update

The workflow updates:

```text
helm/values-prod.yaml
```

For example, if the chart uses the shared image tag:

```yaml
image:
  tag: "1.2.3"
```

The actual YAML structure must match the chart's current values schema.

## 18.5 Automated Git commit

Example:

```text
chore(gitops): deploy v1.2.3
```

The GitOps workflow pushes the updated configuration to `main`.

Argo CD then detects the change and synchronizes the cluster.

## 18.6 Pull request behavior

The intended production behavior is:

| Event                | CI                       | Publish production images  | Update production tag       |
| -------------------- | ------------------------ | -------------------------- | --------------------------- |
| Pull request opened  | Yes                      | No                         | No                          |
| Pull request updated | Yes                      | No                         | No                          |
| Pull request merged  | Yes                      | Release workflow           | After successful publishing |
| GitOps update commit | Validation as configured | No new application release | Already updated             |

The release and Docker workflows must be wired together so that the GitOps update cannot run before all required images have been published.

## 18.7 Prevent workflow loops

The GitOps workflow commits to `main`.

That commit can trigger other workflows.

Configure workflow triggers and release rules carefully so that a GitOps-only commit does not create an unnecessary application release or another GitOps update.

## 18.8 Important production requirements

- Verify all expected GHCR image tags exist.
- Use immutable release tags.
- Give the GitOps workflow write permission.
- Configure branch protection appropriately.
- Avoid parallel production tag updates.
- Ensure Argo CD watches the correct branch and chart path.

---

# 19. Monitoring and Logs

Kubernetes provides commands for inspecting workload status and application logs.

## 19.1 List all resources

```bash
kubectl get all -n hackhub
```

## 19.2 Watch pods

```bash
kubectl get pods -n hackhub -w
```

## 19.3 View logs

```bash
kubectl logs POD_NAME -n hackhub
```

Follow logs:

```bash
kubectl logs -f POD_NAME -n hackhub
```

View previous container logs:

```bash
kubectl logs POD_NAME -n hackhub --previous
```

## 19.4 Describe a Pod

```bash
kubectl describe pod POD_NAME -n hackhub
```

## 19.5 Inspect events

```bash
kubectl get events -n hackhub \
  --sort-by=.metadata.creationTimestamp
```

## 19.6 Monitor resources

```bash
kubectl top nodes
kubectl top pods -n hackhub
```

## 19.7 Inspect Argo CD

```bash
kubectl get applications -n argocd
```

Use the Argo CD UI to inspect:

- Sync status.
- Application health.
- Resource differences.
- Synchronization history.
- Deployment errors.

---

# 20. Updating the Deployment

There are two ways to update HackHub.

## 20.1 Manual Helm update

Use this for a manually managed Helm release.

Update the required chart or values files, then run:

```bash
helm upgrade hackhub ./helm \
  --namespace hackhub \
  -f ./helm/values-prod.yaml \
  --wait \
  --timeout 15m
```

## 20.2 GitOps update

For production managed by Argo CD:

1. Make application changes.
2. Open a pull request.
3. Wait for CI validation.
4. Merge into `main`.
5. Wait for release and image publishing.
6. Wait for the GitOps workflow to update the production Helm configuration.
7. Verify Argo CD synchronization.
8. Verify application rollout.

Monitor:

```bash
kubectl get pods -n hackhub -w
```

Check rollout:

```bash
kubectl rollout status deployment --namespace hackhub
```

Avoid independently running Helm upgrades against an Argo CD-managed release.

---

# 21. Rollback and Recovery

## 21.1 Helm rollback

For a manually managed Helm release, list revisions:

```bash
helm history hackhub -n hackhub
```

Rollback:

```bash
helm rollback hackhub -n hackhub
```

Rollback to a specific revision:

```bash
helm rollback hackhub 2 -n hackhub
```

Verify:

```bash
helm status hackhub -n hackhub
```

## 21.2 GitOps rollback

For Argo CD-managed deployments, Git is the desired-state source.

Find the problematic commit and revert it:

```bash
git revert COMMIT_HASH
git push origin main
```

Argo CD will detect the revert and synchronize the restored configuration.

## 21.3 Database recovery

A Helm rollback or Git revert does not automatically reverse database schema changes.

Before production deployment:

- Back up PostgreSQL.
- Test restoration.
- Keep migration compatibility in mind.
- Define a recovery strategy for failed migrations.
- Avoid assuming that every migration is reversible.

## 21.4 Persistent volume recovery

Before removing persistent storage:

```bash
kubectl get pvc -n hackhub
kubectl get pv
```

Review reclaim policies and backups before deleting a volume.

---

# 22. Troubleshooting

## 22.1 ImagePullBackOff

Inspect:

```bash
kubectl describe pod POD_NAME -n hackhub
```

Check:

- Image repository.
- Image name.
- Image tag.
- GHCR package visibility.
- Image pull credentials.
- Architecture compatibility.

## 22.2 CrashLoopBackOff

Inspect:

```bash
kubectl logs POD_NAME -n hackhub
kubectl logs POD_NAME -n hackhub --previous
```

Check environment variables, application configuration, database connectivity, startup commands, and probes.

## 22.3 Pod Pending

Inspect:

```bash
kubectl describe pod POD_NAME -n hackhub
kubectl get events -n hackhub
```

Check node capacity, PVC binding, storage provisioning, and scheduling constraints.

## 22.4 PostgreSQL connection failure

Check:

```bash
kubectl get pods -n hackhub
kubectl get services -n hackhub
kubectl get pvc -n hackhub
```

Verify:

- Database hostname.
- Database port.
- Database name.
- Username.
- Password.
- Secret keys.
- Database URL.

## 22.5 Redis connection failure

Check:

```bash
kubectl get pods -n hackhub
kubectl get services -n hackhub
```

Inspect Redis logs:

```bash
kubectl logs POD_NAME -n hackhub
```

Verify the Redis hostname, port, password, and connection URL.

## 22.6 Helm rendering failure

Run:

```bash
helm lint ./helm
```

Render:

```bash
helm template hackhub ./helm \
  --namespace hackhub \
  -f ./helm/values-prod.yaml
```

Check template conditions, values names, indentation, resource names, and Kubernetes API compatibility.

## 22.7 Migration Job failure

Check:

```bash
kubectl get jobs -n hackhub
kubectl describe job JOB_NAME -n hackhub
kubectl logs job/JOB_NAME -n hackhub
```

Verify migration files, dependencies, database connectivity, and migration command.

## 22.8 Ingress not working

Check:

```bash
kubectl get ingress -n hackhub
kubectl get ingressclass
kubectl get services -n hackhub
```

Verify DNS, Ingress Controller, host rules, service ports, firewall rules, and TLS.

## 22.9 Argo CD OutOfSync

Inspect:

```bash
kubectl describe application hackhub -n argocd
```

Check:

- Repository access.
- Target branch.
- Chart path.
- Values file names.
- Helm rendering.
- Resource validation.
- Sync policy.

## 22.10 GitOps workflow cannot push

Check:

- `contents: write` permission.
- Branch protection.
- Repository rulesets.
- GitHub Actions token permissions.
- Workflow checkout branch.
- Whether bot commits are permitted.

---

# 23. Security Recommendations

Follow these practices for production deployments:

### Repository security

- Never commit `.env` files or Kubernetes Secrets.
- Use dedicated GitHub tokens.
- Protect the `main` branch.
- Require CI checks before merging.
- Restrict workflow permissions.
- Avoid committing sensitive configuration.

### Container security

- Use versioned image tags.
- Avoid relying on `latest` in production.
- Keep dependencies updated.
- Use minimal production images.
- Avoid running containers as root where possible.
- Scan images for vulnerabilities.

### Kubernetes security

- Configure RBAC permissions.
- Restrict access to the Kubernetes API.
- Keep PostgreSQL and Redis private.
- Configure resource requests and limits.
- Enable HTTPS.
- Review ServiceAccount permissions.
- Monitor storage and node resources.

### Database security

- Use strong database passwords.
- Store credentials in Secrets.
- Back up PostgreSQL regularly.
- Test restoration.
- Restrict database network access.

### GitOps security

- Configure repository access securely.
- Review automated pruning.
- Restrict Argo CD administrator access.
- Avoid storing credentials in Git.
- Review synchronization changes before production releases.

---

# 24. Deployment Checklist

## Cluster preparation

- [ ] Kubernetes cluster is running.
- [ ] Node status is Ready.
- [ ] StorageClass is configured.
- [ ] Cluster capacity is sufficient.
- [ ] Ingress Controller is installed.
- [ ] DNS is configured.

## Helm preparation

- [ ] Chart is located in `helm/`.
- [ ] `Chart.yaml` is configured.
- [ ] Default values are reviewed.
- [ ] Development values are reviewed.
- [ ] Production values are reviewed.
- [ ] `helm lint` passes.
- [ ] Helm templates render successfully.

## Application preparation

- [ ] All ten application images build successfully.
- [ ] Images are published to GHCR.
- [ ] Production tags exist.
- [ ] Image names match the Helm templates.
- [ ] Application environment variables are configured.

## Infrastructure preparation

- [ ] Namespace is created.
- [ ] Kubernetes Secrets are created.
- [ ] PostgreSQL storage is configured.
- [ ] Redis configuration is validated.
- [ ] Database migrations are tested.
- [ ] Ingress routing is validated.
- [ ] TLS is configured.

## GitOps preparation

- [ ] Argo CD is installed.
- [ ] Repository access is configured.
- [ ] Application manifest is applied.
- [ ] Repository branch is `main`.
- [ ] Chart path is `helm`.
- [ ] Production values files are configured.
- [ ] Automated synchronization is enabled.
- [ ] GitHub Actions permissions are configured.
- [ ] GitOps workflow can update the repository.

## Production readiness

- [ ] Resource requests and limits are configured.
- [ ] Health checks are configured.
- [ ] Backups are configured.
- [ ] Recovery procedures are tested.
- [ ] Monitoring is available.
- [ ] Rollback procedures are understood.

---

# 25. Useful Commands

## Cluster

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
kubectl get storageclass
```

## Namespace

```bash
kubectl create namespace hackhub
kubectl get namespace hackhub
```

## Helm

```bash
helm lint ./helm

helm template hackhub ./helm \
  --namespace hackhub \
  -f ./helm/values-prod.yaml

helm list -n hackhub
helm status hackhub -n hackhub
helm history hackhub -n hackhub
```

## Kubernetes resources

```bash
kubectl get all -n hackhub
kubectl get pods -n hackhub -o wide
kubectl get services -n hackhub
kubectl get ingress -n hackhub
kubectl get pvc -n hackhub
kubectl get jobs -n hackhub
```

## Logs and debugging

```bash
kubectl logs POD_NAME -n hackhub

kubectl logs POD_NAME -n hackhub --previous

kubectl describe pod POD_NAME -n hackhub

kubectl get events -n hackhub
```

## Monitoring

```bash
kubectl top nodes
kubectl top pods -n hackhub
kubectl get hpa -n hackhub
kubectl get pdb -n hackhub
```

## Argo CD

```bash
kubectl get pods -n argocd
kubectl get applications -n argocd
kubectl describe application hackhub -n argocd
```

## Rollback

```bash
helm history hackhub -n hackhub

helm rollback hackhub -n hackhub
```

---

# Conclusion

HackHub uses a GitOps-oriented Kubernetes deployment architecture.

Each technology has a specific responsibility:

| Component        | Responsibility                                 |
| ---------------- | ---------------------------------------------- |
| Docker           | Packages applications                          |
| GHCR             | Stores application images                      |
| GitHub Actions   | Automates validation and releases              |
| Semantic Release | Calculates application versions                |
| Helm             | Defines Kubernetes resources                   |
| Argo CD          | Synchronizes Git configuration with Kubernetes |
| Kubernetes       | Runs and manages HackHub                       |
| PostgreSQL       | Stores persistent application data             |
| Redis            | Provides caching and supporting infrastructure |

The production deployment lifecycle is designed to be automated:

1. Developers submit changes through pull requests.
2. GitHub Actions validates the code.
3. Merged changes are released.
4. Docker images are published to GHCR.
5. The GitOps workflow updates production Helm configuration.
6. Argo CD detects the new configuration.
7. Kubernetes synchronizes the updated application.

**Git is the source of truth. Helm defines the deployment. GHCR stores the images. Argo CD keeps Kubernetes synchronized.**

---

**Project:** HackHub  
**Repository:** https://github.com/ChandrakantaMandal/HackHub  
**Deployment:** Kubernetes + Helm + GHCR + Argo CD  
**CI/CD:** GitHub Actions  
**Container Registry:** GitHub Container Registry
