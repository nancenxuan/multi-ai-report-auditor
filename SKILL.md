---
name: multi-ai-report-auditor
description: Report-driven cross-agent audit workflow for Codex, Claude Code, and other AI agents. Use when the user asks to check, supervise, audit, verify, continue, or summarize another AI agent's long-running work; inspect shared AGENTS.md instructions, synced memory, and AI_Reports-style project report files before relying on chat history or taking action.
---

# Multi-AI Report Auditor

Use this skill to audit cross-agent work from durable local files, not from fragile chat memory. The default mode is read-only review: do not invoke another AI CLI, do not run bridge automation, and do not consume additional model quota unless the user explicitly asks.

## Core Workflow

1. Read the nearest workspace `AGENTS.md`.
2. If that file points to a global `AGENTS.md`, read it next.
3. Read the shared memory index named by `AGENTS.md` (often `shared-claude-memory/MEMORY.md`) and only the memory files relevant to the user's request.
4. Identify the project report directory from `AGENTS.md` or the user's request.
5. Read report files in this order when present:
   - `RUN_STATUS.md`
   - `DECISION_LOG.md`
   - `BLOCKERS.md`
   - `FILE_INVENTORY.md`
   - `ACTION_LOG.md`
   - latest file in `CHECKPOINTS/`
6. Cross-check current reality only with safe read-only inspections: logs, file listings, process status, timestamps, hashes, and report freshness.
7. Report findings before recommendations.

If report files are missing, stale, or contradictory, say that clearly and ask for the missing source or perform only read-only discovery. Read large agent JSONL histories only when the report system is insufficient.

## Audit Output

Prefer this structure:

```markdown
Findings
- [P0/P1/P2/P3] Concrete issue with file, log, or timestamp evidence.

Current State
- What appears complete, running, blocked, or unverified.

Missing Verification
- Checks still needed before the user can trust the work.

Safe Next Step
- The least risky next action, including whether user approval is required.
```

If there are no issues, say so explicitly and still name residual risks.

## Hard Stops

Ask the user before any of these:

- Re-submitting external jobs, API requests, downloads, or other quota-consuming actions.
- Deleting or moving large files, generated datasets, run outputs, or important intermediate data.
- Changing simulation dates, model domains, physics schemes, data ranges, output strategy, or other core scientific parameters.
- Switching methods after a failure, timeout, or blocker.
- Installing bridge tools that call another AI CLI or automate desktop apps.

Do not treat "Claude said it is done" or "Codex said it is done" as evidence by itself. Prefer report files, logs, output artifacts, and reproducible checks.

## Writing Audit Records

Only write audit files when the user asks or the local `AGENTS.md` requires it. When writing, use the project's report directory and create an `AUDITS/` subdirectory with timestamped files such as:

```text
AUDITS/YYYY-MM-DD_HHMM_codex-audit.md
AUDITS/YYYY-MM-DD_HHMM_claude-audit.md
```

Keep audit records concise: source files read, findings, missing verification, and approved next step. Do not duplicate full logs.

## Memory Sync

If the workflow uses a synced shared-memory directory, treat it as a read-only snapshot. When freshness matters, inspect the sync log or compare hashes/timestamps between source and shared copies. Do not edit agent-internal memory directories unless the user explicitly asks.

## Reference

For the reusable report directory schema and examples, read `references/report-system.md`.
