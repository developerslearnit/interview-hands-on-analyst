# Senior ASP.NET Core Full Stack Developer Assessment

## Overview

Welcome!

This assessment evaluates your ability to design and build a production-grade full-stack web application using **ASP.NET Core** and **NextJS (TypeScript)**.

At the senior level, we are evaluating more than working CRUD screens. We are looking closely at **architectural boundaries, security and data isolation, SQL-side query efficiency, optimistic concurrency, standardized error handling, automated testing, and your ability to articulate engineering trade-offs**.

---

## Scenario

Your team is building an internal **Employee Task Management System** that allows employees to securely manage their daily work items, track deadlines across time zones, and monitor task completion metrics.

The application must support:

- User Registration, Login, and Token Lifecycle Management
- User-Scoped Task Management (CRUD) with Optimistic Concurrency
- Server-Side Search, Filtering, Sorting, and Pagination
- Dashboard Summary Metrics
- Standardized Error Contracts & Automated Tests

---

## Technology Stack

### Backend
- **ASP.NET Core 8 or later** (Web API)
- **Entity Framework Core** (Code First)
- **SQL Server**
- **JWT Authentication** (Access + Refresh Token rotation)

### Frontend
- **NextJS** with **TypeScript** (strict mode preferred)
- **NextJS App Router**
- **Axios** (with request/response interceptors)
- Any CSS framework or component library (e.g., Tailwind CSS, Bootstrap, Material UI)

---

## Functional Requirements

### 1. Authentication & Authorization

Users must be able to:

- Register a new account
- Log in and obtain tokens
- Refresh expired access tokens seamlessly
- Log out (revoking the active refresh token)

#### User Fields

| Field | Type | Constraints |
| :--- | :--- | :--- |
| `Id` | `Guid` | Primary Key |
| `FullName` | `string` | Required, max 150 chars |
| `Email` | `string` | Required, normalized, unique index |
| `PasswordHash` | `string` | Securely hashed (`PasswordHasher<T>` / Argon2id / BCrypt) |
| `CreatedAtUtc` | `DateTimeOffset` | UTC timestamp |

#### Security Expectations
- Derive the acting user ID strictly from verified JWT claims—never from client request bodies or query parameters.
- Enforce strict resource ownership on every task read, update, and delete operation. Accessing another user's task must not leak resource existence (return a consistent `404 Not Found` or `403 Forbidden` policy).
- Issue short-lived JWT access tokens (e.g., 10–15 minutes) paired with cryptographically random refresh tokens stored hashed in the database with rotation and revocation tracking.

---

### 2. Task Management

Authenticated users must be able to:

- Create a task
- View a paginated, filtered list of their own tasks
- View single task details
- Update an existing task (with concurrency protection)
- Delete a task

#### Task Fields

| Field | Type | Constraints |
| :--- | :--- | :--- |
| `Id` | `Guid` | Primary Key |
| `UserId` | `Guid` | Foreign Key to `Users` (indexed) |
| `Title` | `string` | Required, max 200 chars |
| `Description` | `string?` | Optional, max 2,000 chars |
| `DueDateUtc` | `DateTimeOffset` | Required, stored in UTC; cannot be in the past on creation |
| `Priority` | `enum` | `Low`, `Medium`, `High` |
| `Status` | `enum` | `Pending`, `InProgress`, `Completed` |
| `RowVersion` | `byte[]` | Concurrency token (`[Timestamp]` / `IsRowVersion()`) |
| `CreatedAtUtc` | `DateTimeOffset` | UTC timestamp |
| `UpdatedAtUtc` | `DateTimeOffset` | UTC timestamp |

#### Domain & Concurrency Expectations
- Encapsulate status transitions and validation invariants in the domain/service layer rather than scattering checks across controllers.
- Use `RowVersion` optimistic concurrency on updates; conflicting edits must return `409 Conflict` (`ProblemDetails`) instead of silently overwriting data.

---

### 3. Server-Side Search, Filtering, Sorting & Pagination

Task listing must execute filtering, sorting, and pagination **in SQL Server** (not in memory after loading rows) and project directly into response DTOs (`AsNoTracking()`):

- **Search:** Case-insensitive search on task title (`?search=meeting`)
- **Filter:** Filter by `Status` (`?status=InProgress`) and optionally `Priority` (`?priority=High`)
- **Sort:** Sort by `DueDate`, `Priority`, or `CreatedAt` (`?sortBy=dueDate&sortOrder=asc`)
- **Pagination:** Return paginated metadata (`items`, `page`, `pageSize`, `totalCount`, `totalPages`)

---

### 4. Dashboard Metrics

Display user-scoped summary statistics computed via SQL aggregation:

- **Total Tasks**
- **Pending Tasks**
- **In Progress Tasks**
- **Completed Tasks**
- **Overdue Tasks** (`Status != Completed` and `DueDateUtc < DateTimeOffset.UtcNow`)

---

## Backend API Requirements

### Authentication Endpoints

```http
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
POST /api/auth/logout
```

### Task & Dashboard Endpoints

```http
GET    /api/tasks?search=&status=&priority=&sortBy=&sortOrder=&page=1&pageSize=10
GET    /api/tasks/{id}
POST   /api/tasks
PUT    /api/tasks/{id}
DELETE /api/tasks/{id}
GET    /api/tasks/summary
```

### Error Handling & API Standards
- Configure `AddProblemDetails()` and a centralized exception handler (`IExceptionHandler` or custom middleware) so all unhandled exceptions, validation errors (`400`), auth failures (`401`/`403`), missing resources (`404`), and concurrency conflicts (`409`) return consistent **RFC 9457 / 7807 `ProblemDetails`** responses containing a `traceId`.
- Never expose stack traces or sensitive internal details in production error responses.
- Enable OpenAPI / Swagger documentation with JWT Bearer authorization configured.

---

## Database Requirements

- Use **Entity Framework Core Code First** with clean migrations committed to the repository.
- Configure explicit entity configurations (`IEntityTypeConfiguration<T>`):
  - Unique index on normalized `User.Email`
  - Composite indexes on `Tasks` matching query patterns—e.g., `(UserId, Status, DueDateUtc)` and `(UserId, DueDateUtc)`
  - Optimistic concurrency token (`RowVersion`) on `TaskItem`
- Provide an optional, idempotent database seeder for local development.

---

## Frontend Requirements

Build a responsive, type-safe React + TypeScript application covering:

- **Login & Registration Pages:** Client-side validation aligned with backend rules, clear API error display, and redirect handling.
- **Token Refresh Interceptor:** Automatically refresh expired access tokens on `401` responses (queuing concurrent requests to avoid duplicate refresh calls) and redirect to login when refresh fails.
- **Dashboard:** Displays summary cards (`Total`, `Pending`, `In Progress`, `Completed`, `Overdue`) with loading and error states.
- **Task List:** Debounced search input, status/priority filters, sorting controls, pagination controls, empty states, and quick actions for viewing, editing, and deleting tasks.
- **Create & Edit Task Forms:** Clear validation feedback, UTC/local date handling so users select dates in their local time zone without off-by-one UTC bugs, and graceful handling of `409 Conflict` responses on edit.

---

## Testing Requirements

Include automated tests demonstrating how you verify critical behavior:

- **Backend Unit Tests:** Domain rules, validation invariants, overdue calculation, and authentication/token service logic.
- **Backend Integration Tests:** End-to-end API tests (e.g., via `WebApplicationFactory<Program>` against SQL Server or Testcontainers) verifying user isolation (User A cannot read/update/delete User B's tasks), server-side filtering/pagination, concurrency conflicts (`409`), and `ProblemDetails` error responses.
- **Frontend Tests (Recommended):** Key component or flow tests (e.g., Vitest + React Testing Library) covering form validation, task list filtering, or auth guard behavior.

---

## Bonus Enhancements (Optional)

If time permits, choose high-leverage additions such as:

- **Docker Compose Setup:** Single-command startup (`docker compose up`) orchestrating SQL Server, the ASP.NET Core API, and the React frontend.
- **Structured Logging & Health Checks:** Serilog / structured logs with correlation IDs and `/health` readiness checks verifying SQL Server connectivity.
- **Idempotency Keys:** `Idempotency-Key` header support on `POST /api/tasks` to prevent duplicate task creation on network retries.
- **Soft Delete & Audit Trail:** Soft-deleted tasks with global query filters and audit timestamps.

---

## Suggested Project Structure

### Backend

```text
TaskManagement/
├── src/
│   ├── TaskManagement.Api/            # Controllers, Middleware, Exception Handlers, DI setup
│   ├── TaskManagement.Application/    # Services, DTOs, Validators, Interfaces
│   ├── TaskManagement.Domain/         # Entities, Enums, Domain Exceptions/Rules
│   └── TaskManagement.Infrastructure/ # EF Core DbContext, Entity Configurations, Migrations, Auth/Token Providers
└── tests/
    ├── TaskManagement.UnitTests/
    └── TaskManagement.IntegrationTests/
```

*(A clean single-project layered structure is also acceptable if project boundaries and dependencies remain well-organized.)*

### Frontend

```text
src/
├── api/          # Axios instance, interceptors, typed API clients
├── components/   # Reusable UI, form, and feedback components
├── context/      # Auth state & token lifecycle management
├── hooks/        # Debounce, pagination, query state hooks
├── layouts/      # Authenticated & public route layouts
├── pages/        # Login, Register, Dashboard, TaskList, TaskForm
├── routes/       # ProtectedRoute & router configuration
└── types/        # Shared TypeScript interfaces & ProblemDetails types
```

---

## Evaluation Criteria

| Category | Weight | What We Look For |
| :--- | :---: | :--- |
| **Architecture & Code Quality** | 20% | Clean separation of concerns, SOLID design, maintainable abstractions, no fat controllers |
| **ASP.NET Core & API Design** | 15% | REST conventions, `ProblemDetails` error handling, validation pipeline, Swagger/OpenAPI |
| **Entity Framework Core & SQL** | 15% | SQL-side filtering/pagination/aggregation, `AsNoTracking()`, indexing, migrations, `RowVersion` concurrency |
| **Authentication & Security** | 15% | Short-lived JWT + refresh token rotation, strict user ownership isolation, secure password hashing |
| **NextJS & TypeScript Engineering** | 15% | Strong typing, clean state/data fetching, Axios refresh interceptor, local-to-UTC date handling |
| **Automated Testing** | 10% | Meaningful unit and integration tests covering ownership isolation, rules, and failure modes |
| **UI/UX & Resilience** | 5% | Responsive layout, loading/empty/error states, clear validation and conflict messaging |
| **Git Hygiene & Documentation** | 5% | Atomic commits, `appsettings.example.json`, clear setup steps, and architecture notes |

---

## Deliverables

Submit a GitHub repository containing:

1. **Backend Solution** (`src/` and `tests/`)
2. **Frontend Application**
3. **EF Core Migrations**
4. **`appsettings.example.json`** (and `.env.example` for frontend) with no committed secrets
5. **Updated `README.md`** including:
   - Local setup and test execution instructions
   - **Architectural Decisions & Trade-Offs** (brief notes on auth/token storage, concurrency handling, indexing choices, and what you would improve next for production scale)
