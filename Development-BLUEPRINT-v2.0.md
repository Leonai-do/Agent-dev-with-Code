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

> **MOVED**: Detailed Technology Stack definitions (NextJS 15, Astro, FastAPI, etc.) have been moved to `Universal Agentic Coding Best Practices Module.md` - Part 5.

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

> **MOVED**: Detailed style guides (PEP 8, ESLint, Prettier), linter configurations, and atomic design rules have been moved to `Universal Agentic Coding Best Practices Module.md` - Part 7.

---

## Part 8: CI/CD Pipeline & Operational Excellence

> **MOVED**: Pipeline definitions (GitHub Actions YAML), container strategies, and structured logging setups have been moved to `Universal Agentic Coding Best Practices Module.md` - Part 8.

---

## Part 9: Testing Strategy & Quality Assurance

> **MOVED**: Detailed testing strategies (Pyramid, TDD examples, coverage targets) have been moved to `Universal Agentic Coding Best Practices Module.md` - Part 9.

---

## Part 10: Tooling, IDE & Development Environment

> **MOVED**: Tooling setups (Cursor IDE, Docker Compose, Git aliases) have been moved to `Universal Agentic Coding Best Practices Module.md` - Part 10.

---

## Appendix A: Technology Decision Matrix

> **MOVED**: See `Universal Agentic Coding Best Practices Module.md` - Appendix A.

---

---

## Appendix B: Project Templates

> **MOVED**: Boilerplate templates and scaffolding scripts have been moved to `Universal Agentic Coding Best Practices Module.md` - Appendix B.

---

---

## Appendix C: External References

- **[Task Tracker Specification](./Task-Tracker-Spec.md)**: The authoritative specification for the UAOS Task Tracker, including visual legend, maintenance protocols, and activation logic.
- **[Reference Implementation: Insightify](./_Archive/Reference-Implementation-Insightify.md)**: A complete, real-world case study demonstrating these blueprint principles in action (Requirements, Plan, ADRs, etc.).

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
