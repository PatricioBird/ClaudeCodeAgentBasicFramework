# Activity Log

> Shared, append-only progress log. Every agent and the orchestrator appends entries here.
> All parties read this at startup to understand full context of what has happened.

## Format
<!-- [YYYY-MM-DD HH:MM] [ROLE] ACTION: description -->
<!-- ROLE: orchestrator | architect | developer | code-reviewer -->
<!-- ACTION: START | PROGRESS | DECISION | BLOCKER | COMPLETE -->
