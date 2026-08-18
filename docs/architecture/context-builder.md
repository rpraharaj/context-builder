# Architecture: context builder

Keep every heading. Write `n/a` when a section does not apply. Do not invent services, SLOs, or vendors.

- **Status:** accepted
- **Date:** 2026-08-18
- **Author:** this session
- **Reviewers:** none
- **Related:** [PRD](../prd/2026-08-18-context-builder.md), [approach](../approach.md), [skill pack](../../.agents/skills/README.md), [ADRs](../adr/)

## Summary

Context builder is a skill pack a coding agent runs inside an existing repo. It compiles a structured context IR and projects layered files (`AGENTS.md`, `.context/`) that other tools already know how to load. The durable shape is a compile pipeline (discover → extract → verify → compile → project → review), not a hosted service. The main trade-off is honesty over completeness: unknown fields stay unknown.

## Context

Coding agents need operating facts about existing repos. Today those facts are invented or copied from lying READMEs. This repo ships the procedures and the file contract. The shape in question is: what the team invokes, what is the source of truth, and what a coding tool actually loads.

## Scope of this doc

- In (areas, services): the skill pack as the process boundary; the IR as the data boundary; projections into the target repo; review; later maps.
- Out: application architecture of target repos; SaaS control plane; billing; identity products; a specific LLM vendor platform.

## Goals and non-goals

- Goals: one compile pipeline; one IR per target repo; layered projections; reviewable freshness; no required network.
- Non-goals: multi-tenant hosting; replacing human docs; embedding search as the core store; a standalone create program.

## Current state

Skill pack under `.agents/skills/` (`build-context`, `review-context`, `map-context`, `load-context`) with a shared contract. No application runtime in this repo.

## Actors and systems

- **Operator** — developer already in an AI coding tool, inside the target repo.
- **Target repo** — the existing codebase being described. Source of evidence and place files are written.
- **Skill pack** — create/use interface.
- **Host coding agent** — Grok, Claude, Cursor, Codex, etc. Executes the skills and later reads the projections.
- **Human reviewer** — commits the diff; attests tribal claims.

## Proposed shape

### Boundaries

Things that can fail or deploy apart:

1. **Skill pack** — markdown procedures plus `references/contract.md`. Copied or path-mounted into the target (or user) skill dirs.
2. **Target working tree** — untrusted input. Skills read it; they write only agreed output paths.
3. **IR** (`.context/manifest.json`) — facts. Canonical for claims.
4. **Campaign** (`.context/campaign.json`) — completeness checklist, not a second facts store.
5. **Projections** (`AGENTS.md`, `.context/INDEX.md`, `.context/UNKNOWN.md`, maps) — derived from the IR + campaign.

There is no application server, no database process, no queue.

### Data

- **Inventory** (ephemeral, in the agent session): files and manifests found during discover.
- **Claims** (in the IR): statement, evidence[], status, reasons.
- **IR document**: identity, commands, layout, glossary, unknowns, generator, target git sha.
- **Campaign document**: required and dynamic slots, `next_prompt`, `in_progress` | `complete`.
- **Projections**: markdown compiled from the IR. Managed blocks are owned by the compiler. Text outside markers is owned by humans.
- Movement: target tree → inventory → claims → IR + campaign → projections. Review reads IR + campaign + tree.

Git in the target repo is the durability mechanism.

### Control flow

```text
operator in coding tool
  → /build-context
  → workers fill L0 + packages + entry points
  → review
  → if a slot is missing and human-gated: one question, stop
  → apply answer, write L1, review, repeat
  → campaign complete when no slot is missing
  → operator commits
```

`/map-context` writes one extra L1 file. `/load-context` only reads. See [ADR 0007](../adr/0007-campaign-completeness.md).

### Identity and tenancy

n/a. No user accounts. Isolation is “one session, one target root.”

### External

None required. The host model is whatever the coding tool already uses. It is not a second store.

## Deployment and environments

- Skills are files. Install is copy or a `paths` entry in the host config.
- Environments: the operator’s laptop, inside the target repo. No staging cluster.

## Quality attributes

Use numbers this repo already has, or targets the user set. Otherwise `n/a` — do not invent SLOs.

- Availability: n/a
- Consistency: projections must match the IR after a successful build + review. IR is the winner.
- Latency: n/a
- Throughput: n/a
- Durability: whatever git provides for committed IR/projections
- Security / tenancy: no tenancy. Secret-class files are not ingested.
- Cost: no hosted cost. Optional command runs are the operator’s.

## Data classification

- Target source code: treated as the operator’s data; stays on disk.
- Secret-class: `.env`, `.env.*` except a tracked `.env.example` you do not paste, private keys, `*.pem`, `*.p12`, `id_rsa`, `id_ed25519`, keystores. Do not read into IR excerpts.
- IR excerpts: short, non-secret snippets from manifests/CI/source.
- PII: n/a unless the target repo contains it — we still must not copy dumps or fixtures that look like secret stores.

## Migration and coexistence

In a target repo that already has `AGENTS.md` / `CLAUDE.md`:

- Insert or refresh managed blocks; do not delete unmanaged prose.
- Replace `explore-codebase` managed blocks so L0 is not duplicated (see contract).
- If no `AGENTS.md` exists, create one with defaults + managed blocks.

Expand-then-contract: new IR fields are additive.

## Alternatives considered

### A. Skills write files into the target repo (chosen)

- Pros: matches how the team works; every coding tool can read the output; reviewable diffs.
- Cons: honesty depends on the host following the contract.

### B. Hosted context graph + API/MCP only

- Pros: one place to query; easier cross-repo search later.
- Cons: lock-in; privacy; fails offline; does not by itself feed `AGENTS.md`.

### C. One-shot agent prompt with no IR

- Pros: already how people work.
- Cons: no review contract, no layers, no evidence schema; this is the failure mode.

## Decisions

- Artifacts live in the target repo — [ADR 0001](../adr/0001-files-in-target-repo.md)
- `AGENTS.md` is L0; other tool files are wrappers later — [ADR 0002](../adr/0002-agents-md-is-l0.md)
- IR is canonical; markdown is compiled — [ADR 0003](../adr/0003-ir-is-canonical.md)
- Maps live in `.context/` — [ADR 0004](../adr/0004-context-directory.md)
- Dogfood on our own brownfield repos — [ADR 0005](../adr/0005-dogfood-first.md)
- Skills are the interface — [ADR 0006](../adr/0006-skills-first.md)
- Campaign completeness is finite slots — [ADR 0007](../adr/0007-campaign-completeness.md)

## Risks and operability

- Failure modes: inventing commands (product-fatal); writing secrets; corrupting unmanaged `AGENTS.md` prose; IR/projection skew; host ignoring the skill.
- Observability: the agent’s session report. No metrics backend.
- Rollback: revert the commit of generated files.
- Disaster recovery (RPO/RTO if this repo has them): n/a

## Evolution

Not required for first dogfood: tool wrappers, MCP, nested `AGENTS.md`, embeddings, L2 pack files, L3 handoff skill.

Triggers to revisit the shape:

- CI needs a no-agent verifier.
- A coding tool cannot load files and MCP becomes the only viable L2 path.

## Open questions

- Blocking: none
- Non-blocking: first dogfood target repos besides this one.

## Next

Run `/build-context` on a real brownfield repo and tighten the contract from what review finds.
