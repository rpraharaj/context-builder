# ADR: The context IR is canonical; markdown is compiled

Keep every heading. Write `n/a` when a section does not apply.

- **Status:** accepted
- **Date:** 2026-08-18
- **Deciders:** user (proceeded with recommended bet)
- **Related:** [architecture](../architecture/context-builder.md), [contract](../../.agents/skills/build-context/references/contract.md)

## Context

Free-form markdown is how agents invent structure. If `AGENTS.md` is the source of truth, refresh rewrites prose, evidence cannot be checked, and projections cannot stay in sync.

## Drivers

- Every non-unknown claim needs evidence.
- Multiple projections (L0, index, later maps/wrappers) must not fork.
- Review must be mechanical (fail conditions in the contract).

## Options

### A. Structured IR (JSON/YAML) is canonical; markdown is a projection

- Pros: schema, evidence, check, multi-target compile.
- Cons: humans edit markdown more easily; we must protect unmanaged regions.

### B. Markdown files are canonical; IR is optional cache

- Pros: easy to hand-edit.
- Cons: cannot reliably verify; agents will keep writing essays into the source.

### C. Do nothing (prose only)

- Pros: zero schema work.
- Cons: product thesis fails.

## Decision

Option A. `.context/manifest.json` (or a later additive successor) is canonical. Markdown is compiled. Human notes live outside managed markers and are not parsed as claims.

## Consequences

- Follow through: `/build-context` always writes the IR first; never “just write AGENTS.md.” Campaign state lives in `campaign.json` and must not duplicate facts.
- We accept: a hand-edit inside a managed block is overwritten on the next project.
- Revisit if: the IR needs a breaking shape change — then `data-change` (expand, then contract).
