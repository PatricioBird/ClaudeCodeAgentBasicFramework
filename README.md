# Claude Code Basic Agent Orchestration Framework

A reusable subagent orchestration pattern for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that coordinates three specialized agents — **Architect**, **Developer**, and **Code Reviewer** — through a filesystem-based communication bus.

This framework is pre-configured for **Salesforce Core Platform** development but can be adapted to any technology stack.

## Architecture

```
User Request
    |
    v
+---------------+     writes/reads    +---------------------------+
| Orchestrator  |<==================>|  .claude/orchestration/    |
| (main session)|                    |  task.md, plan.md,         |
+-------+-------+                    |  review.md, lessons.md,    |
        |                            |  activity-log.md           |
        | Task tool calls            +---------------------------+
        | (all Opus 4.6)                   ^  ^  ^
        |                                  |  |  |      all agents
        +------------------+               |  |  |     read & write
        |                  |               |  |  |
  +-----v------+  +-------v----+  +-------v--v--v--+
  | Architect  |  | Developer  |  | Code Reviewer   |
  | (Plan)     |  | (Implement)|  | (Review)        |
  +------------+  +------------+  +-----------------+
```

### How It Works

1. **Orchestrator** (your main Claude Code session) receives a user request
2. **Architect** explores the codebase, designs an implementation plan
3. **Developer** implements code changes following the plan
4. **Code Reviewer** verifies the implementation against the plan and platform standards
5. If issues found, **Developer** reworks based on review feedback (max 3 cycles)
6. All agents log progress to a shared **activity log** for full transparency

### Key Design Principles

| Principle | How |
|---|---|
| **Filesystem as shared memory** | Agents communicate through files, not bloated prompts — saves ~60-80% tokens |
| **Activity log for transparency** | Every agent writes progress updates; downstream agents read full context at startup |
| **Structured reports** | Compact `KEY: value` format for agent-to-orchestrator communication |
| **Persistent learning** | `lessons.md` accumulates insights across sessions — agents get smarter over time |
| **Bounded rework** | Max 3 review/fix cycles before escalating to the user |

## Setup

### Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated
- A project repository (any language/platform)

### Installation

#### Option 1: Clone and copy

```bash
# Clone this framework
git clone https://github.com/PatricioBird/ClaudeCodeAgentBasicFramework.git

# Copy to your project
cp -r ClaudeCodeAgentBasicFramework/.claude /path/to/your/project/
```

#### Option 2: Direct download into your project

```bash
cd /path/to/your/project

# Create directories
mkdir -p .claude/agents .claude/orchestration

# Download agent files
curl -sL https://raw.githubusercontent.com/PatricioBird/ClaudeCodeAgentBasicFramework/main/.claude/agents/architect.md -o .claude/agents/architect.md
curl -sL https://raw.githubusercontent.com/PatricioBird/ClaudeCodeAgentBasicFramework/main/.claude/agents/developer.md -o .claude/agents/developer.md
curl -sL https://raw.githubusercontent.com/PatricioBird/ClaudeCodeAgentBasicFramework/main/.claude/agents/code-reviewer.md -o .claude/agents/code-reviewer.md

# Download orchestration files
curl -sL https://raw.githubusercontent.com/PatricioBird/ClaudeCodeAgentBasicFramework/main/.claude/orchestration/orchestrator-guide.md -o .claude/orchestration/orchestrator-guide.md
curl -sL https://raw.githubusercontent.com/PatricioBird/ClaudeCodeAgentBasicFramework/main/.claude/orchestration/activity-log.md -o .claude/orchestration/activity-log.md
curl -sL https://raw.githubusercontent.com/PatricioBird/ClaudeCodeAgentBasicFramework/main/.claude/orchestration/lessons.md -o .claude/orchestration/lessons.md
curl -sL https://raw.githubusercontent.com/PatricioBird/ClaudeCodeAgentBasicFramework/main/.claude/orchestration/task-template.md -o .claude/orchestration/task-template.md
```

### Post-Install Configuration

After copying the files to your project:

#### 1. Verify the directory structure

```
your-project/
  .claude/
    agents/
      architect.md          # Architecture & design agent
      developer.md           # Implementation agent
      code-reviewer.md       # Code review agent
    orchestration/
      orchestrator-guide.md  # Orchestration flow reference
      activity-log.md        # Shared progress log (append-only during tasks)
      lessons.md             # Persistent learning across sessions
      task-template.md       # Template for task briefs
```

#### 2. For Salesforce projects (ready out of the box)

The framework ships pre-configured for Salesforce Core Platform:
- Governor limit awareness in architecture and review
- Apex/LWC/Aura coding standards
- Deployment dependency ordering
- CRUD/FLS and security review checklists
- Test class requirements (75% minimum coverage)
- Source format path conventions

**Only verify:**
- Your `sfdx-project.json` exists (agents read the API version from it)
- Your source path matches `force-app/main/default/` (or update the references in agent files)

#### 3. For non-Salesforce projects (adapt the agents)

Replace the Salesforce-specific sections in each agent with your platform's equivalents:

**`architect.md`** — Replace:
- "Salesforce Platform Expertise" section with your platform's architecture constraints
- "Design Constraints" table with your platform's limits (e.g., rate limits, memory caps)
- "Architectural Patterns to Prefer" with your framework patterns
- "Deployment Dependency Awareness" with your build/deploy ordering

**`developer.md`** — Replace:
- "Salesforce Development Standards" section with your language/framework conventions
- "Apex Conventions" / "LWC Conventions" with your coding standards
- "Meta-XML Template" with your platform's boilerplate requirements
- "Governor Limit Awareness" checklist with your performance checklist

**`code-reviewer.md`** — Replace:
- "Salesforce-Specific Review Checklist" with your platform's quality gates
- "Governor Limit Violations" table with your performance anti-patterns
- "Security Review" table with your platform's security concerns (OWASP, etc.)
- "Apex Quality Review" / "LWC Quality Review" tables with your code quality standards

**The following are platform-agnostic and work as-is:**
- Startup sequences
- Progress reporting / activity log protocol
- Report formats
- Orchestration flow
- Rework loop
- Learning mechanism

## Usage

### Start Claude Code in your project

```bash
cd /path/to/your/project
claude
```

### Let the orchestrator coordinate

When you give Claude Code a task, it will follow the orchestration flow defined in `orchestrator-guide.md`:

```
You: "Add a new Apex trigger to validate Account phone numbers before insert"
```

Claude Code (as orchestrator) will:
1. Write the task to `.claude/orchestration/task.md`
2. Call the **Architect** to design the plan
3. Call the **Developer** to implement
4. Call the **Code Reviewer** to validate
5. Rework if needed, then present results

### Monitor progress

During execution, you can check the activity log to see real-time progress:

```
.claude/orchestration/activity-log.md
```

This shows every agent's progress updates, decisions, and blockers.

### Invoke agents directly

You can also call agents individually using the `@` syntax:

```
@architect Design an approach for bulk Account deduplication
@developer Implement task 3 from the current plan
@code-reviewer Review the changes in force-app/main/default/classes/
```

## File Reference

| File | Purpose | Written By | Persistence |
|---|---|---|---|
| `agents/architect.md` | Architect agent instructions | You (config) | Permanent |
| `agents/developer.md` | Developer agent instructions | You (config) | Permanent |
| `agents/code-reviewer.md` | Code reviewer agent instructions | You (config) | Permanent |
| `orchestration/orchestrator-guide.md` | Orchestration flow reference | You (config) | Permanent |
| `orchestration/task.md` | Current task brief | Orchestrator | Per-task (overwritten) |
| `orchestration/plan.md` | Implementation plan | Architect | Per-task (overwritten) |
| `orchestration/review.md` | Code review findings | Code Reviewer | Per-review (overwritten) |
| `orchestration/activity-log.md` | Shared progress log | All agents | Per-task (reset + append) |
| `orchestration/lessons.md` | Accumulated learnings | All agents | **Persistent** (append-only) |
| `orchestration/task-template.md` | Template for task briefs | Reference only | Permanent |

## Model Configuration

All agents are configured to use **Claude Opus 4.6** via YAML frontmatter:

```yaml
---
model: claude-opus-4-6
---
```

To change the model for any agent, edit the frontmatter in its `.md` file. Available models:
- `claude-opus-4-6` — Most capable, best for complex Salesforce architecture and review
- `claude-sonnet-4-5-20250929` — Balanced capability and speed
- `claude-haiku-4-5-20251001` — Fastest, suitable for simple tasks

## Learning System

The `lessons.md` file is the framework's long-term memory. All agents read it at startup and contribute new entries when they discover reusable insights.

**How it works:**
1. Agent encounters an issue or discovers a pattern
2. Agent includes the lesson in its `LESSONS` report field
3. Orchestrator appends it to `lessons.md` with timestamp and agent name
4. All future agent invocations benefit from the accumulated knowledge

**Best practices:**
- Do not delete lessons — they're append-only by design
- Periodically review `lessons.md` and consolidate duplicates
- When starting a new project, start with an empty `lessons.md` (keep the template headers)
- Lessons from one project can be selectively copied to another if applicable

## License

See [LICENSE](LICENSE) file.
