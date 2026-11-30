# Workzeno Dashboard Module

## 1. Purpose and responsibilities

The Dashboard module provides one aggregated overview for the currently authenticated Workzeno user. It combines:

- **Project metrics** — total, active, and archived projects the user can access.
- **Task metrics** — task counts by status, overdue tasks, and tasks assigned to the user.
- **My tasks** — up to five open tasks assigned to the current user.

The module is a read-oriented aggregation layer. It does not create or update projects, tasks, memberships, or assignments. It reads project and task data through `DashboardRepository`, maps database projections into response DTOs, and returns one dashboard response.

### Module boundaries

| Concern | Owned by |
|---|---|
| Dashboard endpoint and response composition | Dashboard |
| Project/task persistence and lifecycle | Projects / Tasks |
| Project membership and access relationships | Collaboration / Membership |
| Current authenticated user identity | Identity / Security |
| Business timezone | Shared configuration |

The dashboard deliberately queries the underlying project, membership, task, and task-assignee tables to calculate a compact overview in a small number of database operations.

## 2. Package structure

```text
dashboard/
├── controller/
│   └── DashboardController.java
├── dto/
│   ├── DashboardResponse.java
│   ├── ProjectMetricsResponse.java
│   └── TaskMetricsResponse.java
├── mapper/
│   └── DashboardMapper.java
├── repository/
│   ├── DashboardProjectMetricsView.java
│   ├── DashboardRepository.java
│   ├── DashboardTaskMetricsView.java
│   └── DashboardTaskSummaryView.java
└── service/
    └── DashboardService.java
```

### Responsibilities by class

| Class | Responsibility |
|---|---|
| `DashboardController` | Exposes the dashboard GET endpoint and wraps the result in the standard API response envelope. |
| `DashboardService` | Resolves the current user, determines today's business date, runs dashboard queries, limits the task list, and assembles the response. |
| `DashboardRepository` | Executes aggregate SQL queries and retrieves the current user's open assigned tasks. |
| `DashboardMapper` | Maps repository projections to API response DTOs. |
| `DashboardResponse` | Groups project metrics, task metrics, and the user's task list. |
| `ProjectMetricsResponse` | Carries project counts. |
| `TaskMetricsResponse` | Carries task counts. |
| `DashboardProjectMetricsView` | Interface projection for project aggregate columns. |
| `DashboardTaskMetricsView` | Interface projection for task aggregate columns. |
| `DashboardTaskSummaryView` | Interface projection for the task fields shown in the dashboard list. |

## 3. Architecture and request flow

```mermaid
flowchart TD
    A[Authenticated client] --> B[DashboardController]
    B --> C[DashboardService]
    C --> D[CurrentUserProvider]
    D --> E[Authenticated JWT subject]
    C --> F[Application Clock]
    F --> G[Asia/Riyadh business date]
    C --> H[DashboardRepository]
    H --> I[(projects)]
    H --> J[(project_memberships)]
    H --> K[(tasks)]
    H --> L[(task_assignees)]
    H --> M[Aggregate projections and task rows]
    M --> N[DashboardMapper]
    N --> O[DashboardResponse]
    O --> P[ApiResponseFactory]
    P --> Q[HTTP 200 response]
```

### Detailed sequence

```mermaid
sequenceDiagram
    actor Client
    participant Security as Spring Security
    participant Controller as DashboardController
    participant Service as DashboardService
    participant User as CurrentUserProvider
    participant Clock as Application Clock
    participant Repo as DashboardRepository
    participant Mapper as DashboardMapper

    Client->>Security: GET /api/v1/dashboard + Bearer token
    Security->>Security: Validate JWT and authenticate request
    Security->>Controller: Allow authenticated request
    Controller->>Service: getDashboard()
    Service->>User: getCurrentUserId()
    User-->>Service: Current user's UUID
    Service->>Clock: Read current business date
    Clock-->>Service: LocalDate in Asia/Riyadh
    Service->>Repo: getProjectMetrics(userId)
    Repo-->>Service: Project aggregate projection
    Service->>Repo: getTaskMetrics(userId, today)
    Repo-->>Service: Task aggregate projection
    Service->>Repo: countTasksAssignedToUser(userId)
    Repo-->>Service: Assigned task count
    Service->>Repo: findMyOpenTasks(userId, page 0, size 5)
    Repo-->>Service: Up to five task projections
    Service->>Mapper: Map metrics and task rows
    Mapper-->>Service: Dashboard DTO components
    Service-->>Controller: DashboardResponse
    Controller-->>Client: 200 + standard ApiResponse envelope
```

## 4. API endpoint

### Retrieve the current user's dashboard

| Item | Value |
|---|---|
| Method | `GET` |
| Path | `/api/v1/dashboard` |
| Authentication | Required |
| Request body | None |
| Query parameters | None |
| Success status | `200 OK` |
| Success message | `Dashboard retrieved successfully` |

The endpoint is implemented in `DashboardController.getDashboard(HttpServletRequest)`.

The controller:
1. Logs that a dashboard request was received.
2. Calls `dashboardService.getDashboard()`.
3. Wraps the returned `DashboardResponse` with `ApiResponseFactory.success(...)`.
4. Returns HTTP 200.

The endpoint does not accept a user ID. The identity is always taken from the authenticated security context, preventing a caller from requesting another user's dashboard by changing a request parameter.

### Response envelope

The standard `ApiResponse<T>` wrapper contains:

| Field | Meaning |
|---|---|
| `success` | Whether the request succeeded. |
| `message` | Human-readable result message. |
| `data` | The `DashboardResponse` payload. |
| `timestamp` | Response creation timestamp. |
| `path` | Request URI. |
| `requestId` | Request correlation ID when supplied by the request-ID filter. |

### Dashboard data shape

`DashboardResponse` contains three properties:

```json
{
  "projects": {
    "total": 0,
    "active": 0,
    "archived": 0
  },
  "tasks": {
    "total": 0,
    "todo": 0,
    "inProgress": 0,
    "inReview": 0,
    "done": 0,
    "overdue": 0,
    "assignedToMe": 0
  },
  "myTasks": []
}
```

This is a structural example showing the DTO fields, not a captured production response. Actual values depend on the authenticated user's data.

## 5. Authentication and user scoping

`DashboardService` obtains the user identifier through `CurrentUserProvider.getCurrentUserId()`.

`CurrentUserProvider`:
- Reads the `Authentication` from `SecurityContextHolder`.
- Requires an authenticated `JwtAuthenticationToken`.
- Reads the JWT subject.
- Parses the subject as a UUID.
- Throws an `ApiException` with HTTP `401 Unauthorized` if authentication is missing/invalid or the subject is not a valid UUID.

The `SecurityConfig` also requires authentication for `/api/v1/**`, except for explicitly permitted routes. `/api/v1/dashboard` is not in the public allow-list, so it requires an authenticated request.

**Security rule:** all dashboard repository methods receive the resolved `userId` as a parameter. Project visibility and task assignment are scoped in SQL to that user.

## 6. Project metrics

`DashboardRepository.getProjectMetrics(userId)` calculates three counts in one aggregate query.

### Access scope

A project is included if either condition is true:

1. `projects.owner_id = userId`, or
2. A row exists in `project_memberships` for the same project and user.

This means the dashboard includes both projects owned by the user and projects where the user is a member.

### Metric definitions

| Field | Definition |
|---|---|
| `total` | All projects accessible to the user, regardless of project status. |
| `active` | Accessible projects with status `ACTIVE`. |
| `archived` | Accessible projects with status `ARCHIVED`. |

The SQL uses PostgreSQL aggregate `FILTER` clauses:

```sql
SELECT
    COUNT(*) AS total,
    COUNT(*) FILTER (WHERE p.status = 'ACTIVE') AS active,
    COUNT(*) FILTER (WHERE p.status = 'ARCHIVED') AS archived
FROM projects p
WHERE
    p.owner_id = :userId
    OR EXISTS (
        SELECT 1
        FROM project_memberships pm
        WHERE pm.project_id = p.id
          AND pm.user_id = :userId
    );
```

The `EXISTS` subquery checks membership without multiplying project rows. The query does not filter out archived projects; archived projects are intentionally part of the total and are separately counted.

## 7. Task metrics

`DashboardRepository.getTaskMetrics(userId, today)` calculates task counts across all projects accessible to the user.

### Access scope

The query joins `tasks` to `projects` and includes a task when the user owns its project or has a membership row for that project.

The query does **not** require the project to be active. Tasks in archived projects are included in these dashboard metrics.

### Metric definitions

| Field | Definition |
|---|---|
| `total` | All tasks in projects accessible to the user. |
| `todo` | Accessible tasks whose status is `TODO`. |
| `inProgress` | Accessible tasks whose status is `IN_PROGRESS`. |
| `inReview` | Accessible tasks whose status is `IN_REVIEW`. |
| `done` | Accessible tasks whose status is `DONE`. |
| `overdue` | Accessible tasks with `due_date` earlier than `today` and status other than `DONE`. |
| `assignedToMe` | All accessible tasks assigned to the current user, including completed and incomplete tasks. |

The first six values are returned by the `DashboardTaskMetricsView` projection. The assigned-to-me count is obtained by a separate query and passed to the mapper.

### Overdue rule

The implementation uses:

```sql
t.due_date < :today
AND t.status <> 'DONE'
```

Consequences:
- A task due **today** is not overdue.
- A task with a due date before today is overdue unless its status is `DONE`.
- A completed task is not overdue, even if its due date is in the past.
- A task with no due date is not overdue because the comparison with `NULL` does not evaluate to true.

The overdue metric is a date-based rule, not a timestamp/deadline-time calculation.

### Aggregate query

The repository calculates the status and overdue counts using conditional aggregates in one SQL statement. It joins each task to its project and applies the same owner-or-membership visibility rule as the project metrics query.

## 8. Assigned-to-me count

`DashboardRepository.countTasksAssignedToUser(userId)` counts distinct tasks assigned to the current user.

### Assignment model

The application supports multiple assignees per task. The query therefore uses `task_assignees` rather than a single assignee column on `tasks`.

```sql
JOIN task_assignees ta
    ON ta.task_id = t.id
   AND ta.project_id = t.project_id
```

The query filters by `ta.user_id = :userId` and applies the project visibility rule.

It uses `COUNT(DISTINCT t.id)` so a task is counted once even if joins or later query changes introduce duplicate task rows.

### Important distinction

`assignedToMe` is not the number of open tasks. It counts all tasks assigned to the current user, including tasks with status `DONE`.

The separate `myTasks` list has a different rule: it excludes completed tasks.

## 9. My open tasks list

`DashboardRepository.findMyOpenTasks(userId, pageable)` retrieves tasks assigned to the current user for the dashboard's task list.

`DashboardService` defines:

```java
private static final int MY_TASKS_LIMIT = 5;
```

It calls the repository using:

```java
PageRequest.of(0, MY_TASKS_LIMIT)
```

Therefore the dashboard returns at most five tasks, from the first page.

### Inclusion rules

A task is included when:
- The current user is present in `task_assignees`.
- Its status is not `DONE`.
- Its project is owned by the user or the user has a membership in that project.

The query does not explicitly exclude tasks in archived projects. As written, open assigned tasks in archived projects can appear if the user still satisfies the project visibility rule.

### Deterministic ordering

The repository orders tasks by:

1. `due_date ASC NULLS LAST` — earliest due dates first; tasks without a due date last.
2. `created_at DESC` — newer tasks first when due dates are equal.
3. `id ASC` — stable final tie-breaker.

```sql
ORDER BY
    t.due_date ASC NULLS LAST,
    t.created_at DESC,
    t.id ASC
```

The explicit final ID ordering makes pagination deterministic when earlier sort values are equal.

### Selected task fields

The query returns:
- `id`
- `project_id`
- `title`
- `description`
- `status`
- `priority`
- `due_date`
- `created_at`
- `updated_at`

These fields are projected through `DashboardTaskSummaryView` and mapped to the existing Tasks module's `TaskSummaryResponse`. The dashboard does not define a separate task summary DTO.

## 10. Business timezone and overdue calculation

`DashboardService` receives the shared `Clock` bean and calculates:

```java
LocalDate today = LocalDate.now(applicationClock);
```

The clock is configured in `shared/config/TimeConfig.java`:

```java
public static final ZoneId BUSINESS_ZONE =
        ZoneId.of("Asia/Riyadh");

@Bean
public Clock applicationClock() {
    return Clock.system(BUSINESS_ZONE);
}
```

This ensures the dashboard's overdue boundary uses the Asia/Riyadh business date rather than depending on the host machine's default timezone.

The date is calculated once per dashboard request and passed into the task metrics query. This keeps all overdue comparisons in that response based on the same `today` value.

The `timestamp` in the outer `ApiResponse` is created separately by `ApiResponseFactory` using `Instant.now()`. It is an instant, not the dashboard's business-date calculation.

## 11. Mapping strategy

`DashboardMapper` is a Spring MapStruct mapper.

It maps:
- `DashboardProjectMetricsView` → `ProjectMetricsResponse`
- `DashboardTaskMetricsView` plus the separately calculated `assignedToMe` value → `TaskMetricsResponse`
- `DashboardTaskSummaryView` → `TaskSummaryResponse`

The project/task aggregate projection mappings specify default values of `0L` for nullable aggregate properties. `assignedToMe` is supplied directly as a primitive `long`.

The task summary mapping relies on matching property names and compatible types between the projection and `TaskSummaryResponse`.

## 12. Database entities and relationships used

The dashboard does not own database tables. It reads data maintained by other modules.

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : owns
    USERS ||--o{ PROJECT_MEMBERSHIPS : joins
    PROJECTS ||--o{ PROJECT_MEMBERSHIPS : has
    PROJECTS ||--o{ TASKS : contains
    TASKS ||--o{ TASK_ASSIGNEES : assigned
    USERS ||--o{ TASK_ASSIGNEES : receives

    USERS {
        uuid id PK
    }
    PROJECTS {
        uuid id PK
        uuid owner_id FK
        string status
    }
    PROJECT_MEMBERSHIPS {
        uuid project_id FK
        uuid user_id FK
    }
    TASKS {
        uuid id PK
        uuid project_id FK
        string status
        string priority
        date due_date
        timestamp created_at
    }
    TASK_ASSIGNEES {
        uuid task_id FK
        uuid project_id FK
        uuid user_id FK
    }
```

The diagram shows only columns relevant to dashboard query behavior; it is not a complete ERD of these tables.

## 13. Query and performance characteristics

A dashboard request performs four repository calls:

| Call | Purpose |
|---|---|
| `getProjectMetrics(userId)` | Project aggregate counts. |
| `getTaskMetrics(userId, today)` | Task status and overdue aggregate counts. |
| `countTasksAssignedToUser(userId)` | Count of tasks assigned to the current user. |
| `findMyOpenTasks(userId, PageRequest.of(0, 5))` | Retrieve at most five open assigned tasks. |

The aggregate queries calculate multiple metrics in one database round trip each rather than loading all project/task entities into application memory and counting them in Java.

The task list query is bounded by a page size of five. It selects only the fields needed for `TaskSummaryResponse` through an interface projection.

### Indexes and database tuning

The dashboard queries depend on filtering/joining through:
- `projects.owner_id`
- `project_memberships.project_id` and `project_memberships.user_id`
- `tasks.project_id`, `tasks.status`, and `tasks.due_date`
- `task_assignees.task_id`, `task_assignees.project_id`, and `task_assignees.user_id`

The source inspected for this module does not establish a dashboard-specific index migration or dashboard-specific performance benchmark. Review actual schema indexes and query plans before adding indexes; do not assume an index exists solely because a query uses a column.

## 14. Transaction behavior

`DashboardService.getDashboard()` is annotated with:

```java
@Transactional(readOnly = true)
```

The method performs read operations only. The read-only transaction communicates the intent of the operation to Spring and the persistence infrastructure.

The service obtains all dashboard sections within this service transaction. The source does not declare a custom isolation level or a special snapshot strategy for guaranteeing that all four queries observe an identical database snapshot under concurrent writes.

## 15. Error and edge-case behavior

| Situation | Behavior supported by the implementation |
|---|---|
| Request has no valid authenticated JWT | Rejected by Spring Security / current-user resolution. |
| JWT subject is not a UUID | `CurrentUserProvider` raises an unauthorized API exception. |
| User has no projects | Project aggregate counts are zero; task queries return zero/empty results. |
| User has projects but no tasks | Task metrics are zero; `myTasks` is empty. |
| User has no assigned tasks | `assignedToMe` is zero and `myTasks` is empty. |
| User has more than five open assigned tasks | Only the first five according to the repository ordering are returned. |
| Task due date is null | It is not counted as overdue; in the task list it sorts after dated tasks. |
| Project is archived | It remains included in project/task metrics and may contribute an open task to `myTasks`, subject to user access. |
| Task is DONE | Included in total/status metrics and assigned-to-me count; excluded from overdue and `myTasks`. |

## 16. Important distinctions for future developers

These dashboard values are related but intentionally not interchangeable:

- **Project `total`** includes both active and archived accessible projects.
- **Task `total`** includes tasks in both active and archived accessible projects.
- **Task `assignedToMe`** counts all assigned tasks, including `DONE`.
- **`myTasks`** contains only assigned tasks whose status is not `DONE`, with a maximum of five.
- **Overdue** means due date strictly before the Asia/Riyadh current date and status not `DONE`.
- **Project access** is determined by project ownership or membership, not task assignment alone.

When changing any of these rules, update the SQL, DTO semantics, tests, and this documentation together.

## 17. Testing status and verification notes

The supplied full backend archive contains the general application test and tests for authentication and shared security behavior. It does not contain a dashboard-specific test class under `src/test`.

Therefore, this documentation does not claim that the dashboard queries or mapping have dedicated automated test coverage.

Recommended dashboard tests for a future change:

1. An authenticated user sees projects they own and projects where they are a member.
2. Projects belonging only to other users are excluded.
3. Active, archived, and total project counts are correct.
4. Task status counts include accessible archived projects.
5. A task due yesterday and not `DONE` is overdue in Asia/Riyadh.
6. A task due today is not overdue.
7. A `DONE` task with a past due date is not overdue.
8. `assignedToMe` includes both completed and open assignments.
9. `myTasks` excludes `DONE`, respects project visibility, and returns no more than five rows.
10. The task list ordering handles null due dates and ties deterministically.
11. A request without a valid authenticated JWT cannot retrieve dashboard data.

For date-boundary tests, inject a fixed `Clock` configured with `Asia/Riyadh` rather than relying on the machine's current date.

## 18. Source file map

| File | What to inspect when changing... |
|---|---|
| `dashboard/controller/DashboardController.java` | Endpoint path, response envelope, HTTP behavior. |
| `dashboard/service/DashboardService.java` | Which dashboard queries run, current user, task limit, date calculation, response assembly. |
| `dashboard/repository/DashboardRepository.java` | SQL definitions, access scope, metric definitions, sorting. |
| `dashboard/mapper/DashboardMapper.java` | Projection-to-response mappings and default values. |
| `dashboard/dto/DashboardResponse.java` | Top-level dashboard structure. |
| `dashboard/dto/ProjectMetricsResponse.java` | Project metric fields. |
| `dashboard/dto/TaskMetricsResponse.java` | Task metric fields. |
| `dashboard/repository/DashboardProjectMetricsView.java` | Project aggregate aliases and projection getters. |
| `dashboard/repository/DashboardTaskMetricsView.java` | Task aggregate aliases and projection getters. |
| `dashboard/repository/DashboardTaskSummaryView.java` | Fields selected for the user's task list. |
| `identity/security/service/CurrentUserProvider.java` | How the authenticated user's UUID is resolved. |
| `shared/config/TimeConfig.java` | Business timezone and application clock. |
| `tasks/dto/TaskSummaryResponse.java` | Shared task summary response shape. |
| `identity/security/config/SecurityConfig.java` | Authentication requirement for `/api/v1/**`. |

## 19. Change checklist

Before modifying dashboard behavior:

- [ ] Confirm whether the metric is based on project ownership, membership, assignment, or a combination.
- [ ] Preserve the owner-or-membership visibility rule unless the product requirements explicitly change.
- [ ] Decide explicitly whether archived projects should be included.
- [ ] Keep the distinction between all assigned tasks and open assigned tasks clear.
- [ ] Preserve or intentionally revise the Asia/Riyadh overdue date boundary.
- [ ] Keep task-list ordering deterministic when changing pagination.
- [ ] Update projection aliases and getter names together when changing native SQL.
- [ ] Update DTOs and mapper definitions together.
- [ ] Add tests for changed metric rules and date boundaries.
- [ ] Review SQL query plans and indexes for large datasets.

---

**Documentation scope:** This document is based on the supplied `dashboard.zip` and the supplied full backend archive. It describes the implementation present in those archives. Recommendations and suggested tests are identified as such; they are not claims about existing functionality.
