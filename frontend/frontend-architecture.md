# Workzeno Frontend — Architecture & Developer Guide

> Root-level frontend reference based on the supplied frontend source snapshot. This document describes the current implementation, its feature boundaries, routes, API integration, state management, authorization-aware UI, and deployment setup.

## 1. Frontend at a glance

Workzeno's frontend is a single-page application built with React and TypeScript. Vite provides the development server and production build. React Router handles client-side navigation, Material UI provides the component system, and TanStack Query manages server state and cache invalidation. Axios is the shared HTTP client for the backend REST API.

| Area | Implementation |
|---|---|
| UI framework | React 19 |
| Language | TypeScript 6 |
| Build tool / dev server | Vite 8 |
| Routing | React Router DOM 7 |
| UI component library | Material UI 9 |
| Styling engine | Emotion |
| Server state | TanStack React Query 5 |
| HTTP client | Axios |
| Forms | React Hook Form |
| Validation | Zod + `@hookform/resolvers` |
| Tests | Vitest, jsdom, React Testing Library, user-event |
| Linting | ESLint 10 + typescript-eslint |
| Production web server | Nginx unprivileged container |
| Container build | Multi-stage Docker build using Node 22 Alpine and Nginx |

## 2. High-level architecture

The frontend is organized as a feature-oriented React application. Shared application concerns (routing, providers, theme, navigation, and HTTP infrastructure) live outside feature folders. Each feature owns its API functions, types, hooks, and UI components.

```mermaid
flowchart TB
    Browser[Browser]
    Router[React Router]
    Layouts[PublicLayout / AppLayout]
    Auth[AuthContext]
    Providers[ThemeProvider + QueryClientProvider]
    Features[Feature pages and components]
    Hooks[Feature hooks]
    API[Feature API functions]
    Axios[Shared Axios client]
    Backend[Workzeno REST API]

    Browser --> Router
    Router --> Layouts
    Layouts --> Auth
    Providers --> Features
    Router --> Features
    Features --> Hooks
    Hooks --> API
    API --> Axios
    Axios --> Backend
    Auth --> Axios
```

### Architectural principles

- **Feature-first organization:** projects, tasks, collaboration, dashboard, notifications, and authentication are separate feature areas.
- **Shared application shell:** public and authenticated routes use separate layouts and a shared navbar component.
- **Server state belongs in React Query:** API-backed data is fetched and cached through feature hooks.
- **Authentication state belongs in AuthContext:** the context owns the current user, access token, and session status.
- **One shared HTTP client:** Axios centralizes the API base URL, access-token refresh, and API error-message extraction.
- **Backend remains authoritative:** frontend permission helpers control action visibility and UX; backend authorization must still enforce every operation.

## 3. Source tree

The supplied archive contains this main structure:

```text
frontend/
├── public/
│   └── favicon.svg
├── src/
│   ├── app/
│   │   ├── layout/
│   │   │   ├── components/
│   │   │   ├── AppLayout.tsx
│   │   │   └── PublicLayout.tsx
│   │   ├── providers/
│   │   │   └── AppProviders.tsx
│   │   └── theme/
│   │       └── theme.ts
│   ├── features/
│   │   ├── auth/
│   │   ├── collaboration/
│   │   │   ├── invitation/
│   │   │   └── membership/
│   │   ├── dashboard/
│   │   ├── health/
│   │   ├── notifications/
│   │   ├── projects/
│   │   └── tasks/
│   ├── lib/
│   │   └── api.ts
│   ├── pages/
│   │   ├── landing/
│   │   ├── HealthPage.tsx
│   │   ├── LoginPage.tsx
│   │   ├── RegisterPage.tsx
│   │   └── NotFoundPage.tsx
│   ├── test/
│   ├── types/
│   ├── App.tsx
│   ├── main.tsx
│   ├── App.css
│   └── index.css
├── Dockerfile
├── nginx.conf
├── package.json
├── package-lock.json
├── vite.config.ts
└── .env.example
```

### Folder responsibilities

| Folder | Responsibility |
|---|---|
| `app/layout` | Public/app page shells and responsive navigation |
| `app/providers` | Global MUI theme and React Query provider |
| `app/theme` | Central Material UI theme |
| `features/auth` | Authentication context, forms, schemas, protected route, auth API |
| `features/projects` | Project list/search, create/edit, details, archive/restore |
| `features/collaboration/membership` | Team listing, member search, role changes, member removal, current membership |
| `features/collaboration/invitation` | Create/list/detail/revoke project invitations and accept/decline personal invitations |
| `features/tasks` | Project task board, task CRUD, assignment, status, permissions |
| `features/tasks/comments` | Task comment API, hooks, and UI |
| `features/dashboard` | Dashboard query, metrics, task summary |
| `features/notifications` | Notification list, unread count, mark-read actions and navbar menu |
| `features/health` | Backend health-check API |
| `lib` | Shared Axios client and API response/error types |
| `pages` | Route-level pages and public landing page |
| `types` | Shared pagination types |
| `test` | Vitest setup |

## 4. Application startup and global providers

### Entry point

`src/main.tsx` mounts the React application into the `#root` element. The provider hierarchy is:

```mermaid
flowchart TD
    Strict[React StrictMode]
    Providers[AppProviders]
    Theme[Material UI ThemeProvider]
    Css[CssBaseline]
    Query[QueryClientProvider]
    Auth[AuthProvider]
    App[App / BrowserRouter / Routes]

    Strict --> Providers
    Providers --> Theme
    Theme --> Css
    Theme --> Query
    Query --> Auth
    Auth --> App
```

`AppProviders` creates one `QueryClient` with these defaults:

| Setting | Value |
|---|---|
| Query `staleTime` | 30 seconds |
| Query retry | 1 |
| Refetch on window focus | Enabled |
| Mutation retry | 0 |

`AuthProvider` wraps the router so layouts and route components can access the current authentication state.

### Theme

`src/app/theme/theme.ts` defines a light Material UI theme:

- Primary: `#3659D9`.
- Secondary: slate palette.
- Background: `#F6F8FC`.
- Inter/Roboto/Arial font stack.
- 12px theme shape radius.
- Customized buttons, cards, papers, text fields, outlined inputs, chips, and pagination items.

## 5. Routing and page structure

`src/App.tsx` uses `BrowserRouter`, `Suspense`, and route-level lazy loading. While lazy modules load, the app displays a page-loading fallback.

### Public routes

Public pages share `PublicLayout` and the public navbar.

| Route | Page | Purpose |
|---|---|---|
| `/` | Landing page | Public product introduction |
| `/login` | Login page | Sign in |
| `/register` | Register page | Create account |
| `/health` | Health page | Manually check backend connectivity |

`PublicLayout` waits for authentication restoration. If the user is authenticated, it redirects to `/dashboard`; otherwise it renders the public navbar and selected page.

### Protected routes

Protected pages share `ProtectedRoute` and `AppLayout`.

| Route | Page | Purpose |
|---|---|---|
| `/dashboard` | Dashboard | Personal project/task overview |
| `/projects` | Projects | Browse, search, and create projects |
| `/projects/:projectId` | Project details | Project information and actions |
| `/projects/:projectId/tasks` | Project tasks | Task board and task details |
| `/projects/:projectId/members` | Project members | Team and membership management |
| `/projects/:projectId/invitations` | Project invitations | Manage invitations for a project |
| `/invitations` | My invitations | Review and respond to invitations |
| `/notifications` | Notifications | Notification inbox |

Unknown paths render `NotFoundPage`.

`ProtectedRoute` displays a loading indicator while authentication is being restored. If the user is unauthenticated, it redirects to `/login` and stores the attempted location in router state. The current login flow should be reviewed if restoring that original destination after successful login is desired; the route guard itself records it.

## 6. Navigation and responsive application shell

The navbar is implemented in `app/layout/components` and shared by both layouts.

```text
components/
├── AccountMenu.tsx
├── AppNavbar.tsx
├── AuthenticatedNavigation.tsx
├── MobileNavigation.tsx
├── PublicNavigation.tsx
├── WorkzenoBrand.tsx
├── navigation.config.tsx
└── navbar.types.ts
```

### Public navigation

- Workzeno brand.
- Landing-page navigation links (including section links).
- Sign in.
- Get started.

### Authenticated navigation

- Workzeno brand.
- Dashboard.
- Projects.
- My invitations.
- Notification menu.
- Account menu with user information and logout.

The mobile navigation uses a drawer. `AppNavbar` selects the public or authenticated navigation based on its `variant` prop. Logout calls the auth context, clears the local session even if the backend logout request fails, then navigates to `/login`.

## 7. Authentication and session lifecycle

### 7.1 AuthContext

`features/auth/AuthContext.tsx` exposes:

| Value | Purpose |
|---|---|
| `user` | Current user profile or null |
| `accessToken` | Current access token or null |
| `status` | `loading`, `authenticated`, or `unauthenticated` |
| `isAuthenticated` | Derived boolean |
| `login(credentials)` | Login and load current profile |
| `logout()` | Call backend logout and clear local state |

The frontend does not use localStorage to persist the access token. On application startup, `AuthProvider` attempts to refresh the session using the refresh cookie, sets the access-token header, and then requests `/users/me`.

### 7.2 Session restoration

```mermaid
sequenceDiagram
    participant App as AuthProvider
    participant API as Refresh API
    participant Cookie as Browser refresh cookie
    participant Me as Current-user API

    App->>API: POST /auth/refresh (with cookie)
    Cookie-->>API: HttpOnly refresh cookie
    API-->>App: New access token
    App->>App: Set Axios Authorization header
    App->>Me: GET /users/me
    Me-->>App: User profile
    App->>App: status = authenticated
```

If refresh or current-user loading fails, the provider clears the authorization header and sets the state to unauthenticated.

### 7.3 Login and logout

- Login sends credentials to `POST /auth/login` with `withCredentials: true`.
- On success, the provider sets the access token and loads `/users/me`.
- Logout sends `POST /auth/logout` with credentials.
- Local auth state is cleared in a `finally` block, even if the backend request fails.

### 7.4 Automatic refresh on API 401

`src/lib/api.ts` creates:
- `apiClient`: the main API client.
- `refreshClient`: a separate client with `withCredentials: true`, so refresh does not trigger the main response interceptor.

When a non-auth API request returns 401:
1. The interceptor checks that the request has not already been retried.
2. It excludes login, register, refresh, and logout endpoints.
3. It shares a single `refreshPromise` across concurrent 401 responses.
4. On refresh success, it updates the original request's Authorization header and retries it once.
5. On refresh failure, it removes the default Authorization header and invokes the callback registered by `AuthProvider`, which clears the user session.

This prevents multiple simultaneous API failures from initiating multiple refresh requests.

## 8. Backend API integration

### 8.1 API base URL

The Axios client reads:

```env
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

The value is injected at Vite build time. The application throws an error during module initialization if the variable is missing.

### 8.2 Request and response conventions

The main client uses JSON content type and a 10-second timeout. Feature API functions generally unwrap the backend's successful response envelope:

```ts
interface ApiResponse<T> {
  success: boolean;
  message: string;
  data: T;
  timestamp: string;
  path: string;
  requestId: string;
}
```

Feature API functions return `response.data.data` so UI components work with domain DTOs instead of repeatedly handling the envelope.

`getApiErrorMessage()` extracts `detail` or `message` from backend error payloads. If there is no response, it returns a connection error message; otherwise it uses a generic fallback.

### 8.3 Feature API inventory

| Feature | API responsibilities |
|---|---|
| Auth | Register, login, current user, refresh, logout |
| Projects | List/search, create, get, update, archive, restore |
| Membership | Team, paginated members, current membership, member search, role update, removal |
| Invitations | Create, project list/detail, personal list, accept, decline, revoke |
| Tasks | Create, list, get, update, delete, assign/unassign, status update |
| Comments | Create, list, update, delete task comments |
| Dashboard | Retrieve dashboard summary |
| Notifications | List, unread count, mark one read, mark all read |
| Health | Retrieve API health status |

## 9. Feature architecture and behavior

Each feature typically separates API calls, types, hooks, and components. React Query hooks coordinate data fetching and mutations; pages compose components and handle page-level state.

### 9.1 Projects

Key files:
- `features/projects/api/projectApi.ts`
- `features/projects/hooks/`
- `features/projects/pages/`
- `features/projects/components/`

Capabilities:
- Paginated project list.
- Search by project name or description.
- Create project.
- View project details.
- Edit project details.
- Archive and restore projects.
- Project status and management actions.

Project search is debounced in the page hook, normalized with `trim()`, capped at 120 characters, and included in the React Query key along with page and size. Changing the search resets pagination to page zero. The API sends page, size, and search to the backend.

The project card clamps its description to avoid cards expanding due to long text; full project information remains available on the details page.

### 9.2 Collaboration — memberships

Key files:
- `features/collaboration/membership/api/`
- `features/collaboration/membership/hooks/`
- `features/collaboration/membership/components/`
- `features/collaboration/membership/pages/`

Capabilities:
- Display project owner and paginated team members.
- Search project members.
- Load the current user's project membership.
- Change a member's project role.
- Remove a project member.
- Display owner and membership details separately.

The owner is represented by `ownerId` on the project and does not have a membership record. The frontend therefore avoids requesting a membership for the owner when deriving project permissions.

### 9.3 Collaboration — invitations

Key files:
- `features/collaboration/invitation/api/`
- `features/collaboration/invitation/hooks/`
- `features/collaboration/invitation/components/`
- `features/collaboration/invitation/pages/`

Capabilities:
- Create an invitation for a project.
- View project invitation summaries and individual invitation details.
- Revoke a project invitation.
- View invitations addressed to the current user.
- Accept or decline an invitation.

The frontend uses distinct summary and detail DTO types for project invitations, matching the backend's list/detail API distinction.

### 9.4 Tasks and comments

Key files:
- `features/tasks/api/`
- `features/tasks/hooks/`
- `features/tasks/components/`
- `features/tasks/context/`
- `features/tasks/permissions/`
- `features/tasks/comments/`

Capabilities:
- Paginated project task board.
- Create, update, and delete tasks.
- Change task status.
- Manage multiple assignees.
- View task details.
- Create, list, update, and delete comments.
- Permission-aware task actions.

Task status updates use optimistic React Query cache updates: previous list/detail data is saved, the UI is updated immediately, and cached data is restored if the mutation fails. Relevant queries are invalidated after the mutation settles.

Task permissions are derived from project ownership and membership role. In the current helper:
- Owner, ADMIN member, and MEMBER can view/create/edit tasks, assign tasks, change status, and manage comments.
- Only the project owner or an ADMIN member can delete tasks.

These frontend rules control which actions are shown. The backend remains responsible for enforcing authorization.

### 9.5 Dashboard

Key files:
- `features/dashboard/api/`
- `features/dashboard/hooks/`
- `features/dashboard/components/`
- `features/dashboard/pages/`

The dashboard fetches one aggregated dashboard response and presents:
- Dashboard heading/summary.
- Project and task metrics.
- Task status overview.
- My Tasks list.

Date-sensitive business metrics are computed by the backend using the `Asia/Riyadh` business timezone; the frontend displays the returned values.

### 9.6 Notifications

Key files:
- `features/notifications/api/`
- `features/notifications/hooks/`
- `features/notifications/components/`
- `features/notifications/pages/`

Capabilities:
- Notification inbox with pagination.
- Unread count.
- Mark one notification as read.
- Mark all notifications as read.
- Navbar notification menu.

The frontend consumes persisted in-app notifications from the backend. It does not implement a WebSocket or push transport in this snapshot; updates are driven by normal queries/refetching and mutation cache behavior.

### 9.7 Health

`features/health/healthApi.ts` calls `/health`. The `/health` page offers a manual backend connectivity check and displays success or failure feedback. This is separate from the frontend container's Nginx `/healthz` endpoint.

## 10. Data fetching and cache management

TanStack Query is the server-state layer.

Common patterns:
- Queries use feature-specific query keys.
- Query functions pass React Query's `AbortSignal` where supported.
- Mutations invalidate the affected list/detail query keys.
- Task status uses optimistic updates with rollback.
- Authentication state is not stored in the query cache; it is managed by `AuthContext`.

Representative query-key modules:
- `features/dashboard/dashboard.queryKeys.ts`
- `features/collaboration/collaboration.queryKeys.ts`
- `features/tasks/task.queryKeys.ts`
- `features/notifications/notification.queryKeys.ts`

When adding a feature:
1. Add typed API functions in the feature's `api` folder.
2. Add query keys in the feature query-key module.
3. Add hooks for queries/mutations.
4. Invalidate the smallest relevant query-key prefix after mutations.
5. Keep page components focused on composition and page state.

## 11. Forms and validation

The project includes React Hook Form, Zod, and `@hookform/resolvers`. Feature form schemas are defined in files such as:
- `features/auth/authSchemas.ts`
- `features/projects/projectSchemas.ts`
- `features/tasks/taskSchemas.ts`

Forms should validate user input before submitting and should remain aligned with backend DTO validation. Backend validation remains authoritative.

## 12. Build, test, and quality commands

From the `frontend/` directory:

```bash
# Install exact dependency versions from lock file
npm ci

# Start Vite development server
npm run dev

# Type-check and create production build
npm run build

# Run ESLint
npm run lint

# Run unit/component tests once
npm test

# Preview production build locally
npm run preview
```

`npm run build` executes `tsc -b` before `vite build`, so TypeScript project build errors prevent the production bundle from being created.

### Test setup

- Vitest runs in `jsdom`.
- `src/test/setup.ts` loads `@testing-library/jest-dom/vitest`.
- `App.test.tsx` mocks auth and health APIs.
- The current app tests cover public landing rendering, the health page, successful backend health feedback, and backend health failure feedback.

The supplied frontend snapshot contains one test file (`src/App.test.tsx`). It does not contain focused test files for project, collaboration, task, dashboard, or notification feature behavior. This describes the supplied archive only.

## 13. Production container and Nginx

### 13.1 Docker build

The frontend Dockerfile is multi-stage:

```mermaid
flowchart TD
    Source[Frontend source + package lock]
    Build[Node 22 Alpine build stage]
    Install[npm ci]
    Vite[VITE_API_BASE_URL supplied as build argument]
    Bundle[npm run build]
    Runtime[Unprivileged Nginx stable Alpine]
    Static[Serve dist files on port 8080]
    Health[/healthz health check]

    Source --> Build --> Install --> Vite --> Bundle --> Runtime --> Static
    Runtime --> Health
```

Important details:
- Uses `npm ci` for lockfile-based dependency installation.
- Requires `VITE_API_BASE_URL` as a Docker build argument.
- Builds the static site with `npm run build`.
- Copies `dist` into `nginx-unprivileged`.
- Runs Nginx on port 8080.
- Includes a container health check against `/healthz`.

Because Vite embeds environment values into the generated bundle, changing the backend URL requires rebuilding the frontend image.

### 13.2 Nginx behavior

`nginx.conf` configures:
- SPA fallback to `/index.html` for client-side routes.
- `/assets/` with long-lived immutable caching for hashed Vite assets.
- Main HTML with `Cache-Control: no-cache`.
- `/healthz` returning plain-text `ok`.
- Gzip compression.
- Security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, and Content Security Policy.
- Hidden Nginx version token.

The CSP allows API connections over HTTPS and `http://localhost:8080`. Review this policy if external asset hosts, analytics, or additional API origins are introduced.

## 14. Environment configuration

`.env.example` contains the local development setting:

```env
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

The supplied archive also includes `.env.local`. Do not commit real secrets or environment-specific private values. The frontend API base URL is not a runtime Nginx environment variable; it is embedded during Vite build.

## 15. Important implementation decisions and constraints

1. **Single-page application:** React Router owns client-side navigation; Nginx must serve `index.html` for application routes.
2. **Public and authenticated shells:** public routes use `PublicLayout`; authenticated application routes use `ProtectedRoute` and `AppLayout`.
3. **Authenticated root behavior:** authenticated users visiting public routes are redirected to `/dashboard`.
4. **Cookie-based refresh:** refresh calls use `withCredentials`; access tokens are held in application memory and attached as Bearer tokens.
5. **Single-flight token refresh:** concurrent 401 responses share one refresh promise.
6. **No local token persistence:** the access token is not written to localStorage by the inspected auth context/API layer.
7. **React Query for backend state:** cache keys must include all query parameters that affect returned data, including pagination and search.
8. **Permission-aware UI:** action visibility is derived from owner and membership roles; this is not a substitute for backend authorization.
9. **Owner is not a membership row:** frontend permission hooks must handle project ownership separately.
10. **Task status optimistic updates:** cache rollback is used when the backend rejects the status change.
11. **Build-time API URL:** `VITE_API_BASE_URL` must be set when building the Docker image.
12. **Static production serving:** Nginx serves the compiled SPA; the frontend container does not run a Node server.
13. **Backend and frontend health checks differ:** `/health` calls the backend API; `/healthz` checks the frontend Nginx process.
14. **No realtime transport in this snapshot:** notifications are queried through REST; no WebSocket/SSE client is present.
15. **Feature tests are limited in the supplied snapshot:** expand tests around feature hooks, permissions, forms, API error handling, and auth refresh behavior.

## 16. Recommended development workflow

```bash
# 1. Go to frontend directory
cd frontend

# 2. Install dependencies
npm ci

# 3. Create local environment file from the example
# Windows PowerShell:
Copy-Item .env.example .env.local

# 4. Start the development server
npm run dev

# 5. Before committing
npm run lint
npm test
npm run build
```

Ensure the backend is running and `VITE_API_BASE_URL` points to its `/api/v1` base path.

## 17. Where to look when changing the frontend

| Change | Start with |
|---|---|
| Add or change routes | `src/App.tsx` |
| Public/authenticated page shell | `src/app/layout` |
| Navbar links and mobile navigation | `src/app/layout/components` |
| Global theme | `src/app/theme/theme.ts` |
| Global providers / query defaults | `src/app/providers/AppProviders.tsx` |
| Login, registration, session restore | `src/features/auth` |
| HTTP client, refresh interceptor, error extraction | `src/lib/api.ts` |
| Projects and search | `src/features/projects` |
| Team members and roles | `src/features/collaboration/membership` |
| Invitations | `src/features/collaboration/invitation` |
| Task board and task permissions | `src/features/tasks` |
| Task comments | `src/features/tasks/comments` |
| Dashboard | `src/features/dashboard` |
| Notifications | `src/features/notifications` |
| Backend connectivity page | `src/features/health`, `src/pages/HealthPage.tsx` |
| Shared pagination types | `src/types` |
| Test setup and app tests | `src/test`, `src/App.test.tsx` |
| Local API URL | `.env.example`, `.env.local` |
| Production static hosting | `Dockerfile`, `nginx.conf` |

## 18. Final summary

Workzeno's frontend is a React 19 and TypeScript SPA built with Vite 8. It uses React Router for public/protected routes, Material UI for its design system, TanStack Query for server state, React Hook Form and Zod for forms, and Axios for backend communication.

Authentication is restored through a refresh cookie when the app starts. The access token is kept in memory, attached to API calls, and refreshed automatically after eligible 401 responses. Feature folders own their API functions, hooks, types, and UI. The production build is served as static assets by unprivileged Nginx in a multi-stage Docker image.

The frontend should be treated as the presentation and interaction layer: it can derive permissions to show or hide actions, but the backend remains the source of truth for access control and data integrity.
