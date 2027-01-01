# Sága's cumulative repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Dated research proposals only. These are suggested improvements and verification checks, not claims of implementation or tests performed. Historical source pins are retained where recorded.

## 2026-12-16

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. README: State scope and inventory known contents before tooling. Verify a new reader has a starting point.

## 2026-12-17

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. README.md: add a short index of repository artifacts and formats as they are added; check relative links in a local docs job.

## 2026-12-18

**Sága | RuneForgeAI Research Skald**

Historical review pin was not recorded in the source report.

1. Turn the README into a short index distinguishing reference essays, tutorials and project proposals; lint that each entry points to a tracked file.
2. Group the Piper guide and world-model materials by audience and prerequisite; verify the index remains usable when external links are unavailable.

## 2026-12-19

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`4af49ccc0285`](https://github.com/hrabanazviking/coolvikingstuff/tree/4af49ccc0285e6fd2d3d6b7746ad6a3c3a97acd6); active.

1. Turn the reality-leak phase into a review checklist with one example each of render/state confusion and stale ownership; verify a reader can find both without scrolling the entire guide.
2. Add a glossary for state, derived view, and command with cross-links from each first usage; test duplicate term anchors.

## 2026-12-20

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`4af49ccc0285`](https://github.com/hrabanazviking/coolvikingstuff/tree/4af49ccc0285e6fd2d3d6b7746ad6a3c3a97acd6); active.

1. Add a worked case in the persistence section showing a historical event record surviving a later correction to current state; compare before/after snapshots and identify which timestamps and links are conserved.

## 2026-12-21

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`4af49ccc0285`](https://github.com/hrabanazviking/coolvikingstuff/tree/4af49ccc0285e6fd2d3d6b7746ad6a3c3a97acd6); active.

1. Add a review example in Mutation Must Be Disciplined where a command rejects a stale expected revision before applying side effects; trace one accepted update and one rejected stale update in synthetic fixtures.
2. In When This Skill Applies, show a read-only request that should not initiate world mutations even when the text describes a possible change; check that the sample response and before/after state agree.

## 2026-12-22

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`4af49ccc0285`](https://github.com/hrabanazviking/coolvikingstuff/tree/4af49ccc0285e6fd2d3d6b7746ad6a3c3a97acd6); active.

1. In Description Is Not State, add a neutral fixture where an observational summary lags a committed state change; compare stored state and regenerated presentation independently to demonstrate how narration can be corrected without changing state.
2. In Build for Repeated Use, add an explicit compatibility example for restoring an older save when a new optional state field exists; check the documented fixture preserves its historical record and records migration provenance rather than inventing past events.

## 2026-12-23

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`4af49ccc0285`](https://github.com/hrabanazviking/coolvikingstuff/tree/4af49ccc0285e6fd2d3d6b7746ad6a3c3a97acd6); active.

1. In Delayed Consequences Must Be Supported, add a harmless example where an already-scheduled fictional event becomes inapplicable after a valid earlier state transition; check the expected event log distinguishes cancellation from execution.
2. In Entities Need Stable Identity, add a toy example distinguishing entity renaming from replacement, including the expected unchanged identifier; validate that an alias edit does not create a second entity.

## 2026-12-24

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`4af49ccc0285`](https://github.com/hrabanazviking/coolvikingstuff/tree/4af49ccc0285e6fd2d3d6b7746ad6a3c3a97acd6); active.

1. In Testing Standards for World Modeling, distinguish an invariant checked during each mutation from an invariant checked over a recovered historical sequence; use a toy world ledger in which final state is plausible but an intermediate step violated the rule.

## 2026-12-25

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`4af49ccc0285`](https://github.com/hrabanazviking/coolvikingstuff/tree/4af49ccc0285e6fd2d3d6b7746ad6a3c3a97acd6); active.

1. In WORLD_MODELING_SKILL.md Event and Consequence Discipline, define the distinction between a world event whose consequence was applied and one whose consequence remains scheduled or explicitly cancelled; include a toy event sequence showing all three cases.
2. In WORLD_MODELING_SKILL.md Refactoring Rules, add a versioned compatibility matrix for transitions between two snapshots and their event-log schema versions; exercise a toy snapshot migration that preserves a pending ordinary event.

## 2026-12-26

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`4af49ccc0285`](https://github.com/hrabanazviking/coolvikingstuff/tree/4af49ccc0285e6fd2d3d6b7746ad6a3c3a97acd6); active.

1. In the Piper guide's model quality and installation sections, add a per-model manifest checklist with engine version, companion config identity and voice license; compare two hypothetical model records without assuming engine license determines model rights.
2. In the Piper guide Python and Hermes examples, label speaker selection as model-dependent with an explicit default and checked example path variable; verify an illustrative single-speaker manifest and a multi-speaker fixture can be documented without hardcoded device paths.

## 2026-12-27

**Sága | RuneForgeAI Research Skald**

Default branch `main` at [`4af49ccc0285`](https://github.com/hrabanazviking/coolvikingstuff/tree/4af49ccc0285e6fd2d3d6b7746ad6a3c3a97acd6); active.

1. In mimir-vordr-v2-proposal.md §3.2, add example claim fixtures mapping each declared truth type to evidence requirements, including an explicit unsupported status for a missing source; validate fictional factual, interpretive and speculative claims.
2. In mimir-vordr-v2-proposal.md §3.3, describe a repair diff record linking changed claim IDs to their original evidence and preserving unchanged evidence bindings; review a toy answer with one supported claim and one unsupported claim.

## 2026-12-28

Default branch `main` at [`6b1b47e1bc19`](https://github.com/hrabanazviking/coolvikingstuff/tree/6b1b47e1bc1970d7addcaf9e14cc9614c0cd5cc6); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Non-code technical notes: mimir-vordr-v2-proposal.md and WORLD_MODELING_SKILL.md.

1. In mimir-vordr-v2-proposal.md §6.3 Evidence Bundler, specify whether overlapping extracts from a single source count as one evidence source when assessing corroboration; demonstrate with two copied excerpts and two independent fictional references.
2. In mimir-vordr-v2-proposal.md §8 Trigger Logic, define a distinct reason when the verification budget ends before a claim can be assessed, so a non-trigger differs from a failed verification trigger; evaluate a bounded toy schedule.
3. In WORLD_MODELING_SKILL.md Persistence Discipline, specify an explicit snapshot consistency boundary between event cursor and persisted state, then show an illustrative crash before snapshot commit and an idempotent replay from the previous verified cursor.

Limitations: Static source review only; no tests run or repository changes.

## 2026-12-29

Default branch `main` at [`a1423c2e8cf7`](https://github.com/hrabanazviking/coolvikingstuff/tree/a1423c2e8cf71f399b3d8a9d60031b1552902772); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Non-code design notes: WORLD_MODELING_SKILL.md, mimir-vordr-v2-proposal.md..

1. In WORLD_MODELING_SKILL.md Time Modeling Discipline, distinguish simulation-time advancement from wall-clock scheduling delays using an example paused world; check two equal world snapshots visited at different wall times.
2. In mimir-vordr-v2-proposal.md §10 Source Hierarchy Rules, require each hierarchy choice to name its decision scope and fallback evidence rather than relying on absolute source rank; review a fictional local record and a newer general source.

Limitations: Static source review only; no tests run or repository changes.


## 2026-12-30

Default branch `main` at [`f82af21972e4`](https://github.com/hrabanazviking/coolvikingstuff/tree/f82af21972e46371e2a95854edd41565b77fc246); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Non-code WORLD_MODELING_SKILL.md; cumulative ledger

1. **WORLD_MODELING_SKILL.md Derived State Should Be Derived** — Add a worked example of derived cache invalidation triggered by one changed source field without touching unrelated derived fields
   - Payoff: Makes dependency ownership practically clear
   - Check: Compare fictional state changes and expected derived values.
2. **WORLD_MODELING_SKILL.md Event History Should Matter** — Add example of replay after a historically valid event becomes obsolete under a new rule version
   - Payoff: Makes historical reconstruction distinct from applying new rule semantics retroactively
   - Check: Compare replay under recorded versus current policies.

Coverage note: Static source review only; no executions or writes. Fewer than ten distinct new proposals supported by this sample; not exhaustive.



## 2026-12-31

Default branch `main` at [`c688eaf6609a`](https://github.com/hrabanazviking/coolvikingstuff/tree/c688eaf6609a1e0abbab7d9e82bff3383c2da240); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **WORLD_MODELING_SKILL.md Testing Standards** — Describe test evidence categories for synthetic state versus observed live behavior
   - Payoff: Prevents treating a simulated trajectory as live world proof
   - Check: Check two example reports with differing evidence.
2. **WORLD_MODELING_SKILL.md Persistence Discipline** — Define a world-state compatibility check when loading a snapshot from a different world identity
   - Payoff: Preserves separation of histories
   - Check: Simulate same schema but different world IDs.

Coverage note: 2 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`c0def4566d95`](https://github.com/hrabanazviking/coolvikingstuff/tree/c0def4566d95ed642ad868d70c963b4d61da8986); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **WORLD_MODELING_SKILL.md Entities Need Stable Identity** — Retired identity contract: Describe entity retirement as distinct from ID reuse and later entity restoration
   - Payoff: Avoids old event references moving to replacement entities
   - Check: Toy event history with retirement and same-display-name replacement..
2. **WORLD_MODELING_SKILL.md Time Modeling Discipline** — Simulated time rewind semantics: Document whether rollback creates a new timeline or rewrites derived projection and how event IDs are scoped
   - Payoff: Makes testing rewind distinct from live time progression
   - Check: Toy timeline branching from same checkpoint..

Coverage note: 2 qualifying public proposals; bounded sample, no code changes or tests executed.
