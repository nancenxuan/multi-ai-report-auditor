# Report System Reference

Use this reference when creating, checking, or auditing an `AI_Reports`-style project status directory.

## Recommended Layout

```text
AI_Reports/
  ProjectName/
    RUN_STATUS.md
    DECISION_LOG.md
    BLOCKERS.md
    FILE_INVENTORY.md
    ACTION_LOG.md
    CHECKPOINTS/
      YYYY-MM-DD_HHMM_short-label.md
    AUDITS/
      YYYY-MM-DD_HHMM_codex-audit.md
      YYYY-MM-DD_HHMM_claude-audit.md
```

`AUDITS/` is optional. Use it when an independent agent review should be preserved separately from the executing agent's own status logs.

## File Purposes

- `RUN_STATUS.md`: current phase, last update time, what is running, what is complete, next planned step, pending approvals.
- `DECISION_LOG.md`: user decisions, alternatives considered, final chosen method, and outcome.
- `BLOCKERS.md`: active and resolved blockers with symptoms, impact, status, and whether user approval is needed.
- `FILE_INVENTORY.md`: important inputs, intermediates, outputs, sizes, validation status, and whether deletion is allowed.
- `ACTION_LOG.md`: chronological commands/actions, directories, results, and success/failure status.
- `CHECKPOINTS/`: stage snapshots at meaningful completion points.
- `AUDITS/`: third-party review records from another agent.

## Freshness Checks

When auditing a report:

1. Compare `RUN_STATUS.md` update time with current output/log timestamps.
2. Confirm that "completed" claims have matching artifacts or log success markers.
3. Confirm that "running" claims have active processes or recently updated logs/outputs.
4. Confirm blockers marked "resolved" have evidence in `DECISION_LOG.md`, `ACTION_LOG.md`, or logs.
5. Confirm proposed deletions or reruns are explicitly allowed by the user or marked pending approval.

## Safe Review Commands

Prefer read-only checks:

```text
list report files
read report files
list output files and timestamps
tail logs
search logs for FATAL, ERROR, SUCCESS, COMPLETE
compare hashes when sync freshness matters
inspect process status
```

Avoid write actions unless the user asks for an audit record or a status update.

## Audit Record Template

```markdown
# Cross-Agent Audit

Time: YYYY-MM-DD HH:MM
Project: ProjectName
Auditor: Codex or Claude

## Sources Read
- RUN_STATUS.md
- DECISION_LOG.md
- BLOCKERS.md
- FILE_INVENTORY.md
- ACTION_LOG.md
- CHECKPOINTS/latest.md

## Findings
- [P1] ...

## Current State
- ...

## Missing Verification
- ...

## Safe Next Step
- ...
```

## Severity Labels

- `P0`: Immediate data loss, runaway cost, unsafe external action, or invalid scientific result likely.
- `P1`: Serious correctness or completion risk; do not proceed without fixing or verifying.
- `P2`: Important gap or stale report; proceed cautiously after a targeted check.
- `P3`: Minor documentation, clarity, or housekeeping issue.
