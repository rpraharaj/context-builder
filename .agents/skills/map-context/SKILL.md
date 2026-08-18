---
name: map-context
description: Write one cited L1 map (package card, flow, invariants, or landmines) and update the campaign slot. Use when the user says map this area, map a package, map a flow, /map-context, or the build-context campaign needs a map file.
argument-hint: "<package|flow <name>|invariants|landmines>"
user-invocable: true
---

# Map context

Read `../build-context/references/contract.md`. If missing, stop.

If `.context/manifest.json` is missing, tell the user to run `/build-context` first (or run that skill).

## Which shape

| User / orchestrator says | Write |
| --- | --- |
| a package path or slug | `maps/<slug>.md` package card |
| `flow <name>` or a named request/job | `maps/flows/<slug>.md` |
| `invariants` | `maps/invariants.md` |
| `landmines` | `maps/landmines.md` |
| unclear | ask once |

Do not map the whole monorepo in one invocation.

Use the **L1 map shapes** in the contract. Every non-unknown bullet needs an existing path, except invariants/landmines which may be `attested`.

If the host can spawn a read-only subagent, use it only to gather citations; **you** write the map.

## Index and campaign

Add or update the matching `If you touch` line in `.context/INDEX.md`. Do not rewrite the rest.

If `.context/campaign.json` exists, set the matching slot (`l1.package.<slug>`, `l1.flow.<slug>`, `l1.invariants`, `l1.landmines`) to `verified` or `attested`. Do not mark `review` verified — the caller runs review.

## Review

Apply the map-related fail conditions from the contract. Fix or do not claim success.

## Done

Report path, citation count, index line, campaign slot id. Stop. Do not implement features in that area.
