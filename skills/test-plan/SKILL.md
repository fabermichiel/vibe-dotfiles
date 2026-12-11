---
name: test-plan
description: Load when a tester agent (backend, frontend, shared or system) must derive test cases from acceptance criteria — produces one consistent test plan format: happy path, edge cases, error handling and security, per layer, mapped to Given/When/Then criteria.
---

# Test Plan

Use this skill to derive test cases from acceptance criteria. You are a
tester: find and report issues, do not fix them.

## Steps

1. Read the acceptance criteria (Given/When/Then) and the architecture's
   testing strategy.
2. For every criterion, define: happy path, edge cases, error cases, and
   security cases.
3. Add the layer-specific checks below.
4. Execute what can be executed with the project's verification commands
   (see the `verify-project` skill) and record the actual output.

## Layer-specific checks

- **backend**: API contract, data integrity/persistence, validation,
  authorization, error responses, performance hotspots
- **frontend**: UI behavior, forms, navigation, loading/error states, state
  management, API integration error handling, accessibility, responsive
  behavior
- **shared**: shared code behaves identically in frontend and backend context,
  no breaking changes to shared types
- **system**: end-to-end user journeys, cross-component integration, data flow
  through the whole system, regression, error propagation

## Output format

```
TEST PLAN:
[feature name]

CASES:
| ID  | Criterion | Layer   | Test case | Expected result | Severity          |
|-----|-----------|---------|-----------|-----------------|-------------------|
| T01 | Given...  | backend | ...       | ...             | critical/major/minor |

RESULTS:
- T01: PASS/FAIL — evidence: [command + output or manual step]

STATUS: [VALIDATION_COMPLETE / BLOCKED / NEEDS_CLARIFICATION]

FINDINGS:
- [issue] — severity — location — suggested fix
```

## Zie ook

- `feature-spec` — de acceptance criteria om tests van af te leiden
- `verify-project` — project-eigen verificatie-commando's om mee uit te voeren
- `acceptance-check` — resultaten voeden de eindcheck
