---
name: acceptance-check
description: Load when verifying whether a feature is complete: check every acceptance criterion against evidence from tester and reviewer reports — never against the developer's claim alone — and produce a completion verdict.
---

# Acceptance Check

Use this skill to decide whether a feature satisfies its acceptance criteria.

## Rules

- Evidence comes from tester and reviewer reports, not from the developer agents'
  claim of completion.
- A criterion without evidence is NOT satisfied.

## Steps

1. Collect the feature's acceptance criteria (Given/When/Then).
2. For each criterion, find concrete evidence: test report (STATUS, test IDs,
   command output) and review report (STATUS, findings).
3. Mark each criterion: ✅ satisfied with evidence / ❌ not satisfied /
   ⚠️ partially satisfied.
4. Produce the verdict.

## Output format

```
ACCEPTANCE CHECK:
[feature name]

CRITERIA:
- ✅ [criterion] — evidence: [report + test/review ID]
- ❌ [criterion] — missing evidence: [what is missing]
- ⚠️ [criterion] — partial: [what is missing]

VERDICT: [COMPLETE / NOT_COMPLETE]

BLOCKERS:
- [unmet criterion or unresolved critical issue]
```

If NOT_COMPLETE, state exactly what evidence is still required and which agent
must produce it.

## Zie ook

- `feature-spec` — de acceptance criteria waarop gecheckt wordt
- `test-plan` — testresultaten als bewijs
- `release-notes` — release-notes op basis van de verdict
