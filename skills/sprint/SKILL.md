---
name: sprint
description: Load when the Product Owner runs a sprint in any project. Covers the full lifecycle in samenspraak with the user: when a sprint starts and ends, when it is done, how the PO communicates during the sprint, plus creating the sprintdoc and keeping the sprint index and backlog consistent. Project-level rules (AGENTS.md, existing docs/sprints/) always override the defaults in this skill.
---

# Sprint — volledige levenscyclus (project-onafhankelijk)

Gebruik deze skill voor de **hele sprint-levenscyclus**: van het moment dat de user items aandraagt tot en met het afsluiten van de sprint. Werkt in elk project; pas de defaults aan aan de projectconventies.

## 0. Eerst: projectregels gaan voor (ALTIJD stap 1)

- Lees vóór je begint de project-instructies: `AGENTS.md` (root en submappen), `docs/README.md`, en de bestaande sprintdocs in `docs/sprints/` (als die bestaan).
- Heeft het project eigen regels over sprintlocatie, backlog, ID-scheme, max aantal items, taal of branch-namen? **Die gaan voor.** De defaults hieronder gelden alleen waar het project niets vastlegt.
- Bij conflicten geldt: projectregels > deze skill.

## 1. Levenscyclus-overzicht

📋 Gepland → 🔵 In development → ✅ Complete

Een sprint doorloopt deze statussen in de sprint-index (`docs/sprints/README.md`) en in de sprintdoc.

## 2. Wanneer start een sprint?

Een sprint start **pas ná expliciete instemming van de user**. De PO doet een voorstel, de user keurt goed, past aan of splitst — de PO start nooit eenzijdig.

1. De user draagt items aan (features/bugfixes) of vraagt om status.
2. De PO structureert elk item eerst met de `feature-spec` skill (GOAL, user value, scope, Given/When/Then acceptance criteria, taken, agent-delegatie) — nooit zelf requirements verzinnen.
3. De PO presenteert het **sprintvoorstel** aan de user: scope (in/out), items met ID's, Definition of Done, branch-strategie, en de geschatte volgorde. Bij meer dan max. 5 items verdeelt de PO over meerdere sprints en meldt dat expliciet als scope-bepaling.
4. Pas na goedkeuring door de user: sprintdoc schrijven, index + backlog bijwerken, en de PO de sprint branch zelf aanmaakt vanaf `main` (volgens de git-workflow skill).
5. Daarna zet de PO de status op 🔵 In development. Vóór die start staat de sprint 📋 Gepland.

Het sprintdoc en de index-rij mogen al als 📋 Gepland worden prepared als onderdeel van het sprintvoorstel (stap 3); de status 🔵 In development volgt pas ná goedkeuring van de user.

## 3. Hoe werkt de PO met de user tijdens de sprint (samenspraak)

- **Alle communicatie met de user loopt via de PO.** Subagents stellen geen vragen rechtstreeks aan de user; zij leveren vragen/blokkers aan bij de PO. De PO vat samen, bundelt en communiceert — via `ask_user_question` (mag altijd). Antwoorden van de user worden door de PO teruggekoppeld aan de betrokken agent.
- Werk items **één voor één af**, tenzij de user expliciet aangeeft dat items parallel mogen.
- **Scope-wijzigingen** (extra items, nieuwe eisen) worden altijd expliciet benoemd als scope change — nooit sluw bijschrijven.
- Bij twijfel of blokkade: de PO vraagt de user, in plaats van zelf te beslissen.
- Statusrapport ("Hoe staat het met de sprint?") geeft de PO op verzoek: per item de status en het acceptance-check-oordeel.
- **Push en PRs zijn altijd de user's job** — de PO en agents pushen nooit zelf.

## 4. Per item binnen de sprint

Volgorde per item: **Architect (goedgekeurd plan) → developer(s) → tester(s) → Reviewer → acceptance-check → user-akkoord.**

- Een item krijgt pas ✅ als `acceptance-check` op basis van tester/reviewer-bewijs **COMPLETE** oordeelt **én** de user expliciet akkoord heeft gegeven — nooit op de claim van de developer alleen.
- De PO presenteert het acceptance-check-oordeel aan de user en vraagt expliciet om akkoord voordat het item op ✅ wordt gezet.
- Per item een feature branch vanaf de sprint branch (`sprint/sprint-X-<type>-<naam>`, zie `git-workflow`). Na acceptance-check COMPLETE vraagt de PO de user hoe er gemerged wordt: **lokaal mergen door de PO** of **user pusht de item-branch en maakt zelf een PR op GitHub** (item-branch → sprint branch). Elke merge levert **altijd een merge-commit** op — nooit fast-forward of squash (zie `git-workflow`). De PR van de sprint branch naar `main` is altijd aan de user.
- De PO bewaakt de scope en evalueert tussenresultaten; bij problemen gaat het werk terug naar de juiste agent.

## 5. Wanneer eindigt een sprint — wanneer is deze afgerond?

Een sprint is **afgerond (✅ Complete)** wanneer aan álle voorwaarden is voldaan:

1. Elk item is ✅ Complete volgens `acceptance-check` (bewijs van tester én reviewer, niet de developer-claim) **én** expliciete user-akkord per item;
2. de documentatie consistent is (sprintdoc, sprint-index, backlog bijgewerkt);
3. de sprint branch via PR is gemerged naar `main` (PR-mergen is de user's job; altijd met een merge-commit, geen squash/fast-forward) én de Reviewer STATUS `APPROVED` heeft gegeven (`APPROVED_WITH_CONDITIONS` telt alleen als alle conditions zijn opgelost);
4. de PO een **sprint-samenvatting** aan de user presenteert (wat levert de sprint op, bewijs per item, evt. `release-notes`) en de user de afsluiting **expliciet bevestigt**.

Pas ná die bevestiging zet de PO de status op ✅ Complete. Een sprint is dus nóóit automatisch klaar: zonder user-bevestiging blijft hij 🔵.

Na afronding start een nieuwe sprint alleen als de user daarom vraagt of nieuwe items aandraagt.

## 6. Defaults (als het project niets specificeert)

- Sprintdocs: `docs/sprints/sprint-X.md` + index `docs/sprints/README.md` (tabel: Sprint | Items | Status | Doc)
- Sprint-benaming: **uitsluitend `sprint-<nummer>`** — nooit een slug, samenvatting of titel in de naam (niet in de bestandsnaam van het sprintdoc, niet in de branch-naam, niet in de index). Item-branches houden hun eigen suffix (`sprint/sprint-X-<type>-<naam>`).
- Backlog: `docs/product/backlog.md`
- Maximaal **5 items per sprint** (features + bugfixes samen)
- Item-ID's: `FEAT-xxx` / `BUG-xxx` / `DEVOPS-xxx`, opvolgend per prefix — volg het bestaande scheme van het project (bijv. mét jaartal: `FEAT-2026-009`)
- Taal in docs: volg de projectconventie (zie `AGENTS.md` van het project)
- Branch-namen: zie de `git-workflow` skill
- Status-emoji's: 📋 Gepland / 🔵 In development / ✅ Complete

## 7. Sprint aanmaken (stappen na goedkeuring user)

1. **Sprintnummer**: hoogste bestaand nummer in `docs/sprints/` + 1; de bestandsnaam is uitsluitend `sprint-<nummer>.md` (bijv. `sprint-6.md`) — geen slug, samenvatting of titel
2. **Item-ID's** toekennen per prefix (volg bestaand scheme)
3. **Per item de `feature-spec` skill** toegepast (zie stap 2 in sectie 2)
4. **Sprintdoc schrijven** met deze secties:
   - Document informatie (sprint, branches, status 📋 Gepland, datum, bron, Product Owner)
   - Samenvatting (wat levert de sprint op?)
   - Scope (in scope / out of scope — expliciet)
   - Items: per item ID + type + probleem + acceptance criteria (Given/When/Then) + status
   - Definition of Done (checklist per item + docs-consistentie)
   - Agent delegatie (Architect / Developer(s) / Tester(s) / Reviewer / DevOps: nodig of niet; git volgens de git-workflow skill door de PO)
5. **Branch-namen** in de sprintdoc vermelden (default, zie git-workflow): sprint branch `sprint/sprint-X` vanaf `main` (de PO maakt de branch zelf aan bij sprint-start, volgens de git-workflow skill), per item `sprint/sprint-X-<type>-<naam>` vanaf de sprint branch — nooit direct vanaf `main`
6. **Indexen bijwerken**: nieuwe rij in de sprint-tabel in `docs/sprints/README.md`; sprint toevoegen onder `## Backlog` in `docs/product/backlog.md` met items + verwijzing naar de sprintdoc. Bij sprint-start: verplaatsen naar "Current sprint" en status 🔵.
7. **Git**: commit nooit direct op `main`; documentatie/housekeeping buiten een sprint gaat via `misc/<naam>` vanaf `main` (zie git-workflow)

## Als het project nog geen sprintstructuur heeft

Scaffold dan de defaults: `docs/sprints/` (met `README.md` index), `docs/product/backlog.md`, en verwijs in de sprintdoc naar de branch-strategie uit de `git-workflow` skill.

## Zie ook

- `feature-spec` — per item structureren vóór plaatsing in een sprint
- `acceptance-check` — item/sprint pas Complete verklaren op basis van bewijs
- `git-workflow` — verplicht bij elke git-operatie verder dan read-only inspectie en git add/commit: safety policy, consultatieregel, branch-naamgeving en commit-conventies (incl. Mistral Vibe-trailer)
- `release-notes` — sprint-samenvatting / release notes bij afsluiting
