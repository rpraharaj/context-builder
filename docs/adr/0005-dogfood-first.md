# ADR: Dogfood on our own brownfield repos first

Keep every heading. Write `n/a` when a section does not apply.

- **Status:** accepted
- **Date:** 2026-08-18
- **Deciders:** user (proceeded with recommended bet)
- **Related:** [PRD](../prd/2026-08-18-context-builder.md)

## Context

The failure modes (lying README, monorepos, mixed stacks) only show up on real trees. A general launch before the compiler is honest on repos we already own would optimize for marketing fixtures.

## Drivers

- Honesty checks need messy real inputs.
- We do not have a second customer or a support channel.

## Options

### A. Design-partner = the owner’s existing brownfield repos

- Pros: real CI, real lies, fast iteration; no privacy issue.
- Cons: bias toward those stacks.

### B. General open-source tool from day one

- Pros: broader fixtures.
- Cons: support and scope explode before the contract is proven on real trees.

## Decision

Option A. Prove Honest L0 on this repo plus at least two local brownfield repos the owner already has. Wider packaging comes after `/build-context` + `/review-context` are honest there.

## Consequences

- Follow through: documented manual dogfood list; no synthetic marketing fixtures as the proof.
- We accept: first discover rules bias toward stacks those repos use (Node/TS, lockfiles, GitHub Actions).
- Revisit if: a second person needs the pack before dogfood is done — still no hosted service; just document copy/path install.
