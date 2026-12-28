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

## Topics

- [tools-landscape.md](tools-landscape.md): which SDD tools exist, who uses them, the spec-first / anchored / as-source categories, pros and cons, switching between tools (2026-12-28)
- [spec-as-source.md](spec-as-source.md): is spec-as-source happening? (No, except with formal specs.) Who tried it, the objections, how it has evolved, signals to watch (2026-12-28)

## Open questions

- `[question]` Does OpenSpec's living spec actually stay accurate after many changes, or does it drift like the others? Only hands-on use will tell.
- `[question]` Can "every OpenSpec scenario has a test" be kept up in practice, and does it catch spec drift? See [spec-as-source.md](spec-as-source.md) §5.
- `[question]` How well does each tool fit an existing (brownfield) codebase in practice?

## Session log

- 2026-12-28: Set up the learning log.
- 2026-12-28: Researched the tool landscape: adoption, categories, pros and cons, switching.
- 2026-12-28: Recorded the goal (long-run system) and the decision to try OpenSpec first. Researched the state of spec-as-source.
