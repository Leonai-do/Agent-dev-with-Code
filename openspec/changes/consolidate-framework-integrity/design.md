# Design: Framework Consolidation Strategy

## 1. Task Tracker Centralization

**Principle**: "One Definition, Many References."

- **Target**: `Task-Tracker-Spec.md`
- **Content**: Visual legend, Status definitions, Activation Tiers 1-4, Maintenance protocols.
- **Strategy**:
  - Scan `Universal Agent Initialization Framework v2.0.md` and `GTHF v1.0` for any _inline_ definitions of tracker logic.
  - Replace inline definitions with:
    > **MOVED**: See `Task-Tracker-Spec.md` for [Specific Logic].
  - Ensure `Task-Tracker-Spec.md` is comprehensive before deletion.

## 2. Blueprint vs. Best Practices Split

**Principle**: "Constitution vs. Instruction Manual."

- **Development-BLUEPRINT-v2.0.md (Constitution)**:

  - High-level architectural rules (Clean Architecture, API-First).
  - "The -ilities" (Scalability, Security).
  - Workflow phases (Spec-Driven Development).
  - _References_ the Best Practices module.

- **Universal Agentic Coding Best Practices Module.md (Instruction Manual)**:
  - Detailed Tech Stack specifics (Part 5).
  - Code Style & Formatting (Part 7 - ESLint, Prettier, Ruff configs).
  - CI/CD Pipeline details (Part 8 - GitHub Actions YAMLs).
  - Testing Strategy specifics (Part 9 - Code snippets).
  - Tooling & IDE setup (Part 10 - Cursor settings).

## 3. The "Surgical" Approach

- **Extraction**: Copy text verbatim to the new module first.
- **Replacement**: Replace the original text with a link/pointer:
  > Detailed coding standards, tool configurations, and pipeline definitions have been moved to [Universal Agentic Coding Best Practices Module](...).
- **Verification**: Ensure the new module is formatted correctly and links back to the Blueprint for context.
