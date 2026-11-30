# Collaboration Module

> **Module:** Collaboration  
> **Base package:** `com.workzeno.workzeno.collaboration`  
> **Scope:** Project membership management, project-role authorization, and invitation lifecycle management.  

---

## 1. Overview

The Collaboration module controls **who belongs to a project, what project role each member has, and how a user is invited to join a project**.

It is divided into two submodules with separate responsibilities:

| Submodule | Main responsibility |
|---|---|
| `membership` | Create, read, update, and remove project memberships; expose project authorization checks |
| `invitation` | Create, list, accept, decline, revoke, expire, and audit project invitations |

The separation is intentional. Membership Management owns membership records and membership-specific rules. Invitation Management owns invitation records and invitation state transitions. Invitation Management calls Membership Management through a public interface when an invitation is accepted; it does not access the membership repository directly.

### What Collaboration does not own

- Project creation, project details, or project archive/restore — owned by the Projects module.
- User registration, authentication, or account identity — owned by Identity.
- Task creation and task assignment — owned by Tasks.
- Notification persistence and delivery — owned by Notifications. Collaboration publishes notification events when relevant invitation actions occur.

## 2. Package structure

```text
collaboration/
├── membership/
│   ├── api/
│   │   ├── MembershipManagement.java
│   │   └── ProjectAuthorization.java
│   ├── controller/
│   │   └── ProjectMembershipController.java
│   ├── domain/
│   │   ├── ProjectMembership.java
│   │   └── ProjectMembershipRole.java
│   ├── dto/
│   │   ├── AddProjectMemberRequest.java
│   │   ├── UpdateProjectMemberRoleRequest.java
│   │   ├── ProjectMemberResponse.java
│   │   ├── ProjectOwnerResponse.java
│   │   ├── ProjectTeamResponse.java
│   │   └── MyProjectMembershipResponse.java
│   ├── mapper/
│   │   └── ProjectMembershipMapper.java
│   ├── repository/
│   │   └── ProjectMembershipRepository.java
│   └── service/
│       ├── ProjectMembershipService.java
│       └── ProjectAuthorizationService.java
│
└── invitation/
    ├── controller/
    │   └── ProjectInvitationController.java
    ├── domain/
    │   ├── ProjectInvitation.java
    │   └── ProjectInvitationStatus.java
    ├── dto/
    │   ├── CreateInvitationRequest.java
    │   ├── CreateInvitationResponse.java
    │   ├── AcceptInvitationResponse.java
    │   ├── MyInvitationResponse.java
    │   ├── ProjectInvitationSummaryResponse.java
    │   └── ProjectInvitationResponse.java
    ├── exception/
    │   └── InvitationExpiredException.java
    ├── mapper/
    │   └── ProjectInvitationMapper.java
    ├── repository/
    │   └── ProjectInvitationRepository.java
    └── service/
        └── ProjectInvitationService.java
```

## 3. High-level architecture

The controllers expose HTTP endpoints. Services contain use cases and transaction boundaries. Repositories persist the two collaboration aggregates. DTOs define the API contract, and mappers convert entities into responses.

```mermaid
flowchart TD
    Client[Frontend / API Client] --> Security[Spring Security]
    Security --> MemberController[ProjectMembershipController]
    Security --> InviteController[ProjectInvitationController]

    MemberController --> MemberService[ProjectMembershipService]
    InviteController --> InviteService[ProjectInvitationService]

    MemberService --> MemberRepo[ProjectMembershipRepository]
    InviteService --> InviteRepo[ProjectInvitationRepository]

    MemberService --> ProjectAccess[ProjectAccessService]
    InviteService --> ProjectAccess
    MemberService --> ProjectPolicy[ProjectModificationPolicy]
    InviteService --> ProjectPolicy

    InviteService --> MembershipAPI[MembershipManagement]
    InviteService --> AuthorizationAPI[ProjectAuthorization]
    MemberService -. implements .-> MembershipAPI
    AuthService[ProjectAuthorizationService] -. implements .-> AuthorizationAPI
    MemberService --> AuthorizationAPI

    MemberRepo --> DB[(PostgreSQL)]
    InviteRepo --> DB
    ProjectAccess --> ProjectRepo[ProjectRepository]
    ProjectRepo --> DB

    InviteService --> Events[ApplicationEventPublisher]
    Events --> Notification[Notification module]
```

### Request processing pattern

1. Spring Security authenticates the request.
2. The controller validates path variables, query parameters, and request DTOs.
3. The service obtains the caller's ID from `CurrentUserProvider`; the caller's identity is not trusted from a client-supplied user ID for invitation actions.
4. The service loads the project through `ProjectAccessService` when the operation is project-scoped.
5. The service applies role authorization and project-state rules.
6. The repository reads or writes the membership or invitation.
7. A mapper builds the response DTO when the endpoint returns data.
8. The controller wraps the result using the shared `ApiResponseFactory`.

---

# Part A — Membership Management

## 4. Membership concepts and data model

A membership represents a user's participation in a project and stores the user's project role.

The entity is `ProjectMembership`, mapped to the `project_memberships` table.

| Field | Java type | Meaning |
|---|---|---|
| `id` | `UUID` | Membership record identifier |
| `project` | `Project` | Project to which the user belongs |
| `user` | `User` | Member account |
| `role` | `ProjectMembershipRole` | `ADMIN` or `MEMBER` |
| `joinedAt` | `Instant` | Time the membership row was created |

`joinedAt` is populated in `@PrePersist`. The entity exposes `changeRole(...)` as its role mutation method.

### Membership roles

```java
public enum ProjectMembershipRole {
    ADMIN,
    MEMBER
}
```

The project owner is **not** a membership row. Ownership is stored on the Project entity. As a result, the project team API returns the owner separately from the paginated membership list.

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : owns
    PROJECTS ||--o{ PROJECT_MEMBERSHIPS : contains
    USERS ||--o{ PROJECT_MEMBERSHIPS : joins

    PROJECTS {
        uuid id PK
        uuid owner_id FK
    }

    PROJECT_MEMBERSHIPS {
        uuid id PK
        uuid project_id FK
        uuid user_id FK
        varchar role
        timestamptz joined_at
    }

    USERS {
        uuid id PK
        varchar email
    }
```

### Database integrity

The membership table enforces:

- `project_id` is required and references `projects(id)`.
- `user_id` is required and references `users(id)`.
- `(project_id, user_id)` is unique. A user cannot have duplicate membership rows for the same project.
- `role` is restricted to `ADMIN` or `MEMBER`.
- The migration creates an index on `user_id`; the unique `(project_id, user_id)` constraint also supports project-member lookups.

The database unique constraint is named `uq_project_memberships_project_user`. The service also checks for an existing membership before insertion and translates a duplicate-constraint violation into a `409 Conflict` API error. The database constraint remains the final protection against concurrent duplicate inserts.

## 5. Membership authorization rules

Authorization is centralized in `ProjectAuthorizationService`, which implements the public `ProjectAuthorization` interface.

| Action | Project owner | Project ADMIN | Project MEMBER |
|---|---:|---:|---:|
| View project team / members | Yes | Yes | Yes |
| View own membership role | Yes, if represented by owner context | Yes | Yes |
| Add a `MEMBER` | Yes | Yes | No |
| Add an `ADMIN` | Yes | No | No |
| Change a member's role | Yes | No | No |
| Remove a regular `MEMBER` | Yes | Yes | No |
| Remove an `ADMIN` | Yes | No | No |

Additional rules:

- The owner cannot be added, changed, or removed as a membership row.
- Only the owner can promote a user to `ADMIN`, because adding an ADMIN requires owner authorization.
- Only the owner can change an existing member's role.
- An ADMIN may remove a regular MEMBER, but only the owner may remove an ADMIN.
- Membership changes require the project to be active.
- Read operations require project access, but do not require the caller to be an owner or admin.

### Authorization API

`ProjectAuthorization` exposes two operations:

- `requireOwner(project, userId)`
- `requireOwnerOrAdmin(project, userId)`

`ProjectAuthorizationService` implements these checks by first comparing the caller to `project.owner.id`, then looking up the caller's membership role when needed.

Other modules should depend on this interface instead of querying `ProjectMembershipRepository` directly for authorization.

## 6. Membership use cases

### 6.1 Add a member directly

`ProjectMembershipService.addMember(...)`:

1. Gets the authenticated user ID.
2. Loads the project through `ProjectAccessService`.
3. Requires the project to be active using `ProjectModificationPolicy`.
4. Validates the requested role.
5. Requires owner authorization for `ADMIN`, or owner/admin authorization for `MEMBER`.
6. Rejects attempts to add the project owner as a member.
7. Checks whether the target user is already a member.
8. Loads the target user account.
9. Saves and flushes the membership.
10. Converts a duplicate-membership database constraint failure to a `409 Conflict`.

Request body:

```json
{
  "userId": "USER_UUID",
  "role": "MEMBER"
}
```

### 6.2 Change a member's role

Only the project owner can change a member's role.

The service:

- Requires an active project.
- Requires owner authorization.
- Rejects the owner as a target.
- Loads the membership using a pessimistic write lock.
- Validates the new role and changes it.

The lock is acquired by `findByProjectIdAndUserIdForUpdate(...)`, reducing the risk of concurrent updates to the same membership.

### 6.3 Remove a member

The service:

- Requires an active project.
- Requires owner/admin authorization.
- Rejects the owner as a target.
- Loads the membership with a pessimistic write lock.
- Prevents an ADMIN from removing another ADMIN; only the owner can do that.
- Deletes all task assignments for that project/user pair before deleting the membership.

The assignment cleanup is important because task assignments reference membership. The database relationship does not permit deleting a membership while tasks still refer to it.

### 6.4 Read members and team information

- `getProjectMembers(...)` returns only membership rows.
- `getProjectTeam(...)` returns the owner separately and a page of actual members.
- `getMyProjectMembership(...)` returns the current user's role for the requested project.
- `searchProjectMembers(...)` returns project members whose email starts with the supplied search text. It is intended for task-assignment suggestions and does not return the owner or unrelated users.

### 6.5 Membership created from an accepted invitation

`MembershipManagement.addMemberFromInvitation(...)` is the membership module's public integration operation.

It:

- Requires a non-null Project and User.
- Requires the project to be active.
- Requires a role.
- Rejects the project owner as the target.
- Rejects an existing membership.
- Saves and flushes the new membership.
- Translates the unique membership constraint violation to a membership conflict.

The invitation module calls this method instead of constructing or saving `ProjectMembership` itself.

## 7. Membership API endpoints

Base path:

`/api/v1/projects/{projectId}`

All endpoints require authentication and return the shared `ApiResponse` envelope.

| Method | Endpoint | Purpose | Success |
|---|---|---|---|
| `POST` | `/members` | Add a member | `201 Created` |
| `PATCH` | `/members/{userId}` | Change a member's role | `200 OK` |
| `DELETE` | `/members/{userId}` | Remove a member | `200 OK` |
| `GET` | `/members` | Get paginated membership rows | `200 OK` |
| `GET` | `/team` | Get owner plus paginated members | `200 OK` |
| `GET` | `/my-membership` | Get current user's membership role | `200 OK` |
| `GET` | `/members/search?q={query}&limit={limit}` | Search members by email prefix | `200 OK` |

### Pagination

`GET /members` and `GET /team` accept:

| Parameter | Default | Validation |
|---|---:|---|
| `page` | `0` | Must be `0` or greater |
| `size` | `20` | Must be between `1` and `100` |

Member rows are ordered by `joinedAt` descending.

### Search parameters

`GET /members/search` accepts:

| Parameter | Validation |
|---|---|
| `q` | Required; 2–254 characters |
| `limit` | Default `10`; between 1 and 20 |

The repository searches `LOWER(user.email)` using a prefix match (`query%`) and orders results by email ascending.

### Example: add a member

```http
POST /api/v1/projects/{projectId}/members
Content-Type: application/json
```

```json
{
  "userId": "USER_UUID",
  "role": "MEMBER"
}
```

### Example: promote/demote a member

```http
PATCH /api/v1/projects/{projectId}/members/{userId}
Content-Type: application/json
```

```json
{
  "role": "ADMIN"
}
```

Only the project owner can perform this operation.

---

# Part B — Invitation Management

## 8. Invitation concepts and data model

An invitation represents a request for an existing Workzeno account to join a project with a specified role.

The entity is `ProjectInvitation`, mapped to `project_invitations`.

| Field | Java type | Meaning |
|---|---|---|
| `id` | `UUID` | Invitation identifier |
| `project` | `Project` | Project being offered |
| `inviteeEmail` | `String` | Normalized email of the intended recipient |
| `role` | `ProjectMembershipRole` | Role granted if accepted |
| `invitedBy` | `User` | Account that created the invitation |
| `acceptedBy` | `User`, nullable | Account that accepted it |
| `status` | `ProjectInvitationStatus` | Current lifecycle state |
| `expiresAt` | `Instant` | Time after which it can no longer be accepted |
| `createdAt` | `Instant` | Creation time |
| `acceptedAt` | `Instant`, nullable | Acceptance timestamp |
| `declinedAt` | `Instant`, nullable | Decline timestamp |
| `revokedAt` | `Instant`, nullable | Revocation timestamp |
| `revokedBy` | `User`, nullable | Account that revoked it |

The entity normalizes the invitee email when it is created. It exposes domain methods (`accept`, `decline`, `revoke`, and `expire`) to enforce valid state transitions instead of allowing arbitrary status changes.

### Important: invitations are account-based, not token-based

The current implementation does **not** use invitation tokens or token hashes.

The invitation is associated with a normalized email address. To accept or decline it, the authenticated user's email must match the invitation's `inviteeEmail`. This is why the API uses the invitation ID together with the authenticated account rather than a secret invitation token.

The historical migration sequence initially introduced `token_hash`, but migration `V8__remove_invitation_token_hash.sql` removes that column and its constraints. The final schema and current code are token-free.

## 9. Invitation lifecycle

The status enum contains:

- `PENDING`
- `ACCEPTED`
- `DECLINED`
- `REVOKED`
- `EXPIRED`

```mermaid
stateDiagram-v2
    [*] --> PENDING: Create invitation
    PENDING --> ACCEPTED: Intended recipient accepts
    PENDING --> DECLINED: Intended recipient declines
    PENDING --> REVOKED: Authorized owner/admin revokes
    PENDING --> EXPIRED: Expiration time reached

    ACCEPTED --> [*]
    DECLINED --> [*]
    REVOKED --> [*]
    EXPIRED --> [*]
```

These are terminal outcomes in the current domain model. The entity's transition methods require the current state to be `PENDING`; an already accepted, declined, revoked, or expired invitation cannot be transitioned again.

### Expiration semantics

The application checks expiration when invitation-related operations process records. It does not rely on a database background job in the reviewed implementation.

An invitation is expired when `now` is equal to or later than `expiresAt`.

Expiration is processed in several places:

- Before creating a new invitation for the same project and email, an expired pending invitation is changed to `EXPIRED`.
- Before returning the current user's pending invitations, expired pending invitations for that recipient are expired.
- Before returning a project's invitation history, expired pending invitations for that project are expired.
- Before accept, decline, or revoke, the individual invitation is checked and expired if necessary.

Bulk expiration uses batches of at most 100 IDs, ordered by expiration time and ID. This avoids loading an unbounded number of expired invitation entities in one operation.

For accept/decline/revoke, the service uses `@Transactional(noRollbackFor = InvitationExpiredException.class)`. This is important: the service first persists the `EXPIRED` state and then throws the domain exception without rolling that state change back.

## 10. Invitation creation rules

`ProjectInvitationService.createInvitation(...)` follows this sequence:

1. Resolve the authenticated inviter ID.
2. Load the project through `ProjectAccessService`.
3. Require the project to be active.
4. Validate the requested invitation role.
5. Apply role-based authorization:
   - Creating an `ADMIN` invitation requires the project owner.
   - Creating a `MEMBER` invitation requires the owner or an ADMIN.
6. Normalize the invitee email using `EmailAddress.normalize(...)`.
7. Find an existing Workzeno user with that email. The current implementation invites existing accounts.
8. Reject inviting the project owner.
9. Reject inviting a user who is already a member.
10. Expire any old pending invitation for the same project/email.
11. Reject a remaining pending invitation for that project/email.
12. Calculate `expiresAt` from `createdAt + app.collaboration.invitation.ttl`.
13. Create and save the pending invitation.
14. Publish a `PROJECT_INVITATION` notification event to the invitee.
15. Return the invitation ID, invitee email, role, and expiry timestamp.

### Duplicate prevention

The service performs an application-level check and the database enforces a partial unique index:

```sql
CREATE UNIQUE INDEX uq_project_invitations_pending_project_email
ON project_invitations (project_id, invitee_email)
WHERE status = 'PENDING';
```

This allows a project/email pair to have historical invitations in terminal states while preventing more than one pending invitation for the same pair.

If a concurrent request violates this index, the service maps that specific constraint violation to a `409 Conflict` invitation error.

## 11. Accepting an invitation: end-to-end transaction

Acceptance is the most important cross-submodule workflow.

The invitation service owns the invitation transition. Membership Management owns the creation and persistence of the membership. Both operations execute within the invitation service's transaction.

```mermaid
sequenceDiagram
    autonumber
    actor Recipient
    participant API as ProjectInvitationController
    participant IS as ProjectInvitationService
    participant DB as PostgreSQL
    participant MS as MembershipManagement
    participant NS as Notification module

    Recipient->>API: POST /invitations/{id}/accept
    API->>IS: acceptInvitation(id)
    IS->>DB: Load invitation FOR UPDATE
    DB-->>IS: Locked invitation
    IS->>IS: Check PENDING status
    IS->>IS: Verify authenticated email matches inviteeEmail
    IS->>IS: Check expiration and project ACTIVE
    IS->>MS: addMemberFromInvitation(project, user, role)
    MS->>DB: Insert project_memberships row
    DB-->>MS: Membership persisted
    MS-->>IS: Success
    IS->>IS: Mark invitation ACCEPTED
    IS->>DB: Persist invitation state
    IS->>NS: Publish INVITATION_ACCEPTED event
    IS-->>API: AcceptInvitationResponse
    API-->>Recipient: 200 OK
```

### Why the transaction boundary matters

`acceptInvitation(...)` is transactional. Membership creation and invitation acceptance are performed in the same transaction context.

If membership creation fails, the invitation should not be committed as accepted. If the invitation update fails, the membership insert should not be committed independently. This preserves the invariant that a successfully accepted invitation corresponds to a project membership.

The repository method `findByIdForUpdate(...)` uses a pessimistic write lock. This serializes concurrent state-changing operations on the same invitation, reducing the chance that two requests accept/decline/revoke the same pending invitation at the same time.

### Acceptance validations

Acceptance is allowed only when:

- The invitation exists.
- Its status is `PENDING`.
- The authenticated account's normalized email equals `inviteeEmail`.
- The invitation has not expired.
- The project is active.
- The recipient is not already a member.
- The invitation has a valid role.

On success:

- Membership Management creates the membership with the invited role.
- The invitation records `acceptedBy`, `acceptedAt`, and `ACCEPTED`.
- An `INVITATION_ACCEPTED` notification event is published to the inviter.

## 12. Declining and revoking invitations

### Decline

Only the intended recipient can decline an invitation.

The service:

1. Resolves the authenticated user.
2. Loads the invitation using a pessimistic write lock.
3. Requires `PENDING`.
4. Verifies the authenticated user's normalized email matches the invitee email.
5. Checks whether the invitation has expired.
6. Calls the entity's `decline(...)` method.
7. Saves the invitation with `DECLINED` and `declinedAt`.

Declining does not create a membership.

### Revoke

Revocation is a project-side action. The service:

1. Loads the project through `ProjectAccessService`.
2. Requires the project to be active.
3. Loads and locks the invitation.
4. Verifies that the invitation belongs to the path's project ID.
5. Applies authorization based on the invitation's role:
   - An `ADMIN` invitation can only be revoked by the project owner.
   - A `MEMBER` invitation can be revoked by the owner or an ADMIN.
6. Requires the invitation to be `PENDING`.
7. Checks expiration.
8. Records the revoking user and timestamp.
9. Changes status to `REVOKED`.

The `revokedBy` and `revokedAt` fields provide an audit trail.

## 13. Invitation queries and response models

The module intentionally has different response DTOs for different audiences and use cases.

| DTO | Used by | Information |
|---|---|---|
| `CreateInvitationResponse` | Invitation creator | Invitation ID, invitee email, role, expiry |
| `MyInvitationResponse` | Intended recipient | Invitation ID, project ID/name, inviter email, role, created/expiry timestamps |
| `AcceptInvitationResponse` | Recipient after acceptance | Invitation ID, project ID/name, granted role, accepted timestamp |
| `ProjectInvitationSummaryResponse` | Project owner/admin invitation list | Invitation ID, invitee email, role, status, inviter email, created/expiry timestamps |
| `ProjectInvitationResponse` | Project owner/admin invitation details | Summary plus accepted/declined/revoked timestamps and revoker email |

The summary/detail split avoids returning the full audit payload for every row in a paginated invitation list.

### Current user's pending invitations

`getMyPendingInvitations(...)`:

- Resolves the current user's account.
- Expires old pending invitations for that account's email.
- Queries only `PENDING` invitations whose `expiresAt` is after the current time.
- Orders by `createdAt` descending.
- Maps to `MyInvitationResponse`.

### Project invitation history

`getProjectInvitations(...)`:

- Loads an accessible project.
- Requires owner/admin authorization.
- Expires old pending invitations for the project.
- Returns all invitation statuses, not only pending ones.
- Orders by `createdAt` descending.
- Maps each row to `ProjectInvitationSummaryResponse`.

`getProjectInvitation(...)` returns one invitation's detailed audit response. It also verifies that the invitation ID belongs to the supplied project ID.

---

## 14. Invitation API endpoints

The invitation controller uses base mapping `/api/v1`.

| Method | Endpoint | Purpose | Success |
|---|---|---|---|
| `POST` | `/projects/{projectId}/invitations` | Create an invitation | `201 Created` |
| `GET` | `/invitations/me` | Get current user's pending invitations | `200 OK` |
| `POST` | `/invitations/{invitationId}/accept` | Accept an invitation | `200 OK` |
| `POST` | `/invitations/{invitationId}/decline` | Decline an invitation | `200 OK` |
| `POST` | `/projects/{projectId}/invitations/{invitationId}/revoke` | Revoke a pending invitation | `200 OK` |
| `GET` | `/projects/{projectId}/invitations` | List project invitation history | `200 OK` |
| `GET` | `/projects/{projectId}/invitations/{invitationId}` | Get invitation audit details | `200 OK` |

### Pagination

`GET /invitations/me` and `GET /projects/{projectId}/invitations` accept:

| Parameter | Default | Validation |
|---|---:|---|
| `page` | `0` | Must be `0` or greater |
| `size` | `20` | Must be between `1` and `100` |

### Create invitation request

```http
POST /api/v1/projects/{projectId}/invitations
Content-Type: application/json
```

```json
{
  "inviteeEmail": "teammate@example.com",
  "role": "MEMBER"
}
```

Validation:

- `inviteeEmail` is required, must be a valid email, and cannot exceed 254 characters.
- `role` is required and must be a supported `ProjectMembershipRole`.
- The email must belong to an existing Workzeno account in the current implementation.

### Accept invitation

```http
POST /api/v1/invitations/{invitationId}/accept
```

No invitation token or user ID is supplied in the body. The service uses the authenticated account and verifies its email against the invitation.

### Decline invitation

```http
POST /api/v1/invitations/{invitationId}/decline
```

Only the intended recipient can perform this action.

### Revoke invitation

```http
POST /api/v1/projects/{projectId}/invitations/{invitationId}/revoke
```

The invitation must belong to the specified project and still be pending.

---

# Part C — Cross-module contracts and implementation details

## 15. Public interfaces and dependency direction

The Collaboration module exposes two small interfaces for other modules.

### `MembershipManagement`

Exposes:

- `isMember(projectId, userId)`
- `addMemberFromInvitation(project, user, role)`

Invitation Management uses these operations instead of depending directly on `ProjectMembershipRepository`.

### `ProjectAuthorization`

Exposes:

- `requireOwner(project, userId)`
- `requireOwnerOrAdmin(project, userId)`

Projects and Invitation Management can ask for an authorization decision without knowing how membership roles are stored.

```mermaid
flowchart LR
    Projects[Projects module] -->|ProjectAuthorization| AuthAPI
    Invitations[Invitation Management] -->|ProjectAuthorization| AuthAPI
    Invitations -->|MembershipManagement| MembershipAPI

    AuthAPI[ProjectAuthorization interface]
    MembershipAPI[MembershipManagement interface]

    AuthImpl[ProjectAuthorizationService] -. implements .-> AuthAPI
    MembershipImpl[ProjectMembershipService] -. implements .-> MembershipAPI
    AuthImpl --> MembershipRepo[ProjectMembershipRepository]
    MembershipImpl --> MembershipRepo
```

### Dependency rule to preserve

- Invitation Management may depend on the Membership Management public APIs.
- Invitation Management should not depend directly on `ProjectMembershipRepository`.
- Other modules should use `ProjectAuthorization` for owner/admin checks rather than reimplementing role queries.
- Membership Management remains the only owner of membership persistence and membership-specific invariants.

## 16. Project state integration

Both membership and invitation write operations use `ProjectModificationPolicy.requireActive(project, resource)`.

This means archived projects cannot be modified through these operations, including:

- Adding, changing, or removing members.
- Creating invitations.
- Accepting invitations.
- Revoking invitations.

Read operations such as viewing the team or invitation history are not blocked by this modification policy, provided the caller has the required project access and authorization.

## 17. Notifications integration

Invitation Management publishes application events rather than writing notification records directly.

| Action | Event type | Recipient |
|---|---|---|
| Invitation created | `PROJECT_INVITATION` | Invitee |
| Invitation accepted | `INVITATION_ACCEPTED` | Inviter |

The event includes relevant user IDs, a title, message, navigation target, related entity type, and invitation ID. The Notification module owns handling and persistence of these events.

Declining and revoking do not publish notification events in the reviewed service implementation.

## 18. Concurrency and consistency protections

The implementation uses several layers of protection:

| Risk | Protection |
|---|---|
| Duplicate membership rows | Service existence check plus unique `(project_id, user_id)` constraint |
| Duplicate pending invitations | Service existence check plus partial unique index for pending project/email |
| Concurrent membership role/removal changes | Pessimistic lock when loading a membership for update |
| Concurrent accept/decline/revoke | Pessimistic lock when loading an invitation for update |
| Accept without membership | Same transaction for membership creation and invitation acceptance |
| Invitee email mismatch | Compare authenticated user's normalized email with invitation email |
| Expired invitation treated as pending | Expire during relevant reads and state-changing operations |
| Unbounded expiration work | Process expired invitation IDs in batches of 100 |
| Task assignment referencing removed member | Delete the member's project task assignments before deleting membership |

## 19. Database migrations

The collaboration schema is built incrementally through Flyway migrations.

Relevant migrations in the reviewed backend:

| Migration | Collaboration-related change |
|---|---|
| `V4__create_projects_memberships_and_invitations.sql` | Creates `project_memberships` and initial `project_invitations` schema |
| `V5__add_unique_pending_project_invitation_index.sql` | Adds unique partial index for one pending invitation per project/email |
| `V6__add_declined_invitation_status.sql` | Adds `DECLINED` to the invitation status constraint |
| `V7__add_invitation_audit_fields.sql` | Adds `declined_at`, `revoked_at`, and `revoked_by_user_id` |
| `V8__remove_invitation_token_hash.sql` | Removes the legacy token hash column and its constraints |

### Final invitation schema notes

The initial V4 migration included a token hash. The current application no longer uses it, and V8 removes it. The final invitation entity includes:

- Project and invitee email.
- Requested role.
- Inviter and optional accepter.
- Status and expiry.
- Created, accepted, declined, and revoked timestamps.
- Optional revoking user.

The final status constraint allows `PENDING`, `ACCEPTED`, `DECLINED`, `REVOKED`, and `EXPIRED`.

The partial unique index applies only to rows whose status is `PENDING`, so old terminal invitations remain available for history.

## 20. Error behavior

The service uses the shared `ApiException` model. The API exception handler and `ApiResponse` envelope provide the common HTTP error structure.

Common collaboration outcomes include:

| Condition | HTTP status | Meaning |
|---|---:|---|
| Project is inaccessible or missing | `404 Not Found` | Project access is not available to the caller |
| User lacks owner/admin permission | `403 Forbidden` | Caller is not authorized for the operation |
| Invitation does not exist | `404 Not Found` | Invitation ID is unknown |
| Invitation ID does not belong to the project in the URL | `404 Not Found` | Avoids treating another project's invitation as belonging here |
| Recipient email does not match | `403 Forbidden` | Only the intended account can accept/decline |
| Invitation is no longer pending | `409 Conflict` | Terminal invitation state cannot be changed |
| Invitation has expired | Expired-invitation API exception | Invitation is persisted as `EXPIRED` |
| User is already a member | `409 Conflict` | Duplicate membership is not allowed |
| Pending invitation already exists | `409 Conflict` | Duplicate pending project/email invitation is not allowed |
| Project is archived for a write operation | `409 Conflict` | Project must be active |
| Invalid request DTO or pagination/search values | `400 Bad Request` | Request validation failed |

## 21. Future developer checklist

Before changing Collaboration, review the following.

### Membership changes

- [ ] Does the operation load the project through `ProjectAccessService`?
- [ ] Does it require the project to be active if it changes project data?
- [ ] Is the correct role rule applied?
- [ ] Is the project owner kept separate from membership rows?
- [ ] Does it prevent duplicate membership?
- [ ] If deleting a member, are task assignments handled first?
- [ ] Are concurrency-sensitive membership changes using the locked repository lookup?
- [ ] Are DTOs and endpoint validation updated?

### Invitation changes

- [ ] Does the operation resolve the caller from `CurrentUserProvider`?
- [ ] Is the invitee email normalized consistently?
- [ ] Is the recipient identity checked for accept/decline?
- [ ] Are owner/admin invitation-role rules enforced?
- [ ] Are archived projects blocked for writes?
- [ ] Is the invitation status transition performed through the entity methods?
- [ ] Are expiry checks and persistence behavior correct?
- [ ] Are invitation state-changing operations protected by the pessimistic lock?
- [ ] Does accepting an invitation create membership through `MembershipManagement`?
- [ ] Are membership creation and invitation acceptance in the same transaction?
- [ ] Is the pending invitation unique constraint still handled?
- [ ] Are notification events appropriate for the action?
- [ ] Are summary and detail response DTOs kept separate where useful?

### Database changes

- [ ] Add a Flyway migration rather than editing an already-applied migration.
- [ ] Preserve foreign keys and uniqueness constraints.
- [ ] Update entity mappings and database checks together.
- [ ] Consider existing historical rows when adding a new non-null field or status.
- [ ] Keep migration history aligned with the current entity model.

## 22. Source file map

Primary files reviewed:

```text
src/main/java/com/workzeno/workzeno/collaboration/
├── membership/
│   ├── api/
│   │   ├── MembershipManagement.java
│   │   └── ProjectAuthorization.java
│   ├── controller/
│   │   └── ProjectMembershipController.java
│   ├── domain/
│   │   ├── ProjectMembership.java
│   │   └── ProjectMembershipRole.java
│   ├── dto/
│   │   ├── AddProjectMemberRequest.java
│   │   ├── MyProjectMembershipResponse.java
│   │   ├── ProjectMemberResponse.java
│   │   ├── ProjectOwnerResponse.java
│   │   ├── ProjectTeamResponse.java
│   │   └── UpdateProjectMemberRoleRequest.java
│   ├── mapper/
│   │   └── ProjectMembershipMapper.java
│   ├── repository/
│   │   └── ProjectMembershipRepository.java
│   └── service/
│       ├── ProjectAuthorizationService.java
│       └── ProjectMembershipService.java
│
└── invitation/
    ├── controller/
    │   └── ProjectInvitationController.java
    ├── domain/
    │   ├── ProjectInvitation.java
    │   └── ProjectInvitationStatus.java
    ├── dto/
    │   ├── AcceptInvitationResponse.java
    │   ├── CreateInvitationRequest.java
    │   ├── CreateInvitationResponse.java
    │   ├── MyInvitationResponse.java
    │   ├── ProjectInvitationResponse.java
    │   └── ProjectInvitationSummaryResponse.java
    ├── exception/
    │   └── InvitationExpiredException.java
    ├── mapper/
    │   └── ProjectInvitationMapper.java
    ├── repository/
    │   └── ProjectInvitationRepository.java
    └── service/
        └── ProjectInvitationService.java
```

Related integration points:

```text
projects/service/
├── ProjectAccessService.java
└── ProjectModificationPolicy.java

identity/security/service/
└── CurrentUserProvider.java

notification/
├── event/NotificationEvent.java
└── domain/NotificationType.java

tasks/repository/
└── TaskAssigneeRepository.java
```

## 23. Scope and verification note

This document describes the backend source found in the supplied archives. It does not document the React frontend implementation. The supplied archive contains the Collaboration production classes and migrations; it did not provide collaboration-specific test classes in the inspected test paths. Therefore, this document explains observed implementation behavior but does not claim a particular automated test-coverage level.

For frontend behavior, see the frontend module documentation. For project ownership, project visibility, project lifecycle, and project-level APIs, see the Projects module documentation.
