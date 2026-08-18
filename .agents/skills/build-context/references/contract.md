# Context file contract

Single source of truth for what skills write. Other skills point here. Do not fork these rules into new essays.

## Honesty

- `(unknown)` is a valid value. Invention is a bug.
- A command may appear in L0 only if **this session** ran it and captured exit code 0. Otherwise L0 prints `(unknown)`. The IR may keep `proposed_argv`.
- CI wins over README. If they disagree, record `readme_command_conflicts_with_ci` in unknowns. Never put the README command in the slot.
- Do not infer business invariants. Tribal facts stay unknown until a human attests them in chat.
- Do not copy secret-class files into any output (`.env`, `.env.*` except a tracked `.env.example` you do not paste, `*.pem`, `*.p12`, `id_rsa`, `id_ed25519`, keystores).
- Do not execute a candidate that contains shell metacharacters (`&&`, `|`, `;`, `` ` ``, `$()`, `>`, `<`). Reason: `unsafe_candidate`.
- Do not run install or a full test suite unless the user explicitly asked. Default create path is read-only plus optional cheap commands the user approved.
- Do not start long-lived servers.
- Skip walking: `node_modules`, `.git`, `dist`, `build`, `coverage`, `vendor`, `__pycache__`, `.next`, `.turbo`, `.cache`, `out`, `.venv`, `venv`.
- L0 managed block must stay under **8192 bytes**. If over, shorten layout/glossary — do not drop honesty rules.

## Campaign statuses

A slot is **complete** when its status is not `missing`. Unknown and deferred are allowed complete states.

| Status | Meaning |
| --- | --- |
| `missing` | Never attempted and never asked. Campaign must continue. |
| `unknown` | Attempted; no evidence. |
| `deferred` | Human said not this pass. |
| `verified` | Proved from files or a command this session. |
| `attested` | Human stated it; record that in `detail`. |

Do not ask the human for computed facts (languages, lockfile install, layout, package directory list, CI vs README winner). Ask only the human-gated required slots (scope, flows, invariants, landmines). If README has no one-liner, leave identity `unknown` unless they volunteer a sentence — do not add an extra required slot.

One human question per turn. After each answer: write files, review, then the next `missing` slot. “Defer the rest” sets every remaining human-gated slot to `deferred` and finishes the pass.

First pass: at most **8** questions unless the user asks to map more.

## Required slots

Always create these in `.context/campaign.json`:

| id | Layer | Who fills it | Done when |
| --- | --- | --- | --- |
| `l0.card` | L0 | Agent | `AGENTS.md` managed L0 written |
| `l0.index` | L0 | Agent | `INDEX.md` written |
| `l1.packages` | L1 | Agent | `maps/packages.md` has one row per discovered package dir (or none exist → unknown) |
| `l1.scope` | L1 | Human | In-scope vs deferred recorded for every discovered package |
| `l1.entrypoints` | L1 | Agent | Entry list in `maps/packages.md` or `maps/entrypoints.md` |
| `l1.flows.pick` | L1 | Human | 0–3 flows chosen, or deferred |
| `l1.invariants` | L1 | Human | `maps/invariants.md` written (`- (none attested)` is valid) |
| `l1.landmines` | L1 | Human | `maps/landmines.md` written (`- (none attested)` is valid) |
| `review` | — | Agent | Last review pass has no fail conditions |

Dynamic slots:

- After inventory: `l1.package.<slug>` per `apps/` `packages/` `services/` directory (and root app if none of those exist). In-scope → stub package map. Deferred → status `deferred`, no deep map required.
- After `l1.flows.pick`: `l1.flow.<slug>` per chosen flow → `maps/flows/<slug>.md`.

Campaign `status` is `complete` only when **no slot is `missing`**. Then stop prompting.

## Output paths (target repo root)

| Path | Role |
| --- | --- |
| `AGENTS.md` | L0 always-on card |
| `.context/manifest.json` | Canonical IR (facts) |
| `.context/campaign.json` | Completeness checklist |
| `.context/INDEX.md` | What to open next |
| `.context/UNKNOWN.md` | Gaps |
| `.context/maps/packages.md` | L1 package inventory |
| `.context/maps/entrypoints.md` | Optional if not inlined in packages.md |
| `.context/maps/<slug>.md` | L1 package card |
| `.context/maps/flows/<slug>.md` | L1 one request/job path |
| `.context/maps/invariants.md` | Attested must-not-break |
| `.context/maps/landmines.md` | Attested traps |

Write only these (plus managed blocks inside `AGENTS.md`). Do not create `ARCHITECTURE.md`, `CLAUDE.md`, or Cursor rules unless the user asked for a later wrapper slice.

## Markers

Replace only these regions. If missing, append them. Never delete prose outside markers.

If older `<!-- managed-by: explore-codebase -->` / `explore-codebase-glossary` blocks exist, **remove those two blocks** and use the markers below so L0 is not duplicated.

```html
<!-- managed-by: context-builder:l0 -->
<!-- end-managed-by: context-builder:l0 -->

<!-- managed-by: context-builder:glossary -->
<!-- end-managed-by: context-builder:glossary -->
```

## Command slots

`install` | `run` | `test` | `lint` | `typecheck` | `build`

Candidate rank:

1. CI workflow / pipeline step that clearly matches the slot
2. Manifest or task runner (`package.json` scripts, Makefile, justfile, pyproject)
3. README (lowest). Conflict with rank 1 → landmine, not the winner.

Install argv from lockfile if present: `pnpm-lock.yaml` → `pnpm install`; `yarn.lock` → `yarn install`; `bun.lock` / `bun.lockb` → `bun install`; `package-lock.json` → `npm ci`.

`run` is never executed (servers). It stays unknown unless you only record a proposed script name.

## IR (`version: 1`)

```json
{
  "version": 1,
  "generated_at": "ISO-8601",
  "generator": "context-builder-skills@0.2.0",
  "target": { "root": "<resolved root>", "git_sha": "<sha or null>" },
  "identity": {
    "name": "<package.json name or directory basename>",
    "summary": { "text": "<first README paragraph, max 400 chars, or null>", "confidence": "verified|unknown", "evidence": [] },
    "languages": []
  },
  "commands": {
    "install": {
      "slot": "install",
      "status": "unknown",
      "argv": null,
      "proposed_argv": ["pnpm", "install"],
      "evidence": [],
      "reason": "not_executed"
    }
  },
  "layout": { "summary": "<top-level dirs, max 12>", "do_not_edit": [] },
  "glossary": [],
  "unknowns": [{ "code": "no_candidate", "field": "commands.run", "detail": "no candidate" }]
}
```

Keep all six command slots. Command `status` is only `unknown` or `verified`. Evidence items: `{ "type": "file|cmd|path", "path": "", "excerpt": "", "argv": [], "exit_code": 0, "captured_at": "" }`.

Languages: from manifests that exist (and `.ts` files → TypeScript). Never invent a stack name.

Glossary: max 20. Only (a) directory names under `apps/`, `packages/`, `services/` with meaning = that path, or (b) terms already in a glossary whose string appears elsewhere in the tree. No invented definitions. Empty → `- (none yet)`.

`do_not_edit`: skip-list directories that actually exist, plus `generated/` / `vendor/` if present.

## Campaign file

`.context/campaign.json`:

```json
{
  "version": 1,
  "status": "in_progress",
  "generator": "context-builder-skills@0.2.0",
  "slots": [
    {
      "id": "l0.card",
      "layer": "L0",
      "status": "verified",
      "detail": "",
      "asked_at": null
    }
  ],
  "next_prompt": null
}
```

`next_prompt` is `{ "slot": "<id>", "kind": "scope|conflict|flow_pick|invariants|landmines", "question": "..." }` or `null` when the pass is complete.

## L0 block shape

```markdown
- **Root:** <root>
- **Languages:** <list or (unknown)>
- **Install:** (unknown)
- **Run:** (unknown)
- **Test:** (unknown)
- **Lint:** (unknown)
- **Typecheck:** (unknown)
- **Build:** (unknown)
- **Layout:** <one line or (unknown)>
- **Do not edit:** <list or (none found)>
```

Verified command line: `` `argv joined` `` only.

## New `AGENTS.md` preamble

If the file does not exist, create it with:

```markdown
# Agent defaults

These rules apply in every session in this repository, in any coding agent.

- Do not claim tests, types, lint, or builds passed unless this session ran the command and captured the output.
- Do not commit secrets, `.env` files, credentials, or private keys.
- Match this repository's tools and style. Do not introduce a new stack or formatter.
- Smallest change that satisfies the request. Prefer reuse, the standard library, and native platform features over new code or new dependencies. No drive-by refactors.
- Do not force-push shared branches. Do not amend other people's commits.
- Do not delete or skip a failing test to get a green run.
- Do not invent commands. If a command is (unknown), look at CI, then ask.
- Do not edit generated or vendored paths listed below.
- Before changing an area, read the matching map in .context/INDEX.md.

## This repo

<!-- managed-by: context-builder:l0 -->
<!-- end-managed-by: context-builder:l0 -->

## Glossary

<!-- managed-by: context-builder:glossary -->
<!-- end-managed-by: context-builder:glossary -->
```

## INDEX.md

```markdown
# Context index

Always loaded: /AGENTS.md

Campaign: <in_progress|complete> — resume with /build-context if in_progress.

If you touch:
- apps/** → maps/packages.md
- <path glob> → maps/<file>.md
- (flows) → maps/flows/<slug>.md
- (must-not-break) → maps/invariants.md
- (traps) → maps/landmines.md

If a command is (unknown): do not guess. Open .context/UNKNOWN.md or CI.
Open questions: .context/UNKNOWN.md
```

## UNKNOWN.md

One bullet per unknown: `` - `field` (code): detail ``

Also list campaign slots still `missing` or `unknown`.

## L1 map shapes

**`maps/packages.md`**

```markdown
# Packages

| Path | Slug | Scope |
| --- | --- | --- |
| apps/api | api | in-scope |

## Entry points
- `<path>` — <what starts here, or (unknown)>
```

If no `apps/` `packages/` `services/` dirs, one row for the repo root.

**Package card `maps/<slug>.md`**

```markdown
# <slug>
Scope: <path glob>
Campaign: in-scope

## Role
<one to three sentences from code/README in this area, or (unknown)>

## Entry
- `<path>` — <what starts here>

## Data
- `<path>` — <store or (none found)>

## Citations
- `<path>`
```

**Flow `maps/flows/<slug>.md`**

```markdown
# Flow: <name>
Trigger: `<entry path>`

## Steps
1. `<path>` — <what happens>

## Citations
- `<path>`
```

One path only. At most 15 cited files. No novel.

**`maps/invariants.md` / `maps/landmines.md`**

```markdown
# Invariants
- (none attested)
```

or

```markdown
# Landmines
- README test command conflicts with CI — see UNKNOWN.md (`readme_command_conflicts_with_ci`)
- <human attested trap> — attested
```

Every non-unknown bullet needs an existing path **or** `attested`.

## Review fail conditions

Fail (must fix before claiming the write is clean):

- L0 shows a command that is not `(unknown)` while IR command `status` is not `verified` with evidence
- Missing IR, or IR `version` ≠ 1
- Evidence `path` missing, or non-empty `excerpt` no longer a substring of that file
- Secret-looking content in IR or projections
- L0 managed block > 8192 bytes
- Glossary term that does not appear in the tree
- Invented language or package that has no manifest/path
- L1 map with no existing citation paths (invariants/landmines may use `attested` instead)
- `campaign.json` claims `complete` while any slot is `missing`
- `campaign.json` claims `complete` while `review` is not `verified`
