---
name: report-conflict
description: Load when a subagent hits a conflict between approved requirements/architecture and the existing codebase (or between two requirements) — produces a structured conflict report to the parent agent instead of silently changing requirements or architecture.
---

# Report Conflict

Use this skill when the approved requirements or architecture conflict with
what you find. Never silently change product requirements or architectural
decisions — report the conflict to the parent agent.

## Output format

```
CONFLICT REPORT:

CONFLICT:
[one-sentence description]

REQUIREMENT / ARCHITECTURE SAYS:
[what the approved requirement or architecture states — cite document/section]

CODE / REALITY SHOWS:
[what the existing codebase or constraints actually do — cite files/lines]

WHY IT CONFLICTS:
[the concrete incompatibility]

OPTIONS:
- A: [option] — trade-offs: ...
- B: [option] — trade-offs: ...

RECOMMENDATION:
[which option you recommend and why]

IMPACT IF UNRESOLVED:
[what breaks or stays blocked]
```

Do not proceed with your preferred option until the parent agent decides.

## Zie ook

- `adr` — het architectuurbesluit dat conflicteert
- `feature-spec` — de requirement die conflicteert
- `acceptance-check` — impact op de acceptance criteria
