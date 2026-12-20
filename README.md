# Mistral Vibe — Dotfiles

Persoonlijke configuratie van [Mistral Vibe](https://vibe.mistral.ai) — agents, prompts, tool-rechten en skills. Clone deze repo naar `~/.vibe/` op een nieuwe PC om dezelfde setup te krijgen.

## 📁 Wat zit erin

| Pad | Beschrijving |
|-----|-------------|
| `config.toml` | Globale config: model, providers, tool permissions, bash allow/denylist |
| `agents/*.toml` | 11 agent-definities (po, architect, developers, testers, reviewer, devops) met enabled tools en tool-rechten |
| `prompts/*.md` | System prompts voor elke agent — de "hersenen" van het team |
| `skills/*/SKILL.md` | 9 user-global skills: `feature-spec`, `sprint`, `git-workflow`, `test-plan`, `verify-project`, `acceptance-check`, `adr`, `release-notes`, `report-conflict` |
| `.gitignore` | Houdt secrets en runtime state uit git |
| `.env.example` | Template voor je API key |
| `trusted_folders.toml.example` | Template voor vertrouwde mappen (per PC verschillend) |

## 🚫 Wat zit er NIET in (express)

- `.env` — bevat je `MISTRAL_API_KEY`
- `trusted_folders.toml` — bevat absolute paden van deze machine
- `logs/`, `cache/`, `locks/`, `vibehistory` — runtime state
- `*_cache.json`, `*.lock`, `auth_mechanism.json`, `local_projects.toml`, `model_catalog_cache.json`, `skills-registry-cache/` — gegenereerde/machine-specifieke bestanden

## 🖥️ Setup op een nieuwe PC

```bash
# 1. Clone deze repo naar ~/.vibe
cd ~
git clone <repo-url> .vibe

# 2. API key instellen
cp ~/.vibe/.env.example ~/.vibe/.env
# Vul MISTRAL_API_KEY in .env in

# 3. Vertrouwde mappen instellen
cp ~/.vibe/trusted_folders.toml.example ~/.vibe/trusted_folders.toml
# Pas de paden aan naar jouw projectmappen

# 4. Start Vibe
vibe
```

## 🤖 Agent-overzicht

| Agent | Rol |
|-------|-----|
| `po` | Product Owner — orchestrator |
| `architect` | Technisch ontwerp |
| `backend-developer` | Backend implementatie |
| `frontend-developer` | Frontend implementatie |
| `shared-developer` | Gedeelde types/utils (FE+BE) |
| `devops` | CI/CD, infra, deployment |
| `backend-tester` | Backend validatie |
| `frontend-tester` | Frontend/UX validatie |
| `shared-tester` | Shared code tests |
| `system-tester` | End-to-end integratie tests |
| `reviewer` | Onafhankelijke code review (read-only) |

## 🤝 Werkafspraken

- **Alleen de PO spawn't subagents** (`agents.spawn`); subagents spawnen nooit zelf andere agents — zij vragen de PO om te delegeren.
- **De PO is de baas van de sprint** en ontwikkelt nooit code: alleen docs en sprint/feature-items (requirements, specs, sprintdocs, release notes).
- **Git**: de PO voert lokale, omkeerbare git-operaties zelf uit volgens de `git-workflow` skill (safety policy + consultatieregel), inclusief het mergen van item-branches naar de sprint-branch binnen een sprint. Het mergen van de sprint-branch naar `main` (Acceptatie/Productie) en alle pushes/PRs zijn altijd de user's job. Alle andere agents (behalve de read-only reviewer) mogen zelf alleen `git add`/`git commit` + read-only git-inspectie draaien; de rest vragen ze aan de PO.
- **De reviewer is strikt read-only** (alleen lezen + read-only git-inspectie; ook `git add`/`git commit` zijn voor de reviewer verboden).
- **De bash allow/denylist in `config.toml` is expres niet waterdicht** — het git-beleid staat in de prompts (`## Git usage`) en in de `git-workflow` skill (safety policy + consultatieregel). Sinds `e1712ce` staan de broad git-prefixes (`git pull`/`merge`/`checkout`/`stash`/`reset`/...) in de allowlist; wrapper-commando's (`env`/`timeout`/`nice`/`nohup`/`stdbuf`/`sh`/`bash`/`command`/`xargs`/`python`/`python3`/`perl`/`ruby`) en de `node -e`/`--eval`/`-p`/`-i`-varianten staan sinds de team-review globaal in de **denylist** (een `env git push`- en `sh -c`-bypass was empirisch bewezen). Sinds de Vibe-3.2.4-migratie (`bash_read_only_defaults_v1`, commit `4d5c774`) zitten de ~44 pure read-only commando's (`cat`, `ls`, `grep`, `git log/status/diff`, `jq`, ...) in de **ingebouwde read-only defaults** van Vibe en staan de overige extras in `allowlist_extra` — dat vult de defaults aan, terwijl `allowlist` ze zou vervangen. Let op: `allowlist_extra` werkt alleen op Vibe ≥ 3.2.4; oudere versies negeren de key met een warning in `vibe.log` ("not a Vibe setting") en prompten de extras alsnog (dat was vóór `e1712ce` het geval); voor de main-PO-sessie is de git-policy daardoor prompt-level (de PO-sessie deelt de allowlist met de subagents). De harde denylist dekt de gevaarlijke varianten (`git push`, `git reset --hard`, `git clean -f/-fd/-fx/...`, `git rebase`, `rm -rf`, `npm install`, `sudo`, interactive shells). Blijvende residuen: `git config core.hooksPath`/`alias.*` + hooks in `.git/`; `ext::` transports; `git checkout HEAD -- <pad>`; `git add -f .env`; interpreters: `perl`/`ruby` globaal gedenied; `node` is allowlisted voor testen (`node <script>`/`--test`), inline-eval (`-e`/`--eval`/`-p`/`--print`/`-i`) en kale `node` zijn gedenied, maar `echo '...' | node` (stdin via pipe) blijft een residu-route — zie 'Bekende valkuilen → Bekende residu-routes'; in `reviewer.toml` blijft `node` volledig gedenied; de **subagent**-profielen (`agents/*.toml` m.u.v. `po.toml`) scherpen dit wél hard af met een eigen denylist. `po.toml` is een main agent (`agent_type = "agent"`) en mag géén `denylist`/`allowlist` zetten — Vibe negeert die key met een config-issue ("agent PO zet tools.bash.denylist"); voor de PO-sessie is het git-beleid daarom prompt-level.
- **Subagent-denylists zijn additive** bovenop de globale `denylist`/`denylist_standalone` (een subagent-profiel kan alleen afscherpen, nooit verruimen — conform de Vibe-configregels; alleen `agent_type = "subagent"` mag per-tool denylists zetten, een main agent niet).
- **Redirection-operatoren (`>`, `>>`, `<`) zijn niet via de denylist te blokkeren**: matching is prefix-gebaseerd op de commando-naam, geen commando-naam dus geen match. Redirection is daarmee prompt-level only; schrijf bestanden met `write_file`/`edit`.
- **`git -C` is prompt-level verboden** (sinds 2026-12-20): staat in de `git-workflow` skill (sectie 1) én in de `## Git usage`-sectie van alle 11 agent-prompts. Reden: elke sessie start in de project-/repo-root en agents werken nooit buiten die repo (`outside_workdir = "deny"`), dus `git -C <pad>` is gewoon niet nodig. Het omzeilt bovendien de prefix-gebaseerde allow/denylists (een `git -C <pad> push` matcht de deny-prefix `git push` niet) en leverde bij elke aanroep een approval-prompt op.
- De skill-catalogus in een lopende sessie kan stale zijn (toont bv. nog `sprint-create` na de rename naar `sprint`); na `/reload` of een nieuwe sessie is deze geregenereerd uit de SKILL.md-frontmatter.

## 🔄 Wijzigingen doorvoeren

```bash
cd ~/.vibe
git add <specifieke bestanden>   # liever geen `git add -A` — check eerst `git status`
git commit -m "Beschrijf de wijziging"
# `git push` doet de user zelf: push staat op de denylist voor agents
```

## ⚠️ Bekende valkuilen

- **Schrijven in `~/.vibe` zelf prompt altijd**: Vibe beschermt zijn eigen home (config/agents/hooks "beslissen wat later runt") met een guard-gate — ook onder `accept-edits` krijg je bij `write_file`/`edit` in `~/.vibe` een approval-prompt. In een projectmap daarbuiten gaat `accept-edits` wél automatisch.
- **Approval policy is per sessie gepind**: `/reload` herlaadt config- en agentbestanden, maar niet de policy. `vibe --continue` hervat een sessie zonder opnieuw in te lezen. Wissel van policy met Shift+Tab (of `--approval-policy` bij het starten).
- **`agents/*.toml` laden pas bij `/reload` of een nieuwe sessie** — wijzigingen in agent-profielen werken niet live.
- **`enabled_tools` in een agentbestand is een whitelist**: een tool die daar niet in staat, wordt geweigerd vóórdat `permission = "always"` in `config.toml` überhaupt telt.

### Bekende residu-routes in de bash allow/denylist (bewust geaccepteerd)

De allow/denylist is prefix-gebaseerd en daarom nooit waterdicht. Onderstaande routes zijn tijdens de team-review **empirisch getest** en door de user bewust als residu geaccepteerd (december 2026). Ze vereisen allemaal een doelgerichte omweg — de denylists voorkomen onbedoeld gevaarlijk werk, maar zijn geen sandbox: de echte grens is de approval-prompt en de gebruiker.

| Route | Wat het omzeilt | Status |
|---|---|---|
| `echo 'code' \| node` (stdin via pipe) | de `node -e`/`--eval`-deny: gepipeerde JavaScript wordt gewoon uitgevoerd (node is allowlisted voor testen) | geaccepteerd residu; aanscherpen kan door de allowlist te vernauwen tot `node --test`/`node --version` (dan prompt al het overige node-gebruik) |
| `git config core.hooksPath` / `alias.*` + hooks in `.git/` | het git-beleid via config en hooks | residu |
| `ext::` / `fd::` git-transports | transport-beperkingen | residu |
| `git checkout HEAD -- <pad>` | working-tree restores buiten de denylist | residu |
| `git add -f .env` | sensitive-file-bescherming | residu |
| `git -C <pad> <cmd>` | de prefix-gebaseerde allow/denylists (deny-prefix `git push` matcht niet) | prompt-level dicht sinds 2026-12-20: verboden in de git-workflow skill + alle agent-prompts; sessies starten in de repo-root en `outside_workdir = "deny"` |

**Richtlijn voor agents:** gebruik deze routes nooit. Prefix-matching kan ze niet van legitiem gebruik onderscheiden; kom je ze tegen, meld het aan de PO.
