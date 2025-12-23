# Proposal: Consolidate Framework Integrity & Separate Concerns

**Change ID**: `consolidate-framework-integrity`
**Type**: Refactor / Documentation
**Status**: DRAFING

## Summary

A surgical consolidation of the repository's core framework files to eliminate redundant data and enforce strict separation of concerns. This proposal outlines a 3-stage execution plan to centralize Task Tracker logic and separate detailed coding best practices from the high-level Blueprint.

## Problem Statement

Currently, core framework definitions (Task Tracker logic, Coding Best Practices) are scattered or duplicated across multiple files (`Development-BLUEPRINT-v2.0.md`, `Universal Agent Initialization Framework v2.0.md`, etc.). This violates the "Single Source of Truth" principle, leading to maintenance burden and potential inconsistencies.

## Goals

1.  **Consolidate Task Tracker Logic**: Centralize all tracker visuals, tiers, and rules EXCLUSIVELY in `Task-Tracker-Spec.md`.
2.  **Separate Best Practices**: Extract detailed "how-to" coding standards (style, testing, tooling) from the Blueprint into a new `Universal Agentic Coding Best Practices Module.md`.
3.  **Preserve Integrity**: Ensure zero data loss; use strict references/pointers for moved content.
4.  **Cleanup**: Archive redundant files strictly.

## Execution Plan (3 Stages)

This proposal strictly enforces the user-mandated 3-stage execution model with `STOP` points.

- **Stage 1: Audit & Analysis**: Generate a detailed map of redundancy.
- **Stage 2: Task Tracker Consolidation**: Move logic to Spec, replace with pointers elsewhere.
- **Stage 3: Best Practices Separation**: Extract "How" from "What/Why" in Blueprint.

## Impacted Files

- `Development-BLUEPRINT-v2.0.md` (Source of Best Practices)
- `Universal Agent Initialization Framework v2.0.md` (Source of redundant Tracker logic)
- `Task-Tracker-Spec.md` (Target for Tracker logic)
- `General Task Helping Framework (GTHF v1.0).md` (Check for redundancy)
- `Universal Agentic Coding Best Practices Module.md` (New Target)
