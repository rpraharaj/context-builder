# Context skill pack

Skills a coding agent runs **inside an existing repo** to create and use **layered** context. `/build-context` is a campaign: it fills computed layers, then asks one human question at a time until no campaign slot is `missing`.

| Skill | Slash | Job |
| --- | --- | --- |
| `build-context` | `/build-context` | Orchestrate L0 + L1; prompt until the pass is complete |
| `review-context` | `/review-context` | Demote invented claims; reject a false “complete” |
| `map-context` | `/map-context <area>` | One L1 file (package, flow, invariants, landmines) |
| `load-context` | `/load-context` | Open existing layers for a task (does not create) |

Contract: [build-context/references/contract.md](build-context/references/contract.md).

Complete means every required slot is `verified`, `attested`, `unknown`, or `deferred` — not “everything is known.”

## Install for a team repo

Copy these four directories into the target repository:

```text
<app>/.agents/skills/build-context/
<app>/.agents/skills/review-context/
<app>/.agents/skills/map-context/
<app>/.agents/skills/load-context/
```

Grok also loads `.grok/skills/`, `.claude/skills/`, and `.cursor/skills/` when compatibility is on.

## Install for every local repo

```toml
[skills]
paths = ["/absolute/path/to/context-builder/.agents/skills"]
```

## Typical session

1. `/build-context` — agent writes L0 + packages map, then asks scope.
2. Answer (or **defer the rest**). It continues: stub maps, flow pick, invariants, landmines.
3. When it says the campaign is complete, review the diff and commit.
4. Later work: `/load-context`. More depth: `/map-context flow checkout`.
