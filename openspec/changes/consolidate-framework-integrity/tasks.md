# Tasks: Framework Consolidation

## Stage 1: Audit & Analysis

- [x] 1.1 Analyze `Development-BLUEPRINT-v2.0.md` to identify exact line ranges for "Best Practices" extraction.
- [x] 1.2 Analyze `Universal Agent Initialization Framework v2.0.md` & `GTHF v1.0` for redundant Task Tracker logic.
- [x] 1.3 Generate `docs/framework-consolidation-audit.md` report mapping redundancies and extraction points.
- [x] 1.4 STOP for user review of the audit report.

## Stage 2: Task Tracker Consolidation

- [x] 2.1 Verify `Task-Tracker-Spec.md` contains all logic found in the audit.
- [x] 2.2 Surgical Edit: Replace redundant tracker logic in `Universal Agent Initialization Framework v2.0.md` with pointers.
- [x] 2.3 Surgical Edit: Replace redundant tracker logic in `GTHF v1.0` with pointers.
- [x] 2.4 Surgical Edit: clean up any other file identified in Stage 1 containing tracker visuals.
- [x] 2.5 Generate `docs/consolidation-progress.md` (Part 1) confirming consolidation.
- [x] 2.6 STOP for user review of Stage 2.

## Stage 3: Best Practices Separation & Cleanup

- [x] 3.1 Create `Universal Agentic Coding Best Practices Module.md`.
- [x] 3.2 Extract Part 5 (Tech Stack), Part 7 (Style), Part 8 (CI/CD), Part 9 (Testing Details), Part 10 (Tooling) from Blueprint to the new module.
- [x] 3.3 Update Blueprint to strictly reference the new module in those sections.
- [x] 3.4 Move any fully deprecated files (identified in Stage 1) to `_Archive/` using `git mv`.
- [x] 3.5 Final verification of all cross-file links.
- [x] 3.6 Update `docs/consolidation-progress.md` with final status.
