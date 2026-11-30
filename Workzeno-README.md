# Workzeno

**Workzeno** is a full-stack project and task management application. It brings project organization, team collaboration, task assignment, comments, a personal dashboard, and in-app notifications into one workspace.

This repository contains the complete application:

- **Frontend:** React, TypeScript, Vite, Material UI, React Router, TanStack Query, Axios
- **Backend:** Java 21, Spring Boot 4.1.1, Spring Security, Spring Data JPA, Bean Validation
- **Database:** PostgreSQL 17-compatible, with Flyway-managed schema migrations
- **Local infrastructure:** Docker Compose
- **CI:** GitHub Actions

This README is the repository-level guide: it explains the application, architecture, setup, operating modes, common commands, configuration, and troubleshooting. More detailed module documentation can live alongside the source code.

---

## Contents

- [What Workzeno does](#what-workzeno-does)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Repository layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Quick start: run everything with Docker](#quick-start-run-everything-with-docker)
- [Run without Docker](#run-without-docker)
- [Run a hybrid setup](#run-a-hybrid-setup)
- [Configuration reference](#configuration-reference)
- [Database and migrations](#database-and-migrations)
- [Application operation and main workflows](#application-operation-and-main-workflows)
- [API overview](#api-overview)
- [Tests, linting, and production builds](#tests-linting-and-production-builds)
- [Docker operations and maintenance](#docker-operations-and-maintenance)
- [Deployment notes](#deployment-notes)
- [Security considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)

---

## What Workzeno does

Workzeno is organized around projects and the people working on them.

### Authentication and user identity

- Register an account and sign in.
- Restore a session using the refresh-token cookie.
- Refresh short-lived access tokens when required.
- Sign out and invalidate the refresh session.
- Retrieve the authenticated user's profile.

The backend issues short-lived access tokens and uses a refresh token stored in an HTTP-only cookie. The frontend does not need to store the access token in browser local storage. Its API client coordinates concurrent refresh attempts so multiple failed requests do not all initiate independent refreshes.

### Projects

- Create projects and retrieve projects visible to the current user.
- Search projects by name or description.
- View project details.
- Update project information.
- Archive and restore projects.
- Distinguish project ownership from ordinary membership.

Project visibility is enforced by the backend. A user can see projects they own or belong to; the frontend is not the security boundary.

### Team collaboration

- View a project's team and membership information.
- Add members and update membership roles.
- Remove members.
- Search eligible users for collaboration.
- Create and list project invitations.
- View invitations addressed to the current user.
- Accept or decline an invitation.
- Revoke a project invitation.

Invitation acceptance is tied to the authenticated account and invitation ID. The invitation's email must match the authenticated user's account. Invitations have a finite lifetime and can move through pending, accepted, declined, revoked, and expired states. The backend handles expiration and prevents duplicate pending invitations for the same project/email combination.

### Tasks and comments

- Create, list, retrieve, update, and delete project tasks.
- Set task title, description, priority, due date, and status.
- Assign multiple project members to a task and remove assignees.
- Add, list, edit, and delete task comments.

Task statuses are `TODO`, `IN_PROGRESS`, `IN_REVIEW`, and `DONE`. Priorities are `LOW`, `MEDIUM`, `HIGH`, and `URGENT`. A task can have multiple assignees; assignments are represented by a dedicated task-assignee relationship rather than a single assignee column.

### Dashboard

The dashboard provides an authenticated user's project and task overview, including project counts, task metrics, overdue work, and a short list of open tasks assigned to the current user. Dashboard dates use the `Asia/Riyadh` business timezone.

### In-app notifications

The notification feature provides a paginated notification list, unread count, mark-one-as-read, and mark-all-as-read operations. Current notification events include task assignment, project invitation, and invitation acceptance.

**Current scope:** notifications are persisted and delivered in-app through REST APIs. Email, SMS, push notifications, WebSockets, and server-sent events are not part of the current implementation.

---

## Architecture

Workzeno uses a **modular monolith** backend and a feature-oriented React frontend.

```mermaid
flowchart TB
    Browser[Browser]
    Frontend[React + TypeScript frontend]
    API[Spring Boot REST API]
    Security[Spring Security + JWT]
    Identity[Identity and authentication]
    Projects[Projects]
    Collaboration[Membership and invitations]
    Tasks[Tasks and comments]
    Dashboard[Dashboard aggregation]
    Notifications[Notifications]
    Shared[Shared infrastructure]
    DB[(PostgreSQL)]
    Flyway[Flyway migrations]

    Browser --> Frontend
    Frontend -->|HTTP / JSON + refresh cookie| API
    API --> Security
    Security --> Identity
    API --> Projects
    API --> Collaboration
    API --> Tasks
    API --> Dashboard
    API --> Notifications
    API --> Shared
    Identity --> DB
    Projects --> DB
    Collaboration --> DB
    Tasks --> DB
    Dashboard --> DB
    Notifications --> DB
    Flyway --> DB
```

### Request flow

1. The browser loads the React application.
2. The frontend calls the backend under `/api/v1`.
3. Spring Security authenticates protected requests using the access token.
4. Controllers validate and route requests to application services.
5. Services enforce business rules and project-level authorization.
6. Repositories access PostgreSQL through Spring Data JPA.
7. Flyway applies versioned database migrations; Hibernate validates the resulting schema.
8. The backend returns a consistent API response or a structured error.

### Backend module responsibilities

| Module | Responsibility |
|---|---|
| `identity` | Registration, login, refresh/logout, JWT handling, current user |
| `projects` | Project creation, listing/search, details, updates, archive/restore |
| `collaboration.membership` | Project membership, roles, team data, authorization API |
| `collaboration.invitation` | Invitation creation, listing, acceptance, decline, revoke, expiry |
| `tasks` | Task lifecycle, multiple assignees, task comments |
| `dashboard` | Read-only aggregation for the current user |
| `notification` | Notification persistence, event handling, read state |
| `shared` | API response/error handling, security support, request infrastructure, health/OpenAPI configuration |

The membership and invitation areas are separated. Invitation logic uses the membership-facing API rather than reaching directly into the membership repository. Accepting an invitation creates membership and changes the invitation state as one transactional operation.

### Frontend organization

The frontend is split by feature. Feature folders contain their API functions, hooks, components, pages, and types where applicable. Shared application concerns—routing, providers, layouts, navigation, API configuration, authentication context, and theme—live under the app/shared areas.

TanStack Query manages server state and cache keys. Axios is the HTTP client. React Hook Form and Zod support form state and validation. MUI provides the component system.

---

## Technology stack

| Area | Technology |
|---|---|
| Frontend runtime | React 19, TypeScript 6 |
| Frontend tooling | Vite 8, Node.js 22, npm |
| UI | Material UI 9, Emotion |
| Routing | React Router 7 |
| Server state | TanStack Query 5 |
| HTTP | Axios |
| Forms | React Hook Form, Zod |
| Frontend tests | Vitest, Testing Library, jsdom |
| Backend runtime | Java 21 |
| Backend framework | Spring Boot 4.1.1 |
| Persistence | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Schema migrations | Flyway |
| Security | Spring Security, OAuth2 Resource Server JWT support |
| API documentation | springdoc OpenAPI |
| Containers | Docker, Docker Compose, Nginx |
| CI | GitHub Actions |

The Maven Wrapper is committed, so a separate Maven installation is not required.

---

## Repository layout

```text
Workzeno/
├── .github/
│   └── workflows/
│       └── ci.yml
├── backend/
│   └── workzeno/
│       ├── .mvn/
│       ├── mvnw
│       ├── mvnw.cmd
│       ├── pom.xml
│       ├── Dockerfile
│       └── src/
│           ├── main/
│           │   ├── java/com/workzeno/workzeno/
│           │   │   ├── identity/
│           │   │   ├── projects/
│           │   │   ├── collaboration/
│           │   │   ├── tasks/
│           │   │   ├── dashboard/
│           │   │   ├── notification/
│           │   │   └── shared/
│           │   └── resources/
│           │       ├── application*.yml
│           │       └── db/migration/
│           └── test/
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── package-lock.json
│   ├── .env.example
│   ├── Dockerfile
│   └── nginx.conf
├── compose.yaml
├── .env.example
├── .gitignore
└── README.md
```

The root `compose.yaml` runs PostgreSQL, the backend, and the built frontend. The backend and frontend can also be run independently for development.

---

## Prerequisites

### Required for all development

- Git
- Java Development Kit (JDK) 21
- Node.js 22 and npm
- An IDE or editor (IntelliJ IDEA, VS Code, or equivalent)

### Required for Docker-based operation

- Docker Engine and Docker Compose v2
- On Windows or macOS, Docker Desktop is the simplest option.

Verify installations:

```bash
git --version
java -version
node --version
npm --version
docker --version
docker compose version
```

Verify the Java compiler:

```bash
javac -version
```

---

## Quick start: run everything with Docker

This is the simplest way to start the complete stack. Docker Compose builds and runs all three services:

| Service | Host URL / port |
|---|---|
| Frontend | `http://localhost:5173` |
| Backend API | `http://localhost:8080` |
| PostgreSQL | `localhost:5432` by default |

### 1. Clone the repository

```bash
git clone https://github.com/KhaledAlawi100/workzeno.git
cd workzeno
```

### 2. Create the root environment file

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**Windows Command Prompt:**

```cmd
copy .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Open `.env` and add the frontend build-time API URL (the root example file may not contain this setting yet):

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

The root `.env` should contain the variables shown in [Configuration reference](#configuration-reference). The example values are for local development only.

### 3. Validate Compose configuration

```bash
docker compose config
```

This resolves the Compose file and environment variables without starting containers. If Compose reports a missing required variable, check `.env`.

### 4. Build and start the application

```bash
docker compose up -d --build
```

The first build can take several minutes because Docker downloads base images and builds the Java and frontend applications.

### 5. Check service status

```bash
docker compose ps
```

Wait for the database and backend health checks to pass. The frontend starts after the backend reports healthy.

### 6. Open Workzeno

- Frontend: <http://localhost:5173>
- Backend readiness: <http://localhost:8080/actuator/health/readiness>
- Backend liveness/general health: <http://localhost:8080/actuator/health>
- Backend API base: <http://localhost:8080/api/v1>

If OpenAPI is enabled in `.env`, the Swagger UI is normally available at <http://localhost:8080/swagger-ui.html>.

### 7. View logs

```bash
docker compose logs -f
```

Or inspect a specific service:

```bash
docker compose logs -f db
docker compose logs -f backend
docker compose logs -f frontend
```

Press `Ctrl+C` to stop following logs; this does not stop the containers.

### 8. Stop the application

```bash
docker compose down
```

This removes the containers and network but preserves the named PostgreSQL data volume.

**Destructive operation:** this command removes the database volume and its data:

```bash
docker compose down -v
```

Only use it when you deliberately want to reset the local database.

---

## Run without Docker

In this mode, run PostgreSQL, Spring Boot, and Vite directly on your computer. You can install PostgreSQL natively or use a separate PostgreSQL service/container. The application processes themselves run on the host.

### 1. Start PostgreSQL

Create a PostgreSQL database and user for local development. For example, using `psql` as a PostgreSQL administrator:

```sql
CREATE USER workzeno WITH PASSWORD 'replace-with-a-local-password';
CREATE DATABASE workzeno OWNER workzeno;
```

Ensure PostgreSQL is listening on the port you intend to use (normally `5432`).

The backend uses these environment variables:

```dotenv
DB_URL=jdbc:postgresql://localhost:5432/workzeno
DB_USERNAME=workzeno
DB_PASSWORD=replace-with-a-local-password
```

### 2. Configure the backend environment

The backend's `application-local.yml` imports an optional `.env` file relative to the backend process working directory. The root `.env` is not automatically loaded just because it exists at the repository root. The most predictable cross-platform approach is to export the required variables in the terminal that launches Spring Boot.

Required backend variables:

```dotenv
DB_URL=jdbc:postgresql://localhost:5432/workzeno
DB_USERNAME=workzeno
DB_PASSWORD=replace-with-a-local-password
JWT_SECRET_BASE64=your-base64-encoded-32-byte-secret
CORS_ALLOWED_ORIGIN=http://localhost:5173
REFRESH_COOKIE_SECURE=false
OPENAPI_ENABLED=true
```

Generate a suitable local JWT secret rather than reusing a production secret.

**Linux / macOS (bash or zsh):**

Run from the repository root:

```bash
export DB_URL='jdbc:postgresql://localhost:5432/workzeno'
export DB_USERNAME='workzeno'
export DB_PASSWORD='replace-with-a-local-password'
export JWT_SECRET_BASE64="$(openssl rand -base64 32)"
export CORS_ALLOWED_ORIGIN='http://localhost:5173'
export REFRESH_COOKIE_SECURE='false'
export OPENAPI_ENABLED='true'
export SPRING_PROFILES_ACTIVE='local'
```

**Windows PowerShell:**

Run from the repository root:

```powershell
$env:DB_URL = "jdbc:postgresql://localhost:5432/workzeno"
$env:DB_USERNAME = "workzeno"
$env:DB_PASSWORD = "replace-with-a-local-password"
$env:JWT_SECRET_BASE64 = [Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }))
$env:CORS_ALLOWED_ORIGIN = "http://localhost:5173"
$env:REFRESH_COOKIE_SECURE = "false"
$env:OPENAPI_ENABLED = "true"
$env:SPRING_PROFILES_ACTIVE = "local"
```

**Windows Command Prompt:**

```cmd
set DB_URL=jdbc:postgresql://localhost:5432/workzeno
set DB_USERNAME=workzeno
set DB_PASSWORD=replace-with-a-local-password
set JWT_SECRET_BASE64=replace-with-base64-encoded-32-byte-secret
set CORS_ALLOWED_ORIGIN=http://localhost:5173
set REFRESH_COOKIE_SECURE=false
set OPENAPI_ENABLED=true
set SPRING_PROFILES_ACTIVE=local
```

For Command Prompt, generate the Base64 secret separately (for example with PowerShell or OpenSSL) and paste it into the variable. These variables apply only to the current terminal session.

### 3. Run the backend

Open a terminal and change to the backend project directory:

```bash
cd backend/workzeno
```

**Windows PowerShell / Command Prompt:**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
chmod +x ./mvnw
./mvnw spring-boot:run
```

The backend normally listens on `http://localhost:8080`. Keep this terminal running.

Flyway automatically applies pending migrations during startup. Hibernate uses `ddl-auto: validate`; it validates the schema rather than generating or updating it.

### 4. Configure and run the frontend

Open a second terminal:

```bash
cd frontend
```

Copy the frontend environment example:

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env.local
```

**Windows Command Prompt:**

```cmd
copy .env.example .env.local
```

**Linux / macOS:**

```bash
cp .env.example .env.local
```

Ensure `frontend/.env.local` contains:

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

Install dependencies using the committed lockfile:

```bash
npm ci
```

Start Vite:

```bash
npm run dev
```

Open the URL printed by Vite, normally <http://localhost:5173>.

When you change a Vite environment variable, restart the Vite development server. Vite variables are embedded into the frontend build and are visible to browser users; do not put secrets in them.

### 5. Stop local development processes

Stop the backend and frontend with `Ctrl+C` in their respective terminals. Stop your locally installed PostgreSQL service using the service manager for your operating system.

---

## Run a hybrid setup

You do not have to choose between all-Docker and no-Docker. Common combinations include:

### Docker PostgreSQL + host backend + host frontend

1. Copy and configure the root `.env`.
2. Start only the database:

   ```bash
   docker compose up -d db
   ```

3. For a backend running on your host, use a host database URL, not the Compose service name:

   ```dotenv
   DB_URL=jdbc:postgresql://localhost:5432/workzeno
   ```

4. Run Spring Boot and Vite using the non-Docker instructions above.

The Compose backend uses `db` as the hostname because containers resolve one another by Compose service name. A host process must use `localhost` (or the actual database host).

### Host PostgreSQL + Docker backend/frontend

This is possible, but the backend container must be able to reach the host database. `localhost` inside a container means the container itself, not your computer. Configure a host-reachable address and ensure PostgreSQL accepts the connection. This setup is platform-dependent; the all-Docker setup is simpler.

---

## Configuration reference

### Root `.env` (Docker Compose)

| Variable | Purpose | Local example / default |
|---|---|---|
| `POSTGRES_DB` | Database created by the Postgres container | `workzeno` |
| `POSTGRES_USER` | Database user | `workzeno` |
| `POSTGRES_PASSWORD` | Database password | local placeholder in `.env.example` |
| `POSTGRES_PORT` | Host port mapped to container port 5432 | `5432` |
| `DB_URL` | JDBC URL used by backend container | `jdbc:postgresql://db:5432/workzeno` |
| `DB_USERNAME` | Backend database username | `workzeno` |
| `DB_PASSWORD` | Backend database password | same as local Postgres password |
| `JWT_SECRET_BASE64` | Base64-encoded JWT signing secret | example is development-only |
| `CORS_ALLOWED_ORIGIN` | Permitted frontend origin | `http://localhost:5173` |
| `REFRESH_COOKIE_SECURE` | Whether refresh cookie requires HTTPS | `false` for local HTTP |
| `OPENAPI_ENABLED` | Enable API docs and Swagger UI | `true` locally |
| `WORKZENO_BOOTSTRAP_ADMIN_ENABLED` | Explicitly enable bootstrap admin creation | `false` |
| `WORKZENO_BOOTSTRAP_ADMIN_EMAIL` | Bootstrap admin email, if enabled | empty |
| `WORKZENO_BOOTSTRAP_ADMIN_PASSWORD` | Bootstrap admin password, if enabled | empty |
| `SERVER_PORT` | Host port mapped to backend container port 8080 | `8080` |
| `VITE_API_BASE_URL` | API base URL embedded in frontend image at build time | `http://localhost:8080/api/v1` |

The `.env.example` file is a template. Add `VITE_API_BASE_URL` to the root `.env` before using the supplied Compose configuration if it is not already present. Compose requires this variable when building the frontend image.

### Frontend `.env.local`

| Variable | Purpose |
|---|---|
| `VITE_API_BASE_URL` | Backend API base URL, normally `http://localhost:8080/api/v1` |

Only variables prefixed with `VITE_` are exposed to frontend code. Treat all of them as public.

### Backend configuration

The backend reads configuration from Spring profiles and environment variables:

- `application.yml`: shared defaults and required database/JWT settings.
- `application-local.yml`: local development logging, local defaults, and OpenAPI enablement.
- `application-prod.yml`: production port/proxy behavior, graceful shutdown, and production logging.
- `application-test.yml`: test datasource configuration.

Important settings:

| Setting | Current behavior |
|---|---|
| API prefix | `/api/v1` |
| Default backend port | `8080` |
| Access token lifetime | `15 minutes` |
| Refresh token lifetime | `7 days` |
| Invitation lifetime | `7 days` |
| JPA schema mode | `validate` |
| Migration tool | Flyway |
| Business timezone for dashboard | `Asia/Riyadh` |

The backend expects `JWT_SECRET_BASE64` to decode to a sufficiently strong secret (the configuration comment specifies 32 bytes / 256 bits). Keep production secrets unique and private.

---

## Database and migrations

### Schema ownership

Flyway is the source of truth for schema changes. Migration files are in:

```text
backend/workzeno/src/main/resources/db/migration/
```

Current migration sequence:

| Migration | Purpose |
|---|---|
| V1 | Users |
| V2 | Refresh sessions |
| V3 | Refresh token hash column adjustment |
| V4 | Projects, memberships, and invitations |
| V5 | Unique pending invitation per project/email |
| V6 | Declined invitation status |
| V7 | Invitation audit fields |
| V8 | Remove invitation token hash |
| V9 | Tasks and comments |
| V10 | Support multiple task assignees |
| V11 | Notifications |

Do not edit an already-applied migration in a shared or deployed database. Add a new versioned migration instead. Hibernate is configured to validate the schema, not to update it automatically.

### Database backup and reset

For important local data, back up PostgreSQL before destructive operations. With the Compose database running, a simple logical backup can be created with:

```bash
docker compose exec -T db pg_dump -U workzeno -d workzeno > workzeno-backup.sql
```

Restore into an appropriately prepared database:

```bash
docker compose exec -T db psql -U workzeno -d workzeno < workzeno-backup.sql
```

These commands use the example database/user names; adjust them if your `.env` differs. A restore can overwrite or conflict with existing objects, so use a clean target database when appropriate.

To remove containers but preserve database data:

```bash
docker compose down
```

To delete the Compose database volume and reset local database state:

```bash
docker compose down -v
```

---

## Application operation and main workflows

### First-time use

1. Start the system using Docker or the local development instructions.
2. Open the frontend.
3. Register a user account.
4. Sign in.
5. Create a project.
6. Open the project and manage its team.
7. Invite collaborators or add eligible members.
8. Create tasks, set priorities and due dates, and assign one or more members.
9. Use task comments to discuss work.
10. Review the dashboard and notification center.

A bootstrap administrator can be configured for controlled local administration, but it is disabled by default. Enable it deliberately and supply its email/password through backend environment variables. Do not enable it casually in a public deployment.

### Project ownership and team roles

The project owner is a distinct project-level concept and is not merely an ordinary membership row. Membership roles include `ADMIN` and `MEMBER`. The backend enforces permissions for project and task operations. UI visibility is convenience only; never rely on hiding a button as authorization.

### Invitations

Invitations are internal authenticated workflows. The invited person signs in with the account whose email matches the invitation, then accepts or declines the invitation. Pending invitations can expire; project administrators/owners can revoke invitations according to backend authorization rules.

### Task assignments

Tasks support multiple assignees. Assignees must satisfy the backend's project membership constraints. Removing a project member may require their task assignments to be cleaned up first; the backend handles the relevant domain constraints.

### Notifications

Notifications are generated from application events after the originating business transaction commits. Notification failures are logged separately so a notification failure does not roll back the already-committed business operation. The current implementation does not include a durable outbox/retry pipeline.

---

## API overview

The API is versioned under `/api/v1`. This is a high-level route index; consult controller DTOs and validation annotations for exact request and response shapes.

| Area | Method | Route |
|---|---|---|
| Register | `POST` | `/api/v1/auth/register` |
| Login | `POST` | `/api/v1/auth/login` |
| Refresh session | `POST` | `/api/v1/auth/refresh` |
| Logout | `POST` | `/api/v1/auth/logout` |
| Current user | `GET` | `/api/v1/users/me` |
| Create project | `POST` | `/api/v1/projects` |
| List/search projects | `GET` | `/api/v1/projects` |
| Project details | `GET` | `/api/v1/projects/{projectId}` |
| Update project | `PATCH` | `/api/v1/projects/{projectId}` |
| Archive project | `PATCH` | `/api/v1/projects/{projectId}/archive` |
| Restore project | `PATCH` | `/api/v1/projects/{projectId}/restore` |
| List project members | `GET` | `/api/v1/projects/{projectId}/members` |
| Project team | `GET` | `/api/v1/projects/{projectId}/team` |
| Current user's membership | `GET` | `/api/v1/projects/{projectId}/my-membership` |
| Add member | `POST` | `/api/v1/projects/{projectId}/members` |
| Change member role | `PATCH` | `/api/v1/projects/{projectId}/members/{userId}` |
| Remove member | `DELETE` | `/api/v1/projects/{projectId}/members/{userId}` |
| Create invitation | `POST` | `/api/v1/projects/{projectId}/invitations` |
| List project invitations | `GET` | `/api/v1/projects/{projectId}/invitations` |
| Get invitation | `GET` | `/api/v1/projects/{projectId}/invitations/{invitationId}` |
| My invitations | `GET` | `/api/v1/invitations/me` |
| Accept invitation | `POST` | `/api/v1/invitations/{invitationId}/accept` |
| Decline invitation | `POST` | `/api/v1/invitations/{invitationId}/decline` |
| Revoke invitation | `POST` | `/api/v1/projects/{projectId}/invitations/{invitationId}/revoke` |
| List/create tasks | `GET` / `POST` | `/api/v1/projects/{projectId}/tasks` |
| Get/update/delete task | `GET` / `PUT` / `DELETE` | `/api/v1/projects/{projectId}/tasks/{taskId}` |
| Add task assignee | `POST` | `/api/v1/projects/{projectId}/tasks/{taskId}/assignees` |
| Remove task assignee | `DELETE` | `/api/v1/projects/{projectId}/tasks/{taskId}/assignees/{userId}` |
| Change task status | `PATCH` | `/api/v1/projects/{projectId}/tasks/{taskId}/status` |
| List/create comments | `GET` / `POST` | `/api/v1/projects/{projectId}/tasks/{taskId}/comments` |
| Update/delete comment | `PUT` / `DELETE` | `/api/v1/projects/{projectId}/tasks/{taskId}/comments/{commentId}` |
| Dashboard | `GET` | `/api/v1/dashboard` |
| Notifications | `GET` | `/api/v1/notifications` |
| Unread count | `GET` | `/api/v1/notifications/unread-count` |
| Mark notification read | `PATCH` | `/api/v1/notifications/{notificationId}/read` |
| Mark all read | `PATCH` | `/api/v1/notifications/read-all` |

### Health endpoints

- `GET /actuator/health`
- `GET /actuator/health/readiness`

The frontend container also has an Nginx-only health endpoint at `/healthz`. It confirms Nginx is serving the frontend; it does **not** prove the backend or database is healthy.

### API documentation

OpenAPI and Swagger UI are controlled by `OPENAPI_ENABLED`. For local development, set it to `true`. The production profile disables these endpoints.

---

## Tests, linting, and production builds

Run checks before committing or opening a pull request.

### Backend

From `backend/workzeno`:

**Windows PowerShell / Command Prompt:**

```powershell
.\mvnw.cmd clean verify
```

**Linux / macOS:**

```bash
./mvnw clean verify
```

Useful alternatives:

```bash
./mvnw test
./mvnw -DskipTests package
```

On Windows, use `.\mvnw.cmd` instead of `./mvnw`.

### Frontend

From `frontend`:

```bash
npm ci
npm run lint
npm test
npm run build
```

Other useful commands:

```bash
npm run dev
npm run preview
```

- `npm run dev`: local Vite development server.
- `npm run lint`: ESLint checks.
- `npm test`: Vitest test run.
- `npm run build`: TypeScript project build followed by Vite production build.
- `npm run preview`: serve the already-built frontend locally for preview.

### GitHub Actions

The workflow is `.github/workflows/ci.yml`. It runs on pushes and pull requests targeting `main`.

- Backend job provisions PostgreSQL 17.6, sets Java 21, and runs `./mvnw -B clean verify`.
- Frontend job sets Node.js 22, runs `npm ci`, ESLint, Vitest, and the production build.

CI uses temporary test database credentials; it should not require production secrets. Configure branch protection/rulesets separately if successful CI checks must be required before merging.

---

## Docker operations and maintenance

Run these commands from the repository root.

| Action | Command |
|---|---|
| Start/build all services | `docker compose up -d --build` |
| Start without rebuilding | `docker compose up -d` |
| Stop and remove containers/network | `docker compose down` |
| Show status | `docker compose ps` |
| Follow all logs | `docker compose logs -f` |
| Follow backend logs | `docker compose logs -f backend` |
| Follow frontend logs | `docker compose logs -f frontend` |
| Follow database logs | `docker compose logs -f db` |
| Restart backend | `docker compose restart backend` |
| Rebuild backend | `docker compose up -d --build backend` |
| Rebuild frontend | `docker compose up -d --build frontend` |
| Open a PostgreSQL shell | `docker compose exec db psql -U workzeno -d workzeno` |
| Inspect Compose config | `docker compose config` |
| Show images | `docker compose images` |

### Rebuild behavior

The frontend API URL is supplied as a Docker build argument and embedded into the compiled Vite bundle. If `VITE_API_BASE_URL` changes, rebuild the frontend image:

```bash
docker compose build --no-cache frontend
docker compose up -d frontend
```

Changing backend environment values generally requires recreating/restarting the backend container:

```bash
docker compose up -d --force-recreate backend
```

### Database persistence

The Compose database stores its data in the named volume `workzeno_postgres_data`. Container recreation does not normally erase this volume. Removing the volume with `docker compose down -v` is destructive.

---

## Deployment notes

The repository includes container build definitions suitable for deployment platforms that support Docker images.

### Backend container

- Multi-stage build: Java 21 JDK for compilation and Java 21 JRE for runtime.
- Uses the Maven Wrapper.
- Runs as a dedicated non-root user.
- Uses container-aware JVM memory settings.
- Uses the `prod` Spring profile by default.
- Honors the runtime `PORT` variable (defaults to `8080`).
- Health check calls `/actuator/health/readiness`.

### Frontend container

- Multi-stage build using Node.js 22 and unprivileged Nginx.
- Builds the Vite app with `VITE_API_BASE_URL`.
- Serves the static app on container port `8080`.
- Nginx provides SPA route fallback, gzip compression, security headers, asset caching, and `/healthz`.

### Production configuration checklist

Before deploying:

1. Provision a managed PostgreSQL database and a dedicated database user.
2. Set `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` in the backend service.
3. Generate a unique, strong `JWT_SECRET_BASE64` (32 random bytes encoded as Base64).
4. Set `CORS_ALLOWED_ORIGIN` to the exact public frontend origin.
5. Set `REFRESH_COOKIE_SECURE=true` when serving over HTTPS.
6. Keep bootstrap-admin creation disabled unless you have a deliberate, secure provisioning procedure.
7. Keep `OPENAPI_ENABLED=false` unless public API documentation is intentionally required.
8. Set the frontend `VITE_API_BASE_URL` to the public HTTPS backend API URL **at frontend image build time**.
9. Ensure the backend database is reachable from the deployment environment.
10. Review platform health checks, logs, resource limits, backups, and database retention.
11. Never use the local example secrets in production.

If using free hosting tiers that sleep when idle, the first request after inactivity may be delayed while a service starts. This is a hosting-platform behavior, not an application-level response-time guarantee.

---

## Security considerations

- Never commit `.env`, `.env.local`, real credentials, signing secrets, refresh tokens, or private keys.
- Frontend `VITE_` variables are public. Never put secrets in them.
- Use HTTPS in production and secure refresh cookies.
- Use separate credentials and JWT secrets for local, test, staging, and production environments.
- Do not expose database ports publicly unless required and protected.
- Keep PostgreSQL and base images updated.
- The backend is the authority for authentication and authorization. Frontend route guards and hidden/disabled controls are not substitutes for backend checks.
- Do not edit already-applied Flyway migrations in deployed environments; add a new migration.
- Back up production data and test restoration procedures.
- Treat logs as potentially sensitive; do not log passwords, tokens, or secret values.

---

## Troubleshooting

### `docker compose config` reports a missing variable

- Confirm you copied `.env.example` to `.env` in the repository root.
- Check that all required Compose variables are present.
- Add `VITE_API_BASE_URL=http://localhost:8080/api/v1` to the root `.env` if missing.
- Ensure there are no accidental spaces around variable names or `=`.

### PostgreSQL port is already in use

Change `POSTGRES_PORT` in the root `.env`, for example:

```dotenv
POSTGRES_PORT=5433
```

For Docker Compose, the backend still connects to `db:5432` internally. For a backend running directly on your host, use `localhost:5433` in `DB_URL`.

### Backend cannot connect to PostgreSQL

- Check `docker compose ps` and `docker compose logs db`.
- Wait for the database health check.
- In Compose, use `jdbc:postgresql://db:5432/workzeno`.
- For a host-run backend, use `jdbc:postgresql://localhost:<host-port>/workzeno`.
- Confirm database name, username, and password match.
- Confirm PostgreSQL accepts connections on the expected interface and port.

### Backend fails because a required environment variable is missing

The backend requires datasource credentials and a JWT secret. Docker Compose passes values from the root `.env` into the backend container. A host-run Spring Boot process does not automatically inherit variables from the root `.env`; export them in the terminal first.

### Flyway migration fails

- Read the first migration exception and database error.
- Check the database connection and credentials.
- Inspect the Flyway schema history and current schema.
- Do not delete migration history, disable validation, or drop the database as a first response.
- If a migration has already been applied to a shared database, create a new corrective migration instead of editing the old one.

### Frontend displays a network or CORS error

- Confirm the backend is running and reachable.
- Confirm `VITE_API_BASE_URL` points to the correct `/api/v1` base URL.
- Confirm `CORS_ALLOWED_ORIGIN` exactly matches the browser's frontend origin, including scheme and port.
- Restart Vite after editing `.env.local`.
- If using Docker, rebuild the frontend image after changing `VITE_API_BASE_URL`.

### Login works but a later API call returns 401

- Check that browser cookies are enabled.
- Confirm the frontend API request uses credentials as configured by the Axios client.
- For local HTTP, use `REFRESH_COOKIE_SECURE=false`.
- For production HTTPS, use `REFRESH_COOKIE_SECURE=true`.
- Check backend logs for refresh-session or JWT errors.

### Frontend route returns 404 after refresh in production

The Nginx configuration should route unknown frontend paths to `index.html`. Confirm the deployed image includes the repository's `frontend/nginx.conf` and that the request is reaching the frontend service rather than the backend.

### Maven Wrapper permission error on Linux/macOS

From `backend/workzeno`:

```bash
chmod +x ./mvnw
./mvnw -version
```

### Node dependency installation fails

- Use Node.js 22.
- Run `npm ci` from `frontend/`.
- Do not delete or regenerate `package-lock.json` casually.
- If dependencies changed, commit the updated lockfile together with `package.json`.

---

## Contributing

1. Create a feature branch from `main`.
2. Make focused changes in the relevant module/feature.
3. Add or update tests for changed behavior.
4. Run backend verification and frontend lint/tests/build as applicable.
5. Review migrations, authorization, and environment configuration for unintended effects.
6. Open a pull request and review the GitHub Actions checks.

Keep API contracts and frontend types aligned. For changes that affect permissions, the backend must enforce the rule even if the frontend also adjusts action visibility.

---

## Project status and documentation

This repository contains implemented authentication, projects, collaboration, tasks/comments, dashboard, and in-app notifications. The exact current state is the source code and migrations in the checked-out branch; this README describes the implementation represented by the repository snapshot.

For deeper implementation details, consider maintaining focused documents under `docs/` or module-level documentation near the backend/frontend source. Keep this README as the entry point for setup and operation, and update it whenever commands, environment variables, routes, or infrastructure change.
