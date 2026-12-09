# 🚀 HackHub

**Build. Collaborate. Compete. Showcase.**

HackHub is a full-stack **hackathon collaboration platform** designed to bring developers, teams, judges, and administrators together in one place.

It provides everything needed to organize hackathons, build collaborative projects, manage teams, submit solutions, evaluate projects, communicate in real time, and showcase completed work.

Built with a **pnpm + Turborepo monorepo architecture**, HackHub combines three Next.js frontends, six Express microservices, a centralized API gateway, and an integrated LGTM observability stack.

The platform also supports containerized deployment using Docker and a production-oriented Kubernetes infrastructure powered by Helm, GitHub Actions, GHCR, and Argo CD.

---

## ✨ Features

| Module            | Features                                                                                                |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| 🔐 Authentication | Registration, login, JWT authentication, refresh-token rotation, OTP email verification, password reset |
| 👥 Teams          | Create teams, join or leave teams, manage members, collaborate                                          |
| 📁 Projects       | Create projects, manage tasks, collaborate, submit projects                                             |
| 🏆 Hackathons     | Create and browse hackathons, register, manage participation, submit solutions                          |
| ⚖️ Judging        | Judge authentication, submission reviews, evaluations, scoring, leaderboards                            |
| 💬 Real-time Chat | Socket.io messaging, chat rooms, direct messages, message history, unread counts                        |
| 🌐 Showcase       | Public project feed, likes, comments, project discovery, statistics                                     |
| 🛡️ Admin Console  | Manage users, teams, projects, hackathons, judges, and platform statistics                              |
| 📊 Observability  | Distributed tracing, metrics, centralized logs, Grafana dashboards                                      |

---

## 🛠️ Tech Stack

### Frontend

| Technology         | Purpose                         |
| ------------------ | ------------------------------- |
| Next.js 16         | React framework and App Router  |
| React 19           | UI development                  |
| TypeScript 5       | Static typing                   |
| Tailwind CSS 4     | Styling                         |
| shadcn/ui          | Reusable UI components          |
| Radix UI + Base UI | Accessible component primitives |
| Zustand            | Client-side state management    |
| Framer Motion      | Animations                      |
| Axios              | HTTP requests                   |
| Socket.io Client   | Real-time communication         |
| Lucide React       | Icons                           |
| Sonner             | Toast notifications             |
| next-themes        | Theme management                |

### Backend

| Technology         | Purpose                               |
| ------------------ | ------------------------------------- |
| Node.js 22         | Runtime                               |
| Express 5          | Microservice HTTP servers             |
| TypeScript         | Backend development                   |
| tsx                | TypeScript execution                  |
| Prisma             | Database ORM                          |
| PostgreSQL 16      | Relational database                   |
| Redis 7            | Caching and supporting infrastructure |
| ioredis            | Redis client                          |
| Socket.io 4        | Real-time communication               |
| Zod                | Validation                            |
| JWT                | Authentication                        |
| bcrypt             | Password hashing                      |
| Nodemailer         | Email and OTP delivery                |
| ImageKit           | Image and avatar uploads              |
| express-http-proxy | API gateway routing                   |
| Helmet             | HTTP security headers                 |
| Winston + Morgan   | Application and HTTP logging          |

### DevOps & Infrastructure

| Technology                | Purpose                                        |
| ------------------------- | ---------------------------------------------- |
| pnpm 10                   | Package management                             |
| Turborepo 2               | Monorepo orchestration                         |
| Docker                    | Containerization                               |
| Docker Compose            | Local infrastructure and full-stack deployment |
| Kubernetes (k3s)          | Container orchestration                        |
| Helm 3                    | Kubernetes package management                  |
| GitHub Container Registry | Docker image storage                           |
| GitHub Actions            | CI/CD automation                               |
| Semantic Release          | Automated versioning                           |
| Argo CD                   | GitOps continuous deployment                   |
| OpenTelemetry             | Observability instrumentation                  |
| Grafana                   | Monitoring dashboards                          |
| Loki                      | Log aggregation                                |
| Tempo                     | Distributed tracing                            |
| Prometheus/Mimir          | Metrics                                        |
| Vitest                    | Testing                                        |
| Supertest                 | HTTP integration testing                       |
| ESLint + Prettier         | Code quality and formatting                    |
| Husky + lint-staged       | Git hooks                                      |

---

## 🏗️ Architecture

HackHub follows a modular microservices architecture inside a pnpm + Turborepo monorepo.

### System Architecture

```mermaid
flowchart TB
    USER["Users / Judges / Admins"]

    subgraph FRONTEND["Frontend Applications"]
        WEB["Web App :3000"]
        ADMIN["Admin App :3001"]
        JUDGE["Judge App :3002"]
    end

    GW["API Gateway :8080"]

    subgraph BACKEND["Express Backend Services"]
        AUTH["Auth Service :6001"]
        PROJECT["Project Service :5002"]
        JUDGING["Judge Service :5003"]
        SHOWCASE["Showcase Service :5004"]
        CHAT["Chat Service :5005"]
        ADMINAPI["Admin Service :5006"]
    end

    subgraph DATABASE["Data Layer"]
        PG[("PostgreSQL 16")]
        REDIS[("Redis 7")]
    end

    subgraph OBS["Observability"]
        OTEL["OpenTelemetry"]
        GRAFANA["Grafana"]
        LOKI["Loki"]
        TEMPO["Tempo"]
        PROM["Prometheus / Mimir"]
    end

    USER --> FRONTEND
    FRONTEND --> GW

    GW --> AUTH
    GW --> PROJECT
    GW --> JUDGING
    GW --> SHOWCASE
    GW --> CHAT
    GW --> ADMINAPI

    AUTH --> PG
    PROJECT --> PG
    JUDGING --> PG
    SHOWCASE --> PG
    CHAT --> PG
    ADMINAPI --> PG

    AUTH --> REDIS
    CHAT --> REDIS
    GW --> REDIS

    BACKEND -.-> OTEL
    OTEL --> GRAFANA
    OTEL --> LOKI
    OTEL --> TEMPO
    OTEL --> PROM
```

### Frontend Applications

| Application | Port | Responsibility                    |
| ----------- | ---: | --------------------------------- |
| Web         | 3000 | Main platform for users           |
| Admin       | 3001 | Platform administration           |
| Judge       | 3002 | Submission evaluation and judging |

### Backend Applications

| Service          | Port | Responsibility                                          |
| ---------------- | ---: | ------------------------------------------------------- |
| API Gateway      | 8080 | Centralized API entry point, JWT validation and routing |
| Auth Service     | 6001 | Authentication, OTP and user profiles                   |
| Project Service  | 5002 | Projects, teams, tasks and hackathons                   |
| Judge Service    | 5003 | Judging, evaluations and leaderboard                    |
| Showcase Service | 5004 | Public project feed, likes and comments                 |
| Chat Service     | 5005 | Real-time messaging and chat history                    |
| Admin Service    | 5006 | Administrative operations                               |

**Architecture note:** The deployment consists of ten application workloads: three frontends, six domain microservices, and one API gateway.

### API Gateway

All frontend API traffic enters through a centralized gateway:

```text
http://localhost:8080
```

The gateway provides:

- JWT authentication and authorization guards.
- User identity propagation.
- Centralized routing.
- Rate limiting.
- CORS configuration.
- Security headers.
- Response compression.
- WebSocket proxying for Socket.io.

### Gateway Routes

| Route             | Target           | Authentication                      |
| ----------------- | ---------------- | ----------------------------------- |
| `/api/auth`       | Auth Service     | Public and protected auth endpoints |
| `/api/projects`   | Project Service  | JWT required                        |
| `/api/hackathons` | Project Service  | Public GET, protected operations    |
| `/api/judges`     | Judge Service    | Public login, protected operations  |
| `/api/showcase`   | Showcase Service | Public GET, protected interactions  |
| `/api/chat`       | Chat Service     | JWT required                        |
| `/api/admin`      | Admin Service    | JWT and role authorization          |
| `/gateway-health` | API Gateway      | Public                              |

---

## 📂 Monorepo Structure

```text
HackHub/
│
├── apps/
│   ├── web/                       # Main Next.js frontend
│   ├── admin/                     # Admin dashboard
│   ├── judge/                     # Judge dashboard
│   │
│   ├── api-gateway/               # Central API gateway
│   ├── auth-service/              # Authentication
│   ├── project-service/           # Projects, teams, hackathons
│   ├── judge-service/             # Judging and evaluations
│   ├── showcase-service/          # Public showcase
│   ├── chat-service/              # Real-time chat
│   └── admin-service/             # Administration API
│
├── packages/
│   ├── config/                    # Environment validation
│   ├── database/                  # Prisma schema and client
│   ├── telemetry/                 # OpenTelemetry setup
│   ├── logger/                    # Winston and Morgan
│   ├── error-handler/             # Shared Express error handling
│   ├── redis/                     # Redis client
│   ├── utils/                     # Shared utilities and JWT helpers
│   ├── imagekit/                  # ImageKit integration
│   ├── types/                     # Shared TypeScript types
│   ├── ui/                        # Shared UI components
│   ├── eslint-config/             # Shared ESLint configuration
│   └── typescript-config/         # Shared TypeScript configuration
│
├── helm/                          # Kubernetes Helm chart
│
├── gitops/
│   └── argocd/
│       └── application.yaml       # Argo CD application
│
├── observability/
│   ├── hackhub-lgtm-dashboard.json
│   └── grafana/
│       └── provisioning/
│
├── docs/
│   ├── README.md
│   └── KUBERNETES-HELM.md
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── release.yml
│       ├── docker-publish.yml
│       └── update-gitops.yml
│
├── docker-compose.yml
├── pnpm-workspace.yaml
├── turbo.json
├── vitest.config.ts
├── package.json
└── README.md
```

---

## 🚀 Getting Started

HackHub supports two main development workflows:

1. Docker — run the entire application stack in containers.
2. Local development — run applications directly on your machine with hot reload.

### Prerequisites

| Requirement    | Version                 |
| -------------- | ----------------------- |
| Node.js        | 20+ (22 recommended)    |
| pnpm           | 10.33.4                 |
| Docker         | Docker Engine / Desktop |
| Docker Compose | V2                      |
| Git            | Latest stable           |

Verify your installations:

```bash
node --version
pnpm --version
docker --version
docker compose version
```

### 1. Clone the repository

```bash
git clone https://github.com/ChandrakantaMandal/HackHub.git

cd HackHub
```

### 2. Install dependencies

```bash
pnpm install
```

### 3. Configure environment variables

Create your local environment file:

```bash
cp .env.example .env
```

Configure the required variables:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/hackhub

ACCESS_SECRET=your-access-secret
REFRESH_SECRET=your-refresh-secret

REDIS_URL=redis://localhost:6379

GMAIL_USER=your-email@gmail.com
GMAIL_APP_PASSWORD=your-gmail-app-password
```

Additional variables may be required depending on the services and integrations you enable.

Refer to `.env.example` for the complete environment template.

**Important:** Never commit your actual `.env` file or production credentials.

---

## 🐳 Docker Deployment

Docker Compose provides a complete environment for running HackHub.

It can start:

- PostgreSQL.
- Redis.
- Database migration container.
- Six backend microservices.
- API Gateway.
- Three frontend applications.
- LGTM observability stack.

### Start the complete platform

```bash
pnpm docker:start
```

This command builds the required images, starts the containers, applies database migrations, and attempts to seed the initial admin account.

### Useful Docker Commands

| Command                  | Description                                 |
| ------------------------ | ------------------------------------------- |
| `pnpm docker:build`      | Build all application images                |
| `pnpm docker:start`      | Build, start and seed admin                 |
| `pnpm docker:up`         | Start the complete stack                    |
| `pnpm docker:infra`      | Start PostgreSQL, Redis and LGTM            |
| `pnpm docker:obs`        | Start observability only                    |
| `pnpm docker:migrate`    | Execute database migrations                 |
| `pnpm docker:seed-admin` | Seed the initial admin                      |
| `pnpm docker:ps`         | Show container status                       |
| `pnpm docker:logs`       | Follow application logs                     |
| `pnpm docker:restart`    | Restart the stack                           |
| `pnpm docker:down`       | Stop containers                             |
| `pnpm docker:clean`      | Remove containers, volumes and local images |

### Application URLs

| Application | URL                   |
| ----------- | --------------------- |
| Web         | http://localhost:3000 |
| Admin       | http://localhost:3001 |
| Judge       | http://localhost:3002 |
| API Gateway | http://localhost:8080 |
| Grafana     | http://localhost:3009 |

Grafana default local credentials:

```text
Username: admin
Password: admin
```

Change default credentials before exposing Grafana outside your local environment.

---

## 💻 Local Development

For day-to-day development, you can run the applications directly on your machine.

### 1. Start infrastructure

Start PostgreSQL, Redis, and observability:

```bash
pnpm docker:infra
```

Ensure the PostgreSQL and Redis ports are published in Docker Compose if your local applications need to access them.

### 2. Generate Prisma Client

```bash
pnpm db:generate
```

### 3. Run database migrations

```bash
pnpm db:migrate
```

### 4. Seed the initial admin

```bash
pnpm db:seed-admin
```

This step is optional.

### 5. Start all applications

```bash
pnpm dev
```

Turborepo starts the applications concurrently.

### Run individual applications

```bash
pnpm --filter web dev

pnpm --filter admin dev

pnpm --filter judge dev

pnpm --filter api-gateway dev

pnpm --filter auth-service dev

pnpm --filter project-service dev
```

---

## 🗄️ Database

HackHub uses PostgreSQL 16 with Prisma ORM.

### Database location

```text
packages/database/
└── prisma/
    ├── schema.prisma
    └── migrations/
```

The database schema contains 21 models covering the platform's core functionality.

Some important models include:

- User
- Team
- Project
- Task
- Submission
- Judge
- Evaluation
- JudgeScore
- Hackathon
- Room
- Message
- ShowcaseProject
- Comment
- Badge

### Database Commands

```bash
# Generate Prisma Client
pnpm db:generate

# Apply development migrations
pnpm db:migrate

# Open Prisma Studio
pnpm db:studio

# Seed initial administrator
pnpm db:seed-admin
```

---

## 🧪 Testing & Code Quality

HackHub uses Vitest and Supertest for automated testing.

The workspace currently includes **553 tests** across unit and integration test suites.

### Run tests

```bash
pnpm test
```

### Watch mode

```bash
pnpm test:watch
```

### Test coverage

```bash
pnpm test:coverage
```

### Type checking

```bash
pnpm typecheck
```

### Linting

```bash
pnpm lint
```

### Formatting

```bash
pnpm format
```

### Quality tools

| Tool        | Purpose                      |
| ----------- | ---------------------------- |
| Vitest      | Unit and integration testing |
| Supertest   | HTTP endpoint testing        |
| ESLint 9    | Code linting                 |
| Prettier    | Code formatting              |
| TypeScript  | Type checking                |
| Husky       | Git hooks                    |
| lint-staged | Staged-file validation       |

---

## 📊 Observability — LGTM Stack

HackHub includes a built-in observability platform using the LGTM stack.

**LGTM = Loki + Grafana + Tempo + Metrics.**

It provides centralized monitoring for the backend services.

### Architecture

```mermaid
flowchart LR
    subgraph SERVICES["HackHub Services"]
        AUTH["Auth"]
        PROJECT["Project"]
        JUDGE["Judge"]
        CHAT["Chat"]
        ADMIN["Admin"]
        GATEWAY["Gateway"]
    end

    OTEL["OpenTelemetry Collector"]

    LOKI["Loki"]
    TEMPO["Tempo"]
    PROM["Prometheus / Mimir"]

    GRAFANA["Grafana Dashboard"]

    SERVICES --> OTEL

    OTEL --> LOKI
    OTEL --> TEMPO
    OTEL --> PROM

    LOKI --> GRAFANA
    TEMPO --> GRAFANA
    PROM --> GRAFANA
```

### Components

| Component        | Responsibility                   |
| ---------------- | -------------------------------- |
| OpenTelemetry    | Collect traces, metrics and logs |
| Loki             | Centralized log storage          |
| Tempo            | Distributed tracing              |
| Prometheus/Mimir | Metrics storage and querying     |
| Grafana          | Visualization and dashboards     |

### Features

- Distributed request tracing.
- HTTP request metrics.
- Error-rate monitoring.
- Request latency analysis.
- Centralized application logs.
- Service-level monitoring.
- TraceQL-based trace exploration.
- Preconfigured HackHub dashboard.

The repository includes a Grafana dashboard with 33 panels.

### Start observability

```bash
pnpm docker:obs
```

Open:

```text
http://localhost:3009
```

---

## ☸️ Kubernetes & Helm Deployment

HackHub supports Kubernetes-based deployment using **k3s, Helm, Docker, GHCR, GitHub Actions, and Argo CD**.

The Kubernetes deployment configuration is maintained separately from the main application documentation.

### Deployment Architecture

```mermaid
flowchart TD
    DEV["Developer"]
    GIT["GitHub Repository"]
    CI["GitHub Actions CI"]
    RELEASE["Semantic Release"]
    DOCKER["Docker Image Build"]
    GHCR["GitHub Container Registry"]
    GITOPS["Update Helm Production Values"]
    ARGO["Argo CD"]
    K8S["Kubernetes / k3s"]
    APP["HackHub Applications"]

    DEV --> GIT
    GIT --> CI
    CI --> RELEASE
    RELEASE --> DOCKER
    DOCKER --> GHCR
    GHCR --> GITOPS
    GITOPS --> ARGO
    ARGO --> K8S
    K8S --> APP
```

### Deployment Technologies

| Technology       | Responsibility                      |
| ---------------- | ----------------------------------- |
| Docker           | Application containerization        |
| Kubernetes / k3s | Application orchestration           |
| Helm             | Kubernetes deployment configuration |
| GHCR             | Container image registry            |
| GitHub Actions   | CI/CD automation                    |
| Semantic Release | Automated versioning                |
| Argo CD          | GitOps continuous deployment        |

### Deployment Capabilities

- Ten application workloads deployed to Kubernetes.
- Helm-based application configuration.
- Development and production values files.
- PostgreSQL and Redis infrastructure.
- Kubernetes Secrets and ConfigMaps.
- Database migration Jobs.
- Kubernetes Services and Ingress.
- Resource requests and limits.
- Horizontal Pod Autoscaling.
- Pod Disruption Budgets.
- Automated Docker image publishing.
- Semantic version-based releases.
- GitOps-based deployment synchronization.
- Helm rollback and Git-based recovery.

### Deployment Documentation

For the complete step-by-step Kubernetes deployment instructions, configuration examples, GitHub Actions workflows, Helm chart setup, GHCR integration, and Argo CD configuration, see:

📖 **[Kubernetes, Helm & GitOps Deployment Guide](./docs/KUBERNETES-HELM.md)**

Additional documentation:

- [Documentation Index](./docs/README.md)
- [GitOps & Argo CD Guide](./gitops/README.md)

**Production deployment flow:**

1. Push application changes to GitHub.
2. GitHub Actions validates the code.
3. Semantic Release calculates the application version.
4. Docker images are built and published to GHCR.
5. The GitOps workflow updates production Helm values.
6. Argo CD detects the Git change.
7. Kubernetes synchronizes and deploys the new version.

Git remains the source of truth for the desired production deployment configuration.

---

## 📜 Scripts Reference

Run these commands from the repository root.

| Command              | Description                         |
| -------------------- | ----------------------------------- |
| `pnpm dev`           | Start all applications              |
| `pnpm build`         | Build all packages and applications |
| `pnpm test`          | Run all tests                       |
| `pnpm test:watch`    | Run tests in watch mode             |
| `pnpm test:coverage` | Generate test coverage              |
| `pnpm lint`          | Run ESLint                          |
| `pnpm format`        | Format project files                |
| `pnpm typecheck`     | TypeScript validation               |
| `pnpm db:generate`   | Generate Prisma Client              |
| `pnpm db:migrate`    | Run database migrations             |
| `pnpm db:studio`     | Open Prisma Studio                  |
| `pnpm db:seed-admin` | Create initial admin                |
| `pnpm docker:start`  | Start full Docker stack             |
| `pnpm docker:down`   | Stop Docker stack                   |
| `pnpm docker:clean`  | Clean Docker resources              |

For the complete list of Docker and development scripts, refer to the root `package.json`.

---

## 🔐 Security

HackHub implements multiple application and infrastructure security practices.

- JWT access and refresh-token authentication.
- Refresh-token rotation.
- HTTP-only authentication cookies.
- bcrypt password hashing.
- OTP email verification.
- Zod request validation.
- Centralized gateway authentication.
- Role-based authorization.
- Helmet security headers.
- CORS restrictions.
- API rate limiting.
- Environment variable validation.
- Kubernetes Secrets for sensitive configuration.
- Non-root Docker runtime users.
- Private internal database and Redis services.

**Production recommendations:**

- Use strong, unique secrets.
- Enforce HTTPS.
- Never commit credentials.
- Restrict access to administrative interfaces.
- Use immutable production image tags.
- Configure database backups.
- Review Kubernetes RBAC permissions.
- Regularly scan and update container images.

---

## 🗺️ Development Roadmap

The following areas represent possible future improvements:

- [ ] Advanced team collaboration tools.
- [ ] Improved project discovery and filtering.
- [ ] Enhanced judging analytics.
- [ ] Advanced hackathon management.
- [ ] Notification system.
- [ ] Expanded observability dashboards.
- [ ] Production-grade backup automation.
- [ ] Multi-node Kubernetes deployment.
- [ ] Automated security and vulnerability scanning.

---

## 🤝 Contributing

Contributions are welcome!

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run tests and quality checks.
5. Commit your changes.
6. Open a pull request.

### Example

```bash
git checkout -b feat/your-feature

git add .

git commit -m "feat: add your feature"

git push origin feat/your-feature
```

Please ensure your changes pass the project's CI checks before submitting a pull request.

---

## 📚 Documentation

| Document                                       | Description                                                   |
| ---------------------------------------------- | ------------------------------------------------------------- |
| [Main README](./README.md)                     | Project overview, architecture and development                |
| [Documentation Index](./docs/README.md)        | Documentation navigation                                      |
| [Kubernetes & Helm](./docs/KUBERNETES-HELM.md) | Complete Kubernetes, Helm, GHCR, CI/CD and Argo CD deployment |
| [GitOps Guide](./gitops/README.md)             | GitOps configuration and Argo CD                              |

---

## 📄 License

Add your project's chosen license here and include the corresponding `LICENSE` file in the repository.

---

## 👨‍💻 Project Information

**Project:** HackHub

**Repository:** [ChandrakantaMandal/HackHub](https://github.com/ChandrakantaMandal/HackHub)

**Architecture:** pnpm + Turborepo Monorepo + Express Microservices

**Frontend:** Next.js + React + Tailwind CSS

**Backend:** Express + TypeScript + Prisma

**Database:** PostgreSQL + Redis

**Containerization:** Docker + Docker Compose

**Orchestration:** Kubernetes + Helm

**CI/CD:** GitHub Actions + Semantic Release

**GitOps:** Argo CD

**Observability:** OpenTelemetry + Grafana + Loki + Tempo + Prometheus/Mimir

---

<p align="center">
  <strong>HackHub — Build Together. Compete Together. Grow Together. 🚀</strong>
</p>
