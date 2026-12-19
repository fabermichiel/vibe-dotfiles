---
name: verify-project
description: Load when an agent must verify its work with the project's own verification commands — discover them from package.json scripts, README or CONTRIBUTING, run only those within the bash allowlist, and report the exact commands and output. Never install packages or run destructive commands.
---

# Verify Project

Use this skill to run the project's configured verification commands.

## Discovery order

1. `package.json` scripts (e.g. `test`, `lint`, `typecheck`, `build`, `check`, `fix`)
2. `README.md` / `CONTRIBUTING.md` — documented verification steps
3. CI configuration (`.github/workflows/`, `.gitlab-ci.yml`) — the commands CI runs

## Rules

- Run only the project's configured verification commands, and only to verify
  your own work.
- The global bash allowlist permits read-only commands and `npm run build`,
  `npm run check`, `npm audit`, `npm run test`, `npm test` en `node <script>` (geen `node -e`). It denies
  `npm install`, `npm update`, `npm audit fix`, `pip`, `curl`, `wget`,
  `git push`, interactive editors, and similar. Note: `npm run fix` is
  allowlisted globally, but the architect, reviewer and git-agent profiles
  deny it — only developers, testers and devops may run it.
- If a needed command is denied, report BLOCKED with the reason — do not work
  around the denylist.
- Never install packages, start servers, or run destructive commands without
  explicit approval.
- Always report the exact command and its output. Never claim tests passed
  unless you actually executed them.

## Output format

```
VERIFICATION:
- command: `...` → PASS/FAIL
  output: [relevant excerpt]

STATUS: [VERIFIED / BLOCKED / NEEDS_CLARIFICATION]

BLOCKERS:
- [denied command or missing verification step]
```

## Zie ook

- `test-plan` — testcases draaien mee via de project-commando's
- `release-notes` — verification evidence in de release notes
