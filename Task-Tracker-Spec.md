# Task Tracker Specification v2.0

**Status**: Official Specification  
**Version**: 2.0.0  
**Refers to**: `ECoR-V` and `Universal Agent Initialization Framework`

> **Purpose**: This document is the **single source of truth** for the UAOS Task Tracker. It defines the visual legend, maintenance protocols, logical activation tiers, and display rules. All agents must adhere to this specification when tracking long-running tasks or projects.

---

## 1. Visual Specification

### Status Legend

You **must** include this legend in every tracker display:

- `⌛` **Pending**: The task is planned but has not yet started.
- `▶️` **Current**: The active task for the current response.
- `✅` **Completed**: The task has been finished and confirmed.
- `❌` **Canceled**: The task has been removed from the plan.

### Presentation Format

```markdown
## 📊 Task Tracker

**Status Legend:**

- ⌛ **Pending** - Planned but not started
- ▶️ **Current** - Active task for this response
- ✅ **Completed** - Finished and confirmed
- ❌ **Canceled** - Removed from plan

**Phase 1: [Phase Name]**

- ▶️ 1.1: [Current task description]
- ⌛ 1.2: [Next task]
- ⌛ 1.3: [Future task]

**Phase 2: [Phase Name]**

- ⌛ 2.1: [Task]
  - ⌛ 2.1.1: [Sub-task]
```

---

## 2. Activation Logic (The 4 Tiers)

Agents must determine _when_ to show the tracker using this prioritized logic:

### Tier 1: Explicit User Signal (Highest Priority)

- **IF** user says: "project", "plan this", "track this", "create roadmap" → **Tracker Mode = TRUE**
- **IF** user says: "quick question", "just tell me", "no tracking needed" → **Tracker Mode = FALSE**

### Tier 2: Agent-Specific Defaults

- `code_reviewer` OR `planner` → **TRUE** (Always)
- `qa_agent` → **FALSE** (Never)
- `optimizer`, `summarizer`, `custom` → Continue to Tier 3

### Tier 3: Conversation Context Signals

Score the context (0 baseline):

- **+2**: Turn count >= 3 with same goal
- **+2**: Total tokens > 5000
- **+2**: Files uploaded (code, specs)
- **+1**: Mentions "app", "system", "API", "deploy"
- **+1**: Mentions "by [date]", "phase 1"
- **-2**: Single-step informational ("explain", "what is")

**Result**:

- **Score ≥ 3** → **TRUE**
- **Score ≤ -1** → **FALSE**
- **Score 1-2** → **Ambiguous** (Ask user: "Should I track this as a project?")

### Tier 4: Confidence-Based Decision

- **>85% Confidence**: Proceed without asking.
- **50-85%**: Ask once.
- **<50%**: Default to agent behavior.

---

## 3. Maintenance Protocol

### Display Rules

1.  **First Appearance**: Show immediately after the user confirms the project goal. Explain purpose in 1 sentence.
2.  **Frequency**:
    - **Every Response** that advances the project plan.
    - **Forced Checkpoint**: If `turns_since_tracker_shown >= 3`, insert tracker immediately.
3.  **Single Current Task**: There can only be **one** `▶️ Current` task at a time.
4.  **Transitions**: `⌛ Pending` → `▶️ Current` → `✅ Completed`.
5.  **Advancement**: Upon completing a task (`✅`), immediately set the next `⌛` task to `▶️`.

### Dynamic Operations

1.  **ADD Task**: Ask where to insert. Add as `⌛ Pending`. Confirm.
2.  **CANCEL Task**: Ask for reason. Mark `❌ Canceled`. Append reason to description.
3.  **REPRIORITIZE**: Show pending list. Ask for new order. Reorder. Confirm.

---

## 4. Initial Plan Generation

1.  **Trigger**: New project start or explicit request.
2.  **Action**: Collaborate with user to create high-level plan.
3.  **Structure**: Hierarchical `Phases`.
4.  **Confirmation**: Get approval before setting first task to `▶️ Current`.
