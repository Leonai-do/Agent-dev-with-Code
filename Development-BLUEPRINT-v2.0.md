# The Comprehensive Software Development Blueprint v2.0

## A Unified Framework for Multi-Stack Development

**Document Version:** 2.0.0  
**Last Updated:** November 14, 2025  
**Status:** Official Constitution for All SWE Work  
**Maintainer:** Software Development Team

---

## Executive Summary

This document is the **definitive, single source of truth** for all software development work across your organization. It synthesizes your existing Constitution (v1.0.0), introduces Spec-Driven Development (SDD) as a foundational lifecycle process, and establishes a **problem-type taxonomy** that maps each class of software challenge to its optimal technology stack and architectural patterns.

**Scope:** This blueprint is **globally mandatory** for all projects and services. Deviations require explicit ADR (Architectural Decision Record) entries in each project's `decisions.md` file.

---

## Table of Contents

1. [Part 1: Foundational Principles](#part-1-foundational-principles)
2. [Part 2: The Development Lifecycle (Spec-Driven + TDD)](#part-2-the-development-lifecycle)
3. [Part 3: Problem-Type Taxonomy & Tech Stack Selection](#part-3-problem-type-taxonomy)
4. [Part 4: Immutable Rules of Engagement](#part-4-immutable-rules)
5. [Part 5: Technology Stack Details](#part-5-technology-stack-details)
6. [Part 6: Architectural Patterns & Clean Architecture](#part-6-architectural-patterns)
7. [Part 7: Code Style & Formatting Standards](#part-7-code-style)
8. [Part 8: CI/CD Pipeline & Operational Excellence](#part-8-cicd-pipeline)
9. [Part 9: Testing Strategy & Quality Assurance](#part-9-testing-strategy)
10. [Part 10: Tooling, IDE & Development Environment](#part-10-tooling-environment)
11. [Appendix A: Technology Decision Matrix](#appendix-a-matrix)
12. [Appendix B: Project Templates](#appendix-b-templates)

---

## Part 1: Foundational Principles

### 1.1 The "-ilities" (Architecture Pillars)

All systems, regardless of tech stack or problem type, **must be designed around these non-functional requirements:**

- **Modularity & Decoupling:** High cohesion within modules, low coupling between them. Enable independent testing, deployment, and scaling.
- **Scalability:** Systems must handle growth in data volume, user concurrency, and feature complexity without rearchitecting.
- **Performance:** Measured explicitly; budgets are enforced as first-class requirements, not afterthoughts.
- **Resiliency & Fault Tolerance:** Graceful degradation on partial failures; timeouts, retries, circuit breakers on external dependencies.
- **Security:** Least privilege, defense in depth, secure-by-default. Never trust user input; always validate.
- **Maintainability:** Code must be readable, testable, and evolvable. Future developers (including future you) must understand intent quickly.
- **Observability:** Structured logging, metrics, distributed tracing. If it doesn't emit signals, it doesn't exist in production.

### 1.2 API-First Design Principle

**The API contract is the most critical artifact.** Design it before implementing:

- Define all endpoints (REST/GraphQL), request/response schemas, error codes, and authentication/authorization rules **up front**.
- Use **OpenAPI (Swagger)** for REST APIs and **GraphQL SDL** for GraphQL services; treat these as contracts.
- Generate **TypeScript types** and documentation from the spec automatically; the spec is the source of truth.
- **Change the spec only via ADR** when business requirements evolve.
- **Never implement features** that aren't reflected in the API spec.

### 1.3 Clean Architecture Mandate

All services and applications **must follow Clean Architecture principles:**

- **Domain Layer (Core):** Business logic, entities, value objects—zero dependency on frameworks or external libraries.
- **Application Layer:** Use cases, orchestration, validation. Depends on domain only.
- **Infrastructure Layer:** Frameworks, databases, external APIs, HTTP clients. Depends on domain and application.
- **Adapter Layer:** Convert between external formats and internal models. Enable swappable implementations (e.g., swap PostgreSQL for MongoDB, REST client for GraphQL, Redis adapter for in-memory cache).

**Key benefit:** Core business logic is testable without spinning up databases, external APIs, or full frameworks.

### 1.4 Determinism & Reproducibility

All systems **must be deterministic** by design:

- **No unseeded randomness** in critical paths; use seeded random generators for testing.
- **Deterministic IDs:** ULID or UUID v5 (namespace + hash), never auto-increment for distributed systems.
- **Stable ordering:** Ensure results are consistent across runs (sort by deterministic fields).
- **Reproducible builds:** Pinned dependencies, locked versions, multi-stage Docker builds with deterministic layer caching.

**Why:** Reproducibility enables reliable testing, debugging, and auditing. Non-deterministic behavior introduces flakes and makes root-causing issues nearly impossible.

---

## Part 2: The Development Lifecycle (Spec-Driven + TDD)

### 2.1 The Spec-Driven Development (SDD) Framework

**Spec-Driven Development is the foundation of all work.** It precedes and sits _above_ TDD:

#### Phase 0: Intake & Refinement

1. **Accept a GitHub Issue** (every change must start here).
2. **Clarify the goal** through conversation or requirements gathering.
3. **Write a minimal PRD or FR list** that includes:
   - Problem statement and success criteria.
   - User stories (As a `<role>`, I want `<goal>` so that `<reason>`).
   - Acceptance criteria (When `<condition>`, Then `<system>` SHALL `<behavior>`).
   - Edge cases and error scenarios.

#### Phase 1: Design & Specify

1. **Write the specification document** (`docs/requirements.md` or equivalent):

   - High-level overview of the feature.
   - Functional requirements (FR-001, FR-002, ...) linked to user stories.
   - Non-functional requirements (latency, throughput, consistency).
   - API contract (endpoints, request/response shapes, error codes).
   - Data model (entities, relationships, constraints).
   - Assumptions and open questions.

2. **Review the spec** with stakeholders and document decisions in `decisions.md` (ADR-XXX).

3. **Specification artifacts** become part of the repo, versioned alongside code:
   ```
   docs/
   ├── requirements.md        # PRD / FR list
   ├── api-spec.openapi.yaml  # REST API spec (or GraphQL SDL)
   ├── data-model.md          # Entity/schema definitions
   ├── decisions.md           # ADRs (Architectural Decision Records)
   └── architecture.md        # High-level design diagram / text
   ```

#### Phase 2: Planning

1. **Create `docs/plan.md`** that breaks requirements into **testable, implementable tasks:**

   - Group tasks into **phases** (e.g., Core Entities → API Layer → UI Integration).
   - Each task should be completable in 1–4 hours.
   - Link each task explicitly to related FRs.
   - Identify dependencies and risks.

2. **Create test specs** (`tests/[feature].spec.md`) that outline what tests must exist and what they verify, mapped 1:1 to FRs.

#### Phase 3: Implementation (TDD-First)

1. **Write failing tests first** (TDD cycle):

   - Create test file(s) with failing tests for each task.
   - Use **TEST-XXX IDs** tied to FR-XXX.
   - Tests should verify contract, not implementation detail.

2. **Implement minimal code** to make tests pass (Red → Green → Refactor).

3. **Ensure all tests pass locally** before committing.

#### Phase 4: Integration & Validation

1. **Lint → Test → Build → Deploy** gates (immutable CI/CD pipeline).
2. **Update spec** if implementation discovers gaps or edge cases.
3. **Write ADRs** for any deviations from the plan.

#### Phase 5: Documentation & Release

1. **README.md** reflects current state and usage.
2. **API documentation** auto-generated from spec.
3. **CHANGELOG.md** documents user-facing changes.
4. **decisions.md** updated with any new ADRs.

**Why Spec-Driven First?**

- Surfaces assumptions and ambiguities before coding.
- Prevents "I thought you meant X" problems mid-sprint.
- Spec becomes the shared source of truth across teams.
- Enables parallel work (backend spec → frontend mocks, database schema → ORM models).
- Reduces rework because the contract is locked down early.

### 2.2 Test-Driven Development (TDD) Process

**TDD is the code-level implementation discipline within the SDD framework:**

```
Red → Green → Refactor → Repeat
```

#### The Cycle

1. **Red:** Write a **failing test** that describes the expected behavior.

   - Test should use domain language, not implementation details.
   - Focus on **what**, not **how**.
   - Example:
     ```python
     def test_transfer_between_accounts_deducts_from_source():
         source = Account(balance=100)
         destination = Account(balance=50)
         source.transfer(destination, 30)
         assert source.balance == 70
         assert destination.balance == 80
     ```

2. **Green:** Write **minimal code** to make the test pass.

   - Don't over-engineer; just make it pass.
   - Example:
     ```python
     class Account:
         def __init__(self, balance):
             self.balance = balance
         def transfer(self, dest, amount):
             self.balance -= amount
             dest.balance += amount
     ```

3. **Refactor:** **Improve the code** without changing behavior.

   - Extract functions, consolidate logic, improve naming.
   - Ensure all tests still pass.
   - Example: Add validation, error handling, type hints.

4. **Repeat** for the next behavior.

#### Test Structure

- **Unit tests:** Fast, isolated, test a single behavior. Run 1000+ per second.
- **Integration tests:** Slower, test layers together (e.g., API + database). Run 100s per second.
- **E2E tests:** Slowest, test full user workflows. Run 10s per second. Use sparingly.

**Test Pyramid (Recommended Ratio):**

```
        ▲ E2E Tests (10-15%)
       /\
      /  \
     /    \
    /      \ Integration Tests (20-30%)
   /________\
  |          | Unit Tests (60-70%)
```

#### When TDD Is Hard

- **UI components:** Use presentational patterns to isolate logic; test selectors, events, callbacks separately.
- **Database:** Use in-memory adapters (SQLite in-memory, mock repositories) for unit tests; integration tests use real DB.
- **External APIs:** Mock with stubs/fakes; record real responses for regression tests.
- **Asynchronous code:** Use async/await patterns; test with timeouts and deterministic clock/timers.

### 2.3 Combined SDD + TDD Workflow Example

**Feature: User Registration**

**Step 1: Write Spec (docs/requirements.md)**

```markdown
# User Registration Feature

## FR-001: Register with Email & Password

As a new user, I want to register with an email and password so I can access the platform.

### Acceptance Criteria

- WHEN user submits email and password via POST /api/v1/auth/register
- THEN the system SHALL validate the email format
- AND the system SHALL validate the password (min 8 chars, 1 uppercase, 1 number)
- AND the system SHALL hash the password using bcrypt with salt rounds 12
- AND the system SHALL store the user in the database
- AND the system SHALL return a 201 Created response with user ID
- AND the system SHALL send a confirmation email

## FR-002: Prevent Duplicate Registrations

- WHEN user submits an email that already exists
- THEN the system SHALL return a 409 Conflict with error message "Email already registered"

## Error Scenarios

- Invalid email format → 400 Bad Request
- Password too weak → 400 Bad Request
- Database error → 500 Internal Server Error (log stack trace, return generic error)
```

**Step 2: Write Plan (docs/plan.md)**

```markdown
# Implementation Plan: User Registration

## Phase 1: Domain Layer

- [ ] 1.1 Create User domain entity with email and password fields
- [ ] 1.2 Add password validation logic (min 8, uppercase, number)
- [ ] 1.3 Add email validation logic

## Phase 2: Application Layer

- [ ] 2.1 Create RegisterUserUseCase service
- [ ] 2.2 Implement bcrypt hashing

## Phase 3: API Adapter

- [ ] 3.1 Create POST /api/v1/auth/register endpoint
- [ ] 3.2 Add request/response schema validation

## Phase 4: Persistence Layer

- [ ] 4.1 Create User repository with save() method
- [ ] 4.2 Add email uniqueness index to database

## Phase 5: Testing

- [ ] 5.1 Integration test: successful registration
- [ ] 5.2 Integration test: duplicate email rejection

## Phase 6: Documentation

- [ ] 6.1 Update API spec
- [ ] 6.2 Add README section on authentication
```

**Step 3: Write Failing Tests (tests/auth/registration.spec.py)**

```python
# TEST-001: Domain validation
def test_create_user_with_valid_credentials():
    user = User.create(email="alice@example.com", password="SecurePass123")
    assert user.email == "alice@example.com"
    assert user.password_hash != "SecurePass123"  # Must be hashed

def test_reject_weak_password():
    with pytest.raises(ValueError, match="Password must be at least"):
        User.create(email="alice@example.com", password="weak")

def test_reject_invalid_email():
    with pytest.raises(ValueError, match="Invalid email format"):
        User.create(email="not-an-email", password="SecurePass123")

# TEST-002: Use case
def test_register_user_successfully(db):
    use_case = RegisterUserUseCase(user_repo=UserRepository(db))
    user = use_case.execute(email="bob@example.com", password="SecurePass123")
    assert user.id is not None
    assert user.email == "bob@example.com"

def test_reject_duplicate_registration(db):
    use_case = RegisterUserUseCase(user_repo=UserRepository(db))
    use_case.execute(email="charlie@example.com", password="SecurePass123")
    with pytest.raises(DuplicateEmailError):
        use_case.execute(email="charlie@example.com", password="SecurePass123")

# TEST-003: API contract
def test_register_endpoint_returns_201(client):
    response = client.post("/api/v1/auth/register", json={
        "email": "dave@example.com",
        "password": "SecurePass123"
    })
    assert response.status_code == 201
    assert response.json()["user"]["id"] is not None
    assert response.json()["user"]["email"] == "dave@example.com"
```

**Step 4: Implement (Green phase)**

```python
# domain/user.py
class User:
    def __init__(self, email: str, password_hash: str):
        if not self._is_valid_email(email):
            raise ValueError("Invalid email format")
        self.email = email
        self.password_hash = password_hash

    @staticmethod
    def create(email: str, password: str) -> "User":
        if len(password) < 8 or not re.search(r'[A-Z]', password) or not re.search(r'\d', password):
            raise ValueError("Password must be at least 8 chars with 1 uppercase and 1 number")
        hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt(rounds=12))
        return User(email, hashed.decode())

    @staticmethod
    def _is_valid_email(email: str) -> bool:
        return re.match(r'^[\w\.-]+@[\w\.-]+\.\w+$', email) is not None

# application/register_user_use_case.py
class RegisterUserUseCase:
    def __init__(self, user_repo: UserRepository, email_service: EmailService):
        self.user_repo = user_repo
        self.email_service = email_service

    def execute(self, email: str, password: str) -> User:
        if self.user_repo.find_by_email(email):
            raise DuplicateEmailError(f"Email {email} already registered")
        user = User.create(email, password)
        self.user_repo.save(user)
        self.email_service.send_confirmation(user.email)
        return user

# api/handlers/auth.py
from fastapi import APIRouter, HTTPException

router = APIRouter(prefix="/api/v1/auth", tags=["auth"])

@router.post("/register", status_code=201)
async def register(request: RegisterRequest, use_case: RegisterUserUseCase = Depends()):
    try:
        user = use_case.execute(request.email, request.password)
        return {"user": {"id": user.id, "email": user.email}}
    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))
    except DuplicateEmailError as e:
        raise HTTPException(status_code=409, detail=str(e))
```

**Step 5: Commit with Spec-Linked Message**

```
feat(auth): add user registration endpoint

- Implement User domain entity with email/password validation
- Add RegisterUserUseCase for business logic
- Add POST /api/v1/auth/register endpoint
- Ensure bcrypt hashing with 12 salt rounds

Linked to: FR-001, FR-002
Tests: TEST-001, TEST-002, TEST-003
[Test-Tier:2]  # Core business logic, moderate scope
```

---

## Part 3: Problem-Type Taxonomy & Tech Stack Selection

### 3.1 Problem Types & Default Stacks

| Problem Type                         | Primary Use Case                                   | Default Frontend                                           | Default Backend                                                                | CMS/Content                                        | Comments                                                                |
| ------------------------------------ | -------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------- | ----------------------------------------------------------------------- |
| **Web Application**                  | Interactive, app-like SPA/SSR                      | NextJS 15+ with React + TypeScript + Vite                  | FastAPI + PostgreSQL                                                           | N/A                                                | Choose NextJS for dynamic apps, Astro for content-heavy.                |
| **Content-Heavy Website**            | Marketing, docs, blogs (static/minimal JS)         | **Astro** + islands (optional React/Vue for interactivity) | FastAPI REST or Strapi headless                                                | WordPress + wpGraphQL OR Strapi                    | Use Astro for <100 kB JS bundle; pair with CMS for editorial workflows. |
| **Mobile Application**               | iOS/Android (native experience)                    | **Flutter** (Dart)                                         | FastAPI for Python; NodeJS Express/Fastify if JS code-sharing desired          | N/A (if standalone); Strapi if content-driven      | Flutter enables single codebase for iOS/Android + desktop.              |
| **Desktop Application**              | Windows/macOS/Linux native client                  | **Flutter Desktop** OR Electron + React                    | FastAPI or NodeJS                                                              | N/A                                                | Flutter for consistent cross-platform UI; Electron for web-tech reuse.  |
| **Agentic AI Tool / LLM Service**    | Agent orchestration, RAG, inference                | NextJS (for UI dashboards)                                 | **FastAPI** + LangGraph + Vector DB (Milvus) + Ollama/OpenAI                   | N/A (if data-heavy, use Strapi for knowledge base) | Python ecosystem critical for AI; FastAPI scales for LLM calls.         |
| **Headless CMS / Content Platform**  | Content modeling & delivery for multiple frontends | N/A (headless)                                             | **Strapi 5** (Node-based, TypeScript, GraphQL + REST) OR WordPress + wpGraphQL | **Strapi 5** or **WordPress**                      | Strapi for custom models + plugins; WordPress for ecosystem + plugins.  |
| **Learning Management System**       | Education, training, online courses                | Custom React app OR Moodle LMS UI                          | **Moodle 5.0** with AI support OR FastAPI + Moodle plugin architecture         | **Moodle** (integrated)                            | Moodle for out-of-box LMS; extend with plugins.                         |
| **Real-Time Collaboration**          | Live editing, notifications, presence              | NextJS or React (with WebSocket)                           | **NodeJS** (Socket.io, Fastify) + Redis (pub/sub)                              | N/A                                                | NodeJS shines for event-driven, real-time apps; Celery too heavy.       |
| **Data Pipeline / Batch Processing** | ETL, scheduled jobs, async work                    | N/A (internal tools only)                                  | **FastAPI + Celery + Redis** OR **NodeJS + Bull**                              | N/A                                                | FastAPI + Celery for heavy Python workloads; Bull for Node.             |
| **Public API / Microservice**        | RESTful or GraphQL API for external consumers      | N/A                                                        | **FastAPI** (REST) or **Strapi** (GraphQL) or **NodeJS** (mixed)               | N/A (if internal content)                          | Choose REST for simplicity + caching; GraphQL for flexibility.          |

### 3.2 Stack Selection Flowchart

```
START: New Project/Feature
  ↓
[Is it primarily content-driven (blogs, docs, marketing)?]
  YES → Use Astro (frontend) + WordPress/Strapi (CMS backend)
  NO → Continue
  ↓
[Does it require rich interactivity (forms, real-time, state)?]
  YES → NextJS (web) or Flutter (mobile/desktop)
  NO → Continue (likely static/marketing)
  ↓
[Is it mobile-first?]
  YES → Flutter (cross-platform) or React Native alternative
  NO → Web or desktop → Continue
  ↓
[Is it AI/agentic (LLM, RAG, agents)?]
  YES → FastAPI backend + NextJS/React frontend for dashboard
  NO → Continue
  ↓
[Is it real-time (chat, collaboration, live sync)?]
  YES → NodeJS (Fastify) + Socket.io + Redis pub/sub
  NO → Continue
  ↓
[Does it have complex business logic (domain-heavy)?]
  YES → FastAPI (Python for math, science, data) OR NextJS if full-JS desired
  NO → Continue
  ↓
[Is it a simple CRUD app or API?]
  YES → FastAPI (REST) with PostgreSQL OR Strapi (headless CMS)
  NO → Escalate to architect
  ↓
END: Selection complete; proceed to API-First spec phase
```

### 3.3 Technology Decision Matrix

See **Appendix A** for detailed matrix including performance, learning curve, and trade-offs.

---

## Part 4: Immutable Rules of Engagement

These rules apply **globally** to all projects under this Constitution.

### 4.1 Development Environment

- **All commands, scripts, and development activities MUST execute within WSL2 Ubuntu (Linux subsystem for Windows).**

  - WSL2 ensures consistency, avoids Windows path issues, and uses native Linux tooling.
  - IDE integration: Use VSCode or Cursor on Windows to connect to WSL2 backend.

- **Primary IDE: Cursor.**
  - Cursor provides integrated AI assistance, real-time linting, and formatting.
  - All formatting and linting tools (ruff, ESLint, Prettier, Tailwind CSS) must be integrated into Cursor for real-time feedback.
  - Alternative: VSCode with equivalent extensions is acceptable, but Cursor is preferred.

### 4.2 Issue-First Workflow (GitHub)

- **All work begins with a GitHub Issue.**

  - Issue title: `[TYPE] Brief description` (e.g., `[feat] user registration`, `[fix] optimize diff algorithm`).
  - Issue body: problem statement, acceptance criteria, links to related issues.
  - Issue is the "source of truth" for scope and success criteria.

- **Branching convention:** Create a branch from `main` with name `<type>/<issue-number>-<slug>`.

  - Example: `feat/142-user-registration`, `fix/88-memory-leak`, `docs/95-api-guide`.
  - Branch must be tied to a GitHub Issue number.

- **Pull Requests must use the standardized PR template** (see Section 4.7).

### 4.3 Test-Driven Development (Mandatory)

- **All new code MUST be developed test-first (TDD).**

  - Write failing test(s) before implementation.
  - Tests must pass before merging.
  - Existing tests must not be broken.

- **Test coverage:**

  - Aim for >80% coverage on critical domains.
  - 100% coverage of business logic and error paths.
  - UI/presentation layers can have lower coverage (>60%) but must test interactions and state changes.

- **Test naming & organization:**
  - Use `test_<function_or_feature>_<scenario>` naming (e.g., `test_user_registration_with_valid_email`).
  - Organize tests by feature or layer (e.g., `tests/auth/`, `tests/api/`, `tests/domain/`).

### 4.4 Conventional Commits & Commit Messages

All commits **MUST follow Conventional Commits** specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`.

**Example:**

```
feat(auth): add email verification flow

- Implement email verification token generation using JWT
- Add POST /api/v1/auth/send-verification-email endpoint
- Add GET /api/v1/auth/verify-email?token=<token> endpoint
- Send verification email via SES

Closes #142
[Test-Tier:2]
```

**Mandatory suffix:** `[Test-Tier:X]` where X ∈ {0, 1, 2, 3}:

- **Tier 0:** No tests added/changed (docs, config, infra). Should be rare.
- **Tier 1:** Only unit tests (<10 tests, <100 LOC); low-risk changes.
- **Tier 2:** Mix of unit and integration tests; moderate-risk business logic.
- **Tier 3:** Comprehensive tests across domain, application, API layers; high-risk or architectural changes.

### 4.5 CI/CD Pipeline (Mandatory, Immutable Order)

The path to production is a strict sequence of gates that **cannot be skipped or reordered:**

```
Lint → Test → Build → Deploy
```

**Stage 1: Lint**

- Enforce code style and common errors.
- Tools: `ruff` (Python), `ESLint` + `Prettier` (JavaScript/TypeScript).
- **Failure stops the pipeline; cannot merge with lint errors.**

**Stage 2: Test**

- Run all unit and integration tests.
- Minimum coverage threshold must be met.
- **Failure stops the pipeline; cannot merge with failing tests.**

**Stage 3: Build**

- Build Docker image (if containerized).
- Build frontend bundle (if applicable).
- Run type checker (`mypy`, `tsc --noEmit`).
- **Failure stops the pipeline; cannot deploy broken builds.**

**Stage 4: Deploy**

- Tag Docker image with commit SHA and version.
- Push to registry.
- Deploy to staging or production (via CD).
- Run smoke tests post-deployment.

**GitHub Actions Configuration:**

```yaml
name: CI/CD Pipeline
on: [push, pull_request]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Lint
        run: npm run lint
  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Test
        run: npm test -- --coverage
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build
        run: npm run build
  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy
        run: ./scripts/deploy.sh
```

### 4.6 Agent Interaction Protocol

- **Guided Execution:** The AI agent MUST present any command (shell, Docker, etc.) for review before execution.
- **Explicit Approval:** The agent MUST wait for explicit user approval before executing any command.

---

## Part 5: Implementation & Tech Stack Details (The "How")

````

### 4.6 Code Review Standards

Code reviews focus on **logic, architecture, and edge cases**—not style (linters handle that).

**Reviewer's Checklist:**

- Does the code implement the spec correctly?
- Are edge cases and error scenarios handled?
- Does it follow Clean Architecture principles?
- Are there security vulnerabilities?
- Could it be simpler or more performant?
- Are tests adequate and meaningful?
- Is the commit message clear and linked to an issue?

**Author's Responsibility:**

- PR description must explain _why_ the change exists, not just _what_ it does.
- Link to the GitHub Issue and any related ADRs.
- Acknowledge any trade-offs or open questions.

### 4.7 Pull Request Template

**Location:** `.github/pull_request_template.md`

```markdown
## Related Issue

Closes #<issue-number>

## Description

Brief summary of what this PR does and why.

## Type of Change

- [ ] New feature (non-breaking)
- [ ] Bug fix (non-breaking)
- [ ] Breaking change
- [ ] Documentation update

## Changes Made

- Bullet point of changes
- With emphasis on what changed and why

## Testing

- How was this tested? (unit tests, integration tests, manual?)
- Test coverage before/after
- Any edge cases tested?

## Checklist

- [ ] Tests pass locally (`npm test`, `pytest`)
- [ ] Code lints (`npm run lint`, `ruff check`)
- [ ] TypeScript compiles without errors (`tsc --noEmit`)
- [ ] Commit messages follow Conventional Commits + [Test-Tier:X]
- [ ] API spec updated (if applicable)
- [ ] Documentation updated (if applicable)
- [ ] No new console.log or debugger statements
- [ ] No hardcoded secrets, API keys, or credentials

## Screenshots (if UI change)

[Add screenshots of before/after if applicable]

## ADR or Architectural Notes

[Any new ADRs triggered? Any trade-offs?]
````

### 4.8 File Modification Protocol (Surgical Edits)

**NEVER rewrite entire files for small changes.** Default to targeted edits:

1. **For 1–10 line changes:** Use `edit_block` or `replace` operations with minimal context.
2. **For 10–30 line changes:** Use `edit_block` with surrounding context to prevent mismatches.
3. **For 30–100 line changes:** Request confirmation before proceeding; consider breaking into multiple PRs.
4. **For >100 line changes or refactors:** Create a separate refactoring PR with its own test suite and ADR.

**Audit principle:** Every modification must be auditable. If you can't explain the exact change in 2 sentences, it's likely too large.

---

## Part 5: Technology Stack Details

### 5.1 Frontend Stacks

#### A. NextJS 15+ with React + TypeScript (Web Applications)

**When to use:** Interactive single-page apps, dashboards, authenticated portals, real-time interfaces.

**Key characteristics:**

- **Framework:** NextJS 15+ (App Router, Server Components, Incremental Static Regeneration).
- **Language:** TypeScript (strict mode, `noImplicitAny`, `strictNullChecks`).
- **Styling:** Tailwind CSS + custom CSS variables for theming.
- **UI Components:** shadcn/ui for headless, accessible components.
- **State Management:** Zustand for global state; `useState` for local; `useContext` for shared scope.
- **Data Fetching:** NextJS server actions, tRPC (if preferred), or SWR/React Query for client-side.
- **Testing:** Vitest for unit/component tests; Playwright for E2E.

**Project Structure:**

```
nextjs-app/
├── app/                        # NextJS App Router
│   ├── (auth)/                 # Route group
│   │   └── login/page.tsx
│   ├── dashboard/              # Protected routes
│   │   └── layout.tsx
│   └── api/                    # API routes (optional if backend separate)
├── components/
│   ├── ui/                     # Atoms (Button, Input, Card, etc.)
│   ├── composed/               # Molecules (SearchBar, Breadcrumbs)
│   └── features/               # Organisms (UserProfile, Analytics)
├── hooks/                      # Custom React hooks
├── lib/                        # Utilities, helpers, formatters
├── state/                      # Zustand stores
│   ├── auth.store.ts
│   ├── ui.store.ts
│   └── features/
├── types/                      # TypeScript types & interfaces
├── public/                     # Static assets
├── styles/                     # Global styles, Tailwind config
├── tests/                      # Test files (*.test.ts, *.spec.ts)
├── tsconfig.json
├── tailwind.config.js
├── next.config.js
└── package.json
```

**Tailwind CSS + CSS Variables:**

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: "hsl(var(--color-primary) / <alpha-value>)",
        secondary: "hsl(var(--color-secondary) / <alpha-value>)",
      },
    },
  },
};

/* styles/globals.css */
@layer base {
  :root {
    --color-primary: 214 88% 46%;  /* Blue */
    --color-secondary: 160 84% 39%; /* Green */
  }
  [data-theme="dark"] {
    --color-primary: 214 100% 60%;
    --color-secondary: 160 100% 50%;
  }
}
```

**Zustand Store Pattern:**

```typescript
// state/auth.store.ts
import { create } from "zustand";
import { devtools, persist } from "zustand/middleware";

interface AuthState {
  isAuthenticated: boolean;
  user: User | null;
  setUser: (user: User) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>()(
  devtools(
    persist(
      (set) => ({
        isAuthenticated: false,
        user: null,
        setUser: (user) => set({ user, isAuthenticated: true }),
        logout: () => set({ user: null, isAuthenticated: false }),
      }),
      { name: "auth-store" }
    )
  )
);
```

**API Integration Pattern (Server Actions):**

```typescript
// app/actions/auth.ts
"use server";

export async function loginUser(email: string, password: string) {
  try {
    const response = await fetch("http://api.backend/auth/login", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ email, password }),
    });
    if (!response.ok) throw new Error("Login failed");
    const data = await response.json();
    return { ok: true, data };
  } catch (error) {
    return { ok: false, error: error.message };
  }
}
```

#### B. Astro (Content-Heavy Websites)

**When to use:** Marketing sites, documentation, blogs, portfolio sites—anything where static HTML + selective interactivity is desired.

**Key characteristics:**

- **Island Architecture:** HTML by default; JavaScript only where needed (components with `client:load`, `client:idle`, etc.).
- **Build-time rendering:** Pages generated at build time; no client-side hydration overhead.
- **Framework mixing:** Use React, Vue, Svelte in the same Astro project.
- **CMS integration:** Query headless CMS (WordPress + wpGraphQL, Strapi) at build time.
- **Performance:** <5 kB JavaScript by default; 40x faster builds than Gatsby.

**Project Structure:**

```
astro-site/
├── src/
│   ├── pages/                  # File-based routing (.astro, .md, .mdx)
│   │   ├── index.astro
│   │   ├── blog/
│   │   │   └── [slug].astro
│   │   └── api/                # API routes (getStaticPaths)
│   ├── components/
│   │   ├── Card.astro
│   │   └── Counter.tsx         # React island (interactive)
│   ├── layouts/
│   │   └── Base.astro
│   ├── content/
│   │   ├── config.ts           # Content collections schema
│   │   └── blog/
│   │       ├── post-1.md
│   │       └── post-2.md
│   ├── lib/
│   └── styles/
├── astro.config.mjs
├── tailwind.config.js
└── package.json
```

**Content Collections (Type-Safe Content):**

```typescript
// src/content/config.ts
import { defineCollection, z } from "astro:content";

const blog = defineCollection({
  type: "content",
  schema: z.object({
    title: z.string(),
    description: z.string(),
    pubDate: z.date(),
    tags: z.array(z.string()),
  }),
});

export const collections = { blog };

// src/pages/blog/[slug].astro
---
import { getCollection } from "astro:content";

export async function getStaticPaths() {
  const posts = await getCollection("blog");
  return posts.map((post) => ({
    params: { slug: post.slug },
    props: { post },
  }));
}

const { post } = Astro.props;
const { Content } = await post.render();
---

<h1>{post.data.title}</h1>
<Content />
```

**React Island (Interactive Component):**

```astro
<!-- src/components/Counter.astro -->
---
import CounterComponent from "./CounterComponent.tsx";
---

<CounterComponent client:idle />  <!-- Hydrates when idle -->
```

### 5.2 Mobile & Cross-Platform Stacks

#### Flutter (iOS, Android, Desktop, Web)

**When to use:** Cross-platform mobile apps, desktop applications, embedded systems.

**Key characteristics:**

- **Language:** Dart (similar to Java/Kotlin but more expressive).
- **Rendering:** Direct-to-pixel rendering via Skia engine; no platform-specific widgets.
- **Performance:** Compiles to native ARM code; performance near native.
- **Hot Reload:** See changes instantly without restarting.
- **State Management:** Provider, Riverpod, or BLoC pattern.
- **Testing:** Flutter test framework + Mockito for mocks.

**Project Structure:**

```
flutter_app/
├── lib/
│   ├── main.dart                # App entry point
│   ├── screens/                 # Screens (pages)
│   │   ├── home_screen.dart
│   │   └── detail_screen.dart
│   ├── widgets/                 # Reusable widgets
│   ├── models/                  # Data models, state
│   ├── services/                # API clients, repositories
│   ├── providers/               # State management (Riverpod)
│   └── utils/                   # Helpers, constants
├── test/                        # Unit and widget tests
├── integration_test/            # Integration tests
├── pubspec.yaml                 # Dependencies (like package.json)
└── android/ / ios/ / windows/   # Platform-specific code
```

**State Management (Riverpod):**

```dart
// lib/providers/user_provider.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

final userProvider = StateNotifierProvider<UserNotifier, User>((ref) {
  return UserNotifier();
});

class UserNotifier extends StateNotifier<User> {
  UserNotifier() : super(User.empty());

  void setUser(User user) {
    state = user;
  }
}

// Usage in widget
class UserProfile extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final user = ref.watch(userProvider);
    return Text(user.name);
  }
}
```

### 5.3 Backend Stacks

#### A. FastAPI with PostgreSQL (Primary Backend)

**When to use:** Microservices, APIs, AI/LLM backends, data-heavy applications.

**Key characteristics:**

- **Framework:** FastAPI (async, modern, auto-generated OpenAPI docs).
- **Database:** PostgreSQL + SQLAlchemy ORM + Alembic migrations.
- **Async:** Native async/await; non-blocking I/O via `asyncio`.
- **Validation:** Pydantic V2 for request/response validation.
- **Performance:** <100 ms response times typical; 1000+ concurrent connections.
- **Caching:** Redis for session/result caching.
- **Async jobs:** Celery + Redis for background tasks.

**Project Structure:**

```
fastapi_app/
├── app/
│   ├── main.py                 # App initialization, middleware, CORS
│   ├── config.py               # Pydantic Settings (environment config)
│   ├── dependencies.py         # FastAPI dependencies (DB sessions, auth)
│   ├── domain/                 # Domain layer (business logic)
│   │   ├── user.py             # Entities, value objects
│   │   ├── services.py         # Use cases
│   │   └── exceptions.py       # Domain exceptions
│   ├── application/            # Application layer
│   │   ├── dto.py              # Data transfer objects
│   │   └── services.py         # Service layer
│   ├── infrastructure/         # Infrastructure layer
│   │   ├── database.py         # SQLAlchemy session management
│   │   ├── repository.py       # Repository pattern
│   │   └── external/           # External API clients
│   ├── api/                    # API adapters
│   │   ├── routes/
│   │   │   ├── auth.py
│   │   │   └── users.py
│   │   ├── schemas.py          # Pydantic schemas for validation
│   │   └── error_handlers.py
│   ├── migrations/             # Alembic migrations (db schema changes)
│   └── tasks/                  # Celery tasks (background jobs)
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/               # Test fixtures, factories
├── .env                        # Environment variables (not versioned)
├── .env.example                # Template for .env
├── pyproject.toml              # Python project config (dependencies)
├── alembic.ini                 # Alembic config
└── requirements.txt            # Pinned dependencies
```

**Pydantic Configuration & Validation:**

```python
# app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    redis_url: str
    secret_key: str
    debug: bool = False

    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"

settings = Settings()

# app/domain/user.py
from pydantic import BaseModel, EmailStr, Field

class User(BaseModel):
    id: int
    email: EmailStr
    name: str = Field(..., min_length=1, max_length=100)
    is_active: bool = True

    model_config = ConfigDict(from_attributes=True)  # ORM mode
```

**API Endpoints with Error Handling:**

```python
# app/api/routes/users.py
from fastapi import APIRouter, Depends, HTTPException, status

router = APIRouter(prefix="/api/v1/users", tags=["users"])

@router.post("/", status_code=status.HTTP_201_CREATED)
async def create_user(
    user_data: UserCreate,
    db: Session = Depends(get_db),
) -> UserResponse:
    """
    Create a new user.

    **Endpoint Spec (FR-001):**
    - POST /api/v1/users
    - Request: {"email": "user@example.com", "name": "Alice"}
    - Response: 201 {"id": 1, "email": "user@example.com", "name": "Alice"}
    - Error: 409 if email exists; 400 if validation fails
    """
    try:
        user = UserService(db).create(user_data)
        return UserResponse(**user.model_dump())
    except DuplicateEmailError:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="Email already registered",
        )
    except ValueError as e:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=str(e),
        )
```

**Structured JSON Logging:**

```python
# app/logging_config.py
import json
import logging
from datetime import datetime

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "service": "user-service",
            "logger": record.name,
            "message": record.getMessage(),
        }
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        return json.dumps(log_data)

# Configure in main.py
logging.basicConfig(
    level=logging.INFO,
    handlers=[logging.StreamHandler()],
    format="%(message)s",
)
logging.getLogger().handlers[0].setFormatter(JSONFormatter())
```

**Alembic Migrations (Database Schema Changes):**

```bash
# Initialize Alembic
alembic init migrations

# Create migration from model changes
alembic revision --autogenerate -m "add user table"

# Apply migration
alembic upgrade head

# Rollback
alembic downgrade -1
```

**Celery + Redis for Async Tasks:**

```python
# app/tasks/email_tasks.py
from celery import Celery, shared_task
from app.config import settings

celery_app = Celery(broker=settings.redis_url)

@shared_task
def send_welcome_email(user_email: str, user_name: str):
    """Send welcome email to new user."""
    # Email sending logic
    print(f"Sending email to {user_email}")

# Usage in API
from app.tasks import send_welcome_email

@router.post("/users/")
async def create_user(...):
    user = ...
    send_welcome_email.delay(user.email, user.name)  # Async task
    return user
```

#### B. NodeJS with Express/Fastify (JavaScript-Centric Backend)

**When to use:** Full-stack JavaScript projects, real-time apps, when code-sharing with frontend is valuable.

**Key characteristics:**

- **Framework:** Fastify (modern, fast) or Express (mature, extensive ecosystem).
- **Language:** TypeScript (strict mode).
- **Runtime:** Node 20+ (LTS).
- **Async:** Native `async/await`; non-blocking I/O via libuv.
- **Database:** TypeORM or Prisma for ORM; PostgreSQL as primary.
- **Real-time:** Socket.io for WebSocket communication.
- **Task Queue:** Bull (Redis-backed) or BullMQ for job queues.

**Project Structure:**

```
nodejs_app/
├── src/
│   ├── main.ts                 # App entry point
│   ├── server.ts               # Fastify server setup
│   ├── config/                 # Configuration (env, constants)
│   ├── domain/                 # Business logic layer
│   ├── application/            # Use cases, services
│   ├── infrastructure/         # Database, external services
│   ├── api/                    # HTTP routes, controllers
│   ├── middleware/             # Custom middleware
│   ├── utils/                  # Helpers
│   └── types/                  # TypeScript interfaces
├── tests/
├── migrations/                 # Database migrations
├── .env
├── package.json
├── tsconfig.json
└── docker-compose.yml          # Local dev environment
```

**Fastify Setup:**

```typescript
// src/server.ts
import Fastify from "fastify";
import { config } from "./config";

const app = Fastify({ logger: true });

// Register plugins
app.register(import("@fastify/cors"));
app.register(import("@fastify/jwt"), { secret: config.jwtSecret });

// Routes
app.post<{ Body: CreateUserRequest }>("/api/v1/users", async (req, reply) => {
  const result = await userService.create(req.body);
  reply.code(201).send(result);
});

export default app;
```

### 5.4 CMS & Content Management

#### Strapi 5 (Node-Based Headless CMS)

**When to use:** Content modeling + API generation, multi-channel content delivery, editor workflows.

**Key characteristics:**

- **Language:** TypeScript (100% codebase migration in Strapi 5).
- **APIs:** Automatic REST and GraphQL from content models.
- **Customization:** Plugin architecture; custom controllers, services, hooks.
- **Deployment:** Self-hosted or Strapi Cloud.
- **Ecosystem:** Marketplace for plugins (SEO, comments, analytics, auth integrations).

**Strapi 5 Plugin Architecture:**

```typescript
// src/plugins/custom-plugin/server/register.ts
export default ({ strapi }) => {
  strapi.customAdmin.services.myService = {
    async getCustomData() {
      return { message: "Hello from plugin" };
    },
  };
};
```

**Content Type Definition (Strapi UI or Code):**

```typescript
// src/api/blog-post/content-types/blog-post/schema.json
{
  "kind": "collectionType",
  "collectionName": "blog_posts",
  "info": { "singularName": "blog-post", "pluralName": "blog-posts" },
  "attributes": {
    "title": { "type": "string", "required": true },
    "slug": { "type": "uid", "targetField": "title" },
    "content": { "type": "richtext" },
    "publishedAt": { "type": "datetime" },
    "category": { "type": "relation", "relation": "manyToOne", "target": "api::category.category" }
  }
}
```

**GraphQL Query (wpGraphQL or Strapi):**

```graphql
query GetBlogPosts {
  blogPosts(pagination: { limit: 10 }, sort: "publishedAt:desc") {
    data {
      id
      attributes {
        title
        slug
        content
        category {
          data {
            attributes {
              name
            }
          }
        }
      }
    }
  }
}
```

### 5.5 DevOps & Infrastructure

#### Docker & Containerization

**Docker Image Best Practices:**

- Use **multi-stage builds** to reduce image size.
- Run containers as **non-root** user.
- Pin base image versions (e.g., `node:20-alpine`, not `node:latest`).
- Minimize layers; use `.dockerignore` to exclude unnecessary files.

**Dockerfile Example (FastAPI):**

```dockerfile
# Stage 1: Builder
FROM python:3.12-slim as builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Stage 2: Runtime
FROM python:3.12-slim
RUN groupadd -r app && useradd -r -g app app
WORKDIR /app
COPY --from=builder /usr/local/lib/python3.12/site-packages /usr/local/lib/python3.12/site-packages
COPY . .
USER app
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### Portainer (Container Management)

**Use Portainer for:**

- Unified management of Docker and Kubernetes environments.
- Visual deployment of containers and stacks.
- Access control (RBAC) and SSO integration.
- Container monitoring and log aggregation.

#### Database Management

**PostgreSQL Best Practices:**

- Use **connection pooling** (PgBouncer or pgpool).
- Enable **WAL-based replication** for high availability.
- Regular **VACUUM** and index maintenance.
- Automated **backups** (daily snapshots).
- Enable **SSL connections** from clients.

**Alembic Migrations (Version Control for Schema):**

- All schema changes go through Alembic, never direct SQL.
- Migrations are reversible (supports `upgrade` and `downgrade`).
- Test migrations on staging before production.

#### Redis (Caching & Session Store)

**Use Redis for:**

- **Session storage:** Fast, distributed session management.
- **Result caching:** Cache expensive query results.
- **Pub/Sub messaging:** Real-time event broadcasting.
- **Task queue:** Celery jobs backed by Redis.
- **Rate limiting:** Token bucket algorithm for API quotas.

**Redis Connection Pattern:**

```python
# app/infrastructure/cache.py
import redis
from app.config import settings

redis_client = redis.Redis.from_url(settings.redis_url, decode_responses=True)

async def get_cached(key: str):
    return redis_client.get(key)

async def set_cached(key: str, value: str, ttl: int = 3600):
    redis_client.setex(key, ttl, value)
```

---

## Part 6: Architectural Patterns & Clean Architecture

### 6.1 Clean Architecture Layers

**Dependency Rule:** Inner layers MUST NOT depend on outer layers. Dependency flows **inward only.**

```
┌─────────────────────────────────────────┐
│           UI / Web / Frameworks         │ ← Frameworks, HTTP, Web UI
├─────────────────────────────────────────┤
│          Adapters / Controllers         │ ← API handlers, presenters
├─────────────────────────────────────────┤
│    Application / Use Cases / Services   │ ← Business orchestration
├─────────────────────────────────────────┤
│        Domain / Entities / Rules        │ ← Pure business logic
└─────────────────────────────────────────┘
```

**Layer Responsibilities:**

| Layer              | Responsibility                                                    | Example                                                            |
| ------------------ | ----------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Domain**         | Pure business logic; entities, value objects, aggregates.         | User entity, password validation rule, transfer logic.             |
| **Application**    | Use cases; orchestrate domain logic and repositories.             | RegisterUserUseCase calls User.create() and UserRepository.save(). |
| **Infrastructure** | Technical implementations; database, external APIs, file systems. | UserRepository (PostgreSQL), EmailService (AWS SES).               |
| **Adapters**       | Convert between formats; HTTP handlers, presenters, CLI.          | REST endpoint maps JSON to UserDTO → Use case → Domain.            |

**Example: User Registration Flow**

```python
# 1. Domain Layer (no external dependencies)
class User:
    def __init__(self, email: str, password_hash: str):
        if not self._validate_email(email):
            raise DomainError("Invalid email")
        self.email = email
        self.password_hash = password_hash

    @staticmethod
    def create(email: str, password: str) -> "User":
        hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
        return User(email, hashed.decode())

# 2. Application Layer (orchestrates domain and infrastructure)
class RegisterUserUseCase:
    def __init__(self, user_repo: UserRepository):
        self.user_repo = user_repo

    def execute(self, email: str, password: str) -> User:
        if self.user_repo.find_by_email(email):
            raise ApplicationError("Email already registered")
        user = User.create(email, password)
        self.user_repo.save(user)
        return user

# 3. Infrastructure Layer (technical details)
class UserRepository:
    def __init__(self, db: Session):
        self.db = db

    def find_by_email(self, email: str) -> Optional[UserModel]:
        return self.db.query(UserModel).filter(UserModel.email == email).first()

    def save(self, user: User) -> User:
        user_model = UserModel(email=user.email, password_hash=user.password_hash)
        self.db.add(user_model)
        self.db.commit()
        return user

# 4. Adapter Layer (HTTP endpoint)
@router.post("/api/v1/auth/register")
async def register_user(request: RegisterRequest, db: Session = Depends(get_db)):
    use_case = RegisterUserUseCase(user_repo=UserRepository(db))
    try:
        user = use_case.execute(request.email, request.password)
        return {"id": user.id, "email": user.email}
    except ApplicationError as e:
        raise HTTPException(status_code=409, detail=str(e))
```

### 6.2 Ports & Adapters (Hexagonal Architecture)

**Ports** are interfaces; **adapters** implement them.

**Inbound Ports (driven by external actors):**

- HTTP handlers, CLI commands, message listeners.

**Outbound Ports (driven by the application):**

- Database repositories, external API clients, email services.

**Example:**

```python
# Port: Abstract repository
from abc import ABC, abstractmethod

class UserRepositoryPort(ABC):
    @abstractmethod
    def find_by_email(self, email: str) -> Optional[User]:
        pass

    @abstractmethod
    def save(self, user: User) -> User:
        pass

# Adapter 1: PostgreSQL implementation
class PostgreSQLUserRepository(UserRepositoryPort):
    def __init__(self, db: Session):
        self.db = db

    def find_by_email(self, email: str) -> Optional[User]:
        model = self.db.query(UserModel).filter(UserModel.email == email).first()
        return User.from_orm(model) if model else None

    def save(self, user: User) -> User:
        model = UserModel(**user.dict())
        self.db.add(model)
        self.db.commit()
        return user

# Adapter 2: In-memory implementation (for testing)
class InMemoryUserRepository(UserRepositoryPort):
    def __init__(self):
        self.users = {}

    def find_by_email(self, email: str) -> Optional[User]:
        return next((u for u in self.users.values() if u.email == email), None)

    def save(self, user: User) -> User:
        self.users[user.id] = user
        return user

# Use case doesn't care which adapter; it depends on the port
class RegisterUserUseCase:
    def __init__(self, user_repo: UserRepositoryPort):  # Port, not concrete
        self.user_repo = user_repo

    def execute(self, email: str, password: str) -> User:
        if self.user_repo.find_by_email(email):
            raise ApplicationError("Email exists")
        user = User.create(email, password)
        return self.user_repo.save(user)

# Testing: use in-memory adapter
def test_register_user():
    repo = InMemoryUserRepository()
    use_case = RegisterUserUseCase(repo)
    user = use_case.execute("alice@example.com", "SecurePass123")
    assert user.email == "alice@example.com"
```

---

## Part 7: Code Style & Formatting Standards

### 7.1 Python (PEP 8 Extended)

**Tool Chain:**

- **Linter:** `ruff` (fast, comprehensive).
- **Formatter:** `black` or `ruff format` (88-char line length).
- **Type Checker:** `mypy` (strict mode).

**Style Rules:**

- **Line Length:** 88 characters (enforced by Black).
- **Indentation:** 4 spaces.
- **Naming:** `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_SNAKE_CASE` for constants.
- **Strings:** Double quotes by default; f-strings for interpolation.
- **Docstrings:** Google-style docstrings for all public modules, classes, functions.
- **Type Hints:** Mandatory on all function signatures and class attributes.

**Example:**

```python
"""Module for managing user accounts.

This module provides user creation, authentication, and profile management.
"""

from typing import Optional

MAX_LOGIN_ATTEMPTS = 5

class UserManager:
    """Manages user accounts and authentication.

    Attributes:
        db: Database connection instance.
    """

    def __init__(self, db):
        """Initialize UserManager.

        Args:
            db: Database connection.
        """
        self.db = db

    def register_user(self, email: str, password: str) -> dict:
        """Register a new user with email and password.

        Args:
            email: User's email address.
            password: User's password (min 8 chars, must include uppercase and number).

        Returns:
            A dictionary with user ID and email.

        Raises:
            ValueError: If email format is invalid or password is weak.
            DuplicateEmailError: If email already exists.
        """
        if not self._validate_email(email):
            raise ValueError(f"Invalid email: {email}")
        if not self._validate_password(password):
            raise ValueError("Password too weak")

        user = User.create(email, password)
        self.db.save(user)
        return {"id": user.id, "email": user.email}

    @staticmethod
    def _validate_email(email: str) -> bool:
        """Validate email format."""
        import re
        return bool(re.match(r"^[^@]+@[^@]+\.[^@]+$", email))

    @staticmethod
    def _validate_password(password: str) -> bool:
        """Validate password strength."""
        return len(password) >= 8 and any(c.isupper() for c in password) and any(c.isdigit() for c in password)
```

**pyproject.toml:**

```toml
[tool.ruff]
line-length = 88
target-version = "py312"

[tool.black]
line-length = 88
target-version = ["py312"]

[tool.mypy]
python_version = "3.12"
strict = true
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
```

### 7.2 JavaScript / TypeScript (NextJS, React, Astro)

**Tool Chain:**

- **Linter:** ESLint with TypeScript support.
- **Formatter:** Prettier (80-char line length).
- **Type Checker:** TypeScript (strict mode).
- **Style:** Tailwind CSS + CSS variables.

**Style Rules:**

- **Line Length:** 80 characters.
- **Indentation:** 2 spaces.
- **Naming:** `camelCase` for variables/functions, `PascalCase` for components/classes, `UPPER_SNAKE_CASE` for constants.
- **Strings:** Single quotes by default; template literals for interpolation.
- **Imports:** Organize by: React → External libraries → Internal modules.
- **Components:** Functional components with hooks; export default only for route-level components.
- **JSDoc:** Mandatory for exported functions and components.

**Example (React Component):**

```typescript
import React, { useState, useEffect } from "react";
import { Button } from "@/components/ui/button";
import { UserService } from "@/services/user";

const MAX_USERNAME_LENGTH = 50;

interface UserProfile {
  id: string;
  name: string;
  email: string;
}

/**
 * UserCard component displays user information and allows editing.
 *
 * @param userId - The ID of the user to display
 * @param onUpdate - Callback when user is updated
 * @returns Rendered user card component
 */
export function UserCard({
  userId,
  onUpdate,
}: {
  userId: string;
  onUpdate: (user: UserProfile) => void;
}): React.ReactElement {
  const [user, setUser] = useState<UserProfile | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const fetchUser = async () => {
      try {
        const data = await UserService.getUser(userId);
        setUser(data);
      } finally {
        setIsLoading(false);
      }
    };

    fetchUser();
  }, [userId]);

  const handleNameChange = (newName: string) => {
    if (newName.length <= MAX_USERNAME_LENGTH && user) {
      const updated = { ...user, name: newName };
      setUser(updated);
      onUpdate(updated);
    }
  };

  if (isLoading) return <div>Loading...</div>;
  if (!user) return <div>User not found</div>;

  return (
    <div className="p-4 border rounded-lg shadow">
      <h2 className="text-lg font-bold">{user.name}</h2>
      <p className="text-sm text-gray-600">{user.email}</p>
      <Button onClick={() => handleNameChange("New Name")}>Edit</Button>
    </div>
  );
}
```

**Tailwind CSS with CSS Variables:**

```css
/* globals.css */
@layer base {
  :root {
    --primary: #3b82f6;
    --secondary: #10b981;
    --danger: #ef4444;
  }

  [data-theme='dark'] {
    --primary: #60a5fa;
    --secondary: #34d399;
    --danger: #f87171;
  }
}

/* Component usage */
<button className="bg-[var(--primary)] text-white px-4 py-2 rounded">
  Click Me
</button>
```

**eslint.config.mjs:**

```javascript
export default [
  {
    files: ["**/*.ts", "**/*.tsx"],
    languageOptions: {
      parser: "@typescript-eslint/parser",
      parserOptions: { ecmaVersion: "latest", sourceType: "module" },
    },
    rules: {
      "no-console": ["warn", { allow: ["warn", "error"] }],
      "no-debugger": "error",
      "@typescript-eslint/strict-boolean-expressions": "error",
      "@typescript-eslint/no-explicit-any": "error",
    },
  },
];
```

### 7.3 Atomic Design for UI Components

**Hierarchy:**

- **Atoms:** Smallest, reusable units (Button, Input, Label, Icon).
- **Molecules:** Combinations of atoms (SearchBar = Input + Button; Card = div + padding + border).
- **Organisms:** Complex components (Form, Navigation, UserProfile).
- **Templates:** Page layouts.
- **Pages:** Full pages with data.

**File Structure:**

```
components/
├── ui/                    # Atoms
│   ├── Button.tsx
│   ├── Input.tsx
│   └── Card.tsx
├── composed/              # Molecules
│   ├── SearchBar.tsx
│   ├── Breadcrumbs.tsx
│   └── FormField.tsx
└── features/              # Organisms
    ├── UserProfile.tsx
    ├── UserForm.tsx
    └── AnalyticsDashboard.tsx
```

**No Cross-Feature Imports:**

```typescript
// ✅ GOOD: Components in feature A reference only their own components
// features/auth/LoginForm.tsx
import { Input } from "@/components/ui/input";
import { Button } from "@/components/ui/button";
import { AuthService } from "@/services/auth";

// ❌ BAD: Feature A imports from feature B
// features/auth/LoginForm.tsx
import { UserProfile } from "@/components/features/profile"; // FORBIDDEN
```

---

## Part 8: CI/CD Pipeline & Operational Excellence

### 8.1 GitHub Actions Workflows

**Lint → Test → Build → Deploy (in strict order)**

**`.github/workflows/ci-cd.yml`:**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: pip install -r requirements-dev.txt

      - name: Run ruff linter
        run: ruff check .

      - name: Check type hints
        run: mypy app/

  test:
    name: Test
    needs: lint
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_PASSWORD: testpass
          POSTGRES_DB: testdb
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: pip install -r requirements-dev.txt

      - name: Run tests
        env:
          DATABASE_URL: postgresql://postgres:testpass@localhost:5432/testdb
        run: pytest tests/ --cov=app --cov-report=xml

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage.xml

  build:
    name: Build
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Log in to registry
        if: github.event_name == 'push'
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=sha,prefix={{branch}}-
            type=semver,pattern={{version}}

      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: ${{ github.event_name == 'push' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    name: Deploy to Production
    needs: build
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: production

    steps:
      - uses: actions/checkout@v3

      - name: Deploy to production
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
          DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
          DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
        run: |
          mkdir -p ~/.ssh
          echo "$DEPLOY_KEY" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key
          ssh-keyscan -H $DEPLOY_HOST >> ~/.ssh/known_hosts
          ssh -i ~/.ssh/deploy_key $DEPLOY_USER@$DEPLOY_HOST "cd /app && docker-compose pull && docker-compose up -d"

      - name: Run smoke tests
        run: |
          sleep 10
          curl -f https://api.example.com/health || exit 1

      - name: Notify Slack
        if: always()
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "Deploy ${{ job.status }}: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}"
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

### 8.2 Monitoring & Observability

**Structured JSON Logging:**
All logs must include: `timestamp`, `level`, `service`, `request_id`, `message`, and context.

**FastAPI Logging Middleware:**

```python
import json
import logging
import uuid
from starlette.middleware.base import BaseHTTPMiddleware

logger = logging.getLogger(__name__)

class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
        request.state.request_id = request_id

        response = await call_next(request)

        logger.info(json.dumps({
            "timestamp": datetime.utcnow().isoformat(),
            "level": "INFO",
            "service": "user-service",
            "request_id": request_id,
            "method": request.method,
            "path": request.url.path,
            "status_code": response.status_code,
        }))

        return response
```

**Health Check Endpoint:**

```python
@app.get("/health")
async def health_check():
    """Liveness probe for Kubernetes/orchestrators."""
    return {
        "ok": True,
        "service": "user-service",
        "timestamp": datetime.utcnow().isoformat(),
    }
```

---

## Part 9: Testing Strategy & Quality Assurance

### 9.1 Test Pyramid & Coverage Targets

```
         E2E Tests (5–10%)
        /                  \
       /    Integration     \  (20–30%)
      /        Tests        \
     /________________________\
    |      Unit Tests        | (60–70%)
    |_________________________|
```

**Coverage Targets:**

- **Critical domain logic:** 100% coverage.
- **Application layer (use cases):** 90%+ coverage.
- **API endpoints:** 80%+ coverage.
- **UI components:** 60%+ coverage.
- **Infrastructure/external services:** 50%+ (use mocks).

### 9.2 TDD Test Examples

**Unit Test (Domain Logic):**

```python
def test_user_password_must_be_at_least_8_chars():
    """FR-001: User password validation."""
    with pytest.raises(ValueError, match="Password must be at least 8 chars"):
        User.create(email="alice@example.com", password="short")

def test_user_password_must_include_uppercase():
    """FR-001: User password validation."""
    with pytest.raises(ValueError, match="must include uppercase"):
        User.create(email="alice@example.com", password="onlylowercase123")

def test_user_password_must_include_number():
    """FR-001: User password validation."""
    with pytest.raises(ValueError, match="must include number"):
        User.create(email="alice@example.com", password="NoNumber!")

def test_user_creation_with_valid_password():
    """FR-001: Successful user creation."""
    user = User.create(email="alice@example.com", password="ValidPass123")
    assert user.email == "alice@example.com"
    assert user.password_hash != "ValidPass123"  # Must be hashed
    assert len(user.password_hash) > len("ValidPass123")  # Salt added
```

**Integration Test (Use Case + Repository):**

```python
def test_register_user_successfully(db: Session):
    """FR-001: Register user (integration test)."""
    repo = UserRepository(db)
    use_case = RegisterUserUseCase(user_repo=repo)

    user = use_case.execute(email="bob@example.com", password="ValidPass123")

    assert user.id is not None
    assert user.email == "bob@example.com"
    # Verify saved to database
    saved = repo.find_by_email("bob@example.com")
    assert saved is not None

def test_register_duplicate_email_raises_error(db: Session):
    """FR-002: Prevent duplicate email registration."""
    repo = UserRepository(db)
    use_case = RegisterUserUseCase(user_repo=repo)

    use_case.execute(email="charlie@example.com", password="ValidPass123")

    with pytest.raises(DuplicateEmailError):
        use_case.execute(email="charlie@example.com", password="AnotherPass123")
```

**API Integration Test:**

```python
def test_register_endpoint_returns_201(client: TestClient):
    """FR-001: POST /api/v1/auth/register returns 201."""
    response = client.post("/api/v1/auth/register", json={
        "email": "dave@example.com",
        "password": "ValidPass123",
    })

    assert response.status_code == 201
    data = response.json()
    assert data["id"] is not None
    assert data["email"] == "dave@example.com"

def test_register_duplicate_email_returns_409(client: TestClient):
    """FR-002: Duplicate email returns 409."""
    client.post("/api/v1/auth/register", json={
        "email": "eve@example.com",
        "password": "ValidPass123",
    })

    response = client.post("/api/v1/auth/register", json={
        "email": "eve@example.com",
        "password": "AnotherPass123",
    })

    assert response.status_code == 409
    assert "already registered" in response.json()["detail"].lower()
```

---

## Part 10: Tooling, IDE & Development Environment

### 10.1 Cursor IDE Setup

**Installation & Configuration:**

1. Install Cursor from https://cursor.sh
2. Install WSL2 backend extension for remote development.
3. Configure extensions:
   - Python (Pylance, ms-python)
   - TypeScript + JavaScript support (built-in)
   - ESLint, Prettier
   - Tailwind CSS IntelliSense
   - Docker support

**Cursor Settings (`settings.json`):**

```json
{
  "python.linting.ruffEnabled": true,
  "python.linting.ruffPath": "/usr/local/bin/ruff",
  "python.formatting.provider": "black",
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.formatOnSave": true
  },
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true
  },
  "editor.formatOnSave": true,
  "editor.rulers": [88, 120],
  "files.exclude": {
    "**/__pycache__": true,
    "**/node_modules": true
  }
}
```

### 10.2 Local Development Environment (Docker Compose)

**`docker-compose.yml` (Development):**

```yaml
version: "3.9"

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: devuser
      POSTGRES_PASSWORD: devpass
      POSTGRES_DB: devdb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  api:
    build: .
    command: uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
    environment:
      DATABASE_URL: postgresql://devuser:devpass@postgres:5432/devdb
      REDIS_URL: redis://redis:6379/0
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    depends_on:
      - postgres
      - redis

volumes:
  postgres_data:
```

**Start Development Environment:**

```bash
# In WSL2 Ubuntu
cd /path/to/project
docker-compose up -d
docker-compose logs -f api
```

### 10.3 Git Workflow & Aliases

**Essential Git Configuration:**

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Useful aliases
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual 'log --graph --oneline --all'

# Pull with rebase (preferred to avoid merge commits)
git config --global pull.rebase true
```

**Branch Management:**

```bash
# Create feature branch from main
git checkout main
git pull origin main
git checkout -b feat/123-user-registration

# Keep branch updated
git fetch origin
git rebase origin/main

# Merge to main (via PR, never direct merge)
git push origin feat/123-user-registration
# Open PR on GitHub, get reviewed, then merge via GitHub UI
```

---

## Appendix A: Technology Decision Matrix

| Criterion              | NextJS        | Astro                | Flutter            | FastAPI             | NodeJS                  | Strapi       | GraphQL             | REST                 |
| ---------------------- | ------------- | -------------------- | ------------------ | ------------------- | ----------------------- | ------------ | ------------------- | -------------------- |
| **Learning Curve**     | Medium        | Low                  | High               | Low                 | Low                     | Medium       | High                | Low                  |
| **Performance**        | High (SSR)    | Very High (static)   | Very High (native) | High (async)        | Medium-High             | Medium       | Medium (complex)    | High                 |
| **Team Size**          | Small-Large   | Small-Medium         | Small-Medium       | Small-Large         | Small-Large             | Small-Medium | Medium-Large        | Small-Large          |
| **Scalability**        | High          | High (CDN)           | High (native)      | Very High           | High                    | Medium-High  | High (with caching) | High                 |
| **Maturity**           | Very High     | High                 | Very High          | High                | Very High               | Medium-High  | High                | Very High            |
| **Ecosystem**          | Very Rich     | Rich                 | Rich               | Rich                | Very Rich               | Medium       | Rich                | Very Rich            |
| **Maintenance Burden** | Medium        | Low                  | Medium             | Medium              | Medium-High             | Medium       | High                | Low-Medium           |
| **Best For**           | Web apps, SPA | Content sites        | Mobile, desktop    | APIs, microservices | Real-time, JS fullstack | Content CMS  | API flexibility     | Simple APIs, caching |
| **Worst For**          | Static sites  | Complex interactions | Simple web         | Heavy UI            | CPU tasks               | Custom logic | Simple endpoints    | Complex queries      |

---

## Appendix B: Project Templates

### B.1 FastAPI Microservice Template

```bash
# Create new project
mkdir my-service && cd my-service

# Initialize with pyproject.toml
cat > pyproject.toml << 'EOF'
[build-system]
requires = ["setuptools", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "my-service"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi==0.104.1",
    "uvicorn[standard]==0.24.0",
    "sqlalchemy==2.0.23",
    "alembic==1.13.0",
    "pydantic-settings==2.1.0",
    "psycopg[binary]==3.14.1",
    "redis==5.0.1",
    "celery==5.3.4",
    "bcrypt==4.1.1",
]

[project.optional-dependencies]
dev = ["pytest>=7.4", "pytest-cov>=4.1", "mypy>=1.7", "ruff>=0.1"]
EOF

# Create app structure
mkdir -p app/{domain,application,infrastructure,api,migrations}
touch app/__init__.py app/main.py app/config.py app/dependencies.py
touch app/domain/user.py app/domain/exceptions.py
touch app/application/services.py
touch app/infrastructure/database.py app/infrastructure/repository.py
touch app/api/routes/__init__.py app/api/routes/users.py app/api/schemas.py

# Initialize Alembic
alembic init migrations

# Create .env
cat > .env << 'EOF'
DATABASE_URL=postgresql://devuser:devpass@localhost:5432/devdb
REDIS_URL=redis://localhost:6379/0
SECRET_KEY=your-secret-key-here
DEBUG=true
EOF

# Create .gitignore
cat > .gitignore << 'EOF'
__pycache__/
*.py[cod]
*$py.class
*.so
.venv/
venv/
env/
.env
.env.local
*.egg-info/
dist/
build/
.pytest_cache/
.mypy_cache/
.ruff_cache/
*.log
EOF

# Initialize git and first commit
git init
git add .
git commit -m "chore: initialize fastapi project structure"
```

### B.2 NextJS App Template

```bash
# Create new project
npx create-next-app@latest my-app --typescript --tailwind --app

cd my-app

# Create folder structure
mkdir -p components/{ui,composed,features}
mkdir -p state
mkdir -p services
mkdir -p lib
mkdir -p types

# Create Zustand store
cat > state/auth.store.ts << 'EOF'
import { create } from 'zustand';

interface AuthState {
  isAuthenticated: boolean;
  setAuthenticated: (value: boolean) => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  isAuthenticated: false,
  setAuthenticated: (value) => set({ isAuthenticated: value }),
}));
EOF

# Initialize git
git init
git add .
git commit -m "chore: initialize nextjs project"
```

---

## Appendix C: External References

- **[Task Tracker Specification](./Task-Tracker-Spec.md)**: The authoritative specification for the UAOS Task Tracker, including visual legend, maintenance protocols, and activation logic.
- **[Reference Implementation: Insightify](./Reference-Implementation-Insightify.md)**: A complete, real-world case study demonstrating these blueprint principles in action (Requirements, Plan, ADRs, etc.).

---

## Final Notes

**This blueprint is the Constitution of your software development practice.** Every project, service, and tool must adhere to it. When the blueprint needs to evolve:

1. **Propose an ADR** in your project's `decisions.md`.
2. **Document the rationale** for change.
3. **Update this Blueprint** with the new version number.
4. **Communicate** the change to all teams.

**Version Control for This Blueprint:**

- Keep this document in your repository's `docs/BLUEPRINT.md` or similar.
- Version it (e.g., v2.0.0 → v2.1.0 when adding new sections).
- Reference specific sections in ADRs.

**Enforcement:**

- **CI/CD pipelines** enforce Lint → Test → Build → Deploy gates.
- **Code reviews** check adherence to architecture patterns.
- **ADRs** record deviations and decisions.
- **Monitoring** tracks observability and performance compliance.

**Questions? Escalate to Architecture & SWE Leadership.**

---

**Document End**

**Approved by:** [Your Name/Title]  
**Last Reviewed:** November 14, 2025  
**Next Review:** May 2026
