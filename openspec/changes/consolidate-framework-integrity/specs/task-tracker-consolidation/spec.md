# Spec Delta: Task Tracker Consolidation

## ADDED Requirements

#### Scenario: Centralized Definition

- **WHEN** a developer needs to implement or reference Task Tracker logic
- **THEN** they MUST refer exclusively to `Task-Tracker-Spec.md`
- **AND** `Task-Tracker-Spec.md` MUST contain the complete Visual Legend, Activation Tiers, and Maintenance Protocol.

#### Scenario: Redundancy Removal

- **WHEN** `Universal Agent Initialization Framework v2.0.md` or `GTHF v1.0` is read
- **THEN** it MUST NOT contain inline definitions of the Task Tracker visual legend or activation logic
- **BUT** it MUST contain a specific pointer: "See `Task-Tracker-Spec.md`".

## MODIFIED Requirements

#### Scenario: Initialization Framework Reference

- **WHEN** the `Universal Agent Initialization Framework` initializes a session
- **THEN** it MUST use the activation logic defined in `Task-Tracker-Spec.md` (Tiers 1-4)
- **AND** not use any local fallback logic that contradicts the Spec.
