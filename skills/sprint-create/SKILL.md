---
name: sprint-create
description: Load when the Product Owner must turn one or more user requests/items into a new sprint in any project: determine the sprint number, structure each item with the feature-spec skill, create the sprintdoc, and keep the sprint index and backlog consistent. Project-level rules (AGENTS.md, existing docs/sprints/) always override the defaults in this skill.
---

# Sprint aanmaken (project-onafhankelijk)

Gebruik deze skill wanneer je een nieuwe sprint moet opzetten vanuit één of meer items (features/bugfixes) die de user aandraagt. Werkt in elk project; pas de defaults aan aan de projectconventies.

## 0. Eerst: projectregels gaan voor (ALTIJD stap 1)

- Lees vóór je begint de project-instructies: `AGENTS.md` (root en submappen), `docs/README.md`, en de bestaande sprintdocs in `docs/sprints/` (als die bestaan).
- Heeft het project eigen regels over sprintlocatie, backlog, ID-scheme, max aantal items, taal of branch-namen? **Die gaan voor.** De defaults hieronder gelden alleen waar het project niets vastlegt.
- Bij conflicten geldt: projectregels > deze skill.

## Defaults (als het project niets specificeert)

- Sprintdocs: `docs/sprints/sprint-X-<slug>.md` + index `docs/sprints/README.md` (tabel: Sprint | Titel | Items | Status | Doc)
- Backlog: `docs/product/backlog.md`
- Maximaal **5 items per sprint** (features + bugfixes samen)
- Item-ID's: `FEAT-xxx` / `BUG-xxx` / `DEVOPS-xxx`, opvolgend per prefix — volg het bestaande scheme van het project (bijv. mét jaartal: `FEAT-2026-009`)
- Taal in docs: volg de projectconventie (zie `AGENTS.md` van het project)
- Branch-namen: zie de `git-workflow` skill
- Status-emoji's: 📋 Gepland / 🔵 In development / ✅ Complete

## Stappen

1. **Sprintnummer**: hoogste bestaand nummer in `docs/sprints/` + 1; kies een korte slug voor de bestandsnaam (`sprint-6-gedeelde-maandselector.md`)
2. **Item-ID's** toekennen per prefix (volg bestaand scheme)
3. **Per item eerst de `feature-spec` skill** toepassen (GOAL, user value, scope, Given/When/Then acceptance criteria, taken, agent-delegatie) — nooit zelf requirements verzinnen
4. **Max 5 items**; bij meer items verdeel je over meerdere sprints en meld je dat expliciet als scope-bepaling
5. **Sprintdoc schrijven** met deze secties:
   - Document informatie (sprint, branches, status 📋 Gepland, datum, bron, Product Owner)
   - Samenvatting (wat levert de sprint op?)
   - Scope (in scope / out of scope — expliciet)
   - Items: per item ID + type + probleem + acceptance criteria (Given/When/Then) + status
   - Definition of Done (checklist per item + docs-consistentie)
   - Agent delegatie (Architect / Developer(s) / Tester(s) / Reviewer / DevOps / Git-agent: nodig of niet)
6. **Branch-namen** in de sprintdoc vermelden (default, zie git-workflow): sprint branch `sprint/sprint-X` vanaf `main` (PO delegeert de aanmaak aan de git-agent bij sprint-start, in samenspraak), per item `sprint/sprint-X-<type>-<naam>` vanaf de sprint branch — nooit direct vanaf `main`
7. **Indexen bijwerken**: nieuwe rij in de sprint-tabel in `docs/sprints/README.md`; sprint toevoegen onder `## Backlog` in `docs/product/backlog.md` met items + verwijzing naar de sprintdoc. Bij sprint-start: verplaats naar "Current sprint".
8. **Status**: start als 📋 Gepland; pas ✅ Complete ná merge via PR én Reviewer PASS (gebruik `acceptance-check` voor het eindoordeel op basis van tester/reviewer-bewijs, nooit op basis van de developer-claim alleen)
9. **Git**: commit nooit direct op `main`; documentatie/housekeeping buiten een sprint gaat via `misc/<naam>` vanaf `main` (zie git-workflow)

## Als het project nog geen sprintstructuur heeft

Scaffold dan de defaults: `docs/sprints/` (met `README.md` index), `docs/product/backlog.md`, en verwijs in de sprintdoc naar de branch-strategie uit de `git-workflow` skill.

## Zie ook

- `feature-spec` — per item structureren vóór plaatsing in een sprint
- `acceptance-check` — sprint pas Complete verklaren op basis van bewijs
- `git-workflow` — branch-naamgeving en commit-conventies
