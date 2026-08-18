# ADR: AGENTS.md is the L0 projection

Keep every heading. Write `n/a` when a section does not apply.

- **Status:** accepted
- **Date:** 2026-08-18
- **Deciders:** user (proceeded with recommended bet)
- **Related:** [architecture](../architecture/context-builder.md), [ADR 0003](0003-ir-is-canonical.md)

## Context

Coding tools each have an instruction file (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, Copilot instructions, `GEMINI.md`). Maintaining N copies is how teams get drift. `AGENTS.md` is the cross-tool standard most loaders already understand.

## Drivers

- One always-on card, small enough for merge budgets (~32 KiB class).
- Avoid N sources of truth.

## Options

### A. Canonical L0 is `AGENTS.md`; other tools get thin wrappers later

- Pros: one always-on file; wrappers can `@`-import; matches Grok/Codex/Cursor loaders.
- Cons: Claude Code still wants `CLAUDE.md` unless wrapped; not every tool auto-loads it.

### B. Generate a full copy for every tool

- Pros: each tool works with zero config.
- Cons: guaranteed drift; this is the failure mode.

### C. Invent a new always-on filename

- Pros: we control the format.
- Cons: no tool loads it without custom config.

## Decision

Option A. L0 is `AGENTS.md` at the target root (and later nested per package). Tool-specific files are adapters, not siblings of equal authority.

## Consequences

- Follow through: L0 is only `AGENTS.md`; other layers live under `.context/`. Wrappers are later.
- We accept: Claude/Gemini users may need a one-line import until wrappers exist.
- Revisit if: the `AGENTS.md` standard is abandoned by the tools we care about.
