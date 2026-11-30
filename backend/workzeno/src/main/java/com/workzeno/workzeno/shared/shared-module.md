# Shared Module — Workzeno Backend

## 1. Purpose

The Shared module contains cross-cutting infrastructure used by multiple Workzeno backend modules. It provides common HTTP response construction, error handling, request correlation, authentication endpoint rate limiting, token-generation utilities, web configuration, business-time configuration, health endpoints, OpenAPI metadata, and service-method logging.

It is not a business domain module. It supports modules such as Identity, Projects, Collaboration, Tasks, Dashboard, and Notifications.

## 2. Package structure

```text
shared/
├── aop/
│   └── ServiceLoggingAspect.java
├── api/
│   ├── ApiResponse.java
│   └── ApiResponseFactory.java
├── config/
│   ├── OpenApiConfig.java
│   ├── TimeConfig.java
│   └── WebConfig.java
├── exception/
│   ├── ApiException.java
│   ├── GlobalExceptionHandler.java
│   └── ValidationError.java
├── health/
│   ├── ApiHealthResponse.java
│   └── HealthController.java
├── openapi/
│   ├── CreateProjectOperation.java
│   ├── GetProjectsOperation.java
│   ├── LoginOperation.java
│   ├── LogoutOperation.java
│   ├── RefreshTokenOperation.java
│   ├── RegisterOperation.java
│   └── schema/
│       └── ApiErrorResponse.java
├── security/
│   ├── AuthRateLimitInterceptor.java
│   └── TokenGenerator.java
└── web/
    └── RequestIdFilter.java
```

## 3. High-level architecture

```mermaid
flowchart TB
    Client[Frontend / API client]
    Filter[RequestIdFilter]
    Security[Spring Security filter chain]
    Web[Spring MVC]
    RateLimit[AuthRateLimitInterceptor]
    Controller[Feature controllers]
    Factory[ApiResponseFactory]
    Advice[GlobalExceptionHandler]
    Services[Feature services]
    Aspect[ServiceLoggingAspect]
    Config[Shared configuration]
    Client --> Filter --> Security --> Web
    Web --> RateLimit
    Web --> Controller
    Controller --> Factory
    Controller --> Services
    Services -. method execution .-> Aspect
    Controller -. exceptions .-> Advice
    Services -. exceptions .-> Advice
    Config -. configures .-> Web
    Config -. configures .-> Security
```

The diagram is conceptual. The request-ID filter is a servlet filter, the rate limiter is an MVC interceptor, and Spring Security has its own filter chain. The exact ordering between servlet filters is governed by Spring Boot/Spring Security registration rather than by the diagram.

## 4. Standard successful API responses

### 4.1 `ApiResponse<T>`

Successful API responses use the generic record:

| Field | Meaning |
|---|---|
| `success` | Indicates successful processing (`true`) |
| `message` | Human-readable operation message |
| `data` | Typed response payload |
| `timestamp` | Response creation time (`Instant`) |
| `path` | Request URI |
| `requestId` | Request correlation ID, when available |

### 4.2 `ApiResponseFactory`

Controllers use `ApiResponseFactory.success(message, data, request)` to create the common response object. The factory:

1. Reads the request ID from the servlet request attribute populated by `RequestIdFilter`.
2. Uses `Instant.now()` for the response timestamp.
3. Uses `request.getRequestURI()` for the path.
4. Returns an `ApiResponse<T>` with `success = true`.

The factory is used by controllers across Auth, current-user, Projects, Collaboration, Dashboard, Tasks, and Notifications. The health endpoint is an exception: it returns `ApiHealthResponse` directly rather than wrapping it in `ApiResponse`.

Example shape (illustrative):

```json
{
  "success": true,
  "message": "Projects retrieved successfully",
  "data": {},
  "timestamp": "2026-11-30T18:00:00Z",
  "path": "/api/v1/projects",
  "requestId": "generated-request-uuid"
}
```

The `data` value varies by endpoint; the example is not a literal response fixture.

## 5. Request correlation

### `RequestIdFilter`

`RequestIdFilter` extends `OncePerRequestFilter`. For each request that passes through it, it:

- Generates a new UUID.
- Stores it as a request attribute under `RequestIdFilter.REQUEST_ID_ATTRIBUTE`.
- Adds the same value to the response header `X-Request-Id`.
- Continues the filter chain.

The request attribute is consumed by `ApiResponseFactory` and `GlobalExceptionHandler`, allowing successful and most handled error responses to expose the same request identifier.

```mermaid
sequenceDiagram
    participant C as Client
    participant F as RequestIdFilter
    participant S as Controller / Service
    participant R as Response
    C->>F: HTTP request
    F->>F: Generate UUID
    F->>F: Set request attribute
    F->>R: Set X-Request-Id header
    F->>S: Continue filter chain
    alt Success
        S->>R: ApiResponse includes requestId
    else Handled exception
        S-->>R: ProblemDetail includes requestId when available
    end
    R-->>C: HTTP response
```

The filter always generates a fresh ID; it does not accept or preserve a client-supplied `X-Request-Id`.

## 6. Error handling

### 6.1 `ApiException`

`ApiException` is the application-level runtime exception for expected API failures. It carries:

- An `HttpStatus`.
- A human-readable title.
- A detail message stored as the exception message.

Services and infrastructure code can throw it to request a consistent HTTP error response.

### 6.2 `GlobalExceptionHandler`

`GlobalExceptionHandler` is a `@RestControllerAdvice` extending `ResponseEntityExceptionHandler`. It maps several exception categories to RFC 7807-style Spring `ProblemDetail` responses with media type `application/problem+json`.

| Exception / condition | HTTP status | Title / detail behavior |
|---|---:|---|
| `ApiException` | Status carried by exception | Uses exception title and message |
| Unexpected `Exception` | 500 | Generic client detail; full exception logged server-side |
| `MethodArgumentNotValidException` | 400 | Title `Validation failed`; includes an `errors` array |
| `HttpMessageNotReadableException` | 400 | Title `Malformed request`; indicates missing/invalid JSON |
| `AuthorizationDeniedException` | 403 | Generic forbidden detail |
| `ConstraintViolationException` | 400 | Joins property paths and validation messages |

For the common problem response, the handler sets:

- `title`
- `detail`
- `status` (provided by `ProblemDetail`)
- `instance` as the request URI
- `requestId` when the request attribute exists

For bean-validation failures, each `ValidationError` contains `field` and `message`; the list is added as the `errors` extension property.

The unexpected-exception handler logs the request URI and exception, but returns the generic detail `An unexpected error occurred` rather than exposing internal exception text.

**Implementation observations from the inspected source:**

- `ConstraintViolationException` and `AuthorizationDeniedException` handlers construct `ProblemDetail` responses directly. Unlike the common `createProblem` helper, these two handlers do not add the request ID property.
- The authorization-denied handler returns a 403 response directly and does not explicitly set the `application/problem+json` content type in its own `ResponseEntity`.
- The source imports no explicit handler for every possible Spring Security authentication failure. Those failures may be handled by Spring Security's configured/default entry-point behavior rather than this advice.

## 7. Authentication endpoint rate limiting

### 7.1 `AuthRateLimitInterceptor`

The interceptor implements an in-memory, fixed-window counter keyed by request path and remote IP address.

| POST endpoint | Limit | Window |
|---|---:|---|
| `/api/v1/auth/login` | 5 requests | 1 minute |
| `/api/v1/auth/register` | 5 requests | 1 hour |
| `/api/v1/auth/refresh` | 10 requests | 1 minute |

Behavior:

1. Non-POST requests bypass the limiter.
2. The interceptor reads `request.getServletPath()` and selects a configured limit.
3. The client key is `<path>:<remote-address>`. A blank or missing remote address becomes `unknown`.
4. A new or expired window starts with request count 1.
5. Requests below the configured maximum increment the counter.
6. Requests beyond the maximum are rejected with `ApiException` status 429.
7. Rejected responses receive a `Retry-After` header with the calculated number of seconds until the current window expires.

The map is a `ConcurrentHashMap`; updates for a key use `compute`, making counter updates atomic for that key. Expired entries are cleaned only when the map reaches at least 10,000 entries.

### 7.2 Registration

`WebConfig` registers the interceptor for the three authentication paths. The interceptor itself checks the HTTP method, so the configured paths are not rate-limited for GET or other non-POST methods.

### 7.3 Operational boundaries

This implementation is process-local and in-memory:

- Counters are reset when the application process restarts.
- Separate application instances maintain separate counters.
- It does not use a shared Redis/database store.
- The key uses `getRemoteAddr()`; the inspected implementation does not resolve forwarded client-IP headers.
- It is a fixed-window limiter, not a sliding-window or token-bucket algorithm.

These are characteristics of the current implementation, not claims that it is distributed protection.

## 8. Token utility

### `TokenGenerator`

The component provides two operations:

**`generateToken()`**
- Creates 32 random bytes using `SecureRandom`.
- Encodes them with URL-safe Base64 without padding.
- Returns the generated token string.

**`hashToken(token)`**
- Rejects null or blank input with `IllegalArgumentException`.
- Computes SHA-256 over the UTF-8 token bytes.
- Returns the digest as lowercase hexadecimal.
- Wraps an unavailable SHA-256 algorithm in `IllegalStateException`.

The full backend uses `TokenGenerator` from `RefreshTokenService`. The shared component itself does not persist tokens or decide token lifecycle; those responsibilities belong to Identity/security.

## 9. Time configuration

### `TimeConfig`

The module exposes a Spring `Clock` bean configured with the business zone:

```java
public static final ZoneId BUSINESS_ZONE =
        ZoneId.of("Asia/Riyadh");

@Bean
public Clock applicationClock() {
    return Clock.system(BUSINESS_ZONE);
}
```

The Dashboard service injects this `Clock` and obtains the current business date with `LocalDate.now(applicationClock)`. This centralizes the business-time zone and avoids relying on the server's default timezone for that calculation.

`ApiResponseFactory` uses `Instant.now()` directly for its response timestamp; it does not use the configured `Clock`.

## 10. CORS and MVC configuration

### `WebConfig`

The frontend origin is injected from the required property `app.cors.allowed-origin`.

CORS is configured for `/api/**` with:

- One configured allowed origin.
- Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS.
- Headers: `Content-Type`, `Authorization`, `X-Requested-With`.
- Credentials enabled.
- Preflight max age: 3,600 seconds.

`SecurityConfig` calls `.cors(Customizer.withDefaults())`, allowing Spring Security to use the MVC CORS configuration before authorization checks.

The actual allowed origin is environment/configuration dependent and is not hard-coded in this module.

## 11. Health endpoints

### 11.1 Application health endpoint

`HealthController` exposes:

- `GET /api/v1/health`
- Response DTO: `ApiHealthResponse`
- Current response value: `{"status":"UP"}`

This endpoint is explicitly permitted in `SecurityConfig`.

### 11.2 Actuator health

The full backend's `SecurityConfig` also permits:

- `/actuator/health`
- `/actuator/health/**`

The project includes Spring Boot Actuator. The Actuator health endpoint is separate from the custom `/api/v1/health` controller. The inspected Shared module source does not configure detailed health contributors or establish that every dependency is included in the readiness check.

## 12. OpenAPI configuration and reusable operation annotations

### 12.1 `OpenApiConfig`

Defines the API metadata:

- Title: `Workzeno API`
- Version: `v1`
- Description: REST API for Workzeno
- Contact name: `Workzeno Development Team`

It declares two security schemes:

| Scheme | Type | Purpose |
|---|---|---|
| `bearerAuth` | HTTP Bearer, JWT | Access-token authorization |
| `refreshCookie` | API key in cookie | Refresh token cookie named `refreshToken` |

The full backend permits `/v3/api-docs/**`, `/swagger-ui/**`, and `/swagger-ui.html` without authentication.

### 12.2 Reusable operation annotations

The module contains composed annotations for selected controller operations:

| Annotation | Documented operation |
|---|---|
| `RegisterOperation` | User registration |
| `LoginOperation` | Login and HTTP-only refresh-cookie issuance |
| `RefreshTokenOperation` | Refresh access token and rotate refresh token |
| `LogoutOperation` | Revoke refresh token and clear cookie |
| `CreateProjectOperation` | Create a project owned by authenticated user |
| `GetProjectsOperation` | Paginated accessible projects, optional case-insensitive partial search |

These annotations centralize operation summaries, descriptions, response codes, media types, and schema references. They are documentation metadata; they do not implement the endpoint behavior.

`ApiErrorResponse` is an OpenAPI schema record containing `type`, `title`, `status`, `detail`, `instance`, and `requestId`. Runtime error responses can also contain the `errors` extension used for bean-validation failures; that extension is not declared in this record.

## 13. Service execution logging

### `ServiceLoggingAspect`

The aspect wraps methods matching:

```java
execution(* com.workzeno.workzeno..service..*(..))
```

For each intercepted method it logs:

- Start: `<Class>.<method> started`
- Success: `<Class>.<method> completed in <duration> ms`
- Failure: `<Class>.<method> failed after <duration> ms. Exception: <exception-class>`

Duration is measured with `System.nanoTime()`. The aspect rethrows failures after logging; it does not swallow or translate exceptions.

The pointcut is package-name based. It applies to matching service-package methods in the Workzeno namespace, subject to normal Spring AOP proxy limitations.

## 14. Security integration

The full backend's `SecurityConfig` confirms the following integration points:

- Stateless session policy.
- JWT bearer-token resource server.
- JWT `role` claim converted to `ROLE_<role>` authorities.
- Method security enabled with `@EnableMethodSecurity`.
- Public access to the custom health endpoint, Actuator health paths, selected authentication endpoints, and Swagger/OpenAPI paths.
- `/api/v1/admin/**` requires `ADMIN`.
- `/api/v1/user/**` requires `USER` or `ADMIN`.
- Other `/api/v1/**` endpoints require authentication.

The Shared module supplies CORS MVC configuration and the authentication rate-limit interceptor; the JWT authentication and route authorization rules themselves live in the Identity security configuration.

## 15. Main request/error flows

### Successful request

```mermaid
sequenceDiagram
    participant Client
    participant Filter as RequestIdFilter
    participant Security as Spring Security
    participant MVC as Spring MVC
    participant Controller
    participant Factory as ApiResponseFactory
    Client->>Filter: Request
    Filter->>Filter: Generate request UUID
    Filter->>Security: Continue with request attribute
    Security->>MVC: Authorized request
    MVC->>Controller: Invoke endpoint
    Controller->>Factory: success(message, data, request)
    Factory->>Factory: Read request ID and URI
    Factory-->>Controller: ApiResponse<T>
    Controller-->>Client: JSON + X-Request-Id
```

### Expected API exception

```mermaid
sequenceDiagram
    participant Client
    participant Filter as RequestIdFilter
    participant Controller
    participant Service
    participant Advice as GlobalExceptionHandler
    Client->>Filter: Request
    Filter->>Filter: Generate request UUID
    Filter->>Controller: Continue
    Controller->>Service: Execute operation
    Service-->>Advice: Throw ApiException
    Advice->>Advice: Build ProblemDetail
    Advice->>Advice: Add requestId and request URI
    Advice-->>Client: application/problem+json
```

## 16. Testing status

The inspected backend archive contains one Shared-specific test class:

`src/test/java/com/workzeno/workzeno/shared/security/AuthRateLimitInterceptorTest.java`

It verifies:

1. Five login requests from the same IP are allowed.
2. The sixth login request is rejected with HTTP 429 and a non-zero `Retry-After`.
3. Different IP addresses have independent counters.
4. Different authentication endpoints have independent counters.
5. Non-POST requests are not limited.

The inspected test covers the rate limiter only. No Shared-specific tests were present in the inspected archive for:

- Request ID generation and propagation.
- `ApiResponseFactory`.
- Global exception response shapes and request-ID inclusion.
- CORS configuration.
- Token generation/hash behavior.
- Time-zone/Clock configuration.
- Health controller.
- OpenAPI metadata and composed annotations.
- Service logging aspect.

This is a statement about the contents of the supplied archive, not a claim that these behaviors have never been tested manually or elsewhere.

## 17. Current implementation boundaries and potential follow-up work

The following are observations or possible future improvements, not descriptions of existing features:

1. **Distributed rate limiting:** If Workzeno runs multiple backend instances, consider a shared rate-limit store so limits apply across instances.
2. **Proxy-aware client identity:** If deployed behind a trusted reverse proxy, configure a trusted forwarded-header strategy and ensure the application cannot be spoofed by arbitrary forwarded headers.
3. **Rate-limit observability:** Consider metrics for allowed/rejected requests and map-size behavior.
4. **Request-ID propagation:** Consider whether selected security-generated error responses should also include the request ID consistently.
5. **Clock consistency:** Consider injecting the configured `Clock` into `ApiResponseFactory` if deterministic timestamps in tests are desired.
6. **Health semantics:** Decide whether the deployment health/readiness endpoint should report application liveness only or also dependency readiness; configure Actuator contributors accordingly.
7. **OpenAPI schema alignment:** Keep the documented error schema aligned with runtime extensions such as validation `errors`.
8. **Focused tests:** Add tests for request correlation, exception mapping, token utilities, timezone behavior, and CORS.

## 18. Summary

The Shared module establishes Workzeno's common backend conventions:

- Successful responses are standardized through `ApiResponse<T>` and `ApiResponseFactory`.
- Errors are centralized through `GlobalExceptionHandler` and Spring `ProblemDetail`.
- Requests receive a generated `X-Request-Id` for correlation.
- Login, registration, and refresh endpoints have process-local fixed-window rate limits.
- Refresh-token infrastructure reuses a secure token generator and SHA-256 hashing utility.
- MVC CORS, the `Asia/Riyadh` business clock, health endpoints, and OpenAPI metadata are centrally configured.
- Service-package method execution is logged through an AOP aspect.

The module is infrastructure shared by the feature modules; it does not own their business workflows.
