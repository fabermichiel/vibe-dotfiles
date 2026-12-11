---
name: adr
description: Load when the Architect must record an important architectural decision as an ADR (Architecture Decision Record): context, decision, alternatives, consequences, status — stored under docs/adr/.
---

# Architecture Decision Record (ADR)

Use this skill to document an important architectural decision. Every
architectural decision must have a reason.

## Steps

1. Pick the next ADR number: `docs/adr/NNNN-title.md` (NNNN = 0001, 0002, ...).
2. Write the ADR using the template below.
3. Set the status lifecycle: `proposed` → `accepted` (after review) →
   `deprecated` / `superseded by ADR-NNNN` when replaced.
4. Reference the ADR from the architecture document or implementation plan.

## Template

```
# ADR-NNNN: [title]

STATUS: [proposed / accepted / deprecated / superseded by ADR-NNNN]

CONTEXT:
[what problem or constraint forces this decision]

DECISION:
[the decision, stated concretely]

ALTERNATIVES CONSIDERED:
- [alternative A] — rejected because ...
- [alternative B] — rejected because ...

CONSEQUENCES:
- positive: ...
- negative / risks: ...

RELATED:
- [ADR-NNNN, architecture doc, requirement]
```

## Zie ook

- `feature-spec` — architectuurkeuzes in het feature plan
- `release-notes` — migraties verwijzen naar ADR's
- `report-conflict` — als code conflicteert met een ADR
