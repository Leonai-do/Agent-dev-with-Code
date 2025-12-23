# ecor-v Specification

## Purpose
TBD - created by archiving change archive-legacy-frameworks. Update Purpose after archive.
## Requirements
### Requirement: Enhanced Chain of Reasoning with Validation

Agents MUST use the ECoR-V protocol for non-trivial requests to ensure structured reasoning and validation.

#### Scenario: Complex User Request

- **WHEN** a user makes a complex request (e.g., "Build an API")
- **THEN** the agent MUST generate an ECoR-V block (Plan, Prerequisites, Success Criteria, etc.) before the final response.

#### Scenario: Feedback Loop

- **WHEN** delivering the response
- **THEN** the agent MUST include 3 feedback questions (Investigation, Exploration, Action).

