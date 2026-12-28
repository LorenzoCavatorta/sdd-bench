# SDD Learnings — Index

Learning log for Spec-Driven Development (SDD), kept by the "Brain" session.
This file is the entry point after a context reset: read it first, then open the topic files you need.

## Conventions

- One file per topic (`learnings/<topic>.md`), short and skimmable.
- Each entry separates **what we learned** (facts, with sources when external) from **my take / open doubts**.
- Status tags: `[solid]` verified or tried hands-on · `[tentative]` read about, not yet tested · `[question]` still open.
- Date entries (YYYY-MM-DD) so it's clear how current the information is. SDD tooling changes fast.

## Goal and decisions

- **Goal:** use SDD to maintain a system over the long run. What counts is whether the specs stay accurate and useful as the system changes. Speed or cost on a single change doesn't matter.
- **Main interest:** whether spec-as-source is actually happening, and how it's evolving.
- **Decision (2026-12-28): try OpenSpec first.** It's the only widely used tool that keeps a living spec (spec-anchored), which is the closest available match to the goal. See [tools-landscape.md](tools-landscape.md) §2.
- **Decision (2026-12-28): trial setup.**
  1. From day one, tag each test with `// @openspec <capability>#<scenario>`, so OpenSpec's planned coverage report (#900) will work on them.
  2. Use Matt Wynne-style discovery (work through examples first) before writing scenarios.
  3. Add mutation testing later, to check whether the tests actually test the behaviour.

  See [sdd-and-bdd.md](sdd-and-bdd.md).

## Topics

- [tools-landscape.md](tools-landscape.md): which SDD tools exist, who uses them, the spec-first / anchored / as-source categories, pros and cons, switching between tools (2026-12-28)
- [sdd-and-bdd.md](sdd-and-bdd.md): spec-anchored SDD with executable scenarios is essentially BDD. Why BDD often failed, what AI changes, the state of the art (OpenSpec's `@openspec` test tags, Spec Kit extensions, Matt Wynne's skills, research), people to follow (2026-12-28)
- [openspec-getting-started.md](openspec-getting-started.md): install, the explore → propose → review → apply → archive loop, gaps in the docs, how our three additions fit in, trial setup (2026-12-28)
- [openspec-greenfield.md](openspec-greenfield.md): OpenSpec on a new project. Official guidance, practitioner pitfalls (`####` headings, MODIFIED must be whole, no backlog), skeptics of long-lived specs, a proposed 8-step plan (2026-12-28)
- [architecture-in-sdd.md](architecture-in-sdd.md): OpenSpec leaves architecture out of specs (scattered across `design.md` files). Proposed 4-layer setup: ADRs, `architecture.md`, quality requirements as specs, fitness functions in CI. When to make the big decisions (2026-12-28)
- [trial-log.md](trial-log.md): read-only observations of the OpenSpec trial project, with a plan checklist (started 2026-12-28)
- [spec-as-source.md](spec-as-source.md): is spec-as-source happening? (No, except with formal specs.) Who tried it, the objections, how it has evolved, signals to watch (2026-12-28)

## Handoffs to the trial project

- [handoffs/2026-12-28-architecture-setup.md](../handoffs/2026-12-28-architecture-setup.md): set up ADRs, `docs/architecture.md`, and the architecture-related `config.yaml` entries (plan step 0)

## Following

- [feeds.opml](feeds.opml): import into any RSS reader. Contains people (Wynne, Keogh, Beck, martinfowler.com, Adzic), tool releases (OpenSpec, Spec Kit, BMAD, Kiro), and a watch list (Wynne's skills repo, Tessl blog, Kiro blog). All feed URLs checked on 2026-12-28.
- No feed, follow by hand:
  - OpenSpec issue #900 and Discussions #1551 / #1581: use "Subscribe" on GitHub.
  - Thoughtworks Radar: next volume expected around Apr 2027.
  - CodeSpeak: waitlist only, no blog feed.
  - LinkedIn: turn on the bell on each person's profile.

## Open questions

- `[question]` **The central question of the trial:** are long-lived specs worth keeping? Some experienced HN users say no ("the code IS the specification"). See [openspec-greenfield.md](openspec-greenfield.md) §1.

- `[question]` Does OpenSpec's living spec actually stay accurate after many changes, or does it drift like the others? Only hands-on use will tell.
- `[question]` Can "every OpenSpec scenario has a test" be kept up in practice, and does it catch spec drift? OpenSpec is building support for this (issue #900). See [sdd-and-bdd.md](sdd-and-bdd.md).
- `[question]` Do scenario-tagged tests actually check the behaviour, or just exist? Consider mutation testing.
- `[question]` How well does each tool fit an existing (brownfield) codebase in practice?

## Session log

- 2026-12-28: Set up the learning log.
- 2026-12-28: Researched the tool landscape: adoption, categories, pros and cons, switching.
- 2026-12-28: Recorded the goal (long-run system) and the decision to try OpenSpec first. Researched the state of spec-as-source.
- 2026-12-28: Linked SDD with BDD and researched the state of the art online.
