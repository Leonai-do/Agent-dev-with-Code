# Requirements

## ADDED Requirements

### Requirement: Singleton-Task-Tracker

The Task Tracker specification, including its visual legend, maintenance protocols, and activation logic, must be defined in exactly one file: `Task-Tracker-Spec.md`.

#### Scenario: Activation Logic Search

Given the codebase
When I search for "Tier 1: Explicit User Signal"
Then I should find matches ONLY in `Task-Tracker-Spec.md` (and potentially archived files).

### Requirement: Modular-Framework-Structure

The framework architecture must be modular, with the Blueprint acting as the master authority linking to specialized specs.

#### Scenario: Blueprint Linkage

Given `Development-BLUEPRINT-v2.0.md`
When I inspect the "Appendices"
Then I should see a link to `Task-Tracker-Spec.md`
And I should see a link to `Reference-Implementation-Insightify.md`

### Requirement: Non-Redundant-Best-Practices

The `Universal Agentic Coding Best Practies Module.md` must not exist in the active root directory to prevent conflicts with the Blueprint.

#### Scenario: Root Directory Scan

Given the project root
When I list files
Then I should NOT see `Universal Agentic Coding Best Practies Module.md`
And I SHOULD see `Reference-Implementation-Insightify.md`

### Requirement: Zero-Ambiguity

There must be exactly one file claiming to be the "Single Source of Truth" for any given domain (e.g., General Software Development).

#### Scenario: Authority Conflict Scan

Given the active framework files
When I search for "source of truth"
Then I should find exactly one match for "Software Development" (`Blueprint`)
And exactly one match for "Task Tracker" (`Task-Tracker-Spec`)
And NO matches in `Initialization` or `ECoR-V` claiming supreme authority over these domains.

### Requirement: Semantic-Consistency

The frameworks must logically align without contradictory instructions.

#### Scenario: Deep Interpretation

Given the full text of all framework files
When I analyze the "Spirit of the Law" regarding development methodology (e.g., TDD, Agile)
Then I should find consistent instructions across Blueprint, Best Practices, and Execution frameworks.
And I should NOT find cases where one file says "Ask for permission" and another says "Act autonomously" for the same context.
