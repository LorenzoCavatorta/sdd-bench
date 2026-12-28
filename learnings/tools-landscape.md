# SDD tools: landscape, comparison, switching

_2026-12-28._ Sources: three research agents (docs, repos, blogs), plus my own spot checks.
I checked these directly: Spec Kit and OpenSpec star counts, Thoughtworks Radar placements, BMAD and OpenSpec release dates, how OpenSpec's archive step works (from its docs), and Tessl's current website. Everything else comes from the agents and is tagged.

## 1. What exists and what's actually used

| Tool | By | What it is | Cost | GitHub stars | Latest |
|---|---|---|---|---|---|
| Spec Kit | GitHub | CLI + slash-command templates, works with any agent | free, MIT | 157k | v1.5.1, 2026-12-15 |
| OpenSpec | Fission-AI | CLI + slash commands, works with 30+ agents | free, MIT | 78k | v2.4.2, 2026-12-21 |
| BMAD Method | bmad-code-org | set of role-based agent prompts + workflow | free, MIT | 57k | v7.3.0, 2026-12-23 |
| Kiro | AWS | IDE + CLI with a spec workflow built in | free tier, $20–200/mo | closed source | changelog 2026-12-24 |
| Tessl | Tessl Inc. | now a platform for managing agent "skills" (has pivoted, see §2) | free tier + paid | closed source | active |

Niche tools (under 6k stars each): Agent OS, cc-sdd, Spec Workflow MCP, Traycer, spec-kitty.

Adoption signals:
- `[solid]` Thoughtworks Technology Radar puts the general "spec-driven development" technique in **Assess** (Nov 2025) and Spec Kit in **Assess** (Apr 2026). OpenSpec went from **Assess** (Apr 2026) to **Trial** (Nov 2026) because "several of our teams have reported success". It's the only SDD tool to reach Trial.
- `[tentative]` The Stack Overflow 2026 developer survey doesn't mention SDD or any of these tools.
- `[tentative]` Kiro and Tessl name enterprise customers. These are vendor claims.
- `[tentative]` The tools are getting lighter:
  - Agent OS v3 removed its orchestration, saying "frontier models handle planning better than a framework could".
  - Kiro added "Quick Spec".
  - BMAD added a fast lane for small changes.
  - Tessl dropped spec-as-source (this one is `[solid]`).

**Takeaway:** SDD is popular with early adopters of AI coding tools but isn't mainstream yet. Three open-source tools account for most of the use. Kiro is the main commercial option.

## 2. Spec-first / spec-anchored / spec-as-source

Definitions come from Birgitta Böckeler's article (martinfowler.com, Oct 2025): https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- **Spec-first:** you write the spec, build from it, and then the spec is left behind.
- **Spec-anchored:** the spec is kept and updated whenever the feature changes.
- **Spec-as-source:** humans edit only the spec, and the code is regenerated from it.

Each tool is classified by what it does with the spec *after the change ships*:

| Tool | Category | Why |
|---|---|---|
| Spec Kit | spec-first | The per-feature folder `specs/<branch>/` stays in the repo, but nothing updates it. Only `constitution.md` (project-wide rules) is meant to be maintained. |
| Kiro | spec-first | Same pattern: `.kiro/specs/<feature>/` stays, with no sync back from code. Its "steering" files (standing project rules) persist. |
| OpenSpec | spec-anchored `[solid]` | Each change is written as a delta (ADDED/MODIFIED/REMOVED) against `openspec/specs/`. Archiving the change merges the delta in, so `openspec/specs/` always describes current behaviour. It's the only one of the top tools built to work this way. |
| BMAD | between spec-first and spec-anchored `[tentative]` | The PRD and architecture docs are kept and reused as context for later work. Whether they stay accurate is up to you. |
| Tessl | used to be spec-as-source | In 2025 it was Böckeler's example: one spec per code file, with generated code marked "DO NOT EDIT". Its current site no longer mentions this `[solid]`. |

**Takeaway:** no widely used tool does spec-as-source today. In practice "spec-anchored" means OpenSpec. The other tools leave spec maintenance to you.

## 3. Pros and cons of the top 4

**Spec Kit**
- \+ Works with any agent, uses plain markdown, and is very customizable (presets, extensions).
- \+ The constitution file keeps project rules consistent across features.
- − Produces a lot of markdown per feature for you to review: spec, plan, data model, contracts, research, tasks. Böckeler called it "a sledgehammer to crack a nut" for small changes.
- − Specs go stale once the feature is done.
- − How to adopt it on large existing codebases is still an open question in the project's own discussions.

**OpenSpec**
- \+ Keeps an up-to-date description of the system. Each change is small and can be reviewed as a diff against that description.
- \+ Lightweight, works with any agent, and is designed to be added to an existing codebase.
- − The living spec only stays accurate if you archive every change and update the spec whenever code changes outside the workflow.
- − `[tentative]` One practitioner compared it with plain Claude Code on a small task. OpenSpec was slower and more expensive and produced more complex code. This is a single report.

**Kiro**
- \+ Everything in one product: three files (requirements, design, tasks) with an approval step between each.
- \+ Structured requirement format (EARS: "WHEN x THE SYSTEM SHALL y").
- \+ Quick Spec for small changes.
- − Closed source and paid. You're tied to Kiro's IDE/CLI and its credit-based pricing.
- − Specs aren't kept in sync with the code. Böckeler found it unclear what belongs in requirements and what belongs in design.

**BMAD**
- \+ Covers the whole lifecycle with role-based agents (analyst, product manager, architect, developer, etc.).
- \+ Has a fast lane for small changes and documented support for existing codebases.
- \+ Since v7.2 it traces each requirement through to the code.
- − Has the most process and the steepest learning curve. It's not obvious which agent to use when.
- − `[tentative]` It had the highest token cost in one community benchmark. That benchmark is hosted on OpenSpec's repo, so the source is biased.
- − Little independent coverage.

**All tools (Böckeler):** agents sometimes ignore the spec even when it's in their context, and on small changes the extra process doesn't pay off.

## 4. Switching tools mid-project

Facts:
- Every tool stores specs as plain markdown in the repo, so the content itself is never locked in.
- There's no shared format and no official migration tool between any of them. Folder layout and format differ:
  - Spec Kit: `specs/<branch>/spec.md`
  - Kiro: `.kiro/specs/<feature>/requirements.md`, in EARS format
  - OpenSpec: `openspec/specs/` + `openspec/changes/`, with WHEN/THEN scenarios and delta headers
  - BMAD: `_bmad/` (config) + `_bmad-output/` (documents)
- `[tentative]` The research found no reports of teams switching mid-project.
- What you lose when you leave a tool:
  - its commands and templates
  - workflow state: task checkboxes, approvals, archive history
  - its project-rules files (constitution, steering, standards), which you'd have to rewrite for the new tool

My take:
- Leaving a spec-first tool is cheap, because nobody was keeping the old specs up to date anyway. Leave them in place as history and use the new tool from the next feature on.
- Moving *into* OpenSpec costs more. You first need a baseline in `openspec/specs/` that describes how the system behaves now. Old Spec Kit or Kiro specs can be raw material, but they describe what was planned, which may not be what was built.
- Leaving OpenSpec means giving up the living spec. It turns into stale docs as soon as you stop archiving changes.
- What actually lasts is plain-markdown specs in git. Choose a tool for its workflow, not for how it stores files.
