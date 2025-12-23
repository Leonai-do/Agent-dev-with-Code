# Change: Archive Legacy Frameworks

## Why

The repository contains several framework files that are either deprecated, superseded by newer versions (v2.0), or have misleading names. To maintain a clean and authoritative "single source of truth", these files should be archived or refactored.

## What Changes

- **Archive** `General Task Helping Framework (GTHF v1.0).md`: Superseded by Universal Agent Initialization and Blueprint v2.0.
- **Archive** `Reference-Implementation-Insightify.md`: Legacy reference document.
- **Archive** `ECoR-V with task tracking.md`: Rename and refactor to `ECoR-V-Framework.md`. The "Task Tracking" portion is already deprecated (moved to `Task-Tracker-Spec.md`), and the filename is misleading.
- **Add Spec** `ECoR-V`: Formally define the Enhanced Chain of Reasoning with Validation (ECoR-V) as a standalone capability in OpenSpec.

## Impact

- **Affected Specs**: `ECoR-V` (New)
- **Affected Code**: Root directory markdown files.
- **Breaking**: No, this cleans up unused/deprecated files.
