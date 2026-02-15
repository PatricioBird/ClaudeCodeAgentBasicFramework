# Orchestrator Guide — Salesforce Platform

## Overview

The orchestrator (main Claude Code session) coordinates three **Salesforce-specialized** subagents via the **Task tool**, using the filesystem as a shared context bus. All parties stay synchronized through an **activity log** — an append-only record of every action, decision, and progress update.

All agents run on **Claude Opus 4.6** (`model: claude-opus-4-6`) for maximum reasoning capability across Salesforce architecture, implementation, and review.

```
User Request (Salesforce feature/fix)
    │
    ▼
┌─────────────┐     writes/reads    ┌──────────────────────────┐
│ Orchestrator │◀══════════════════▶│  .claude/orchestration/   │
│ (main)       │                    │  task.md, plan.md,        │
└──────┬───────┘                    │  review.md, lessons.md,   │
       │                            │  activity-log.md ◀═══╗   │
       │ Task tool calls            └──────────────────────║───┘
       │ (all Opus 4.6)                    ▲  ▲  ▲         ║
       │                                   │  │  │     all agents
       ├───────────────────┐               │  │  │    read & write
       │                   │               │  │  │
  ┌────▼─────┐  ┌─────────▼──┐  ┌────────▼──▼──▼───┐
  │ Architect │  │ Developer  │  │  Code Reviewer    │
  │ SF Design │  │ SF Impl    │  │  SF Quality       │
  │ (Plan)    │  │ (general)  │  │  (Explore)        │
  └───────────┘  └────────────┘  └───────────────────┘
```

### Agent Specializations
| Agent | Salesforce Focus | Model |
|---|---|---|
| **Architect** | Gov limits design, metadata dependencies, trigger/service patterns, declarative-vs-code decisions | Opus 4.6 |
| **Developer** | Apex/LWC/Aura implementation, test classes, bulk patterns, meta-xml, source format | Opus 4.6 |
| **Code Reviewer** | Gov limit violations, CRUD/FLS, SOQL injection, sharing rules, test coverage, hardcoded IDs | Opus 4.6 |

### Communication Flow
- **Orchestrator → Agents**: Task tool prompts (minimal — point to files)
- **Agents → Orchestrator**: Structured reports (final return value)
- **Agents ↔ Agents**: Activity log (read at startup, write during work)
- **All ↔ All**: Shared files (plan.md, review.md, lessons.md)

## Token Optimization Strategy

1. **Filesystem as context bus** — Agents read/write shared files instead of receiving large inline prompts
2. **Activity log as progress channel** — Agents write compact progress lines instead of verbose inline updates
3. **Compact report format** — Structured key:value reports instead of prose narratives
4. **Selective agent types** — Use the cheapest capable `subagent_type` for each role:
   - Architect → `Plan` (has read-only tools, sufficient for exploration + planning)
   - Developer → `general-purpose` (needs Edit/Write/Bash tools for implementation)
   - Code Reviewer → `Explore` (has read-only tools, sufficient for review)
5. **All agents use Opus 4.6** — Set `model: "opus"` in Task tool calls for Salesforce-depth reasoning
6. **Scoped task assignment** — Assign specific task numbers to the developer, not "do everything"
7. **Short orchestrator prompts** — Point to files, don't inline content
8. **Max turns control** — Set `max_turns` to bound agent execution time

## Orchestrator Logging Protocol

The orchestrator MUST also write to the activity log at key decision points.
This ensures agents have full context when they start.

**When to log (append to `.claude/orchestration/activity-log.md`):**

| When | Entry |
|---|---|
| User request received | `[timestamp] [orchestrator] START: New request — <1-line summary>` |
| Before delegating to any agent | `[timestamp] [orchestrator] DECISION: Delegating to <agent> for <reason>. Tasks: <scope>` |
| After reading an agent's report | `[timestamp] [orchestrator] PROGRESS: <agent> returned STATUS=<status>. Key: <1-line summary of report>` |
| Routing decision after review | `[timestamp] [orchestrator] DECISION: Review verdict=<verdict>. Action: <approve/rework/escalate>` |
| On blocker resolution | `[timestamp] [orchestrator] PROGRESS: Resolved <agent>'s blocker: <what was done>` |
| Rework cycle start | `[timestamp] [orchestrator] DECISION: Starting rework cycle <n>/3. MUST_FIX: <count>` |
| Escalation to user | `[timestamp] [orchestrator] DECISION: Escalating to user — <reason>` |
| Cycle complete | `[timestamp] [orchestrator] COMPLETE: Task finished. Lessons recorded: <yes/no>` |

## Orchestration Flow

### Phase 1: Task Intake
1. Write the user's request to `.claude/orchestration/task.md` using the template
2. Append to activity log: `[timestamp] [orchestrator] START: New request — <summary>`

### Phase 2: Architecture (call @architect)

1. Log delegation:
   `[timestamp] [orchestrator] DECISION: Delegating to architect. Scope: full Salesforce design`

2. Call the Task tool:
```
Prompt:
─────────────────────
You are the Architect agent. Read your instructions from
`.claude/agents/architect.md` and execute your startup sequence.
The task brief is at `.claude/orchestration/task.md`.
```

**Task tool parameters:**
- `subagent_type`: `Plan`
- `model`: `opus`
- `max_turns`: 20
- `description`: "Architect: SF design plan"

3. **After return:**
   - Read the structured report
   - Log: `[timestamp] [orchestrator] PROGRESS: Architect returned STATUS=<status>. Tasks: <n>, Complexity: <S/M/L>, Gov risks: <n>`
   - If STATUS=blocked → log the blocker, resolve it, re-run
   - Read `.claude/orchestration/activity-log.md` to see the architect's decisions and progress
   - Optionally review `.claude/orchestration/plan.md` before proceeding

### Phase 3: Implementation (call @developer)

1. Determine task batch (for plans with >5 tasks, batch into groups of 3-5)
2. Log delegation:
   `[timestamp] [orchestrator] DECISION: Delegating to developer. Tasks: [1,2,3]`

3. Call the Task tool:
```
Prompt:
─────────────────────
You are the Developer agent. Read your instructions from
`.claude/agents/developer.md` and execute your startup sequence.
Implement tasks [1, 2, 3] from the plan at `.claude/orchestration/plan.md`.
```

**Task tool parameters:**
- `subagent_type`: `general-purpose`
- `model`: `opus`
- `max_turns`: 30
- `description`: "Developer: SF implement tasks"

4. **After return:**
   - Read the structured report
   - Log: `[timestamp] [orchestrator] PROGRESS: Developer returned STATUS=<status>. Completed: [tasks]. Files: <count>`
   - If STATUS=blocked → log, resolve, re-run
   - If STATUS=partial → note remaining tasks for next batch
   - Read the activity log to see per-task progress and any decisions/deviations the developer logged

### Phase 4: Code Review (call @code-reviewer)

1. Log delegation:
   `[timestamp] [orchestrator] DECISION: Delegating to code-reviewer. Files to review: [list from developer report]`

2. Call the Task tool:
```
Prompt:
─────────────────────
You are the Code Reviewer agent. Read your instructions from
`.claude/agents/code-reviewer.md` and execute your startup sequence.
Review the implementation against the plan at `.claude/orchestration/plan.md`.
The developer modified these files: [list from developer report].
```

**Task tool parameters:**
- `subagent_type`: `Explore`
- `model`: `opus`
- `max_turns`: 15
- `description`: "Reviewer: SF code review"

3. **After return:**
   - Read the structured report
   - Read the activity log to see per-file review progress and any critical issues flagged in real time
   - **Pay special attention to** `GOVERNOR_ISSUES` and `SECURITY_ISSUES` counts
   - Route based on verdict:

   | Verdict | Action |
   |---|---|
   | `approve` | Log: `DECISION: Review approved. Proceeding to finalize.` → Phase 6 |
   | `request_changes` | Log: `DECISION: Review verdict=request_changes. Starting rework cycle 1/3. MUST_FIX: <n>, Gov issues: <n>, Security: <n>` → Phase 5 |
   | `needs_discussion` | Log: `DECISION: Escalating to user — reviewer flagged items needing discussion` → Present to user |

### Phase 5: Rework Loop (call @developer again)

1. Log: `[timestamp] [orchestrator] DECISION: Starting rework cycle <n>/3. MUST_FIX: <count>`

2. Call the Task tool:
```
Prompt:
─────────────────────
You are the Developer agent. Read your instructions from
`.claude/agents/developer.md` and execute your startup sequence.
This is a REWORK cycle. Address the review findings at
`.claude/orchestration/review.md`. Focus on MUST_FIX items first.
Read the activity log for the reviewer's per-file notes.
```

**Task tool parameters:**
- `subagent_type`: `general-purpose`
- `model`: `opus`
- `max_turns`: 30
- `description`: "Developer: SF rework fixes"

3. **After return:**
   - Log: `[timestamp] [orchestrator] PROGRESS: Developer rework complete. Fixes applied: [finding IDs]`
   - Go back to Phase 4 (re-review)
   - **Cap at 3 rework cycles** — if still not approved:
     - Log: `[timestamp] [orchestrator] DECISION: Escalating to user — 3 rework cycles exhausted`
     - Present remaining issues to user

### Phase 6: Finalize

1. Collect all LESSONS from agent reports (all phases)
2. If any are non-"none", append them to `.claude/orchestration/lessons.md`:
   - Format: `[YYYY-MM-DD] [agent-name] lesson text`
3. Log: `[timestamp] [orchestrator] COMPLETE: Task finished. Lessons recorded: <yes/no>`
4. Present summary to user including:
   - What was built (from plan)
   - Files created/modified (from developer report)
   - Review verdict and any notable findings
   - Governor limit or security items resolved

## Monitoring Agent Progress

Between agent calls, the orchestrator can read the activity log to understand what happened in detail beyond the structured report. Key things to check:

- **Architect DECISION entries** — Understand *why* the plan looks the way it does (e.g., "chose Batch over Queueable for gov limits")
- **Developer BLOCKER entries** — May need orchestrator intervention (e.g., missing Custom Object dependency)
- **Developer DEVIATION entries** — Flag these for the reviewer's attention
- **Reviewer GOVERNOR_ISSUES** — These are always MUST_FIX in Salesforce; if count > 0, rework is mandatory

For long-running developer tasks, consider using `run_in_background: true` and periodically reading the activity log to monitor progress.

## Error Handling

| Scenario | Orchestrator Action |
|---|---|
| Agent returns STATUS=blocked | Log blocker, resolve it, log resolution, re-run same agent |
| Developer deviates from plan | Log the deviation, reviewer will assess. If pattern repeats, add to lessons. |
| Governor limit violation found | Always require rework — never approve with known gov limit violations |
| Security issue found (CRUD/FLS, SOQL injection) | Always require rework — never approve with security gaps |
| Missing test classes | Require rework if plan specified tests; log lesson if plan omitted tests |
| Reviewer and Developer disagree | Log both perspectives, escalate to user with context |
| >3 rework cycles | Log escalation, present full activity log context to user |
| Agent times out (max_turns) | Log timeout, re-run with higher max_turns or split into smaller tasks |
| Activity log gets very long | Summarize completed phases into a `## Phase Summary` section at the top |

## File Manifest

| File | Written By | Read By | Persistence |
|---|---|---|---|
| `task.md` | Orchestrator | Architect | Per-task (overwritten) |
| `plan.md` | Architect | Developer, Reviewer, Orchestrator | Per-task (overwritten) |
| `review.md` | Reviewer | Developer, Orchestrator | Per-review cycle (overwritten) |
| `lessons.md` | All agents + Orchestrator | All agents | **Persistent** (append-only) |
| `activity-log.md` | All agents + Orchestrator | All agents + Orchestrator | **Per-task** (reset at start, append during) |
| `task-template.md` | — | Orchestrator | Permanent (reference) |

## Quick Reference: Orchestrator Decision Tree

```
User request received
  │
  ├─ Log START to activity-log.md
  ├─ Write task.md
  │
  ├─ Log DECISION: delegate to architect
  ├─ Call Architect (Opus 4.6, Plan, max 20) → plan.md
  ├─ Log PROGRESS: architect report summary
  │    └─ blocked? → log, resolve, log resolution, retry
  │
  ├─ Log DECISION: delegate to developer (tasks batch)
  ├─ Call Developer (Opus 4.6, general-purpose, max 30) → implementation
  ├─ Log PROGRESS: developer report summary
  │    └─ blocked? → log, resolve, log resolution, retry
  │
  ├─ Log DECISION: delegate to code-reviewer
  ├─ Call Reviewer (Opus 4.6, Explore, max 15) → review.md
  ├─ Log PROGRESS: reviewer report summary
  │    ├─ approve → Log DECISION: approved → Phase 6
  │    ├─ request_changes → Log DECISION: rework cycle
  │    │    ├─ Call Developer (rework) → Log progress
  │    │    ├─ Call Reviewer (re-review) → Log progress
  │    │    └─ max 3 cycles → escalate to user
  │    └─ needs_discussion → Log DECISION: escalate → ask user
  │
  ├─ Update lessons.md with all agent LESSONS
  └─ Log COMPLETE to activity-log.md
```
