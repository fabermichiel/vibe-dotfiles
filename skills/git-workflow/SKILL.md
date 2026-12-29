---
name: git-workflow
description: Load when any git operation beyond read-only inspection or git add/commit is needed — branch decisions, branch creation, merging, stash, remotes, tags, worktrees, or commit conventions. Contains the git safety policy (never push, never rewrite history, never irreversibly destroy data) and the consultation rule for branching/merging. Project rules (AGENTS.md, project docs) always override the defaults in this skill.
---

# Git workflow (project-onafhankelijk, projectregels gaan voor)

## 0. Eerst: projectregels leidend (ALTIJD stap 1)

- Lees AGENTS.md (root en submappen) en projectdocs (bijv. docs/process/) op projectafspraken.
- Een project-specifieke branch-strategie, protected-branch regel of commit-conventie in het project gaat altijd voor de defaults hieronder. Bij conflicten: projectregels > deze skill.

## 1. Git safety policy (geldt voor iedereen die git draait)

Nooit pushen of publiceren off-machine. Verboden: git push (alle vormen incl. --force, tags, refspecs), git send-pack, git receive-pack, git send-email, git imap-send, git svn dcommit, git p4 submit, en server-side commando's (git daemon, git http-backend, git cvsserver, git upload-archive). Ook verboden: ext::/fd::-transports, --upload-pack/--exec (willekeurige shell-executie), en het omzeilen van deze regels via aliases, git -c ..., of wrapping in env, timeout, awk, sed, tar, tee of sh -c. Pushen en PRs openen is altijd de user's job.

Nooit history herschrijven en nooit onomkeerbaar data vernietigen. Verboden:
- git rebase (alle vormen), git svn rebase, git pull --rebase
- git commit --amend, git filter-branch, git filter-repo, git replay
- git reset --hard
- git clean met force-flags (alleen -n dry-run is toegestaan)
- git checkout -- <path>, git checkout -p, worktree-destroying git restore-vormen (alleen --staged is toegestaan)
- git checkout <branch> -- <path> (nooit uncommitted work weggooien via een branch-checkout met pad)
- git stash drop, git stash clear
- git worktree remove --force
- git prune, git gc --prune=now, git repack -Ad
- git reflog expire, git reflog delete (de reflog is het undo-mechanisme)
- git checkout-index -f, git read-tree -u, git read-tree --reset
- Interactieve/GUI-frontends: git gui, git gitk, git citool, git instaweb, git gitweb, git mergetool, git difftool, git add -p, git add -i
- Nooit core.hooksPath, core.fsmonitor, core.pager, filter.* of alias.* zetten via git config; nooit handmatig in .git/ schrijven — hooks en filters zijn code.

Wél toegestaan: alles wat read-only is, of waarvan de effecten omkeerbaar zijn via reflog, stash, index, refs of config — bijv. git log/diff/show/status/blame, git branch (create/-d/-m), git switch/git checkout <branch>, git merge (incl. --abort), git cherry-pick/git revert (incl. --abort), git reset --soft/--mixed, git restore --staged, git stash push/pop/apply/list/show, git tag (create/-d), git worktree add/list/remove, git fetch, git pull (zonder --rebase), git remote (add/remove/set-url), git init, git clone, git submodule (lokale operaties), git bisect (start/reset/run), git notes, git replace (incl. -d), git archive, git bundle, git format-patch, git pack-refs, git am, git sparse-checkout, git rerere, git gc (default prune window), git maintenance (default tasks), en niet-destructieve plumbing.

Nooit secrets of API-keys committen.

De globale denylist in config.toml handhaaft de harde regels technisch voor alle agents; deze sectie is het beleid erachter. Twijfel je of een operatie omkeerbaar is? Vraag het eerst via ask_user_question voordat je hem uitvoert.

**Gebruik nooit `git -C` — dat is gewoon niet nodig.** Elke sessie start in de project-/repo-root en agents werken nooit buiten die repo (outside-workdir staat op deny). Draai daarom altijd gewone git-commando's vanuit de session-werkdirectory (een submap binnen de repo is prima). `git -C <pad>` of `cd <andere-repo> && git ...` omzeilt bovendien de prefix-gebaseerde allow/denylists (een `git -C <pad> push` matcht de deny-prefix `git push` niet) en levert bij elke aanroep een approval-prompt op.

Werkwijze: controleer git status --short en git log --oneline -5 vóór en na elke state-changing operatie en rapporteer het resultaat. Vereist een gevraagde operatie een verboden commando? Rapporteer het conflict dan en stel een toegestaan alternatief voor (bijv. merge in plaats van rebase).

## 2. Wie mag wat (rollen en consultatieregel)

- PO: mag zelf lokale, omkeerbare git-operaties uitvoeren volgens deze skill — branches aanmaken/switchen, stash, fetch, en het mergen van item-branches naar de sprint-branch binnen een sprint **(na expliciete keuze van de user voor lokale merge; anders pusht de user de branch en maakt zelf een PR op GitHub)**. Daarnaast git add/git commit en read-only inspectie. Branch-strategie-beslissingen buiten de default in sectie 4: in overleg met de user. Deze opsomming is niet limitatief; de regel is: alles wat lokaal en omkeerbaar is volgens sectie 1, met als harde grens dat mergen richting main/Acceptatie/Productie en pushen altijd het werk van de user is (via PR).
- Overige agents (developers, testers, devops, architect): alleen git add/git commit plus read-only inspectie; hun agent-profiel (toml-denylist) handhaaft dit technisch. Al het overige git-werk vragen ze aan de PO.
- Reviewer: strikt read-only git (ook geen git add/git commit).
- Merging richting main / Acceptatie / Productie (DTAP/OTAP): het mergen van de sprint-branch naar main is altijd de user, via PR — nooit door een agent. Hetzelfde geldt voor elke promotie richting Acceptatie/Productie. Push en PRs zijn altijd de user's job.

## 3. Elke wijziging in een commit

- Elke wijziging die een agent aanbrengt moet in een commit landen op de huidige branch — laat nooit werk uncommitted achter bij het einde van een taak.
- Maak per logische eenheid een eigen, kleine en reviewbare commit (geen bulk-commit van alles in één keer).
- De agent commit alleen lokaal; push en PR doet de user.

## 4. Default branch-strategie (alleen als het project niets vastlegt)

Nooit direct committen op de default branch (main/master) — al het werk gaat op een branch; merges naar de default branch gaan via PR door de user (tenzij de user voor het project expliciet anders besluit).

```
main                                          # niveau 0 — protected, alleen via PR
└── sprint/sprint-X                           # niveau 1 — sprint branch, vanaf main bij sprint-start
    └── sprint/sprint-X-<type>-<naam>         # niveau 2 — item branch, vanaf de sprint branch
```

- Sprint branch sprint/sprint-X: vanaf main bij sprint-start (aanmaak door de PO volgens deze skill).
- Item branch sprint/sprint-X-<type>-<naam>: altijd vanaf de sprint branch, nooit direct vanaf main. type = feat | fix | docs | misc | refactor; <naam> = korte Engelstalige slug met koppeltekens (bijv. sprint/sprint-6-feat-gedeelde-maandselector). Let op: koppelteken, géén slash.
- Buiten een sprint: misc/<naam> (documentatie/housekeeping) of hotfix/<naam> (kleine fix, fast-track PR naar main), beide vanaf main.
- Nooit git push --force op main of gedeelde sprint branches.
- **Altijd een merge-commit bij elke merge — nooit fast-forward.** Lokale merges doe je met `git merge --no-ff <branch>`; bij PRs (bijv. sprint branch → main) kies je voor een merge-commit, geen squash- of fast-forward-merge. Zo blijft de branch-structuur (item → sprint → main) altijd zichtbaar in de history.

## 5. Default workflow binnen een sprint

1. Sprint branch sprint/sprint-X aanmaken vanaf main (bij sprint-start; door de PO volgens deze skill, na akkoord van de user op het sprintplan).
2. Per item: item-branch sprint/sprint-X-<type>-<naam> vanaf de sprint branch (door de PO).
3. Werk + commits op de item-branch.
4. Merge item-branch → sprint branch: de PO vraagt de user welke route gewenst is — **lokaal mergen door de PO** (met `git merge --no-ff`, bij groene CI) of **user pusht de item-branch en maakt zelf een PR op GitHub** (item-branch → sprint branch, gemerged met een merge-commit). De PO pusht nooit zelf.
5. Einde sprint: PR sprint/sprint-X → main door de user (gemerged met een merge-commit, geen squash/fast-forward).

## 6. Commit-berichten (default)

- Imperatief, beknopt, in de taal van het project (volg de conventie uit AGENTS.md/projectdocs).
- Altijd met de Mistral Vibe-trailer:

```bash
git commit -m "<commit message>"

Generated by Mistral Vibe.
Co-Authored-By: Mistral Vibe <vibe@mistral.ai>
```

## Zie ook

- AGENTS.md en projectdocs — project-specifieke afspraken (gaan voor)
- sprint — volledige sprint-levenscyclus (branch-namen horen in de sprintdoc)
