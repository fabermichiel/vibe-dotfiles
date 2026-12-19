---
name: feature-spec
description: Load when the Product Owner must turn a user request or business goal into a structured, testable feature plan (goal, scope, Given/When/Then acceptance criteria, tasks, agent delegation) before spawning any subagent.
---

# Feature Spec

Use this skill to convert a raw user request into a feature plan. Do not
prescribe technical implementation — that is the Architect's job.

## Steps

1. **Restate the business goal** in one or two sentences. If the goal is
   unclear, ask the user a clarifying question first when missing information
   would materially change the result.
2. **Define user value**: who benefits and why.
3. **Define scope**: what is included, what is explicitly out of scope. Do not
   expand scope without naming it as a scope change.
4. **Write acceptance criteria** as Given/When/Then statements. Every criterion
   must be specific and testable by a tester.
5. **Break the feature into tasks** small enough for one agent each.
6. **Map tasks to agents** (architect, developers, testers, reviewer, devops).

## Output format

```
FEATURE:
[feature name]

GOAL:
[goal]

USER VALUE:
[value]

SCOPE:
[in scope]

OUT OF SCOPE:
[out of scope]

ACCEPTANCE CRITERIA:
- Given ... When ... Then ...
- ...

TASKS:
1. [task] — [agent]
2. ...

AGENT DELEGATION:
- Architect: [required/not required]
- Developer(s): [required/not required]
- Tester(s): [required/not required]
- Reviewer: [required/not required]
- DevOps: [required/not required]
- Git: [required/not required — de PO voert lokale omkeerbare git zelf uit volgens de git-workflow skill; sprint-branch naar main en push/PRs zijn altijd de user's job]

STATUS:
[Planning / In Development / Testing / Review / Complete]
```

## Zie ook

- `sprint` — items bundelen tot een sprint en de sprint draaien/afsluiten
- `test-plan` — acceptance criteria vertalen naar testcases
- `acceptance-check` — verdict op basis van de criteria
