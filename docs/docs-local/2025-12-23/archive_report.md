# Report: Archive Legacy Frameworks & Formalize ECoR-V

**Date:** 2025-12-23
**Time:** 13:54

## Initial Project State

- Root directory contained deprecated framework files (`GTHF v1.0`, `ECoR-V with task tracking`).
- `Reference-Implementation-Insightify.md` was in root but served as a legacy reference.
- `ECoR-V` logic was buried in a file with a misleading name/scope (Task Tracking section was deprecated).
- No formal OpenSpec definition existed for ECoR-V.

## Changes Made

1. **Archival**:

   - Moved `General Task Helping Framework (GTHF v1.0).md` to `_Archive/`.
   - Moved `Reference-Implementation-Insightify.md` to `_Archive/`.
   - Moved `ECoR-V with task tracking.md` to `_Archive/`.

2. **Refactoring**:

   - Created `ECoR-V-Framework.md` in the root.
   - Content extracted from the old file, removing the deprecated Task Tracker section (now handled by `Task-Tracker-Spec.md`).
   - Renamed for clarity.

3. **Documentation Updates**:

   - Updated `Development-BLUEPRINT-v2.0.md` to point to the archived Insightify reference.
   - Updated `Universal Agentic Coding Best Practices Module.md` to point to the archived Insightify reference.

4. **OpenSpec**:
   - Created and archived change `archive-legacy-frameworks`.
   - Resulted in new spec: `openspec/specs/ecor-v/spec.md`.

## Summary

The repository root is now cleaner. Legacy frameworks are archived but accessible. ECoR-V is raised to a first-class citizen with its own clean definition file and OpenSpec registration.

## Additional Cleanup

- **Deleted** `temp_framework_content.txt` (Confirmed redundant scratchpad).
