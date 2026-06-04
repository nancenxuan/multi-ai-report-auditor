# Multi-AI Report Auditor

Report-driven cross-agent audit skill for Claude Code, Codex, and other AI agents.

This skill helps an AI agent audit another agent's long-running work from durable local files instead of fragile chat history. It is designed for workflows where one agent executes a task, writes status reports, and another agent reviews those reports before advising the user.

## What It Does

- Reads local `AGENTS.md` instructions before acting.
- Uses shared memory snapshots such as `shared-claude-memory/MEMORY.md`.
- Audits `AI_Reports`-style project logs:
  - `RUN_STATUS.md`
  - `DECISION_LOG.md`
  - `BLOCKERS.md`
  - `FILE_INVENTORY.md`
  - `ACTION_LOG.md`
  - latest `CHECKPOINTS/` entry
- Cross-checks reported progress with safe read-only evidence such as logs, file listings, timestamps, hashes, and process status.
- Produces findings, missing verification, and the safest next step.

## What It Does Not Do

- It does not call another AI CLI by default.
- It does not automate desktop apps.
- It does not resubmit external jobs or downloads.
- It does not delete files or change scientific/model parameters without user approval.

This is intentionally a lightweight alternative to full agent bridge automation.

## Recommended Project Layout

```text
AI_Reports/
  ProjectName/
    RUN_STATUS.md
    DECISION_LOG.md
    BLOCKERS.md
    FILE_INVENTORY.md
    ACTION_LOG.md
    CHECKPOINTS/
    AUDITS/
```

`AUDITS/` is optional. Use it when an independent review should be preserved separately from the executing agent's own status logs.

## Installation

### Codex

Copy this repository folder into your Codex skills directory, or install it using any Codex skill installer that supports GitHub repositories.

Typical local layout:

```text
~/.codex/skills/multi-ai-report-auditor/
```

### Claude Code

Claude Code can also read the `SKILL.md` as a skill or as reference material. If installing manually, place the folder under:

```text
~/.claude/skills/multi-ai-report-auditor/
```

Keep your actual machine-specific paths in `AGENTS.md`; do not hard-code private paths into the skill.

## Example Prompt

```text
Use multi-ai-report-auditor to inspect the current project reports and tell me whether the other agent's task is complete, blocked, or still running.
```

## Safety Model

The default workflow is read-only audit. If a task requires rerunning jobs, deleting files, changing simulation parameters, or switching methods after a failure, the agent should stop and ask the user first.

## Repository Structure

```text
SKILL.md
agents/openai.yaml
references/report-system.md
```

## License

MIT License.
