# sdd-bench

Notes from learning **spec-driven development (SDD)**, meaning the practice of writing specs that AI coding agents build from and that are kept alongside the code. The repo has the research, the reasoning behind each choice, and the plan for a real trial.

The research was done with an AI assistant (Claude Code). Claims were checked against the original sources where possible, and each one is tagged with how well it's backed up.

## Start here

**[learnings/INDEX.md](learnings/INDEX.md)** has the goal, the decisions made so far, the list of topics, the open questions and a dated log.

## Topics

| Note | What it covers |
|---|---|
| [tools-landscape.md](learnings/tools-landscape.md) | Which SDD tools exist and who actually uses them (Spec Kit, OpenSpec, BMAD, Kiro, Tessl). Pros and cons, and what switching tools mid-project costs |
| [spec-as-source.md](learnings/spec-as-source.md) | Is "edit the spec, regenerate the code" actually happening? Who tried it, the objections, and how the idea has changed |
| [sdd-and-bdd.md](learnings/sdd-and-bdd.md) | Why spec-anchored SDD with executable scenarios is BDD again. What's being built, research, people to follow |
| [architecture-in-sdd.md](learnings/architecture-in-sdd.md) | Where software and infra architecture fit when you work one feature at a time: ADRs, an architecture doc, quality requirements, automated architecture checks |
| [openspec-getting-started.md](learnings/openspec-getting-started.md) | OpenSpec basics: install, the explore → propose → apply → archive loop, gaps in the docs |
| [openspec-greenfield.md](learnings/openspec-greenfield.md) | Using OpenSpec on a new project: pitfalls reported by users, the skeptics, a step-by-step plan |
| [trial-log.md](learnings/trial-log.md) | Observations from the trial project, checked against the plan |

## Main findings so far (Dec 2026)

- **Most-used tools:** Spec Kit, OpenSpec and BMAD (all open source), plus Kiro (AWS, paid). Outside early adopters of AI coding tools, SDD isn't widely used yet.
- **Specs mostly get left behind.** Most tools are *spec-first*: once the feature ships, nobody updates the spec. OpenSpec is the only widely used tool that keeps a living spec (*spec-anchored*).
- **Spec-as-source isn't happening for general software.** The two tools that tried it (Tessl, CodeSpeak) have moved away from it. It works where specs are formal and machine-checked, e.g. proofs in Lean.
- **The missing piece is checking code against the spec**, not generating code from it. That's why BDD-style executable scenarios are coming back.
- **Switching tools:** the spec content is plain markdown and moves easily, but the workflow and tool-specific files don't.

## The trial

A new project built with OpenSpec, run in a separate repo, to test one question: **are long-lived specs worth keeping?** The plan adds three things to plain OpenSpec:
1. Architecture decision records and an architecture doc, kept outside the specs.
2. Every spec scenario tagged to at least one test (`// @openspec <capability>#<scenario>`).
3. Mutation testing later, to check that those tests actually test something.

Results will go into [trial-log.md](learnings/trial-log.md).

## How the notes are written

- **Tags:**
  - `[solid]`: checked against the source, or tried hands-on.
  - `[tentative]`: reported but not checked.
  - `[question]`: still open.
- **Fact and opinion are kept apart.** Personal judgement is labelled "my take".
- **Everything is dated.** SDD tools change fast, so check the dates before relying on anything here.

## Also here

- [learnings/feeds.opml](learnings/feeds.opml) is an RSS feed list (people and tool releases worth following). Import it into any feed reader.
- [handoffs/](handoffs/) holds instructions written for the agent working on the trial project.
