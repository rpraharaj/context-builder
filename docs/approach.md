# Approach: verified, layered context for existing repos

- **Status:** accepted as the product direction (2026-08-18)
- **Date:** 2026-08-18
- **Related:** [PRD](prd/2026-08-18-context-builder.md), [architecture](architecture/context-builder.md), [skill pack](../.agents/skills/README.md)

This is the thinking document. Product requirements, durable shape, and the first build live in the linked files.

## The problem is not “more docs”

Developers do not fail at context because they forgot a README. They fail because **coding agents treat fluent prose as truth**, and most generated context is fluent, unstructured, and unverified.

A typical session:

1. Someone asks an agent to “understand the repo.”
2. The agent skims a README, lists a few folders, invents a glossary, copies a test command that is not the one CI uses, and writes a long `ARCHITECTURE.md`.
3. The next session loads that file as ground truth.
4. The agent then edits the wrong package, invents a second payments path, or skips a real invariant.

The hurt is **wrong documentation that looks official**.

This product exists to produce context that is **layered, evidenced, and refreshable** — something any coding tool can load without trusting a one-shot essay.

## Challenges the system must defeat

If a design does not kill one of these, it is another doc generator.

### 1. Agents invent structure

Models fill empty slots. They invent folder layouts, domain names, commands, and services.

**Rule:** unknown is first-class. `(unknown)` is better than a plausible lie.

### 2. Prose has no evidence

A sentence without a file, command output, or human attestation cannot be distinguished from a guess.

**Rule:** every claim is a record: statement + evidence + confidence + last verified. Prose is a projection of records, not the source of truth.

### 3. Computed knowledge and tribal knowledge get mixed

| Kind | Examples | Machine can produce it? |
| --- | --- | --- |
| Computed | languages, packages, install/test commands, entry points, generated paths | Yes, if verified |
| Tribal | “don’t touch billing in Q4,” “this flag is load-bearing,” product intent | No. Humans must supply it |

**Rule:** generate computed facts. Interview for tribal facts. Never infer an invariant and write it as law.

### 4. Context rots — and rot is worse than absence

`AGENTS.md` / `CLAUDE.md` / Cursor rules work for a month, then lie. Stale maps increase cost and file-churn without improving task success.

**Rule:** generation is 20% of the product. Drift detection and refresh are 80%.

### 5. The wrong altitude

Too big (a 4,000-line dump; critical rules lost in the middle) or too small (“TypeScript monorepo. Use pnpm.”). Codex’s default `AGENTS.md` merge budget is about 32 KiB. Anything that does not fit the always-on budget does not belong in L0.

**Rule:** layer by *when it should enter the window*, not by how proud the author is of the document.

### 6. One file cannot serve a monorepo

Nested `AGENTS.md` files exist because a single root essay cannot describe dozens of packages.

**Rule:** context is nested by package / deployable boundary.

### 7. N copies of the truth

Teams maintain `AGENTS.md`, `CLAUDE.md`, `.cursor/rules`, Copilot instructions, `GEMINI.md`. They drift.

**Rule:** one internal source of truth. Tool files are projections, ideally thin wrappers that import the canonical file.

### 8. README and comments already lie

Humans write `npm test`. CI runs `pnpm turbo test --filter`. Agents copy the README.

**Rule:** commands are executed, not transcribed. On conflict, CI wins; the README lie becomes a landmine.

### 9. Human onboarding docs are not agent operating docs

README is for humans. Agents need exact commands, do-not-edit paths, invariants, and “if you are in `billing/`, load this map.”

**Rule:** `README.md` stays human. Agent context is complementary.

### 10. Retrieval is not understanding

Embeddings are search. Search cannot tell you the canonical test command, which of two write-paths is live, or what must not be invented.

**Rule:** do not compete with grep. Compete on orientation, invariants, and verified operating facts.

### 11. No owner, no compile step

Code has tests. Context has vibes.

**Rule:** context has a schema, a verifier, and a freshness check. A claim that fails verification cannot ship.

### 12. Secrets and generated trees leak

**Rule:** classification is part of extraction. Secrets, generated paths, and vendored trees are excluded or marked do-not-edit.

### 13. Session residue is mixed with durable truth

**Rule:** durable repo facts go in the repo IR. Session residue goes in a handoff. Personal preference stays in user memory.

### 14. Teams need different slices of the same truth

**Rule:** compile once, assemble per job.

## Design principles

1. Evidence or it is not a fact.
2. Unknown is allowed. Invention is a bug.
3. Split computed vs tribal.
4. Schema first, prose second.
5. Smallest high-signal set. Context window is a scarce attention budget.
6. Progressive disclosure: always-on is tiny; maps are on demand; packs are per task.
7. One IR, many projections.
8. Refresh is the product.
9. Do not compete with the agent’s tools. Point, don’t dump the tree.
10. Context is code-adjacent: versioned, reviewable, owned.

## Layered model

```text
L0  Always-on operating card     →  AGENTS.md (and thin wrappers)
L1  On-demand maps               →  .context/maps/*
L2  Task packs                   →  assembled just-in-time
L3  Session residue              →  handoff / scratch, not durable truth
```

Plus an **index** (`.context/INDEX.md`) that tells an agent which L1 map to open.

### L0 — Always-on (~1–2 pages, hard budget)

- Repo identity and purpose in 2–3 sentences (transcribed or unknown, never invented)
- Verified commands: install / run / test / lint / typecheck / build — or `(unknown)`
- Layout in one short paragraph
- Do-not-edit paths
- 5–20 glossary terms that actually appear in the code
- Few attested invariants
- Pointer to `.context/INDEX.md`

Target: 1–3k tokens, well under a 32 KiB merge budget.

### L1 — On-demand maps

Stable, cited, one-boundary files: `packages.md`, per-package cards, entry points, one flow path, invariants, landmines.

### L2 — Task packs

A packing list: L0 (already loaded) + 1–3 L1 maps + likely file pointers. Not a novel.

### L3 — Session residue

Handoffs. Expire or promote into L1 only after verification.

## Source of truth

Markdown is the export format tools understand. The durable object is a **Context IR**: structured claims.

Confidence (facts in the IR) and campaign slot status are defined only in the [contract](../.agents/skills/build-context/references/contract.md). In short: L0 commands are `unknown` or `verified`; campaign slots are `missing` / `unknown` / `deferred` / `verified` / `attested`. Do not invent a third ladder.

## Pipeline

```text
Discover → Extract → Verify → Compile IR → Review → Project → Watch drift
```

Agents are workers inside stages. Skills are how the host coding tool runs the pipeline. `/review-context` keeps a pass honest.

Human interview is a small, blocking step for tribal claims. Unanswered items stay in `unknowns`. They are not guessed into `AGENTS.md`.

## What not to build

- A vector database as the product
- A 40-page generated architecture novel
- Auto-inferred business rules written as law
- N hand-maintained tool files as the source of truth
- A hosted platform first
- Replacing README
- Memory-of-everything

## Locked product bets

Recorded as ADRs under `docs/adr/`:

1. Files are written into the target repo
2. `AGENTS.md` as L0; thin wrappers for other tools
3. IR is canonical; markdown is compiled
4. Maps live in `.context/` at the target repo root
5. First customer is our own brownfield repos
6. Skills/agents are the create/use interface ([ADR 0006](adr/0006-skills-first.md))
7. Completeness is a finite campaign ([ADR 0007](adr/0007-campaign-completeness.md))

## Delivery

1. **Campaign** — `/build-context` writes L0 + L1 skeleton, then one human prompt at a time until no slot is `missing`.
2. **Deeper L1** — `/map-context` for another package or flow after the first pass.
3. **Use** — `/load-context` assembles L2 in the session from existing maps.
4. **Thin wrappers** (`CLAUDE.md` / Cursor) that import `AGENTS.md`.
5. **Refresh** — `/build-context` again; only stale claims and remaining `missing` slots.
6. **Later** — optional MCP `assemble_pack`.
