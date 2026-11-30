# Tasks Module

> **Module:** Tasks  
> **Base package:** `com.workzeno.workzeno.tasks`  
> **Scope:** Project tasks, multiple task assignees, and task comments.  
>

---

## 1. Purpose and responsibilities

The Tasks module provides the work-tracking capabilities inside a Workzeno project.

It is responsible for:

- Creating tasks within a project.
- Listing tasks for a project with pagination and deterministic ordering.
- Retrieving one task.
- Updating task details and workflow status.
- Deleting tasks.
- Assigning one or more project members to a task.
- Removing a member's assignment from a task.
- Maintaining task discussions through comments.
- Publishing task-assignment notification events.

The module contains two related areas:

| Area | Responsibility |
|---|---|
| Task management | Task details, status, priority, due date, and assignees |
| Task comments | Chronological discussion attached to a task |

A task always belongs to exactly one project. A task comment belongs to a task, and therefore inherits its project context through that task.

### What this module does not own

- Project creation, ownership, visibility, or archive/restore — Projects module.
- Project membership records and role definitions — Collaboration / Membership Management.
- User authentication and current-user identity — Identity module.
- Notification persistence and delivery — Notifications module.
- Dashboard aggregation and dashboard-specific task summaries — Dashboard module.

---

## 2. Package structure

Base package:

`com.workzeno.workzeno.tasks`

```text
tasks/
├── controller/
│   └── TaskController.java
├── domain/
│   ├── Task.java
│   ├── TaskStatus.java
│   ├── TaskPriority.java
│   ├── TaskAssignee.java
│   └── TaskAssigneeId.java
├── dto/
│   ├── CreateTaskRequest.java
│   ├── UpdateTaskRequest.java
│   ├── UpdateTaskStatusRequest.java
│   ├── AssignTaskRequest.java
│   ├── TaskResponse.java
│   ├── TaskSummaryResponse.java
│   └── TaskAssigneeResponse.java
├── mapper/
│   └── TaskMapper.java
├── repository/
│   ├── TaskRepository.java
│   ├── TaskAssigneeRepository.java
│   └── TaskAssigneeView.java
├── service/
│   └── TaskService.java
└── comment/
    ├── controller/
    │   └── TaskCommentController.java
    ├── domain/
    │   └── TaskComment.java
    ├── dto/
    │   ├── CreateTaskCommentRequest.java
    │   └── TaskCommentResponse.java
    ├── mapper/
    │   └── TaskCommentMapper.java
    ├── repository/
    │   ├── TaskCommentRepository.java
    │   └── TaskCommentView.java
    └── service/
        └── TaskCommentService.java
```

### Main class responsibilities

| Class | Responsibility |
|---|---|
| `TaskController` | Task HTTP endpoints, validation, response envelope |
| `TaskService` | Task use cases, access checks, assignment handling, transactions |
| `Task` | Task entity and task-field invariants |
| `TaskAssignee` | One task-to-project-member assignment |
| `TaskRepository` | Task persistence and project-scoped task lookup |
| `TaskAssigneeRepository` | Assignment persistence, bulk loading, and removal |
| `TaskMapper` | Maps task entities to task response DTOs |
| `TaskCommentController` | Task-comment HTTP endpoints |
| `TaskCommentService` | Comment use cases, author checks, transactions |
| `TaskComment` | Comment entity and content normalization |
| `TaskCommentRepository` | Comment persistence and chronological projection query |

---

## 3. High-level architecture

```mermaid
flowchart TD
    Client[Frontend / API Client] --> Security[Spring Security]
    Security --> TaskController[TaskController]
    Security --> CommentController[TaskCommentController]

    TaskController --> TaskService[TaskService]
    CommentController --> CommentService[TaskCommentService]

    TaskService --> TaskRepo[TaskRepository]
    TaskService --> AssigneeRepo[TaskAssigneeRepository]
    TaskService --> MembershipRepo[ProjectMembershipRepository]
    TaskService --> UserRepo[UserRepository]
    TaskService --> TaskMapper[TaskMapper]

    CommentService --> CommentRepo[TaskCommentRepository]
    CommentService --> TaskRepo
    CommentService --> UserRepo
    CommentService --> CommentMapper[TaskCommentMapper]

    TaskService --> ProjectAccess[ProjectAccessService]
    TaskService --> ProjectPolicy[ProjectModificationPolicy]
    TaskService --> Authorization[ProjectAuthorization]
    CommentService --> ProjectAccess
    CommentService --> ProjectPolicy

    TaskService --> EventPublisher[ApplicationEventPublisher]
    EventPublisher --> Notification[Notifications module]

    TaskRepo --> DB[(PostgreSQL)]
    AssigneeRepo --> DB
    MembershipRepo --> DB
    CommentRepo --> DB
    UserRepo --> DB

    TaskMapper --> TaskDTO[Task response DTOs]
    CommentMapper --> CommentDTO[Comment response DTOs]
    TaskDTO --> TaskController
    CommentDTO --> CommentController
```

### Typical request flow

1. Spring Security authenticates the caller.
2. The controller validates the request body and URL/query parameters.
3. The service obtains the caller's ID through `CurrentUserProvider`.
4. The service loads the project through `ProjectAccessService`.
5. For write operations, it checks that the project is active using `ProjectModificationPolicy`.
6. The service loads the task scoped to the project, if the operation targets an existing task.
7. The service applies the operation-specific authorization and business rules.
8. Repositories persist or retrieve the data.
9. Mappers/projections build the response.
10. The controller wraps the result in the shared `ApiResponse` format (or returns `204 No Content` for task deletion).

---

# Part A — Task management

## 4. Task domain model

The `Task` entity maps to the `tasks` table.

| Field | Java type | Database column | Meaning |
|---|---|---|---|
| `id` | `UUID` | `id` | Task identifier |
| `project` | `Project` | `project_id` | Required parent project |
| `title` | `String` | `title` | Required task title, max 200 characters |
| `description` | `String` | `description` | Optional description, max 2000 characters |
| `status` | `TaskStatus` | `status` | Workflow state; defaults to `TODO` |
| `priority` | `TaskPriority` | `priority` | Priority; defaults to `MEDIUM` |
| `dueDate` | `LocalDate` | `due_date` | Optional due date |
| `createdAt` | `Instant` | `created_at` | Creation timestamp |
| `updatedAt` | `Instant` | `updated_at` | Last update timestamp |

IDs are generated as UUIDs. `createdAt` and `updatedAt` are initialized in `@PrePersist`; `updatedAt` is refreshed in `@PreUpdate`.

### Task invariants

- A task must belong to a project.
- A title is required, trimmed, and limited to 200 characters.
- A description is optional, trimmed, and limited to 2000 characters. Blank descriptions are stored as `null`.
- Priority is required by the entity constructor; task creation defaults it to `MEDIUM` when the request omits it.
- New tasks always start with status `TODO`.
- A task may have zero or more assignees.
- The task's project is the authoritative project context for its assignments and comments.

## 5. Task workflow status and priority

### Status

`TaskStatus` contains:

| Status | Meaning |
|---|---|
| `TODO` | Work has not started |
| `IN_PROGRESS` | Work is being performed |
| `IN_REVIEW` | Work is awaiting review |
| `DONE` | Work is complete |

```mermaid
stateDiagram-v2
    [*] --> TODO: Create task
    TODO --> IN_PROGRESS: Start work
    IN_PROGRESS --> IN_REVIEW: Submit for review
    IN_REVIEW --> IN_PROGRESS: Return for changes
    IN_REVIEW --> DONE: Approve / complete
    IN_PROGRESS --> DONE: Complete
    TODO --> DONE: Mark complete
    DONE --> IN_PROGRESS: Reopen
```

The diagram illustrates possible workflow usage; the backend currently validates that a status is one of the enum values, but does not enforce a strict transition graph. `Task.changeStatus(...)` accepts any non-null `TaskStatus`.

### Priority

`TaskPriority` contains:

- `LOW`
- `MEDIUM`
- `HIGH`
- `URGENT`

Priority is independent of status. It describes importance, while status describes workflow progress.

---

## 6. Multiple task assignees

A task can be assigned to multiple project members. The association is represented by the `TaskAssignee` entity and the `task_assignees` table.

### Why there is a separate association entity

A task assignment is not just a list of user IDs. It is a relationship that must obey project membership rules and has its own timestamp (`assigned_at`).

`TaskAssignee` connects:

- One task.
- One project membership.
- The project shared by both.

Its composite primary key is:

`(task_id, user_id)`

The entity also stores `project_id`. This allows the database to enforce that the assignee belongs to the same project as the task.

```mermaid
erDiagram
    PROJECTS ||--o{ TASKS : contains
    TASKS ||--o{ TASK_ASSIGNEES : has
    PROJECTS ||--o{ PROJECT_MEMBERSHIPS : has
    USERS ||--o{ PROJECT_MEMBERSHIPS : joins
    PROJECT_MEMBERSHIPS ||--o{ TASK_ASSIGNEES : assigned_to
    TASKS ||--o{ TASK_COMMENTS : has
    USERS ||--o{ TASK_COMMENTS : writes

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

    PROJECT_MEMBERSHIPS {
        uuid project_id PK, FK
        uuid user_id PK, FK
        varchar role
    }

    TASK_COMMENTS {
        uuid id PK
        uuid task_id FK
        uuid author_id FK
        varchar content
        timestamptz created_at
        timestamptz updated_at
    }
```

### Assignment integrity rules

- The assigned user must already exist.
- The assigned user must be a member of the task's project.
- The same user cannot be assigned to the same task more than once.
- A task cannot be assigned to a user who belongs to a different project.
- Assignments are removed before a project membership is deleted.
- Deleting a task cascades to its assignment rows.

The database enforces these rules through the composite primary key and foreign keys. The service also validates user emails and project memberships before inserting an assignment.

### Assignment API uses email, not user ID

The create-task request accepts `assigneeEmails`. The add-assignee endpoint accepts one `email`. The service normalizes the email using `EmailAddress.normalize(...)`, resolves it to an existing `User`, and then resolves that user to a `ProjectMembership`.

This means the client does not choose an arbitrary user ID to assign. It supplies the account email, and the backend confirms that the account is a member of the project.

---

## 7. Task use cases

### 7.1 Create a task

`TaskService.createTask(...)` performs these steps:

1. Gets the authenticated user ID.
2. Loads the project through `ProjectAccessService`.
3. Requires the project to be active (`ProjectModificationPolicy`).
4. Uses `MEDIUM` if the request does not specify a priority.
5. Resolves all requested assignee emails to project memberships.
6. Rejects invalid or duplicate assignees before saving the task.
7. Creates the task with status `TODO`.
8. Saves the task to obtain its generated ID.
9. Creates one `TaskAssignee` row for each resolved membership.
10. Publishes a `TASK_ASSIGNED` notification event for each initial assignee.
11. Loads assignee details in one bulk query and builds `TaskResponse`.

If `assigneeEmails` is omitted or empty, the task is created without assignees.

All supplied assignee emails must be valid, belong to existing accounts, and resolve to members of the same project. If any email fails validation, the entire request fails.

### 7.2 List project tasks

`TaskService.getProjectTasks(...)`:

- Requires the caller to have project access.
- Loads tasks belonging to the specified project only.
- Returns a page of `TaskSummaryResponse`.
- Does not exclude tasks based on status or project archive state.

The controller sorts by:

1. `createdAt DESC`
2. `id DESC`

The ID tie-breaker makes ordering deterministic when multiple tasks have the same creation timestamp.

### 7.3 Retrieve one task

`TaskService.getTask(...)`:

- Requires project access.
- Loads the task by both `taskId` and `projectId`.
- Returns `404 Task not found` if that task does not belong to the specified project or does not exist.
- Loads assignee information separately in one query.
- Returns the full `TaskResponse`, including assignees.

### 7.4 Update task details

`TaskService.updateTask(...)`:

- Requires project access.
- Requires the project to be active.
- Loads the task within the project.
- Updates title, description, priority, and due date.
- Updates status in the same operation.
- Loads current assignees for the response.

The endpoint uses `PUT`, and the request requires title, priority, and status. Description and due date may be null.

Entity update behavior:

- `title`: if non-null, normalized and updated.
- `description`: normalized on every update; null or blank clears it.
- `priority`: if non-null, updated.
- `dueDate`: assigned directly; null clears it.
- `status`: changed separately through `changeStatus(...)`.

### 7.5 Update only task status

`TaskService.updateTaskStatus(...)` provides a smaller operation for Kanban movement.

It:

- Requires project access.
- Requires the project to be active.
- Loads the task within the project.
- Changes only the status.
- Returns the updated full `TaskResponse`, including assignees.

The endpoint accepts only a `status` property.

### 7.6 Delete a task

`TaskService.deleteTask(...)`:

1. Resolves the caller.
2. Loads the accessible project.
3. Requires the project to be active.
4. Requires owner-or-admin authorization through `ProjectAuthorization`.
5. Loads the task within the project.
6. Deletes the task.

The database cascades deletion to task comments and task assignment rows.

**Important permission distinction:** In the reviewed implementation, task deletion requires project owner or ADMIN. Other task mutations (update details, change status, assign, unassign) require project access and an active project, but do not add an owner/admin check in `TaskService`.

### 7.7 Assign a member to a task

`TaskService.assignMember(...)`:

1. Requires project access and an active project.
2. Loads the task within the project.
3. Normalizes the supplied email.
4. Confirms the account exists and belongs to the project.
5. Checks whether the user is already assigned.
6. Creates and saves a `TaskAssignee`.
7. Publishes a `TASK_ASSIGNED` notification event to the assigned user.
8. Reloads assignees and returns the full task response.

If the user is already assigned, the service returns `409 Conflict`.

### 7.8 Unassign a member

`TaskService.unassignMember(...)`:

- Requires project access and an active project.
- Loads the task within the project.
- Deletes the assignment by `(taskId, userId)`.
- Returns `404 Assignment not found` when no row was deleted.
- Reloads assignees and returns the updated task response.

The reviewed implementation does not add an owner/admin check to this operation; it requires project access and an active project.

---

## 8. Assignee resolution and bulk loading

### Resolving supplied emails

The helper `resolveAssigneeMemberships(...)` performs bulk resolution rather than issuing a query for every email.

Process:

```mermaid
flowchart TD
    Input[Supplied assignee emails] --> Empty{Null or empty?}
    Empty -->|Yes| NoAssignees[Return empty list]
    Empty -->|No| Normalize[Normalize each email]
    Normalize --> Unique{Any duplicates?}
    Unique -->|Yes| Invalid[400 Invalid task assignee]
    Unique -->|No| FindUsers[Bulk load users by email]
    FindUsers --> AllExist{All accounts exist?}
    AllExist -->|No| Invalid
    AllExist -->|Yes| FindMemberships[Bulk load memberships for project and users]
    FindMemberships --> AllMembers{All users are project members?}
    AllMembers -->|No| Invalid
    AllMembers -->|Yes| Return[Return memberships]
```

The helper enforces:

1. Null/empty list means no assignees.
2. Emails are normalized.
3. Duplicate normalized emails are rejected.
4. All emails must resolve to existing users.
5. Every resolved user must have a membership in the requested project.
6. If any supplied email is invalid, no partial assignment list is returned.

### Bulk loading assignees for responses

The service uses `TaskAssigneeRepository.findAssigneesByTaskIds(...)` with a projection (`TaskAssigneeView`) to retrieve only:

- `taskId`
- `userId`
- `email`

The result is grouped into `Map<UUID, List<TaskAssigneeResponse>>`.

This avoids loading complete Task, ProjectMembership, and User entity graphs for response mapping. It also avoids a separate assignment query for every task in a page when bulk loading is used.

`TaskMapper.toResponse(...)` intentionally ignores the `assignees` field. The service combines the mapped scalar task fields with the separately loaded assignee list in `toTaskResponse(...)`.

---

## 9. Task HTTP API

Base path:

`/api/v1/projects/{projectId}/tasks`

All endpoints require authentication. Successful data responses use the shared `ApiResponse` envelope.

| Method | Endpoint | Purpose | Success |
|---|---|---|---|
| `POST` | `/api/v1/projects/{projectId}/tasks` | Create a task, optionally with assignees | `201 Created` |
| `GET` | `/api/v1/projects/{projectId}/tasks` | List project tasks | `200 OK` |
| `GET` | `/api/v1/projects/{projectId}/tasks/{taskId}` | Get one task and its assignees | `200 OK` |
| `PUT` | `/api/v1/projects/{projectId}/tasks/{taskId}` | Update task details and status | `200 OK` |
| `PATCH` | `/api/v1/projects/{projectId}/tasks/{taskId}/status` | Change only task status | `200 OK` |
| `DELETE` | `/api/v1/projects/{projectId}/tasks/{taskId}` | Delete a task | `204 No Content` |
| `POST` | `/api/v1/projects/{projectId}/tasks/{taskId}/assignees` | Assign a project member | `200 OK` |
| `DELETE` | `/api/v1/projects/{projectId}/tasks/{taskId}/assignees/{userId}` | Remove an assignment | `200 OK` |

### Pagination

`GET /tasks` accepts:

| Parameter | Default | Validation |
|---|---:|---|
| `page` | `0` | Must be zero or greater |
| `size` | `20` | Between 1 and 100 |

### Create task request

```http
POST /api/v1/projects/{projectId}/tasks
Content-Type: application/json
```

```json
{
  "title": "Prepare release notes",
  "description": "Collect changes for the next release.",
  "priority": "HIGH",
  "dueDate": "2026-12-15",
  "assigneeEmails": [
    "developer@example.com",
    "reviewer@example.com"
  ]
}
```

Validation:

- `title`: required, non-blank, max 200 characters.
- `description`: optional, max 2000 characters.
- `priority`: optional; defaults to `MEDIUM`.
- `dueDate`: optional ISO date (`YYYY-MM-DD`).
- `assigneeEmails`: optional; max 50 entries.
- Each email must be non-blank, valid, and max 254 characters.

### Update task request

```http
PUT /api/v1/projects/{projectId}/tasks/{taskId}
Content-Type: application/json
```

```json
{
  "title": "Prepare final release notes",
  "description": "Include reviewed changes and known issues.",
  "priority": "URGENT",
  "status": "IN_PROGRESS",
  "dueDate": "2026-12-18"
}
```

`title`, `priority`, and `status` are required by request validation. Description and due date are nullable; null clears those fields through the entity update method.

### Change task status

```http
PATCH /api/v1/projects/{projectId}/tasks/{taskId}/status
Content-Type: application/json
```

```json
{
  "status": "IN_REVIEW"
}
```

### Assign a member

```http
POST /api/v1/projects/{projectId}/tasks/{taskId}/assignees
Content-Type: application/json
```

```json
{
  "email": "developer@example.com"
}
```

### Remove an assignment

```http
DELETE /api/v1/projects/{projectId}/tasks/{taskId}/assignees/{userId}
```

The path `userId` identifies the member being unassigned. It is not an assignment-row ID.

---

# Part B — Task comments

## 10. Comment domain model

The `TaskComment` entity maps to `task_comments`.

| Field | Java type | Meaning |
|---|---|---|
| `id` | `UUID` | Comment identifier |
| `task` | `Task` | Required task being discussed |
| `author` | `User` | Authenticated user who wrote the comment |
| `content` | `String` | Required comment text, max 2000 characters |
| `createdAt` | `Instant` | Original creation timestamp |
| `updatedAt` | `Instant` | Last edit timestamp |

Comments belong to tasks, not directly to projects. The task determines the project to which the comment belongs.

### Comment invariants

- A comment must reference a task.
- A comment must reference an author.
- Content cannot be null or blank.
- Content is trimmed before storage.
- Content cannot exceed 2000 characters.
- Editing a comment does not change its author or original creation timestamp.
- `updatedAt` is refreshed on update.

The client supplies only comment content. The backend resolves the author from `CurrentUserProvider`; clients must not supply `authorId`.

## 11. Comment authorization and behavior

| Operation | Required conditions |
|---|---|
| Read comments | Caller can access the project and the task belongs to that project |
| Add comment | Project access, project is active, task belongs to project |
| Edit comment | Project access, project is active, task/comment relationship is valid, caller is comment author |
| Delete comment | Project access, project is active, task/comment relationship is valid, caller is comment author |

There is no owner/admin override in `TaskCommentService`: only the comment author can edit or delete that comment.

Read operations do not call `ProjectModificationPolicy`, so comments can still be read in an archived project by a user who has project access. Adding, editing, and deleting comments require an active project.

### Comment request lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Controller as TaskCommentController
    participant Service as TaskCommentService
    participant Access as ProjectAccessService
    participant Policy as ProjectModificationPolicy
    participant DB as PostgreSQL

    User->>Controller: POST comment content
    Controller->>Service: addComment(projectId, taskId, request)
    Service->>Access: loadAccessibleProject(projectId, userId)
    Access-->>Service: Accessible project
    Service->>Policy: requireActive(project, "Comment")
    Policy-->>Service: Project is active
    Service->>DB: Load task scoped to project
    DB-->>Service: Task
    Service->>DB: Load authenticated author
    DB-->>Service: User
    Service->>DB: INSERT task_comments
    DB-->>Service: Saved comment
    Service-->>Controller: TaskCommentResponse
    Controller-->>User: 201 Created
```

### Editing and deleting

For update and delete, the service:

1. Loads the accessible project.
2. Requires an active project.
3. Confirms the task belongs to the specified project.
4. Loads the comment and confirms it belongs to the specified task.
5. Compares `comment.author.id` with the authenticated user ID.
6. Rejects a non-author with `403 Forbidden`.
7. Updates the content or deletes the comment.

A comment ID from another task cannot be used through the current task's URL; the service returns `404 Comment not found`.

## 12. Comment API endpoints

Base path:

`/api/v1/projects/{projectId}/tasks/{taskId}/comments`

| Method | Endpoint | Purpose | Success |
|---|---|---|---|
| `POST` | `/api/v1/projects/{projectId}/tasks/{taskId}/comments` | Add a comment | `201 Created` |
| `GET` | `/api/v1/projects/{projectId}/tasks/{taskId}/comments` | List task comments | `200 OK` |
| `PUT` | `/api/v1/projects/{projectId}/tasks/{taskId}/comments/{commentId}` | Edit a comment | `200 OK` |
| `DELETE` | `/api/v1/projects/{projectId}/tasks/{taskId}/comments/{commentId}` | Delete a comment | `204 No Content` |

### Create or update comment request

```http
POST /api/v1/projects/{projectId}/tasks/{taskId}/comments
Content-Type: application/json
```

```json
{
  "content": "I have completed the first review."
}
```

The same `CreateTaskCommentRequest` DTO is used for editing a comment with `PUT`.

Validation:

- `content` is required.
- `content` cannot be blank.
- `content` is limited to 2000 characters.

### Comment pagination and order

`GET /comments` accepts:

| Parameter | Default | Validation |
|---|---:|---|
| `page` | `0` | Must be zero or greater |
| `size` | `20` | Between 1 and 100 |

Comments are returned chronologically:

1. `createdAt ASC`
2. `id ASC`

The repository query uses a matching count query to construct the `Page` metadata.

The response is built from `TaskCommentView`, a lightweight projection containing the fields required by the API. This avoids loading full author and task entity graphs for each comment row.

---

# Part C — Persistence, integrations, and operational rules

## 13. Database schema and constraints

The Tasks schema is introduced and evolved by Flyway migrations.

### Migration V9 — `V9__create_tasks_and_comments.sql`

Creates:

- `tasks`
- `task_comments`

Important task constraints in V9:

- `tasks.project_id` references `projects(id)` with `ON DELETE CASCADE`.
- Task title must contain 1–200 non-whitespace characters.
- Status is restricted to `TODO`, `IN_PROGRESS`, `IN_REVIEW`, `DONE`.
- Priority is restricted to `LOW`, `MEDIUM`, `HIGH`, `URGENT`.
- The original V9 schema had a single optional `assignee_id` and a composite foreign key to project membership. This single-assignee design was replaced by V10.

Important comment constraints:

- `task_comments.task_id` references `tasks(id)` with `ON DELETE CASCADE`.
- `task_comments.author_id` references `users(id)` with `ON DELETE RESTRICT`.
- Comment content must contain 1–2000 non-whitespace characters.
- Indexes support task comment chronology and author lookup.

### Migration V10 — `V10__support_multiple_task_assignees.sql`

V10 changes the original single-assignee design into a many-to-many assignment model:

1. Adds unique constraint `uq_tasks_id_project` on `(id, project_id)`.
2. Creates `task_assignees`.
3. Uses `(task_id, user_id)` as the primary key.
4. Uses `(task_id, project_id)` as a composite foreign key to `tasks(id, project_id)`, with `ON DELETE CASCADE`.
5. Uses `(project_id, user_id)` as a composite foreign key to `project_memberships(project_id, user_id)`, with `ON DELETE NO ACTION`.
6. Migrates existing non-null `tasks.assignee_id` values into `task_assignees`.
7. Adds indexes for project/member assignment lookup.
8. Removes the old single-assignee column and related indexes/constraint.

### Final relationship guarantees

```mermaid
flowchart LR
    Task[Task row] -->|task_id + project_id| Assignment[TaskAssignee row]
    Membership[ProjectMembership row] -->|project_id + user_id| Assignment
    Assignment -->|primary key task_id + user_id| Unique[One assignment per user per task]
```

The composite foreign keys prevent a task in Project A from being assigned to a member of Project B, even if application-level validation were accidentally bypassed.

### Delete behavior

- Deleting a task cascades to its `task_assignees` rows.
- Deleting a task cascades to its `task_comments` rows.
- Removing a project member requires the member's task assignments to be deleted first because the assignment-to-membership foreign key uses `ON DELETE NO ACTION`.
- Deleting a comment does not delete its task or author.
- Comment author deletion is restricted while comments reference that user.

---

## 14. Project access and archived-project behavior

Task and comment operations use `ProjectAccessService` to ensure the caller can access the project.

Project modification checks are shared with the Projects module:

`ProjectModificationPolicy.requireActive(project, resource)`

### Task operations

| Operation | Project access required | Active project required | Additional role/ownership check |
|---|---:|---:|---|
| List tasks | Yes | No | None |
| Get one task | Yes | No | None |
| Create task | Yes | Yes | None |
| Update task details/status via PUT | Yes | Yes | None |
| Change task status via PATCH | Yes | Yes | None |
| Assign member | Yes | Yes | None |
| Unassign member | Yes | Yes | None |
| Delete task | Yes | Yes | Owner or ADMIN |

### Comment operations

| Operation | Project access required | Active project required | Additional check |
|---|---:|---:|---|
| List comments | Yes | No | None |
| Add comment | Yes | Yes | Authenticated user becomes author |
| Edit comment | Yes | Yes | Caller must be comment author |
| Delete comment | Yes | Yes | Caller must be comment author |

**Important:** Project access means owner or member according to `ProjectAccessService`. Do not assume all task write operations require ADMIN. The exact rules are listed above from the service implementation.

---

## 15. Notifications integration

`TaskService` publishes application events through `ApplicationEventPublisher`.

The Tasks module does not directly persist notification records.

### Event: task assigned

Published when:

- A task is created with one or more assignees.
- A member is added to an existing task.

Event type:

`NotificationType.TASK_ASSIGNED`

Recipient: the assigned member.

The event includes:

- Recipient user ID.
- Actor/current user ID.
- Notification type.
- Title: `You were assigned a task`.
- Message containing task title and project name.
- Navigation URL: `/projects/{projectId}/tasks`.
- Related entity type: `TASK`.
- Related entity ID: task ID.

No task-unassigned event is published in the reviewed `TaskService`.

```mermaid
sequenceDiagram
    autonumber
    actor Assigner
    participant TaskService
    participant DB as PostgreSQL
    participant Publisher as ApplicationEventPublisher
    participant Notifications as Notifications module

    Assigner->>TaskService: Create task with assignees / assign member
    TaskService->>DB: Save task and assignment
    DB-->>TaskService: Persisted
    TaskService->>Publisher: Publish TASK_ASSIGNED
    Publisher-->>Notifications: Handle notification event
    TaskService-->>Assigner: TaskResponse
```

---

## 16. Dashboard integration

The Dashboard module has its own repository queries over `tasks` and `task_assignees`. These queries are not part of `TaskService`, but they rely on the Tasks schema.

The reviewed dashboard repository:

- Counts tasks across projects accessible to the current user.
- Counts tasks by status.
- Counts overdue tasks when `due_date < today` and status is not `DONE`.
- Counts tasks assigned to the current user.
- Retrieves a limited list of open tasks assigned to the current user.

The assigned-task query joins `task_assignees` and checks that the task's project is accessible to the current user. It excludes `DONE` tasks and orders by:

1. Due date ascending, with null due dates last.
2. Creation timestamp descending.
3. Task ID ascending.

This demonstrates why the `task_assignees` table is the source of truth for assignments. Dashboard queries must not use the removed `tasks.assignee_id` column.

---

## 17. Response DTOs

### Task responses

| DTO | Use | Fields |
|---|---|---|
| `TaskResponse` | Full task view and mutation responses | Task ID, project ID, assignees, title, description, status, priority, due date, created/updated timestamps |
| `TaskSummaryResponse` | Paginated project task list | Task ID, project ID, title, description, status, priority, due date, created/updated timestamps |
| `TaskAssigneeResponse` | Assignee information nested in full task response | User ID and email |

`TaskSummaryResponse` intentionally does not include the assignee list. The full `TaskResponse` includes it.

### Comment response

`TaskCommentResponse` contains:

- Comment ID.
- Task ID.
- Author ID.
- Author email.
- Content.
- Created timestamp.
- Updated timestamp.

The client does not supply the author ID when creating or editing a comment.

---

## 18. Error behavior

The exact outer error JSON is handled by the shared API exception mechanism. The task services produce these important outcomes:

| Condition | HTTP status | Meaning |
|---|---:|---|
| Project missing or caller cannot access it | `404 Not Found` | Project is unavailable to caller |
| Task missing or belongs to another project | `404 Not Found` | Task is not in the requested project |
| Assignment already exists | `409 Conflict` | User is already assigned to task |
| Assignment does not exist when unassigning | `404 Not Found` | No matching task/user assignment |
| Supplied assignee email is duplicated | `400 Bad Request` | Duplicate normalized email |
| Assignee account does not exist | `400 Bad Request` | One or more supplied emails are unknown |
| Assignee is not a member of the project | `400 Bad Request` | Only project members can be assigned |
| Caller tries to delete task without owner/admin permission | `403 Forbidden` | Deletion is restricted |
| Caller edits/deletes another user's comment | `403 Forbidden` | Only the comment author can modify it |
| Comment is not attached to the requested task | `404 Not Found` | Comment is not found in that task |
| Project is archived for a write operation | `409 Conflict` | Project must be active |
| Invalid DTO or pagination values | `400 Bad Request` | Request validation failed |

---

## 19. Performance and query design

Several implementation choices are important to preserve.

### Stable pagination

The project task list is sorted by `createdAt DESC` and `id DESC`. Keep both sort fields to ensure stable page boundaries when timestamps match.

Comment pagination uses chronological ordering by `createdAt ASC` and `id ASC`, with a matching count query.

### Bulk assignment reads

`loadAssigneesByTaskIds(...)` loads assignees for one or more tasks in one repository call. The `TaskAssigneeView` projection selects only the task ID, user ID, and email needed by the API.

Avoid replacing this with one assignment query per task; that would create an N+1 query pattern for task lists.

### Bulk email and membership resolution

Assignee resolution loads users by a set of normalized emails and memberships by project ID plus user IDs. Avoid reverting to one database query per supplied email.

### Database indexes

V9 indexes task project/status and project/priority. V10 adds indexes on `task_assignees(project_id, user_id)` and `(project_id, user_id, task_id)`. V9 also indexes comments by `(task_id, created_at, id)` and by author.

---

## 20. Future developer checklist

### Task changes

- [ ] Does the operation load the project through `ProjectAccessService`?
- [ ] Does a write operation call `ProjectModificationPolicy.requireActive(...)`?
- [ ] Is the task always loaded using both task ID and project ID?
- [ ] Is the correct authorization rule applied? In particular, task deletion is owner/admin-only.
- [ ] Are title, description, priority, status, and due-date semantics preserved?
- [ ] Does a new task start as `TODO`?
- [ ] Does omitted priority default to `MEDIUM`?
- [ ] Are pagination and deterministic sorting preserved?
- [ ] Are full and summary response DTOs kept appropriately separate?

### Assignment changes

- [ ] Are emails normalized before lookup?
- [ ] Are duplicate emails rejected?
- [ ] Must every assignee account already exist?
- [ ] Must every assignee be a member of the same project?
- [ ] Is duplicate task/user assignment prevented?
- [ ] Is the composite `(task_id, user_id)` primary key preserved?
- [ ] Are both project-scoped composite foreign keys preserved?
- [ ] Are task-assignment notifications published where appropriate?
- [ ] Does member removal delete assignments before membership deletion?
- [ ] Are assignment response rows loaded in bulk?

### Comment changes

- [ ] Does a comment always belong to a task?
- [ ] Is the author resolved from the authenticated account?
- [ ] Is content trimmed, non-blank, and limited to 2000 characters?
- [ ] Is the comment verified to belong to the task in the URL?
- [ ] Can only the comment author edit or delete it?
- [ ] Are reads still available for archived projects to users with access?
- [ ] Are writes blocked for archived projects?
- [ ] Is chronological ordering and the matching count query preserved?

### Database changes

- [ ] Add a new Flyway migration; do not edit migrations already applied to environments.
- [ ] Preserve composite keys and foreign keys that enforce same-project assignment.
- [ ] Consider existing task and assignment rows during schema changes.
- [ ] Update JPA mappings, database constraints, and repository queries together.
- [ ] Check Dashboard queries when changing `tasks` or `task_assignees`.

---

## 21. Source file map

Primary source files reviewed:

```text
src/main/java/com/workzeno/workzeno/tasks/
├── controller/
│   └── TaskController.java
├── domain/
│   ├── Task.java
│   ├── TaskAssignee.java
│   ├── TaskAssigneeId.java
│   ├── TaskPriority.java
│   └── TaskStatus.java
├── dto/
│   ├── AssignTaskRequest.java
│   ├── CreateTaskRequest.java
│   ├── TaskAssigneeResponse.java
│   ├── TaskResponse.java
│   ├── TaskSummaryResponse.java
│   ├── UpdateTaskRequest.java
│   └── UpdateTaskStatusRequest.java
├── mapper/
│   └── TaskMapper.java
├── repository/
│   ├── TaskAssigneeRepository.java
│   ├── TaskAssigneeView.java
│   └── TaskRepository.java
├── service/
│   └── TaskService.java
└── comment/
    ├── controller/
    │   └── TaskCommentController.java
    ├── domain/
    │   └── TaskComment.java
    ├── dto/
    │   ├── CreateTaskCommentRequest.java
    │   └── TaskCommentResponse.java
    ├── mapper/
    │   └── TaskCommentMapper.java
    ├── repository/
    │   ├── TaskCommentRepository.java
    │   └── TaskCommentView.java
    └── service/
        └── TaskCommentService.java
```

Related integration points:

```text
projects/service/
├── ProjectAccessService.java
└── ProjectModificationPolicy.java

collaboration/membership/
├── api/ProjectAuthorization.java
├── domain/ProjectMembership.java
└── repository/ProjectMembershipRepository.java

identity/
├── security/service/CurrentUserProvider.java
└── user/
    ├── domain/EmailAddress.java
    ├── domain/User.java
    └── repository/UserRepository.java

notification/
├── domain/NotificationType.java
└── event/NotificationEvent.java

dashboard/repository/
└── DashboardRepository.java
```

## 22. Scope and verification note

This document covers the backend Tasks module, including task comments and the assignment integration used by the Dashboard module. It does not document the React frontend.

The supplied source archives contained the task and comment production classes and the Flyway migrations V9 and V10. No task-specific test classes were present in the inspected test paths. Therefore, this document describes the implementation found in source; it does not claim a particular automated test-coverage level.

For project ownership and project access, see the Projects module documentation. For membership lifecycle and role definitions, see the Collaboration module documentation. For notification persistence and display, see the Notifications module documentation.
