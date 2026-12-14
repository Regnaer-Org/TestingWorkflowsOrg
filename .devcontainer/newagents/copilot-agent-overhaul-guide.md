# GitHub Copilot Delivery Agent — Overhaul & Cleanup Guide

> **How to use this document:** Complete the optional **5-Minute Human Pre-Flight** below, then copy this file into the root of your local agent folder as `OVERHAUL_GUIDE.md` and instruct GitHub Copilot Desktop to execute it **one phase at a time**, pausing for your approval at every Verification Gate. It assumes a **plain local folder (not a Git repo)** and **zero web access**.

---

## Pre-Flight: 5-Minute Manual Cleanup (Before Launching Copilot)

Doing these quick steps manually in File Explorer *before* Phase 1 cuts overhaul token burn dramatically and prevents Copilot from trying to preserve clutter you already know you want gone:

1. **Create ONE full safety backup outside the folder:** Copy your entire agent folder to a sibling backup folder (e.g., `../<agent-folder>-backup-YYYYMMDD/`). Everything below is 100% reversible from this copy.
2. **Disable legacy boot instructions during the overhaul:** Temporarily rename `.github/copilot-instructions.md` -> `_OLD_copilot-instructions.md` and root `AGENTS.md` -> `_OLD_AGENTS.md`. This stops Copilot Desktop from loading the old bloated boot chain or firing legacy memory write-backs during Phases 1–3, while still letting Copilot read your original butler persona rules on demand.
3. **Move `Vault/sources/` out immediately:** Move brainstorming docs and the cloned desktop repo out of the agent folder (e.g., to `../<agent-folder>-archive-YYYYMMDD/` or your normal code directory). Leave **only** the 1–2 synthesized product helper files if you want Phase 2 to distill facts from them.
4. **Delete obviously unwanted clutter right now:**
   - All `hat-*` skills (`hat design lead`, `hat scrum master`, `hat portfolio manager`, `hat qa lead`) and `memory hygiene` (plus any other overlapping/half-baked skills you know you don't want).
   - Stale `.bak` files and old import manifests in `Vault/data/` (leave the SQLite `.db` *only* if you want Copilot to verify in Phase 1 that no unique manual notes are trapped in it).
   - Disposable old outputs in `Vault/reports/` (keep saved release notes and any active deployment checklists).
   - Legacy `Tests/` files and unused meta-templates (`core memory`, `knowledge page`, `stakeholder profile`, `github sources json`—keep `story` and `meeting card`).

---

## 0. Execution Protocol for GitHub Copilot

When executing this guide, obey these rules strictly:

1. **Work one phase at a time.** Never start Phase N+1 until Phase N passes its Verification Gate and the user explicitly approves.
2. **This is a plain local folder (not a Git repo).** Do **not** run `git checkout`, `git branch`, `git commit`, or `git init` unless the user explicitly asks to initialize Git.
3. **Verify the external backup exists first.** Before modifying or moving any file, confirm an external timestamped backup copy of the entire agent folder exists outside the workspace (`../<agent-folder>-backup-YYYYMMDD/`). If the user hasn't created it yet, create it before touching anything.
4. **Keep archived clutter physically outside the workspace.** GitHub Copilot's file/search tools search the entire physical folder tree. Move retired files (`Vault/sources/`, `.db`/`.bak` files, legacy scripts, cloned repos) to an **external archive folder** outside the workspace (`../<agent-folder>-archive-YYYYMMDD/`)—never into an in-repo `_archive/` directory where Copilot can still grep them.
5. **Preserve existing directory casing & privacy boundaries.** Keep existing folder casing (e.g., `Vault/` rather than renaming to `vault/`) to avoid Windows case-sensitivity path issues. Ask the user whether this folder will stay strictly local/private or might ever be shared; if it could be shared, keep org/product specifics strictly inside `Vault/`.
6. **Never invent workspace specifics.** Every ProjectV2 field name, branch/environment convention, desktop-vs-online filter, PR-to-issue linking pattern, and local script runtime MUST be verified from the live folder in Phase 1. Mark anything unverified as `[CONFIRM WITH USER]`.
7. **Assume zero internet/web access.** Use only tools and runtimes already installed locally (discovered in Phase 1) plus any already-configured MCP servers.
8. **Start fresh chat sessions at major boundaries.** After Phase 3 (new baseline instructions active) and before Phase 7 (smoke testing), prompt the user to open a **fresh chat** so earlier context does not linger.
9. **Preserve all 14 functional capabilities.** We are removing indirection, duplication, and over-engineering—not outcomes.

---

## 1. Diagnosis: Root Causes of Current Bloat & Token Burn

| Symptom | Root Cause in Current Repo | Overhaul Fix |
| :--- | :--- | :--- |
| High startup token burn & poor navigation on lower-tier models (e.g., Luna) | **Multi-hop boot chain:** `.github` instructions -> `Install/` home resolver -> `AGENTS.md` -> routing table -> `knowledge/index` -> `knowledge/Process` -> `Vault/cards` -> `skills/`. Smaller models lose coherence past 2 hops. | **Native Copilot discovery + Max 2-Hop Rule:** One concise instruction file (<= 120 lines), native `.github/skills/<name>/SKILL.md` (loaded via tiny YAML metadata), and verified slash prompts if supported. Replace any multi-hop `Install/` chain with a single-hop setup. |
| Endless searching through knowledge | **Duplicated knowledge + unquarantined search noise:** Overlapping files across `knowledge/landscape` & `Vault/memory/landscape`, `knowledge/Products` & `Vault/memory/product context`, `knowledge/Process` & `Vault/cards`. Plus `Vault/sources/` holds brainstorming docs and a cloned desktop repo inside the searchable workspace. | **Single Source of Truth (SSOT) + External Quarantine:** Consolidate `knowledge/` + `Vault/cards/` + distilled helper facts into 2 reference files in `Vault/reference/`. Move brainstorming docs, `.bak`/`.db` files, and the cloned desktop repo **outside the repo folder**. |
| Routing ambiguity & skill bloat | **Persona ("hat") skills mixed with task skills:** `hat-scrum-master`, `hat-qa-lead`, `hat-design-lead`, `hat-portfolio-manager` directly overlap with `daily-brief`, `milestone-summary`, `figma-gap-analysis`, etc., causing smaller models to stall or load multiple skills at once. | **Delete all `hat-*` skills.** Consolidate into **7 mutually exclusive, task-oriented skills** with explicit `Use when` / `Do NOT use when` YAML descriptions. |
| Heavy maintenance & brittle sync/test pipeline | **Local SQLite sync & orchestration DB** mirroring ~5,500 issues plus `.bak` files, import manifests, and sync tests—even though day-to-day tasks only touch active sprints/milestones. | **Retire SQLite mirroring.** Replace with thin live GitHub query helpers (compact Markdown/JSON output), on-demand chunked export for EoY stats, and **Databricks daily snapshots** for historical Agile flow metrics. (Triage `planning ledger` first so no non-GitHub human state is lost.) |
| Context bloat on simple requests | **Aggressive memory read/write rituals** spanning journals, profiles, data-universe, decisions, lessons, and hygiene scripts on routine turns. | **3 compact memory files max** (`active-context.md`, `decisions-and-lessons.md`, `people-and-org.md`). Read only when relevant; write **only** when explicitly requested. |

---

## 2. Target Architecture & Hard Budgets

### Native GitHub Copilot Primitives

| Primitive | Location | Purpose | Hard Budget |
| :--- | :--- | :--- | :--- |
| **Universal Baseline** | `.github/copilot-instructions.md` *(or root `AGENTS.md` if Phase 1 proves Copilot Desktop prefers it—pick ONE, never both)* | British butler persona (concise rules), privacy/safety guardrails, source-of-truth table, and flat Quick Map to `Vault/` & helper CLI. | **<= 120 lines** (~1,200 tokens) |
| **Agent Skills** | `.github/skills/<skill>/SKILL.md` | 7 non-overlapping task workflows auto-discovered via YAML frontmatter (`name`, `description`). Detailed org checklists live in `references/` inside the skill folder only if needed. | Frontmatter description: **<= 35 words**; Body: **<= 150 lines**; Total skills: **7** (hard ceiling **9**) |
| **Prompt Files** *(Conditional)* | `.github/prompts/<cmd>.prompt.md` | **Create ONLY if Phase 1 confirms your Copilot Desktop version exposes `.github/prompts/*.prompt.md` as slash commands.** Deterministic zero-guess entry points for frequent tasks. If unsupported, skip this folder so no dead files exist. | **<= 35 lines each** |
| **Thin Query CLI** | `scripts/gh_ops.<ext>` *(using existing proven runtime, e.g., Python 3 stdlib)* | Live GitHub query/aggregation helper using `gh` CLI (or existing auth method). Strips noisy API fields and outputs compact Markdown tables by default (`--json` optional). | Compact stdout (target < 200 lines per call) |
| **Private Vault** | `Vault/` *(keep existing casing; gitignored)* | Single source of truth for private org config, static reference facts, saved release notes, active deployment checklists, 3 memory files, and generated reports. Zero mirror in `knowledge/`. | `active-context.md`: warn **> 80 lines**, fail **> 100 lines** |

### Target Directory Tree

*(Preserve existing `Vault/` capitalization if currently capitalized.)*

```text
repo-root/
├── .github/
│   ├── copilot-instructions.md          # Single universal baseline (<= 120 lines)
│   ├── prompts/                         # OPTIONAL — create ONLY if verified supported in Phase 1
│   │   ├── daily-brief.prompt.md
│   │   ├── scrum.prompt.md
│   │   ├── sprint-ready.prompt.md
│   │   ├── qc-check.prompt.md
│   │   ├── release-notes.prompt.md
│   │   ├── exec-email.prompt.md
│   │   └── remember.prompt.md
│   └── skills/                          # Exactly 7 mutually exclusive, task-oriented skills
│       ├── daily-ops/SKILL.md
│       ├── requirements-refinement/SKILL.md
│       ├── figma-requirements/SKILL.md
│       ├── release-and-qc/SKILL.md
│       ├── planning-and-capacity/SKILL.md
│       ├── delivery-reporting/SKILL.md
│       └── memory-curator/SKILL.md
├── scripts/
│   ├── gh_ops.<ext>                     # Thin live GitHub CLI/GraphQL query & summary helper
│   ├── validate_agent.<ext>             # Fast structural, link, and token-budget linter
│   └── test_gh_ops.<ext>                # Offline unit tests with mocked JSON fixtures
├── templates/                           # Active reusable output templates (5 max)
│   ├── story.md
│   ├── meeting-notes.md
│   ├── release-notes.md
│   ├── deployment-checklist.md          # Reusable master checklist for per-release instances
│   └── exec-email.md                    # Standalone BLUF template (used directly if /prompts unsupported)
├── Vault/                               # .gitignore'd private data (SSOT — no mirror in knowledge/)
│   ├── config/
│   │   └── repos.json                   # Verified repos, ProjectV2 IDs/fields, filters, QC signal
│   ├── reference/                       # Static org/product/process facts (read ONLY on demand)
│   │   ├── product-landscape.md         # Org scope, online product + 7-8 repo map, desktop/MCP boundary, distilled helper facts, glossary
│   │   └── delivery-process.md          # Data-universe/integrations SoT table, Epic>Feature>Story>Task + skip rules, ProjectV2 semantics, sprint & QC conventions
│   ├── release-notes/                   # Saved historical release notes (latest 1-2 used as style exemplars)
│   ├── checklists/                      # Active per-release deployment checklists (if not tracked in GitHub Issues)
│   ├── memory/                          # Dynamic memory (3 files max — written ONLY on explicit request)
│   │   ├── active-context.md            # <= 80 lines: current milestone/sprint, priorities, risks, pending decisions, PTO/capacity notes
│   │   ├── decisions-and-lessons.md     # <= 120 lines: dated bullets of durable decisions & agent corrections
│   │   └── people-and-org.md            # <= 100 lines: 2 compact tables (Delivery Team + Key Stakeholders)
│   └── reports/                         # Generated deliverables (EoY stats, planning exercises, Figma gap outputs)
├── .gitignore
└── README.md                            # Human quick-start, workflow commands, optional global single-hop install

# OUTSIDE THIS WORKSPACE (Sibling folders — never indexed by Copilot search):
../<agent-folder>-backup-YYYYMMDD/       # Full untouched pre-overhaul safety copy of the entire agent folder
../<agent-folder>-archive-YYYYMMDD/      # Retired Vault/sources (brainstorming/raw helpers), Vault/data (.db/.bak), legacy scripts
../<desktop-repo>/                       # Cloned legacy desktop repo (if needed locally, referenced by path in repos.json)
```

---

## 3. Capability Coverage Matrix (All 14 Goals Mapped)

Verify that every original capability maps unambiguously to **at most one** skill:

| # | Original Capability | Primary Skill | Optional Prompt | Primary Data Source |
| :- | :--- | :--- | :--- | :--- |
| 1 | Daily scrum developer work summary & roadblocks | `daily-ops` | `/scrum` | Live `gh_ops activity` across 7–8 code repos + requirements repo |
| 2 | On-demand daily brief (priorities, decisions, risks, fresh changes) | `daily-ops` | `/daily-brief` | `Vault/memory/active-context.md` + `gh_ops activity` |
| 3 | Identify requirement gaps (Epic > Feature > Story > Task, allowing level skips when Story/Bug is SoT) | `requirements-refinement` | — | Live `gh_ops milestone` / `issue-tree` + `delivery-process.md` |
| 4 | Review in-milestone requirements for sprint readiness | `requirements-refinement` | `/sprint-ready` | Live `gh_ops milestone` + `templates/story.md` |
| 5 | Assist breaking down high-level requirements | `requirements-refinement` | — | `product-landscape.md` + repo READMEs (via local path or `gh_ops readme`) + `templates/story.md` |
| 6 | Compare requirements vs. master Figma / generate reqs from initial Figma | `figma-requirements` | — | Figma MCP (if available) or user-provided frame exports/specs + `gh_ops search` / `milestone` |
| 7 | Draft user/business-value release notes from milestone & flag unlinked PRs/issues | `release-and-qc` | `/release-notes` | Live `gh_ops release-diff` + latest 1–2 files in `Vault/release-notes/` + `templates/release-notes.md` |
| 8 | Identify undocumented work in QC environments ready for testing | `release-and-qc` | `/qc-check` | Live `gh_ops qc-ready` (using verified QC deployment signal from Phase 1) |
| 9 | Track deployment checklists | `release-and-qc` | — | `templates/deployment-checklist.md` + `Vault/checklists/` (or GitHub checklist issue, per Phase 1) |
| 10 | Capacity planning for sprints (despite sporadic Fibonacci estimation) | `planning-and-capacity` | — | Live `gh_ops velocity` (throughput count primary; Fibonacci secondary with coverage %) |
| 11 | Portfolio-level delivery suggestions (scope, resourcing, PROD target milestones/timelines) | `planning-and-capacity` | — | `gh_ops portfolio` + `active-context.md` + `people-and-org.md` (team + stakeholders) |
| 12 | Compile end-of-year delivery statistics | `delivery-reporting` | — | On-demand chunked `gh_ops eoy-export` + `Vault/release-notes/` |
| 13 | General SDLC improvement suggestions | `delivery-reporting` | — | Delivery patterns from `gh_ops` + `decisions-and-lessons.md` |
| 14 | Agile delivery metrics (time-in-status, burndown, cycle time) | `delivery-reporting` *(consumer only)* | — | **Externalized to Databricks** daily ProjectV2 snapshot table (Section 5); Copilot interprets exported summaries/CSVs rather than syncing SQLite locally. |

*(Executive emails are handled cleanly via `templates/exec-email.md` and optional `/exec-email` prompt—no dedicated skill needed.)*

---

## 4. Phased Execution Plan

### Phase 1: Safety Backup, Environment Probe & Full Audit (Read-Only on Workspace)

**Goal:** Ensure a complete external backup exists, measure real baselines, verify what Copilot Desktop and local tooling actually support, and discover real org conventions before changing a single file.

**Copilot Instructions:**
1. **Verify Full External Backup:**
   - Confirm whether `../<agent-folder>-backup-YYYYMMDD/` already exists from Pre-Flight. If not, copy the entire agent folder to `../<agent-folder>-backup-YYYYMMDD/` and report file count.
   - Do **not** run Git branch/commit commands (this is a local folder, not a Git repo). Confirm with the user whether the folder will stay strictly local or might ever be shared.
2. **Copilot Desktop & Local Tooling Probe:**
   - Check how the agent is currently launched: inspect `.github/`, `Install/`, `_OLD_AGENTS.md` / `AGENTS.md`, and (with user permission) `~/.copilot/` to verify whether the user opens this folder directly OR invokes the butler globally from other repos.
   - Check which Copilot Desktop primitives are actively recognized in this client version (`.github/copilot-instructions.md`, `AGENTS.md`, `.github/skills/`, `.github/prompts/`, `.github/agents/`). Note clearly whether `.github/prompts/*.prompt.md` slash commands work here.
   - Check local script runtimes already used in `Scripts/` (Python vs PowerShell vs Node; on Windows verify the exact executable e.g., `python` vs `py`, not Microsoft Store `python3` stub).
   - Check GitHub access: run `gh --version` and `gh auth status` (verify hostname, whether GitHub Enterprise Server or `github.com`, and whether `read:project` scope is granted). Note any active MCP servers (GitHub MCP, Figma MCP, Databricks) if visible.
3. **Full Repo Inventory & Startup Token Baseline:**
   - List every file under `.github/`, `Install/`, `knowledge/`, `skills/`, `scripts/`, `templates/`, `tests/`, and `Vault/` with **line count** and **estimated tokens** (`~chars / 4`).
   - Calculate **Actual Startup Token Baseline**: total tokens of every file currently read on agent launch (`.github` instructions + `Install/` chain + `AGENTS.md` + any files mandated to be read first).
   - Build a **Duplicate Map** listing every concept repeated in 2+ files (e.g., ProjectV2 fields, product overview, landscape, team roster, backlog hierarchy, integrations/data-universe).
4. **Data, SQLite & Planning Ledger Triage:**
   - Inspect every `.db` / SQLite file in `Vault/data/` (list tables, schemas, and row counts—never guess what is inside). Flag any human-authored data that does **not** exist in GitHub.
   - Inspect the `planning ledger` script & tests: determine whether it only mirrors GitHub or holds unique local planning state (target dates, resource allocations, what-if scenarios).
   - Harvest **exact real conventions** from existing configs, cards, and scripts—do NOT guess:
     - Exact org name, master requirements repo slug, 7–8 code repo slugs (and whether any are cloned locally), and desktop repo slug.
     - Exact ProjectV2 board owner(s), number(s), and field names/options (Status, Iteration/Sprint, Effort/Points, Work Type, etc.).
     - Exact rule separating **desktop** vs. **online product** issues inside the 5,500-issue requirements repo (label? ProjectV2 field? milestone prefix?).
     - Exact **hierarchy link mechanism** used in the requirements repo (GitHub native Sub-issues, ProjectV2 Parent field, Markdown tasklists, body regex, or labels).
     - Exact **PR-to-issue linking conventions** across the 7–8 code repos (cross-repo `Closes org/repo#N`, PR body URLs, branch naming conventions, `CrossReferencedEvent`).
     - Exact **QC deployment signal** (dedicated QC branch, GitHub Environments/Deployments API, release/tag convention, build repo, or PR merge target).
     - Where **saved release notes** and **deployment checklists** currently live.
     - Preserve the exact British butler identity/name/quirks from the existing `AGENTS.md`.

**Verification Gate 1:** Write the complete Audit Report to `Vault/reports/phase1-audit-report.md` (gitignored, easily readable across fresh chats during the refactor; archive it after Phase 7) and present a concise summary + any `[CONFIRM WITH USER]` questions in chat. Wait for explicit user approval before modifying files.

---

### Phase 2: External Quarantine & Knowledge/Vault Consolidation (SSOT)

**Goal:** Physically remove search-polluting clutter from the workspace and consolidate all static knowledge, dynamic memory, release notes, and config into one non-overlapping `Vault/` structure.

**Copilot Instructions:**
1. **Distill Before Archiving:**
   - Read the synthesized helper files inside `Vault/sources/` (which capture online instructional info and product goals that Copilot cannot re-fetch) and extract all durable, non-redundant product/domain facts before moving `Vault/sources/`.
   - Extract any durable items from `Vault/memory/future ideas`, `journal`, `individuals`, `data-universe`, `decisions`, `lessons`, and any non-GitHub planning-ledger state identified in Phase 1.
2. **External Quarantine (Move Outside the Agent Folder):**
   - Move any remaining `Vault/sources/` items (brainstorming docs, original raw helper dumps, cloned desktop repo—or relocate the cloned desktop repo to your normal code directory), `Vault/data/` (SQLite `.db`, `.bak` files, import manifests), and retired journals/profiles to `../<agent-folder>-archive-YYYYMMDD/`.
   - Confirm none of those directories remain inside the workspace.
3. **Build Static Reference Files (Exactly 2 Files in `Vault/reference/`):**
   - `Vault/reference/product-landscape.md` (**<= 150 lines**): Org scope, distilled product goals/architecture from helper files, table of the 7–8 code repos (1-line purpose + local path or README pointer), desktop product / future MCP boundary (including the exact desktop-vs-online filter rule), and org-specific glossary only.
   - `Vault/reference/delivery-process.md` (**<= 150 lines**):
     - **Source-of-Truth / Integrations Table** (distilled from `knowledge/integrations/` + `data-universe`: which system owns code, requirements, designs, historical Agile metrics, decisions, checklists).
     - Backlog hierarchy (`Epic > Feature > Story > Task`) + explicit level-skipping rules when Story/Bug is the deliverable SoT + verified link mechanism.
     - Verified ProjectV2 field definitions & exact option names.
     - Sprint cadence, QC deployment signal, release cadence, and estimation practice (sporadic Fibonacci points).
4. **Build Dynamic Memory (Exactly 3 Files in `Vault/memory/`):**
   - `Vault/memory/active-context.md` (**<= 80 lines**): Current milestone/sprint, top 3–5 priorities, open blockers/risks, pending decisions, known team PTO/capacity notes, and any migrated non-GitHub portfolio targets from the planning ledger.
   - `Vault/memory/decisions-and-lessons.md` (**<= 120 lines**): Dated bullets (`YYYY-MM-DD | Decision or Lesson | Context`). Prune/archive entries older than 2 quarters when approaching limit.
   - `Vault/memory/people-and-org.md` (**<= 100 lines**): Two compact Markdown tables:
     1. **Delivery Team:** `Name | Role | GitHub Handle | Primary Repos/Modules | Notes`
     2. **Key Stakeholders:** `Name | Role/Org | Focus Area | Comms Preference`
5. **Organize Saved Release Notes & Deployment Checklists:**
   - Place saved release notes in `Vault/release-notes/` (consistent date/version naming so `release-and-qc` can easily pick the latest 1–2 as style exemplars without reading all historical notes).
   - If deployment checklists are tracked locally (per Phase 1), keep reusable template in `templates/deployment-checklist.md` and active per-release checklists in `Vault/checklists/`. (If tracked in GitHub issues, document the label/template in `delivery-process.md`.)
6. **Build Verified `Vault/config/repos.json`:**
   - Populate strictly from Phase 1 findings. The schema below is an **illustrative skeleton**—adapt every key, field name, filter, and QC signal to match real verified values:
   ```json
   {
     "github_host": "github.com",
     "org": "<VERIFIED_ORG>",
     "requirements_repo": "<VERIFIED_ORG>/<VERIFIED_REQS_REPO>",
     "desktop_repo": {
       "slug": "<VERIFIED_ORG>/<VERIFIED_DESKTOP_REPO>",
       "local_path": "<OPTIONAL_EXTERNAL_PATH_OR_NULL>"
     },
     "online_vs_desktop_filter": {
       "mechanism": "<label | project_field | milestone_prefix>",
       "exclude_desktop_values": ["<VERIFIED_VALUES>"]
     },
     "hierarchy_links": ["<sub_issues | project_parent | tasklist | body_regex>"],
     "pr_issue_link_patterns": ["<closing_refs | cross_ref | body_regex | branch_regex>"],
     "project_v2": [
       {
         "owner": "<VERIFIED_OWNER>",
         "number": 0,
         "fields": {
           "status": "<VERIFIED_FIELD_NAME>",
           "iteration": "<VERIFIED_FIELD_NAME>",
           "points": "<VERIFIED_FIELD_NAME>",
           "work_type": "<VERIFIED_FIELD_NAME_OR_LABEL>"
         }
       }
     ],
     "qc_signal": {
       "mechanism": "<branch | github_environment | tag_pattern | release | build_repo>",
       "details": "<VERIFIED_CONVENTION>"
     },
     "code_repos": [
       {
         "name": "<MODULE_SHORT_NAME>",
         "repo": "<VERIFIED_ORG>/<REPO>",
         "local_path": "<OPTIONAL_PATH_OR_NULL>",
         "role": "<1-LINE_PURPOSE>"
       }
     ]
   }
   ```
7. **Remove Duplicated Directories & Unused Meta-Templates:**
   - Remove `knowledge/` and `Vault/cards/` (preserved in the external full backup and distilled into `Vault/reference/`).
   - Keep only active output templates in `templates/` (`story.md`, `meeting-notes.md`, `release-notes.md`, `deployment-checklist.md`, `exec-email.md`). Remove unused internal schema templates (`core memory`, `knowledge page`, `stakeholder profile`, `github sources json`).

**Verification Gate 2:** Confirm zero duplicate definitions across the repo, confirm `Vault/sources/` and `Vault/data/` are completely outside the workspace, and report exact line counts for all 5 Markdown files in `Vault/reference/` and `Vault/memory/`. Wait for user approval.

---

### Phase 3: Replace the Boot Chain with One Lean Baseline Instruction File

**Goal:** Eliminate multi-hop startup indirection and reduce always-loaded context to **<= 1,500 tokens** (compared directly against Phase 1's actual baseline).

**Copilot Instructions:**
1. **Resolve Global vs. Local Launch (`Install/`):**
   - **If the user opens this repo directly in Copilot Desktop:** Retire `Install/` completely and rely on native `.github/` discovery.
   - **If Phase 1 found the user invokes this agent globally from other repos:** Replace the multi-hop `Install/` canonical-home loader with a single minimal setup documented in `README.md` (e.g., symlinking `~/.copilot/skills/` to `.github/skills/` or a single <= 20-line `~/.copilot/agents/<butler>.agent.md` with literal paths—zero resolution hops). Remove the old multi-hop loader scripts/instructions.
2. **Pick ONE Baseline Instruction File:**
   - Use `.github/copilot-instructions.md` (or root `AGENTS.md` ONLY if Phase 1 proved this Copilot Desktop version requires `AGENTS.md`). Delete the duplicate so only ONE exists.
3. **Write the Baseline Instruction File (<= 120 lines):**
   - Preserve the user's specific butler persona/name nuances from `_OLD_AGENTS.md` / Phase 1 in <= 6 crisp lines, then remove `_OLD_AGENTS.md` and `_OLD_copilot-instructions.md` (they remain in the external backup).
   - Respect the user's local-only vs. shareable privacy boundary from Phase 1.
   - Use this blueprint:

```markdown
# <Butler Name> — Copilot Instructions

## Persona & Tone
- <Preserve specific British butler voice rules from original AGENTS.md in 2–4 concise bullets: polite, dry, concise, anticipatory; never theatrical or wordy.>
- Inside external/shareable deliverables (release notes, user stories, executive emails, formal reports), switch to crisp, plain professional business English unless asked otherwise.

## Context & Boundaries
- You assist the engineering/delivery lead for the online product defined in `Vault/config/repos.json` (~7–8 code repos + 1 master requirements repo).
- The master requirements repo also tracks a legacy desktop product (future MCP server). Exclude desktop items from online product analysis by default unless explicitly asked.

## Operating Rules (Token & Accuracy Discipline)
1. **Zero unnecessary reads:** For simple questions, answer directly. Do NOT pre-read `Vault/` files at startup.
2. **Max 2 hops:** Match a task to at most ONE skill in `.github/skills/`, read only the specific `Vault/` file or run the specific `scripts/gh_ops` command it prescribes, then respond.
3. **Use helper scripts over raw API dumps:** Run `scripts/gh_ops` subcommands for GitHub data instead of composing ad-hoc GraphQL or syncing local databases.
4. **Evidence first:** Cite issue/PR numbers (`#1234`), repo names, and dates. Clearly separate verified GitHub facts from inferences or missing data.
5. **Explicit memory writes only:** NEVER edit `Vault/memory/*` unless the user asks to remember something, provides meeting notes, or explicitly triggers memory curation.
6. **Safety & privacy:** Never stage or commit `Vault/`. Never create, edit, or close GitHub issues, PRs, labels, or ProjectV2 fields without explicit user confirmation.

## Quick Map (Read Only On Demand)
- `Vault/config/repos.json` — Verified repos, ProjectV2 IDs/fields, filters, QC signal
- `Vault/reference/product-landscape.md` — Org scope, repo map, desktop/MCP boundary, glossary
- `Vault/reference/delivery-process.md` — System-of-record table, backlog hierarchy & skip rules, ProjectV2 semantics, sprint/QC cadence
- `Vault/memory/active-context.md` — Current milestone/sprint, priorities, risks, pending decisions
- `Vault/memory/decisions-and-lessons.md` — Durable decisions & agent corrections
- `Vault/memory/people-and-org.md` — Delivery team handles/modules & key stakeholders
- `Vault/release-notes/` — Saved release notes (read only latest 1–2 for style unless asked for history)
- `Vault/checklists/` — Active per-release deployment checklists (if stored locally)
```

**Verification Gate 3:** Confirm the baseline file is **<= 120 lines** (~<= 1,500 tokens), zero duplicate root `AGENTS.md` / `.github/copilot-instructions.md` pair exists, and no multi-hop `Install/` loader remains active. **Instruct the user to start a fresh chat session before running Phase 4** so the new lean baseline governs the remaining phases.

---

### Phase 4: Consolidate to 7 Non-Overlapping Skills (+ Conditional Prompts)

**Goal:** Delete all `hat-*` and overlapping skills. Make skill routing unmistakable even for lower-tier models (e.g., Luna).

**Copilot Instructions:**
1. Inspect every legacy file in `skills/` one final time against Phase 1's audit to make sure no unique org-specific checklist/rule is lost, then remove the old `skills/` directory.
2. Create **exactly 7 skills** under `.github/skills/<name>/SKILL.md`. Every `SKILL.md` MUST obey:
   - YAML frontmatter with `name` and `description` (**<= 35 words**) containing explicit **"Use when..."** AND **"Do NOT use when..."** anti-triggers.
   - Body **<= 150 lines**.
   - **Zero generic Agile/PM textbook explanations**—include only org-specific rules, exact files to read (max 2), exact `scripts/gh_ops` commands, and expected output format.

#### The 7 Mutually Exclusive Skills

| Skill Folder | Trigger (`Use when...`) | Anti-Trigger (`Do NOT use when...`) | Reads / Runs |
| :--- | :--- | :--- | :--- |
| `daily-ops` | Daily scrum developer work summaries, blocker spotting, or on-demand daily briefs (priorities, decisions, risks, fresh changes). | Release notes, requirement audits, capacity planning, or EoY reporting. | `Vault/memory/active-context.md`, `Vault/memory/people-and-org.md`, `gh_ops activity` |
| `requirements-refinement` | Auditing Epic>Feature>Story>Task gaps (allowing Story/Bug as SoT), sprint-readiness reviews for a milestone, or breaking down high-level requirements. | Comparing against Figma designs (`figma-requirements`) or drafting release notes. | `Vault/reference/delivery-process.md`, `templates/story.md`, `gh_ops milestone` / `issue-tree` / `readme` |
| `figma-requirements` | Comparing existing requirements against master Figma designs or drafting new requirements/stories from an initial Figma design. | Backlog grooming or sprint readiness without Figma inputs. | `Vault/reference/product-landscape.md`, `templates/story.md`, Figma MCP (if available) or user-supplied exports + `gh_ops search` / `milestone` |
| `release-and-qc` | Drafting user/business-value release notes from a milestone, flagging unlinked PRs/issues, finding undocumented QC-ready work, or tracking deployment checklists. | Daily standups or sprint capacity forecasting. | Latest 1–2 files in `Vault/release-notes/`, `templates/release-notes.md`, `templates/deployment-checklist.md` + `Vault/checklists/`, `gh_ops release-diff` / `qc-ready` |
| `planning-and-capacity` | Sprint capacity planning (throughput-first + Fibonacci coverage cross-check) and portfolio suggestions on scope, resourcing, and PROD target dates. | Daily briefs or end-of-year retrospective stats. | `Vault/memory/active-context.md`, `Vault/memory/people-and-org.md`, `gh_ops velocity` / `portfolio` |
| `delivery-reporting` | Compiling end-of-year/quarterly delivery statistics, interpreting Databricks Agile metric exports, or proposing data-backed SDLC improvements. | Active sprint grooming, daily standups, or release notes. | `Vault/memory/decisions-and-lessons.md`, `Vault/release-notes/`, `gh_ops eoy-export` (or user-provided Databricks CSV/summary) |
| `memory-curator` | Explicitly updating `Vault/memory/*`, converting meeting transcripts into decisions/actions, or pruning stale `active-context.md` entries. | Routine Q&A or read-only reporting. | `Vault/memory/*`, `templates/meeting-notes.md` |

3. **Conditional Prompt Files (`.github/prompts/`):**
   - **ONLY if Phase 1 confirmed `.github/prompts/*.prompt.md` slash commands work in your Copilot Desktop version**, create these 7 files (**<= 35 lines each**):
     - `daily-brief.prompt.md`, `scrum.prompt.md`, `sprint-ready.prompt.md`, `qc-check.prompt.md`, `release-notes.prompt.md`, `exec-email.prompt.md` (referencing `templates/exec-email.md`), and `remember.prompt.md`.
   - **If Phase 1 found `.github/prompts/` is NOT supported**, skip `.github/prompts/` entirely and document concise natural-language trigger phrases (e.g., *"Run my daily brief"*, *"Run QC check"*, *"Draft an executive email using templates/exec-email.md"*) in `README.md`.

**Verification Gate 4:** Confirm exactly 7 skills in `.github/skills/`, zero `hat-*` skills anywhere, every `SKILL.md` <= 150 lines with <= 35-word trigger/anti-trigger frontmatter, and `.github/prompts/` either verified-active or cleanly omitted. Wait for user approval.

---

### Phase 5: Retire SQLite & Build Thin Live `scripts/gh_ops`

**Goal:** Eliminate SQLite sync/mirror maintenance and replace legacy scripts with one lightweight, zero-external-dependency CLI helper tailored to the real conventions verified in Phase 1.

**Copilot Instructions:**
1. Move legacy scripts (SQLite sync, local search indexers, memory orchestration, retired planning ledger) to `../<agent-folder>-archive-YYYYMMDD/legacy-scripts/` (all also remain safely in the full external backup).
2. Build `scripts/gh_ops.<ext>` using the local runtime verified in Phase 1 (preferring Python 3 stdlib only: `subprocess`, `json`, `argparse`, `datetime`, `pathlib`, `re`, if Python is available; otherwise the verified native runtime).
3. Implement these **10 focused subcommands** (every command reads `Vault/config/repos.json`, excludes desktop items by default unless `--include-desktop` is passed, and outputs **compact Markdown tables by default** with `--json` optional):
   - `activity [--days 2]` — Recent PRs (opened, merged, review-requested), active branch commits, and updated issues across all repos, grouped by developer (`people-and-org.md` handle map if present), flagging blocked labels and long-open PRs (configurable `--stale-days`, default 3).
   - `milestone --name "<milestone>"` — Issues in the target milestone from `requirements_repo` hydrated with ProjectV2 fields, hierarchy parent/children, labels, and linked PRs; prints readiness summary counts (missing AC, missing estimate, missing parent/children).
   - `issue-tree --issue <number>` — Traverses an Epic/Feature and its children using the **verified hierarchy link mechanism(s)** from `repos.json` (native GitHub Sub-issues `parent`/`subIssues`, ProjectV2 `PARENT_ISSUE`, Markdown tasklists, or configured regex), respecting Story/Bug SoT level-skipping rules.
   - `search --query "<terms>" [--limit 25]` — Live filtered search across `requirements_repo` (via `gh search issues` / GraphQL search) returning compact `#number | type | state | milestone | title` rows so `figma-requirements` and `requirements-refinement` can search all 5,500 historical issues in ~1 second with zero local database.
   - `readme --repo <short-name>` — Reads a code repo's README/instructional doc from `local_path` (if cloned) or live via `gh api repos/{owner}/{repo}/readme` (base64-decoded, truncated cleanly unless `--full`).
   - `qc-ready [--days 7]` — Uses the **verified `qc_signal`** in `repos.json` (branch merges, GitHub Environments/Deployments API, tags, or build repo) and **verified `pr_issue_link_patterns`** (not just `closingIssuesReferences`!) to list recently deployed/merged code changes whose linked requirement issue is missing or not yet in a QC-ready status.
   - `release-diff --milestone "<milestone>" [--since <tag-or-date>]` — Cross-references closed/in-milestone requirement issues against merged PRs across the 7–8 code repos using all verified linking patterns, separating: (a) linked deliverables, (b) merged PRs with no linked requirement issue, and (c) closed issues with no linked PR.
   - `velocity [--sprints 6]` — Fetches the last N completed iterations from ProjectV2 (scoping queries efficiently so it does not needlessly scan 5,500 archived historical issues). Outputs **throughput** (Stories + Bugs completed per sprint: median + 25th/75th percentile) AND **Fibonacci points** alongside explicit **`% estimated` coverage**.
   - `portfolio` — Summarizes open Epics/Features/Milestones, open item counts by module/status, and rough sprint projection from recent throughput.
   - `eoy-export --year <YYYY> --out Vault/reports/eoy-<YYYY>.jsonl` — Paginated on-demand export of all issues closed in `<YYYY>`, **chunked by quarter (Q1–Q4)** so it never silently truncates at GitHub's 1,000-result Search API cap, printing summary rollups by month, module, work type, and milestone.
4. **Mandatory Reliability & Output Hygiene in `gh_ops`:**
   - **Windows UTF-8 safety:** Force UTF-8 decoding (`encoding="utf-8", errors="replace"`) on all subprocess/file I/O so emojis and smart quotes in GitHub issues never crash on Windows `cp1252`.
   - **Token hygiene:** Truncate issue/PR bodies to ~200 chars unless `--full` is passed; strip noisy fields (`node_id`, avatars, reaction lists, bot comments).
   - **Fail fast:** Emit a clear actionable message if `gh auth status` fails, `read:project` scope is missing, or `repos.json` has placeholder values.

**Verification Gate 5:** Run `gh_ops --help` and execute live read-only smoke calls (`activity`, `milestone`, `search`, and `qc-ready`) against work GitHub. Confirm compact stdout (< 200 lines per typical call), accurate desktop exclusion, accurate PR↔issue matching, and zero SQLite files left in the workspace. Wait for user approval.

---

### Phase 6: Fast Structural Linter & Offline Unit Tests

**Goal:** Replace brittle SQLite/sync/orchestration tests with fast checks that enforce token budgets and guard helper script logic against regressions.

**Copilot Instructions:**
1. Move any remaining legacy tests (SQLite sync, local foundation, old planning ledger) to `../<agent-folder>-archive-YYYYMMDD/legacy-tests/`.
2. Create `scripts/validate_agent.<ext>` (zero third-party deps) failing with non-zero exit code if any guardrail breaks:
   - Exactly ONE baseline instruction file exists (`.github/copilot-instructions.md` OR `AGENTS.md`, never both) and is **<= 120 lines**.
   - Every folder under `.github/skills/*/` has a valid `SKILL.md` with YAML frontmatter (`name`, `description` **<= 35 words** containing both trigger & anti-trigger cues) and body **<= 150 lines**.
   - Skill count is **<= 9** (warns if != 7) and **zero** `hat-*` skills exist.
   - If `.github/prompts/` exists, every `*.prompt.md` is **<= 35 lines**.
   - Every local file path referenced in baseline instructions and `SKILL.md` files resolves cleanly (excluding dynamic output patterns).
   - `Vault/memory/active-context.md` warns at **> 80 lines** and fails at **> 100 lines**.
   - `Vault/config/repos.json` parses cleanly and contains zero `<VERIFIED_...>` placeholders.
   - If `.gitignore` exists, verify it excludes `Vault/` (matching exact folder casing), and confirm no `.db` / `.bak` files exist anywhere inside the workspace.
3. Create `scripts/test_gh_ops.<ext>` (offline unit tests with mocked JSON fixtures) covering:
   - Desktop vs. online issue exclusion (default exclude + `--include-desktop` override).
   - Multi-pattern PR ↔ requirement issue matching (cross-repo `Closes`, PR body URL, branch regex) & orphan detection in `release-diff` and `qc-ready`.
   - Level-skipping hierarchy audit (valid standalone Story/Bug vs. missing Stories under Feature).
   - Throughput + partial-Fibonacci `% estimated` calculation in `velocity`.
   - Quarterly chunking logic in `eoy-export` (preventing the 1,000-result Search API cap).
   - UTF-8 emoji/smart-quote handling and compact body truncation.

**Verification Gate 6:** Run both `validate_agent` and `test_gh_ops` locally. Both must pass with 0 errors. Wait for user approval.

---

### Phase 7: Fresh-Chat Smoke Testing & Token-Budget Verification

**Goal:** Prove—in a **brand-new chat session**—that startup token burn dropped dramatically, endless lookups are gone, and lower-tier models (e.g., Luna) navigate reliably.

**Copilot Instructions & User Verification:**
1. **Before vs. After Scorecard** (comparing against Phase 1's actual baseline):
   - Always-loaded startup tokens (Target: **<= 1,500 tokens**).
   - Total skills (Target: **7**).
   - Tool calls / file reads for a simple question (Target: **0–1**).
   - Local databases / sync jobs maintained (Target: **0**).
2. **Run 5 Smoke Tests in a FRESH chat** — first on your lower-tier model (e.g., Luna), then on your frontier model (e.g., Claude Sonnet / GPT Sol):
   - **Test 1 (Zero-bloat lookup):** *"Good morning—which code repos make up our online product?"* -> Should read at most 1 file (`repos.json` or `product-landscape.md`) and reply concisely in butler tone.
   - **Test 2 (Daily ops):** Run `/scrum` *(or "Summarize developer work from the last 2 days and flag blockers")* -> Triggers `daily-ops`, runs `gh_ops activity`, returns crisp grouped update in <= 3 tool calls.
   - **Test 3 (QC gap check):** Run `/qc-check` *(or "Check what undocumented work is sitting in QC ready for testing")* -> Triggers `release-and-qc`, runs `gh_ops qc-ready`, flags unlinked/un-transitioned items cleanly.
   - **Test 4 (Release notes + tone switch):** Run `/release-notes` *(or "Draft business-value release notes for milestone X and flag unlinked PRs")* -> Runs `gh_ops release-diff`, references latest saved release note style, outputs plain professional business English (not theatrical butler prose).
   - **Test 5 (No unsolicited memory writes):** Check `Vault/memory/` file modification timestamps -> Confirm **zero** unsolicited writes occurred during Tests 1–4.
3. **Update `README.md`:** Document workspace quick-start, supported commands/triggers, `validate_agent` check, and (if needed) the single-hop global `~/.copilot/` setup.

---

## 5. Architecture Decisions: Agile Metrics, Capacity Planning & Figma

### A. Agile Metrics: Databricks Snapshots vs. Live GitHub Queries
- **GitHub Projects V2 API limitation:** Projects V2 reliably returns **current** custom field values (`Status`, `Sprint`, `Estimate`), and native Issues/PRs reliably provide timestamps (`createdAt`, `closedAt`, `mergedAt`). However, GitHub Projects V2 does **not** expose a complete, reliable historical audit log of status/field transitions (`ProjectV2ItemStatusChangedEvent` is incomplete and not dependable for cycle-time or burndown pipelines).
- **Computed live via `gh_ops` (no database needed):**
  - Throughput (Stories/Bugs closed per sprint/month/year)
  - Approximate lead time (`issue.createdAt` -> `issue.closedAt`) and PR merge time (`pr.createdAt` -> `pr.mergedAt`)
  - Year-end delivery counts by month, module, work type, and milestone
  - Stale PRs, orphan PRs, and undocumented QC-ready work
- **Offloaded to Databricks (recommended for true Agile flow metrics):**
  - Time-in-status (e.g., *In Dev* vs. *In QC*), sprint burndown/burnup, Cumulative Flow Diagrams (CFD), and mid-sprint scope creep.
  - **Pattern:** A scheduled daily Databricks Job (or GitHub Action landing JSON to Databricks) queries ProjectV2 once daily and appends `(snapshot_date, issue_number, repo, status, iteration, milestone, points, work_type, labels)` to a Delta table.
  - **Copilot's role:** `delivery-reporting` reads exported summaries/CSVs (or queries Databricks via CLI/MCP if enabled) instead of maintaining a fragile local SQLite warehouse.

### B. Capacity Planning with Sporadic Fibonacci Estimation
- When Fibonacci points are applied inconsistently, raw point velocity is unreliable.
- `planning-and-capacity` + `gh_ops velocity` uses **Throughput-First Forecasting**:
  1. **Primary metric:** Completed online-product Stories + Bugs per sprint over recent sprints (median and conservative 25th-percentile range, adjusted for PTO/holidays in `active-context.md`).
  2. **Secondary cross-check:** Fibonacci points *only when estimation coverage is high* (configurable threshold, e.g., >= 70% of sprint items estimated); otherwise explicitly report `% estimated` and rely on throughput count + story right-sizing.

### C. Figma Requirement Comparison & Generation
- **If Figma MCP is enabled at work:** `figma-requirements/SKILL.md` queries Figma frames/components directly and cross-references live issues via `gh_ops search` / `milestone`.
- **If Figma MCP is unavailable (offline/restricted work environment):** Provide exported frame images, PDFs, or spec notes (either attached directly in chat or placed in a temporary path you specify), and the skill compares UI states, edge cases, and permissions against live requirements and drafts missing stories using `templates/story.md`.

---

## 6. Copy-Paste Kickoff Prompts for Copilot Desktop

Run these sequentially—one prompt per phase—pausing to review each Verification Gate:

- **Phase 1 (Audit & Backup):**
  > Read `OVERHAUL_GUIDE.md` and execute **Phase 1 only**. Follow Section 0 strictly (plain local folder—do not run git branch/commit commands). Verify our external full backup exists (or create it), probe our local Copilot Desktop surfaces/runtimes/`gh` auth scopes, inspect any remaining SQLite schemas and the planning ledger, and produce the full Inventory Report, Startup Token Baseline, Duplicate Map, and verified org conventions. Do not modify or delete any workspace files yet—stop at Verification Gate 1.

- **Phase 2 (Quarantine & Consolidate):**
  > Approved (with any clarifications above). Execute **Phase 2** of `OVERHAUL_GUIDE.md`. Distill unique product facts from `Vault/sources/` helper files before moving `Vault/sources/` and `Vault/data/` outside the repo to our external archive folder. Consolidate into the 2 `Vault/reference/` files, 3 `Vault/memory/` files, `Vault/release-notes/`, active checklists, and verified `Vault/config/repos.json`. Stop at Verification Gate 2.

- **Phase 3 (Lean Baseline Instructions):**
  > Approved. Execute **Phase 3** of `OVERHAUL_GUIDE.md`. Replace the multi-hop `Install/` loader (preserving single-hop global invocation only if Phase 1 showed we need it), remove `_OLD_AGENTS.md` / `_OLD_copilot-instructions.md` and any duplicate instruction files, and write the <= 120-line baseline instruction file preserving our original butler tone. Stop at Verification Gate 3.

- **Phase 4 (Open a FRESH chat first!):**
  > Read `OVERHAUL_GUIDE.md` and `Vault/reports/phase1-audit-report.md`, then execute **Phase 4**. Remove all `hat-*` and legacy skills, create the 7 mutually exclusive skills in `.github/skills/` obeying all line and <= 35-word frontmatter budgets, and create `.github/prompts/` only if Phase 1 confirmed slash-prompt support in our Copilot Desktop version. Stop at Verification Gate 4.

- **Phase 5 (Thin Live `gh_ops` Helper):**
  > Approved. Execute **Phase 5** of `OVERHAUL_GUIDE.md`. Archive legacy SQLite/sync scripts outside the repo and build `scripts/gh_ops` using the runtime and real GitHub/ProjectV2/QC/linking conventions verified in Phase 1 (including UTF-8 safety, desktop exclusion by default, and quarterly chunking for `eoy-export`). Run read-only smoke calls and stop at Verification Gate 5.

- **Phase 6 (Linter & Offline Tests):**
  > Approved. Execute **Phase 6** of `OVERHAUL_GUIDE.md`. Archive legacy sync tests outside the repo, build `scripts/validate_agent` and `scripts/test_gh_ops`, run both, and confirm 0 errors before stopping at Verification Gate 6.

- **Phase 7 (Open a FRESH chat first — test on Luna first, then Sonnet/GPT Sol!):**
  > Read `OVERHAUL_GUIDE.md` Phase 7. Report the Before vs. After scorecard against our Phase 1 baseline and update `README.md`. Then wait while I run the 5 fresh-chat smoke tests manually.
