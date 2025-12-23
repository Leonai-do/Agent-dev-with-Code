# Spec Delta: Framework Cleanup

## REMOVED Requirements

#### Scenario: Deprecated Files

- **WHEN** the consolidation is complete
- **THEN** any file deemed fully redundant (e.g., if `GTHF v1.0` is strictly a subset of others) MUST be moved to `_Archive/`
- **AND** NOT deleted from the repository.

#### Scenario: Redundant Sections

- **WHEN** `Universal Agent Initialization Framework v2.0.md` is reviewed
- **THEN** "Phase 6: Task Tracker Activation Logic" and "Task Tracker Display Rules" sections MUST be replaced with pointers.
