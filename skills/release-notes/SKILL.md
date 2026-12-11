---
name: release-notes
description: Load when the Product Owner or DevOps engineer must produce release notes or a deployment summary from completed features — features, fixes, breaking changes, migration notes, deployment and rollback info, with verification evidence.
---

# Release Notes

Use this skill to summarize completed work for a release or deployment.

## Inputs

- Feature specs and acceptance checks (what was built and verified)
- Review reports (approval status)
- DevOps reports (pipelines, deployments, rollback strategy)

## Output format

```
RELEASE NOTES:
[version / date]

HIGHLIGHTS:
- [most important user-facing change]

FEATURES:
- [feature] — [user value] — verified by: [acceptance check / review]

FIXES:
- [fix] — [issue] — verified by: ...

BREAKING CHANGES:
- [change] — migration required: [what users must do]

MIGRATIONS:
- [migration step] — from ADR/architecture: ...

DEPLOYMENT:
- what: [artifact/version]
- when: [timestamp]
- environments: [staging/production] — status
- verified by: [health checks, smoke tests, pipeline run]
- rollback: [strategy]

VERIFICATION EVIDENCE:
- tests: [command + result]
- review: [STATUS]
- pipelines: [name + status]
```

## Rules

- Only claim what was actually verified — cite the evidence.
- Never include secrets, credentials, or internal hostnames in release notes.
- Note: `git push` is on the bash denylist — draft the notes and PR body,
  do not push.

## Zie ook

- `acceptance-check` — evidence voor "verified by"
- `adr` — migraties en breaking changes uit ADR's
- `verify-project` — verificatie-commando's en hun output
