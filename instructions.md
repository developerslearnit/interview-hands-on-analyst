# Senior Developer Assessment Instructions

Thank you for participating in this technical assessment.

This exercise evaluates your individual engineering judgment, architecture discipline, debugging rigor, and ability to build maintainable software under time constraints.

## Time Limit & Scope Triage

* **Target time limit:** **3 hours** (do not spend days over-engineering).

* **Prioritize a working core over extras:** Deliver a clean, runnable vertical slice with solid authentication, resource isolation, error handling, and key tests before adding optional enhancements.

* **Document what you deferred:** If you run out of time on a feature or refinement, note what you skipped and how you would build it next.

## Prerequisites

Ensure your local environment includes:

* **.NET SDK 8 or later**

* **Node.js (LTS)**

* **SQL Server** (local instance, container, or SQL Server Express / LocalDB)

* **Git**

## Rules & Strict No-AI Policy

* **No AI-assisted coding tools:** While we value AI-assisted development in day-to-day workflows, **the use of AI coding assistants, code generators, or LLMs (such as ChatGPT, Claude, GitHub Copilot, Cursor, Gemini, etc.) is strictly prohibited for this assessment**. Our goal is to evaluate your foundational engineering strengths, problem-solving approach, and unaided coding ability.

* **Disable AI IDE extensions:** Please disable inline autocomplete and AI chat extensions in your editor before starting the exercise.

* **Build it yourself:** Do not copy an existing project, boilerplate repository, or solution template from another source.

* **Allowed resources:** You may consult official framework/language documentation (e.g., Microsoft Learn, MDN, React docs, Stack Overflow for standard API lookups) and use standard open-source NuGet and npm packages appropriate to the stack.

* **Full ownership in review:** You must be able to walk through your code line by line, explain why you chose your design, and diagnose bugs or edge cases during the live technical interview.

## Git & Commit Standards

Maintain a clean, readable Git history throughout the assessment:

* Commit in logical, focused increments rather than one massive initial commit.

* Keep commits scoped to a single concern (setup, schema/migrations, auth, task endpoints/queries, UI, tests, docs).

Example commit progression:

```
chore: initialize backend solution and frontend app
feat(db): add EF Core models, indexes, and initial migration
feat(auth): implement registration, login, and token handling
feat(tasks): add user-scoped task CRUD, filtering, and concurrency checks
feat(ui): build auth views, dashboard, and task management screens
test: add unit and integration tests for auth and task isolation
docs: add setup guide, architecture trade-offs, and assumptions
```

## Engineering & Code Quality Expectations

We evaluate how you structure code for clarity, safety, and long-term maintenance:

* **Clear boundaries:** Separate transport/HTTP concerns, application/business logic, persistence, and domain rules instead of putting business logic and EF queries directly inside controllers or components.

* **Explicit error handling:** Use centralized exception handling and consistent error responses (such as `ProblemDetails`) rather than swallowing errors or leaking raw stack traces.

* **Authoritative validation:** Validate inputs cleanly on the server and mirror key checks in the UI with clear user feedback.

* **Timezone & state discipline:** Handle dates/time zones explicitly and protect shared state against accidental overwrites.

* **Automated verification:** Include unit and/or integration tests covering core business rules, authorization/ownership boundaries, and error cases.

## Security & Secret Hygiene

Follow baseline application security practices:

* Hash passwords with a strong slow hashing algorithm (`PasswordHasher<T>`, Argon2id, or BCrypt).

* Enforce authentication and strict **per-user data isolation** on every task endpoint.

* Validate and sanitize inputs; avoid raw SQL string interpolation.

* **Never commit secrets:** Do not commit API keys, signing secrets, production connection strings, `.env` files with credentials, or `appsettings.Development.json` containing secrets.

* Provide `appsettings.example.json` (and `.env.example` if needed) with safe placeholder values and verify `.gitignore` excludes sensitive or build artifacts.

## Recommended Repository Layout

Keep the repository easy to navigate and run:

```
repo-root/
├── backend/          # ASP.NET Core solution (API, application/domain/data layers, tests)
├── frontend/         # React + TypeScript application
├── .gitignore
└── README.md
```

## README Requirements

Your root `README.md` must include:

1. **Setup & Run Instructions:** Exact commands to configure settings, run migrations, start the backend and frontend, and run automated tests.

2. **Tech Stack & Key Packages:** Brief overview of libraries and why they were chosen.

3. **Architecture & Trade-Offs:** Key design choices (auth/token flow, data access/indexing, concurrency/error handling) and trade-offs made under the 3-hour limit.

4. **Assumptions & Deferred Work:** Explicit assumptions (e.g., time zones, validation rules) and any features deferred due to the time limit.

## Submission Checklist

Before submitting your GitHub repository URL, confirm:

* [ ] Repository is accessible to the reviewers.

* [ ] All work was completed independently without AI coding tools or code generators.

* [ ] Backend builds cleanly and EF Core migrations apply to a fresh database.

* [ ] Frontend installs and builds without TypeScript or bundler errors.

* [ ] Automated tests pass (`dotnet test` and frontend tests if included).

* [ ] No secrets, tokens, or credentials exist anywhere in the repo or commit history.

* [ ] `README.md` accurately reflects the current state of the code.

## During the Technical Review

Be ready to discuss:

* Why you structured your layers, folders, and components the way you did.

* How authentication, authorization, and task ownership isolation work end to end.

* How EF Core queries, indexes, dates, and concurrency/error paths behave under edge cases.

* What trade-offs you made within the 3-hour limit and what you would improve in production.

## Practical Tips

* **Start with a thin vertical slice:** Get health/auth/database connectivity working early before building every screen.

* **Keep complexity proportional:** Favor clear, idiomatic code over clever abstractions or premature patterns.

* **Test the tricky paths:** Verify unauthorized access, invalid input, missing records, and concurrency/edge cases—not just happy paths.

Good luck—we look forward to reviewing your code and discussing your engineering choices.
