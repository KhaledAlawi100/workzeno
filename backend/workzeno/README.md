# Workzeno Backend — System Architecture & Technical Overview

> Root-level backend reference for understanding the application as a whole. This document describes the source code and database migrations in the supplied backend snapshot. It is intended for developers onboarding to the backend, maintaining modules, or planning cross-module changes.

## 1. Project at a glance

Workzeno is a modular Spring Boot REST API for project and team collaboration. Authenticated users can create and manage projects, collaborate through project memberships and invitations, manage tasks and comments, view a dashboard, and receive in-app notifications.

| Area | Implementation |
|---|---|
| Language / runtime | Java 21 |
| Framework | Spring Boot 4.1.1 |
| API | Spring MVC REST |
| Persistence | Spring Data JPA / Hibernate |
| Database | PostgreSQL |
| Schema management | Flyway SQL migrations |
| Authentication | JWT access tokens + refresh-token cookie/session records |
| Authorization | Spring Security URL rules, method security, and domain-level project authorization |
| Validation | Jakarta Bean Validation + domain validation |
| Mapping | MapStruct |
| Boilerplate reduction | Lombok |
| API documentation | Springdoc OpenAPI / Swagger UI |
| Operations | Spring Boot Actuator |
| Container | Multi-stage Docker image using Eclipse Temurin 21 |
| Tests in supplied snapshot | Application context, Auth, Auth origin validation, Shared rate limiter |

## 2. High-level architecture

Workzeno uses a modular monolith: one Spring Boot application and one deployable backend, organized into feature-oriented packages. Modules share one PostgreSQL database but keep their controllers, services, repositories, DTOs, and domain models grouped by responsibility.

```mermaid
flowchart TB
    Browser[React frontend / API client]
    API[Spring Boot REST API]
    Security[Spring Security + JWT]
    Shared[Shared infrastructure]
    Identity[Identity]
    Projects[Projects]
    Collaboration[Collaboration]
    Tasks[Tasks + Comments]
    Dashboard[Dashboard]
    Notifications[Notifications]
    DB[(PostgreSQL)]
    Flyway[Flyway migrations]

    Browser --> API
    API --> Security
    Security --> Identity
    Security --> Shared
    API --> Identity
    API --> Projects
    API --> Collaboration
    API --> Tasks
    API --> Dashboard
    API --> Notifications

    Identity --> DB
    Projects --> DB
    Collaboration --> DB
    Tasks --> DB
    Dashboard --> DB
    Notifications --> DB
    Flyway --> DB
    Shared -. cross-cutting support .-> Identity
    Shared -. cross-cutting support .-> Projects
    Shared -. cross-cutting support .-> Collaboration
    Shared -. cross-cutting support .-> Tasks
    Shared -. cross-cutting support .-> Dashboard
    Shared -. cross-cutting support .-> Notifications
```

### Architectural characteristics

- **Single deployable application:** all feature modules run in the same Spring Boot process.
- **Shared relational database:** modules own their domain behavior but use the same PostgreSQL schema.
- **Feature-oriented organization:** package boundaries reflect business capabilities rather than technical layers alone.
- **Layered module internals:** controllers handle HTTP, services coordinate use cases, repositories access persistence, mappers translate DTOs, and domain entities enforce local invariants.
- **Cross-module contracts:** Collaboration exposes membership/authorization APIs used by other modules, rather than requiring every caller to manipulate membership repositories directly.
- **Database-enforced integrity:** foreign keys, unique constraints, check constraints, and indexes protect important relationships and query paths.

This is not a microservices architecture. There are no separately deployed services or inter-service network calls in the supplied backend source.

## 3. Source tree and module responsibilities

Base package:

```text
com.workzeno.workzeno
```

Main package layout:

```text
src/main/java/com/workzeno/workzeno/
├── WorkzenoApplication.java
├── identity/
│   ├── auth/
│   ├── bootstrap/
│   ├── security/
│   └── user/
├── projects/
│   ├── controller/
│   ├── domain/
│   ├── dto/
│   ├── mapper/
│   ├── repository/
│   └── service/
├── collaboration/
│   ├── invitation/
│   └── membership/
├── tasks/
│   ├── comment/
│   ├── controller/
│   ├── domain/
│   ├── dto/
│   ├── mapper/
│   ├── repository/
│   └── service/
├── dashboard/
└── notification/
└── shared/
    ├── aop/
    ├── api/
    ├── config/
    ├── exception/
    ├── health/
    ├── openapi/
    ├── security/
    └── web/
```

### 3.1 Identity

Responsible for account identity and authentication:

- User registration and login.
- Password hashing and authentication.
- JWT access-token creation and validation.
- Refresh-token creation, rotation, revocation, and cookie handling.
- Current authenticated-user lookup.
- User role and account status.
- Optional bootstrap administrator creation/reset support.

Core database tables: `users`, `refresh_sessions`.

### 3.2 Projects

Responsible for project lifecycle and project-level data:

- Create and list accessible projects.
- Optional project search.
- Retrieve and update project details.
- Archive and restore projects.
- Enforce project visibility and modification policy.

A project has one owner and may also have project membership rows for collaborators. Project ownership and membership are separate concepts in the schema.

Core database table: `projects`.

### 3.3 Collaboration

Split into two related capabilities:

**Membership management**
- Add/remove project members.
- List project members and team information.
- Retrieve the current user's membership.
- Change a member's project role.
- Provide project authorization and membership operations through interfaces.

**Invitation management**
- Create invitations.
- List invitations for a project and invitations for the current user.
- Accept or decline invitations.
- Revoke invitations.
- Track invitation status and audit timestamps.
- Expire stale pending invitations when they are processed.

Core database tables: `project_memberships`, `project_invitations`.

The membership API (`MembershipManagement`, `ProjectAuthorization`) is an important internal boundary. Invitation workflows use membership capabilities through this contract. Acceptance is designed to create the membership and mark the invitation accepted within the same transaction.

### 3.4 Tasks and comments

Responsible for project work items and task discussions:

- Create, list, retrieve, update, and delete tasks.
- Change task status.
- Add and remove assignees.
- List task assignees.
- Create, list, edit, and delete task comments.
- Ensure assignees are members of the same project as the task.

A task belongs to exactly one project. A task can have zero or more assignees through the `task_assignees` association table.

Core database tables: `tasks`, `task_assignees`, `task_comments`.

### 3.5 Dashboard

Provides a read-only aggregate view for the authenticated user:

- Project counts, including active and archived projects.
- Task counts by status.
- Overdue task metrics.
- Tasks assigned to the current user.
- A short list of open assigned tasks.

Dashboard data is assembled from repository queries; it does not own separate dashboard tables.

The configured business clock uses `Asia/Riyadh` for the dashboard's current-date calculations.

### 3.6 Notifications

Provides in-app notification persistence and retrieval:

- List notifications for the current user.
- Get unread count.
- Mark one notification as read.
- Mark all current-user notifications as read.
- Create notifications from application events after the business transaction commits.

Current notification types in the domain are `TASK_ASSIGNED`, `PROJECT_INVITATION`, and `INVITATION_ACCEPTED`.

The supplied implementation is in-app persistence/API functionality. It does not implement email, SMS, push delivery, WebSockets, or a durable outbox/retry pipeline.

### 3.7 Shared

Provides infrastructure used across feature modules:

- Standard successful API response (`ApiResponse<T>`) and factory.
- Global exception handling with Spring `ProblemDetail`.
- Request correlation IDs (`X-Request-Id`).
- Authentication endpoint rate limiting.
- Secure random token generation and SHA-256 token hashing.
- CORS and MVC configuration.
- `Asia/Riyadh` business `Clock`.
- Health endpoint and OpenAPI configuration.
- Service execution logging aspect.

## 4. Module interaction and important workflows

### 4.1 Authentication and authenticated API access

```mermaid
sequenceDiagram
    participant UI as Frontend
    participant Auth as AuthController / AuthService
    participant User as UserRepository
    participant DB as PostgreSQL
    participant JWT as AccessTokenService
    participant Cookie as RefreshCookieService

    UI->>Auth: POST /auth/login
    Auth->>User: Load user by normalized email
    User->>DB: Query users
    DB-->>User: User record
    User-->>Auth: User
    Auth->>Auth: Verify password and account status
    Auth->>JWT: Create short-lived access token
    Auth->>Cookie: Create/rotate refresh session cookie
    Cookie->>DB: Persist hashed refresh session
    Auth-->>UI: Access token + refresh cookie
    UI->>API: Protected request with Bearer token
    API->>API: Validate JWT and map role claim
```

Configuration in the supplied `application.yml` sets the access-token TTL to 15 minutes and refresh-token TTL to 7 days. Refresh tokens are represented in the database by SHA-256 hashes, not stored as raw cookie values.

### 4.2 Project invitation acceptance

```mermaid
sequenceDiagram
    participant User as Invitee
    participant API as Invitation API
    participant Service as ProjectInvitationService
    participant Membership as MembershipManagement
    participant DB as PostgreSQL

    User->>API: Accept invitation ID
    API->>Service: accept(invitationId, currentUser)
    Service->>Service: Load invitation and verify state/expiry/email
    Service->>Membership: Create project membership
    Membership->>DB: Insert project_memberships
    Service->>DB: Mark invitation ACCEPTED
    Note over Service,DB: Both changes participate in one transaction
    DB-->>Service: Commit
    Service-->>API: Acceptance response
    API-->>User: Success
```

Acceptance is account-based: the authenticated user's normalized email must match the invitation email. The current invitation schema has no invitation token column; migration V8 removed the earlier token-hash mechanism.

### 4.3 Task assignment and notification

```mermaid
flowchart TD
    A[Task creation or assignee added] --> B[TaskService validates project and assignees]
    B --> C[Persist task / task_assignees]
    C --> D[Publish NotificationEvent]
    D --> E[Business transaction commits]
    E --> F[Transactional event listener runs AFTER_COMMIT]
    F --> G[Create notification in separate transaction]
    G --> H[Recipient sees in-app notification]
```

The notification listener runs after commit and creates the notification in a new transaction. Notification persistence failure is logged and does not roll back the already committed business operation. The implementation does not provide a durable outbox, so failed notification writes are not automatically replayed.

## 5. Database architecture

### 5.1 Entity relationship diagram

The following ER diagram represents the core tables created by Flyway migrations V1–V11. It focuses on the relational structure and omits some non-relational scalar details for readability.

```mermaid
erDiagram
    USERS {
        uuid id PK
        varchar email UK
        varchar password_hash
        varchar role
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    REFRESH_SESSIONS {
        uuid id PK
        uuid user_id FK
        uuid family_id
        varchar token_hash UK
        timestamptz expires_at
        timestamptz created_at
        timestamptz revoked_at
        uuid replaced_by_id FK
    }

    PROJECTS {
        uuid id PK
        varchar name
        varchar description
        uuid owner_id FK
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    PROJECT_MEMBERSHIPS {
        uuid id PK
        uuid project_id FK
        uuid user_id FK
        varchar role
        timestamptz joined_at
    }

    PROJECT_INVITATIONS {
        uuid id PK
        uuid project_id FK
        varchar invitee_email
        varchar role
        uuid invited_by_user_id FK
        uuid accepted_by_user_id FK
        uuid revoked_by_user_id FK
        varchar status
        timestamptz expires_at
        timestamptz created_at
        timestamptz accepted_at
        timestamptz declined_at
        timestamptz revoked_at
    }

    TASKS {
        uuid id PK
        uuid project_id FK
        varchar title
        varchar description
        varchar status
        varchar priority
        date due_date
        timestamptz created_at
        timestamptz updated_at
    }

    TASK_ASSIGNEES {
        uuid task_id PK, FK
        uuid project_id FK
        uuid user_id PK, FK
        timestamptz assigned_at
    }

    TASK_COMMENTS {
        uuid id PK
        uuid task_id FK
        uuid author_id FK
        varchar content
        timestamptz created_at
        timestamptz updated_at
    }

    NOTIFICATIONS {
        uuid id PK
        uuid recipient_id FK
        uuid actor_id FK
        varchar type
        varchar title
        varchar message
        varchar target_url
        varchar reference_type
        uuid reference_id
        timestamptz read_at
        timestamptz created_at
    }

    USERS ||--o{ REFRESH_SESSIONS : has
    REFRESH_SESSIONS o|--o{ REFRESH_SESSIONS : replaced_by
    USERS ||--o{ PROJECTS : owns
    USERS ||--o{ PROJECT_MEMBERSHIPS : joins
    PROJECTS ||--o{ PROJECT_MEMBERSHIPS : has
    PROJECTS ||--o{ PROJECT_INVITATIONS : receives
    USERS ||--o{ PROJECT_INVITATIONS : invites
    USERS o|--o{ PROJECT_INVITATIONS : accepts
    USERS o|--o{ PROJECT_INVITATIONS : revokes
    PROJECTS ||--o{ TASKS : contains
    TASKS ||--o{ TASK_ASSIGNEES : has
    PROJECT_MEMBERSHIPS ||--o{ TASK_ASSIGNEES : assigned_member
    TASKS ||--o{ TASK_COMMENTS : has
    USERS ||--o{ TASK_COMMENTS : authors
    USERS ||--o{ NOTIFICATIONS : receives
    USERS o|--o{ NOTIFICATIONS : actor
```

**Important interpretation notes**

- `TASK_ASSIGNEES` has a composite primary key `(task_id, user_id)`. It also stores `project_id` so the database can enforce that the task and membership belong to the same project.
- The `TASK_ASSIGNEES` diagram shows the relationship to `PROJECT_MEMBERSHIPS` through the composite FK `(project_id, user_id)`, not merely to a user. This is the database-level guarantee that an assignee is a member of the task's project.
- `PROJECTS.owner_id` points to `USERS`. The owner is not represented as an automatic `PROJECT_MEMBERSHIPS` row by the schema; ownership and membership are distinct.
- `PROJECT_INVITATIONS.invitee_email` is an email value, not a foreign key to `USERS`. An invitation can exist before the invitee has an account.
- `NOTIFICATIONS.reference_type` and `reference_id` form a checked pair but are not a polymorphic database foreign key to tasks/projects/invitations.
- `REFRESH_SESSIONS.replaced_by_id` is a self-reference to another refresh session.
- The V9 single-assignee `tasks.assignee_id` column was removed by V10. The current schema uses `task_assignees`.

### 5.2 Table responsibilities

| Table | Responsibility | Key constraints / relationships |
|---|---|---|
| `users` | Accounts and global roles/status | Unique normalized email; role `USER`/`ADMIN`; status `ACTIVE`/`DISABLED`/`LOCKED` |
| `refresh_sessions` | Hashed refresh-session lifecycle | User FK; unique token hash; family ID; expiry check; replacement self-FK |
| `projects` | Project metadata and ownership | Owner FK with `ON DELETE RESTRICT`; status `ACTIVE`/`ARCHIVED` |
| `project_memberships` | User's role inside a project | Unique `(project_id,user_id)`; project/user cascade deletes |
| `project_invitations` | Invite-by-email lifecycle and audit | Project FK; inviter/accepter/revoker user FKs; partial unique pending project/email |
| `tasks` | Project work items | Project FK with cascade; status and priority checks |
| `task_assignees` | Many-to-many task assignment | PK `(task_id,user_id)`; composite task/project and membership FKs |
| `task_comments` | Task discussion and authorship | Task cascade; author FK with restrict |
| `notifications` | In-app notification inbox | Recipient cascade; actor set null; reference type/id pair check |

### 5.3 Important database invariants

1. **Normalized account and invitation emails:** `users.email` and `project_invitations.invitee_email` must be lowercase and trimmed.
2. **One membership per user/project:** unique constraint on `(project_id, user_id)`.
3. **One pending invitation per project/email:** partial unique index where `status = 'PENDING'`.
4. **Invitation acceptance consistency:** accepted invitations must have both `accepted_by_user_id` and `accepted_at`; non-accepted invitations must have neither.
5. **Task assignment membership integrity:** `(project_id,user_id)` in `task_assignees` must reference a membership in the same project.
6. **No duplicate task assignee:** composite primary key `(task_id,user_id)`.
7. **Task and comment value constraints:** task title/status/priority and comment content are constrained.
8. **Notification reference consistency:** `reference_type` and `reference_id` must both be null or both be populated.
9. **Refresh-token storage:** only a 64-character lowercase SHA-256 hex hash is stored in `refresh_sessions.token_hash`.

### 5.4 Delete behavior and lifecycle implications

| Parent / relationship | Database behavior | Practical implication |
|---|---|---|
| User → refresh sessions | `ON DELETE CASCADE` | Sessions are removed with the user |
| User → project memberships | `ON DELETE CASCADE` | Membership rows are removed with the user |
| Project → memberships | `ON DELETE CASCADE` | Memberships disappear with project |
| Project → invitations | `ON DELETE CASCADE` | Invitations disappear with project |
| Project owner → project | `ON DELETE RESTRICT` | Owner cannot be deleted while owning projects |
| Project → tasks | `ON DELETE CASCADE` | Project deletion removes tasks |
| Task → task assignees | `ON DELETE CASCADE` through composite task FK | Task deletion removes assignments |
| Membership → task assignees | `ON DELETE NO ACTION` | Assignments must be removed before a member is removed |
| Task → comments | `ON DELETE CASCADE` | Task deletion removes comments |
| Comment author → comments | `ON DELETE RESTRICT` | User deletion is blocked while authored comments remain |
| Notification recipient → notifications | `ON DELETE CASCADE` | Recipient deletion removes their notifications |
| Notification actor → notifications | `ON DELETE SET NULL` | Actor deletion preserves notification content |

The `NO ACTION` assignment constraint is especially important: membership removal must clean up that member's task assignments first. This should be treated as a required part of the membership-removal workflow, not as optional cleanup.

## 6. Flyway migration history

The schema is versioned through SQL migrations in `src/main/resources/db/migration`.

| Migration | Main change |
|---|---|
| V1 | Create users, normalized email, global role/status constraints |
| V2 | Create refresh sessions, token hash, expiry and replacement relationships |
| V3 | Change refresh token hash column from `CHAR(64)` to `VARCHAR(64)` |
| V4 | Create projects, project memberships, project invitations, indexes and constraints |
| V5 | Add unique partial index for pending invitation per project/email |
| V6 | Add `DECLINED` invitation status |
| V7 | Add invitation decline/revocation audit fields |
| V8 | Remove invitation token hash mechanism |
| V9 | Create tasks and task comments, initially with one optional task assignee |
| V10 | Replace single assignee with `task_assignees` many-to-many table |
| V11 | Create in-app notifications and indexes |

### Schema ownership rule

`application.yml` configures:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
```

Flyway owns schema changes. Hibernate validates the mapped schema at startup; it is not configured to generate or update production tables automatically.

For future database changes:
1. Add a new sequential Flyway migration.
2. Keep applied migration files immutable.
3. Test migration against PostgreSQL.
4. Update entity mappings and this ER documentation together.
5. Avoid manually changing a deployed schema without a matching migration.

## 7. API surface overview

All feature APIs use the `/api/v1` prefix, except Actuator and OpenAPI endpoints.

| Area | Base path | Main operations |
|---|---|---|
| Health | `/api/v1/health` | Application health |
| Authentication | `/api/v1/auth` | Register, login, refresh, logout |
| Current user | `/api/v1/users` | Get `/me` |
| Projects | `/api/v1/projects` | Create, list/search, get, update, archive, restore |
| Memberships | `/api/v1/projects/{projectId}` | Add/list/search members, team, current membership, role update, remove member |
| Invitations | `/api/v1` | Create/list project invitations, list my invitations, accept, decline, revoke, get invitation |
| Tasks | `/api/v1/projects/{projectId}/tasks` | Create/list/get/update/delete, assign/unassign, change status |
| Task comments | `/api/v1/projects/{projectId}/tasks/{taskId}/comments` | Create/list/update/delete |
| Dashboard | `/api/v1/dashboard` | Get dashboard summary |
| Notifications | `/api/v1/notifications` | List, unread count, mark one read, mark all read |

### Key route examples

```text
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout
GET    /api/v1/users/me

POST   /api/v1/projects
GET    /api/v1/projects?page=0&size=20&search=
GET    /api/v1/projects/{projectId}
PATCH  /api/v1/projects/{projectId}
PATCH  /api/v1/projects/{projectId}/archive
PATCH  /api/v1/projects/{projectId}/restore

GET    /api/v1/projects/{projectId}/team
GET    /api/v1/projects/{projectId}/members
POST   /api/v1/projects/{projectId}/members
PATCH  /api/v1/projects/{projectId}/members/{userId}
DELETE /api/v1/projects/{projectId}/members/{userId}

POST   /api/v1/projects/{projectId}/invitations
GET    /api/v1/projects/{projectId}/invitations
GET    /api/v1/projects/{projectId}/invitations/{invitationId}
GET    /api/v1/invitations/me
POST   /api/v1/invitations/{invitationId}/accept
POST   /api/v1/invitations/{invitationId}/decline
POST   /api/v1/projects/{projectId}/invitations/{invitationId}/revoke

POST   /api/v1/projects/{projectId}/tasks
GET    /api/v1/projects/{projectId}/tasks
GET    /api/v1/projects/{projectId}/tasks/{taskId}
PUT    /api/v1/projects/{projectId}/tasks/{taskId}
DELETE /api/v1/projects/{projectId}/tasks/{taskId}
POST   /api/v1/projects/{projectId}/tasks/{taskId}/assignees
DELETE /api/v1/projects/{projectId}/tasks/{taskId}/assignees/{userId}
PATCH  /api/v1/projects/{projectId}/tasks/{taskId}/status

GET    /api/v1/dashboard
GET    /api/v1/notifications
GET    /api/v1/notifications/unread-count
PATCH  /api/v1/notifications/{notificationId}/read
PATCH  /api/v1/notifications/read-all
```

Use the controller classes and OpenAPI annotations as the source of truth for exact request/response schemas and endpoint-specific status codes.

## 8. Authentication and authorization model

### 8.1 Access tokens

- API authentication uses JWT bearer tokens.
- The JWT contains a `role` claim.
- `JwtAuthenticationConverter` maps that claim to `ROLE_<role>`.
- The access-token TTL in the supplied configuration is 15 minutes.
- Spring Security uses stateless session management.

### 8.2 Refresh sessions

- Refresh token values are delivered through a cookie named `refreshToken`.
- The database stores a SHA-256 hash, not the raw refresh token.
- Refresh sessions track `family_id`, expiry, revocation time, and replacement session ID.
- Refresh token TTL is configured as 7 days.
- Cookie security attributes are handled by `RefreshCookieService` and configuration.

### 8.3 URL-level security

The supplied `SecurityConfig`:

- Permits health endpoints.
- Permits register, login, refresh, and logout.
- Permits Swagger/OpenAPI routes when enabled.
- Restricts `/api/v1/admin/**` to `ADMIN`.
- Restricts `/api/v1/user/**` to `USER` or `ADMIN`.
- Requires authentication for other `/api/v1/**` routes.
- Enables method security.

### 8.4 Domain-level authorization

Authentication answers “who is calling?” Project authorization answers “what can this user do in this project?”

Project access and mutation policies are implemented in feature services, particularly:
- `ProjectAccessService`
- `ProjectModificationPolicy`
- `ProjectAuthorizationService`
- Membership and invitation services
- Task and comment services

Do not assume that being globally authenticated or having the global `USER` role automatically grants access to every project. Project ownership, project membership, project role, and project status are separate authorization inputs.

## 9. API response and error conventions

### Successful responses

Feature controllers use `ApiResponse<T>` via `ApiResponseFactory`. Its common fields are:

- `success`
- `message`
- `data`
- `timestamp`
- `path`
- `requestId`

The custom health endpoint returns `ApiHealthResponse` directly.

### Error responses

`GlobalExceptionHandler` maps application and framework errors to Spring `ProblemDetail` responses, normally using `application/problem+json`. Common properties include title, detail, status, instance, and request ID. Bean-validation failures add an `errors` array with field/message entries.

### Request correlation

`RequestIdFilter` generates a UUID per request, stores it as a request attribute, and returns it in the `X-Request-Id` response header. This ID is also included in the standard success envelope and common error responses when the handler has access to it.

## 10. Important operational configuration

### 10.1 Main configuration

The main `application.yml` requires environment-provided database credentials, JWT secret, and CORS origin.

| Property | Current configured value / purpose |
|---|---|
| `DB_URL` | PostgreSQL JDBC URL |
| `DB_USERNAME` / `DB_PASSWORD` | Database credentials |
| `JWT_SECRET_BASE64` | Base64 JWT signing secret |
| `CORS_ALLOWED_ORIGIN` | Allowed frontend origin |
| `OPENAPI_ENABLED` | Enables/disables OpenAPI and Swagger |
| `app.auth.refresh-token.ttl` | `7d` |
| `app.auth.refresh-token.cookie-secure` | Defaults to `true` |
| `app.collaboration.invitation.ttl` | `7d` |
| JWT issuer | `workzeno-api` |
| JWT access-token TTL | `15m` |
| Business timezone | `Asia/Riyadh` |
| JPA `ddl-auto` | `validate` |
| Flyway | Enabled, validates migration history |

The exact deployed values depend on the environment. Do not commit production secrets or real `.env` values.

### 10.2 Profiles

- `application.yml`: shared/default configuration.
- `application-local.yml`: optional `.env` import, local PostgreSQL defaults, verbose SQL/application logging, OpenAPI enabled.
- `application-prod.yml`: Render-provided port support, forwarded-header handling, graceful shutdown, reduced logging, Swagger/OpenAPI disabled.
- `application-test.yml`: test database connection configuration.

### 10.3 Local database with Docker Compose

`docker-compose.yml` defines a PostgreSQL 17.6 database container with:
- Environment-configured database name/user/password.
- Host port configurable through `POSTGRES_PORT` (default 5432).
- Named persistent volume `workzeno_postgres_data`.
- `pg_isready` health check.

The Compose file starts the database only; the backend can be run separately using the local Spring profile.

### 10.4 Docker backend image

The Dockerfile uses a multi-stage build:

1. Build stage: Eclipse Temurin 21 JDK, Maven wrapper, package the executable JAR.
2. Runtime stage: Eclipse Temurin 21 JRE.
3. Runs as a dedicated non-root `workzeno` user (UID 10001).
4. Defaults to the `prod` Spring profile.
5. Uses container-aware JVM memory settings.
6. Exposes port 8080; Render can provide `PORT`.
7. Docker health check calls `/actuator/health/readiness`.

The Dockerfile skips tests during image packaging (`-DskipTests`); test execution must happen separately in CI or the developer workflow.

## 11. Health, readiness, and API documentation

### Health endpoints

- `GET /api/v1/health`: custom API health response.
- `/actuator/health`: Spring Boot Actuator health.
- `/actuator/health/readiness`: readiness probe, configured to include readiness state and database health.

The custom health route and Actuator health routes are distinct endpoints.

### OpenAPI

Springdoc scans `com.workzeno.workzeno`. Swagger UI and API docs are controlled by `OPENAPI_ENABLED`; production profile disables both. The configured OpenAPI security schemes describe JWT bearer authentication and the `refreshToken` cookie.

## 12. Important implementation decisions and constraints

1. **Modular monolith, not microservices:** feature modules are code boundaries within one process and deployment.
2. **Flyway is the schema authority:** Hibernate validates rather than auto-mutates the schema.
3. **Project ownership is distinct from membership:** authorization logic must account for both.
4. **Membership is the source of truth for task eligibility:** database composite FKs prevent assigning a task to someone who is not a member of that same project.
5. **Invitation acceptance is authenticated and email-bound:** the account email must match the invitation email; invitation token hashes were removed in V8.
6. **One pending invitation per project/email:** enforced by a partial unique index, with application logic responsible for expiring stale pending invitations before creating a replacement.
7. **Task assignment is many-to-many:** V10 migrated from the original `tasks.assignee_id` to `task_assignees`.
8. **Membership removal has a task-assignment dependency:** remove assignments before deleting membership rows.
9. **Notifications are post-commit and best-effort:** the listener runs after business commit and uses a separate transaction, but there is no durable retry/outbox mechanism.
10. **Dashboard dates use Riyadh business time:** avoid server-default timezone assumptions for business-date logic.
11. **Rate limiting is in-memory:** auth limits are per process and keyed by request path plus remote address; multiple instances do not share counters.
12. **API error and success formats differ:** success uses the custom envelope; errors use ProblemDetail.
13. **Production documentation is disabled by profile:** local OpenAPI can be enabled for development.
14. **No soft-delete model for projects:** archive/restore changes project status; project records remain in the database.

## 13. Testing snapshot and verification notes

The supplied ZIP contains these test classes:

```text
src/test/java/com/workzeno/workzeno/
├── WorkzenoApplicationTests.java
├── identity/auth/
│   ├── AuthControllerTest.java
│   ├── AuthOriginValidatorTest.java
│   └── AuthServiceTest.java
└── shared/security/
    └── AuthRateLimitInterceptorTest.java
```

The archive therefore shows focused automated coverage for application startup, authentication, auth-origin validation, and authentication rate limiting.

No dedicated test classes for Projects, Collaboration, Tasks, Dashboard, or Notifications were present in the supplied snapshot. This is a statement about the uploaded source snapshot only; it does not imply that those modules have not been manually tested or tested in another branch/environment.

Before a release, verify at minimum:
- A clean Flyway migration from an empty PostgreSQL database.
- Registration/login/refresh/logout, refresh rotation, and revocation behavior.
- Project owner/member access boundaries and archived-project behavior.
- Invitation expiry, duplicate prevention, accept/decline/revoke transitions, and transactional membership creation.
- Membership removal with assigned tasks.
- Multi-assignee task creation/update/removal and comment authorization.
- Dashboard metrics and deterministic task ordering in `Asia/Riyadh`.
- Notification creation after commit and recipient isolation.
- Production readiness endpoint and cookie/CORS behavior behind the deployment proxy.

## 14. Developer workflow

Typical local workflow:

```bash
# 1. Start PostgreSQL
docker compose up -d db

# 2. Run the backend with the local profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=local

# 3. Run the test suite
./mvnw test

# 4. Build the executable JAR
./mvnw clean package
```

On Windows, use `mvnw.cmd` in place of `./mvnw`.

Ensure the required database, JWT, and CORS environment variables are configured before starting the application. The `.env.example` file provides local-development placeholders; replace example secrets before using any environment beyond local development.

## 15. Where to look when changing the system

| Change needed | Start with |
|---|---|
| Login, JWT, refresh cookie, session revocation | `identity/auth`, `identity/security` |
| User profile or global role/status | `identity/user` |
| Project lifecycle, search, visibility | `projects` |
| Project roles, membership, authorization | `collaboration/membership` |
| Invitation lifecycle and acceptance | `collaboration/invitation` |
| Task fields, status, assignment | `tasks` |
| Task discussion | `tasks/comment` |
| Dashboard metrics and assigned-task list | `dashboard` |
| Notification types/events/inbox | `notification` |
| Shared success/error envelope | `shared/api`, `shared/exception` |
| Request correlation | `shared/web` |
| CORS, time zone, OpenAPI | `shared/config` |
| Auth rate limits and token hashing | `shared/security` |
| Database schema | `src/main/resources/db/migration` |
| Runtime profiles | `src/main/resources/application*.yml` |
| Container build and health check | `Dockerfile`, `docker-compose.yml` |

## 16. Final system summary

Workzeno's backend is a Java 21 / Spring Boot modular monolith backed by PostgreSQL. Identity provides JWT authentication and refresh-session management. Projects owns project lifecycle and visibility. Collaboration manages project membership and invitation workflows. Tasks provides project-scoped tasks, multi-assignee relationships, and comments. Dashboard aggregates user-specific project/task information using Riyadh business time. Notifications persists in-app events. Shared provides response conventions, error handling, request IDs, rate limiting, configuration, health, and API documentation.

The most important cross-module integrity rule is that task assignees must be members of the task's project, enforced by a composite foreign key. The most important collaboration boundary is the membership API used by invitation workflows. The most important operational rule is that Flyway migrations own schema evolution while Hibernate validates the resulting schema.
