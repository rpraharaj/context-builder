# Context Builder: Codebase Maps and AGENTS.md

See a [small Python CLI example](docs/example-python-cli.md) with a command you can run, a cited flow map, and a deployment detail left explicitly unknown.


**Stop coding agents from inventing your repo.**

A portable skill pack that compiles **verified, layered context** for an existing codebase — from inside the AI coding tool your team already uses. Output is plain files (`AGENTS.md`, `.context/`) that Cursor, Claude Code, Codex, Copilot, Grok, and anything else that reads project rules can load.

`(unknown)` is a valid answer. A fluent lie is not.

## Why this exists

Point an agent at a brownfield repo and it will write a confident architecture essay: invented packages, a test command copied from a lying README, a glossary of words that do not appear in the tree. The next session treats that file as law.

context-builder treats context as a **compile step**, not a chat:

- **Evidence or unknown.** Commands appear in L0 only if this session ran them.
- **Layers.** A tiny always-on card. Maps on demand. No 40-page dump.
- **A campaign, not a one-shot.** The agent fills what the tree can prove, then asks you one question at a time until the pass is complete.
- **Defer is done.** Skipped areas stay unmarked. They are not invented.

## What it writes

```text
your-app/
  AGENTS.md                 always-on operating card (L0)
  .context/
    manifest.json           facts (IR)
    campaign.json           completeness checklist
    INDEX.md                if you touch X, open this map
    UNKNOWN.md              explicit gaps
    maps/packages.md        workspace inventory
    maps/<pkg>.md           one package card
    maps/flows/<name>.md    one cited request/job path
    maps/invariants.md      attested must-not-break (or none)
    maps/landmines.md       traps (CI vs README, frozen packages)
```

Complete means every required slot is `verified`, `attested`, `unknown`, or `deferred` — not “we documented the universe.”

## Install

**Team repo (recommended):** copy the four skill folders into the app:

```text
<app>/.agents/skills/build-context/
<app>/.agents/skills/review-context/
<app>/.agents/skills/map-context/
<app>/.agents/skills/load-context/
```

Tools that also scan `.grok/skills/`, `.claude/skills/`, or `.cursor/skills/` can use the same folders there.

**Every local repo:** point Grok at this pack once:

```toml
# ~/.grok/config.toml
[skills]
paths = ["/absolute/path/to/context-builder/.agents/skills"]
```

More detail: [.agents/skills/README.md](.agents/skills/README.md).

## First session

Work in the **application** repo, not this one.

| Command | Role |
| --- | --- |
| `/build-context` | Create or resume the layered campaign |
| `/review-context` | Demote invented or unevidenced claims |
| `/map-context billing` | One extra L1 map (package, flow, invariants, landmines) |
| `/load-context` | Open the right existing files for a change |

1. Run `/build-context`. The agent writes L0 + the packages map, then asks **one** question (usually: which packages are in scope?).
2. Answer, or say **defer the rest**. That finishes the pass. Deferred areas are not filled with guesses.
3. Review the diff. A command shown as `(unknown)` was not executed — do not treat it as fact.
4. Commit `AGENTS.md` and `.context/` in the app repo.

Later sessions pick up L0 automatically. Use `/load-context` when you start a change.

The agent must follow the [context file contract](.agents/skills/build-context/references/contract.md).

## Contributing

This project is early and the problem is real. Useful PRs are small and stay inside the honesty rules.

**High-value contributions**

- Tighter discover rules (CI vs manifests, more stacks) **without inventing commands**
- Clearer L1 map shapes or INDEX patterns that stayed honest on a messy monorepo
- Host adapters (Claude / Cursor / Copilot loaders) that **import** `AGENTS.md` instead of copying it
- Review fail conditions you hit in the wild
- Docs fixes and examples that do not invent a second product

**Please do not**

- Add a “write a full ARCHITECTURE.md” path
- Infer business invariants from comments
- Reintroduce a required CLI or hosted service
- Expand the always-on card past the 8 KiB L0 budget

**How to send work**

1. Open an issue first if the change is a new slot, a new skill, or a contract change.
2. Keep the [contract](.agents/skills/build-context/references/contract.md) as the single home for honesty rules — do not fork them into a new essay.
3. Match the existing skill style: short procedures, one job per skill, unknown allowed.
4. Describe how you exercised the change (even a manual run on a public repo).

Questions and “this lied on my repo” reports are contributions. File them.

## Docs

Design and decisions (why, not how):

- [Docs index](docs/README.md)
- [Approach](docs/approach.md)
- [PRD](docs/prd/2026-08-18-context-builder.md)
- [Architecture](docs/architecture/context-builder.md)
- [ADRs](docs/adr/) — files in the target repo, skills-first, campaign completeness

## License

[MIT](LICENSE). Use it, fork it, ship it in your team’s repos.
