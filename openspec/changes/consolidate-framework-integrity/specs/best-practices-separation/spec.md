# Spec Delta: Best Practices Separation

## ADDED Requirements

#### Scenario: Best Practices Module

- **WHEN** a developer looks for coding standards (Style, Linting, Testing configurations)
- **THEN** they MUST find them in `Universal Agentic Coding Best Practices Module.md`
- **AND** NOT in the high-level `Development-BLUEPRINT-v2.0.md`.

## MODIFIED Requirements

#### Scenario: Blueprint Authority

- **WHEN** `Development-BLUEPRINT-v2.0.md` is consulted
- **THEN** it MUST remain the authoritative Constitution for high-level principles (Architecture, "Part 1: Foundational Principles")
- **BUT** sections detailing distinct Tooling, Tech Stack specifics, and CI/CD pipelines MUST be replaced with links to the Best Practices Module.

#### Scenario: Instruction Manual

- **WHEN** setting up a new environment
- **THEN** the `Universal Agentic Coding Best Practices Module.md` SHALL act as the "Instruction Manual" containing all copy-pasteable configurations and setup commands.
