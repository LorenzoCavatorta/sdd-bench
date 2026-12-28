# Architecture (software and infra) in SDD / OpenSpec

_2026-12-28._ Sources: OpenSpec docs (concepts, lifecycle actions) and issues #1980 and #1430, all read the same day. The background on ADRs, fitness functions, walking skeleton and C4 is well-established practice, from my own knowledge.

## The problem

Working feature by feature means making architecture decisions one at a time, inside each change. Nothing gives you the overall picture or pushes you to make the big decisions deliberately.

## What OpenSpec does with architecture `[solid]`

- **Specs exclude it by design.** Specs cover only externally observable behaviour. "Library or framework choices" and internal structure go in each change's `design.md`.
- **The decisions end up scattered.** `design.md` is archived together with its change and is *not* merged into anything that stays current. After 20 changes, your architecture is spread across 20 archived design files.
- **What specs *can* hold:** the concepts doc lists "External constraints (security, privacy, reliability, compatibility)" as spec content. Quality requirements you can observe from outside (latency, uptime, recovery time) fit as requirements with scenarios.
- **The team knows about the gap.** Issue #1980 (open): performance budgets, ADRs, lasting architecture docs and glossaries "don't fit" the spec format. The maintainer's direction (2026-12-03): "start by asking whether they need to live inside OpenSpec at all." Keep them in `docs/`, and let OpenSpec link intent to implementation.
- **Automatic architecture checks aren't built in.** Issue #1430 (open, marked "future-roadmap") proposes turning architecture rules into executable checks with dependency-cruiser, import-linter or ArchUnit: "Architecture rules stop being instructions the agent *may* follow and become gates the implementation *must* pass."
- **Lifecycle hooks can't enforce anything.** Hooks such as `change.apply.before` or `change.archive.before` can ask the agent to run a script, but "OpenSpec does not enforce action results as policy gates. Use CI for checks that must… block merging."
- **The other tools have an explicit place for architecture** `[tentative, from earlier research]`:
  - Spec Kit: a project-wide `constitution.md` plus a `plan.md` for each feature.
  - Kiro: "steering" files.
  - BMAD: an architect agent that writes an architecture document up front.

  OpenSpec deliberately leaves this out.

## Proposed setup (my take)

Architecture lives in four layers, each with one job:

| Layer | Where | Holds | Changes how |
|---|---|---|---|
| Decisions (the *why*) | `docs/adr/NNNN-title.md` | One Architecture Decision Record per hard-to-reverse choice: context, options, decision, consequences | Never edited. A new ADR replaces the old one |
| Current shape (the *what*) | `docs/architecture.md` | Components, data flow, deployment, at the level of a C4 context and container diagram | Updated whenever an ADR is accepted |
| Quality requirements | `openspec/specs/platform/spec.md` (or similar) | Observable qualities: "SHALL respond within X ms p95", "deploys SHALL NOT cause downtime", "SHALL be restorable within 1 h" | Through normal OpenSpec changes |
| Enforcement | CI | "Fitness functions": automated architecture tests (allowed dependencies, layer boundaries), IaC checks, load tests | Fail the build |

Infra follows the same split. IaC (e.g. Terraform) holds *how* it's built, ADRs record *why* (choice of cloud, database, deploy model), and specs state the required *qualities*.

**How to wire it into OpenSpec (`config.yaml`):**
- `context`: "Before writing design.md, read docs/architecture.md and docs/adr/. A design that contradicts an accepted ADR must propose a new ADR instead."
- `rules.design`: "If this change makes a hard-to-reverse decision, add an ADR."
- `operations.archive`: "If the system's shape changed, update docs/architecture.md."

**When to make the big decisions:**
1. **Before change 1, hold one architecture session.** Use explore mode without proposing anything. It should produce the first ADRs and a v0 of `architecture.md`.
2. **Decide only what's expensive to change later:** language and runtime, data store, hosting and deploy model, auth model, module boundaries. Leave everything else to individual changes, to be decided when it's needed and not before.
3. **The walking skeleton (change 1) is where you prove the architecture.** It runs end to end through every layer you chose, and its `design.md` refers to the ADRs.
4. **Review the architecture every ~5 changes.** Compare the recent `design.md` files with `architecture.md`, and write ADRs for any decision that crept in without one.

**Link to spec-as-source:** behaviour specs alone don't pin down architecture. If you regenerated code from them, the structure could come out different each time. ADRs plus fitness functions are what would hold it steady. This is another reason spec-as-source needs automated checks, not just better generation.
