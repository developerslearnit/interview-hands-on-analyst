# ASP.NET Core Full Stack Developer Assessment

## Overview

Welcome!

This assessment is designed to evaluate your ability to build a small full-stack web application using **ASP.NET Core** and **React**.

We are interested in how you structure your code, solve problems, and implement a complete application—not just whether every feature is finished.

---

# Scenario

Your company has been asked to build an **Employee Task Management System**.

Employees should be able to create and manage their daily tasks through a web application.

The application should support:

- User Registration
- User Login
- Task Management (CRUD)
- Search & Filtering
- Dashboard Statistics

---

# Technology Stack

## Backend

- ASP.NET Core 8 or later
- Entity Framework Core
- SQL Server
- JWT Authentication

## Frontend

- React
- TypeScript (preferred)
- React Router
- Axios
- Any CSS Framework

Examples:

- Tailwind CSS
- Bootstrap
- Material UI

---

# Functional Requirements

## 1. Authentication

Users should be able to:

- Register
- Login

Each user should only have access to their own tasks.

### User Fields

| Field | Type |
|--------|------|
| Full Name | string |
| Email | string |
| Password | string |

Passwords must be securely hashed.

---

## 2. Task Management

Authenticated users should be able to:

- Create Task
- View All Tasks
- View Task Details
- Update Task
- Delete Task

### Task Fields

| Field | Type |
|--------|------|
| Id | Guid |
| Title | string |
| Description | string |
| Due Date | DateTime |
| Priority | Low / Medium / High |
| Status | Pending / In Progress / Completed |
| Created Date | DateTime |

---

## 3. Search & Filter

Implement:

- Search by task title
- Filter by task status

Example:

```
Pending
Completed
In Progress
```

---

## 4. Dashboard

Display:

- Total Tasks
- Pending Tasks
- Completed Tasks
- Overdue Tasks

---

# Backend API Requirements

## Authentication

```
POST /api/auth/register

POST /api/auth/login
```

---

## Tasks

```
GET    /api/tasks

GET    /api/tasks/{id}

POST   /api/tasks

PUT    /api/tasks/{id}

DELETE /api/tasks/{id}
```

Optional:

```
GET /api/tasks?status=Completed

GET /api/tasks?search=meeting
```

---

# Database

Use Entity Framework Core Code First.

Requirements:

- Create migrations
- Seed sample data (optional)

---

# Frontend Pages

Create the following pages.

## Login

- Email
- Password

---

## Register

- Full Name
- Email
- Password

---

## Dashboard

Display summary statistics.

---

## Task List

Display tasks in a table or cards.

Each task should support:

- Edit
- Delete

---

## Create Task

A form that allows users to create tasks.

---

## Edit Task

Allow updating an existing task.

---

# Validation

Implement validation both on the backend and frontend.

Examples:

- Title is required
- Email must be valid
- Password minimum length is 6 characters
- Due date cannot be in the past

Display validation errors clearly to the user.

---

# Bonus Features (Optional)

Choose any of the following:

- Pagination
- Sorting
- Loading indicators
- Dark Mode
- Unit Tests
- Docker Support
- Swagger
- Refresh Tokens
- Soft Delete
- Global Exception Middleware
- Logging
- Email Notification
- Responsive Design

---

# Suggested Project Structure

## Backend

```
TaskManagement.Api
│
├── Controllers
├── Models
├── DTOs
├── Services
├── Repositories
├── Data
├── Middleware
├── Authentication
└── Migrations
```

---

## Frontend

```
src
│
├── pages
├── components
├── services
├── hooks
├── layouts
├── routes
└── types
```

---

# Evaluation Criteria

| Category | Weight |
|------------|--------|
| ASP.NET Core Fundamentals | 20% |
| Entity Framework Core | 15% |
| API Design | 10% |
| Authentication & Authorization | 15% |
| React Fundamentals | 15% |
| State Management | 5% |
| UI/UX | 5% |
| Code Quality | 10% |
| Git Usage | 5% |

---

# Deliverables

Submit a GitHub repository containing:

- Backend Project
- Frontend Project
- README
- EF Core Migrations
- appsettings.example.json
- Optional screenshots

---

# Good Luck!

We are excited to review your submission.

Focus on writing clean, maintainable, and well-structured code.