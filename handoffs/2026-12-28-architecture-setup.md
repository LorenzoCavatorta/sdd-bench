# Handoff: set up the architecture layer (software + infra)

**For:** the agent working in the `learning_and_sharing` project (worktree `System-Setup`).
**From:** the user's planning session, 2026-12-28.
**Scope:** architecture only. Don't start feature work, the walking skeleton, or any other OpenSpec change.

## Context

- This is a **new (greenfield) project** that will be maintained over the long run with spec-driven development using **OpenSpec**.
- `openspec init` has been run. `openspec/config.yaml` is still the default template, and nothing is committed yet.
- **Why this task exists.** OpenSpec specs describe only externally observable behaviour. Tech decisions go in each change's `design.md`, and that file is archived together with its change instead of being merged into anything that stays current. Without a separate home, architecture decisions get scattered across many archived design files.
- The OpenSpec maintainers recommend keeping this knowledge in the project's own docs, outside OpenSpec (GitHub issue Fission-AI/OpenSpec#1980).

## Goal

Set up four layers, each with a single job:

| Layer | Location | Holds |
|---|---|---|
| Decisions (the *why*) | `docs/adr/NNNN-title.md` | One record per hard-to-reverse decision. Never edited after acceptance; a new ADR supersedes the old one |
| Current shape (the *what*) | `docs/architecture.md` | Components, data flow, deployment, deferred decisions. Kept current |
| Quality requirements | later: `openspec/specs/platform/` | Observable qualities (latency, uptime, recovery, security). Only *listed* in this task |
| Enforcement | CI, later | Automated architecture checks ("fitness functions"). Only *chosen* in this task |

Infra follows the same split: infrastructure code is the *how*, ADRs are the *why*, and specs hold the required *qualities*.

## Steps

### 1. Architecture discovery session with the user

- Work in conversation (OpenSpec explore mode is fine). Don't propose an OpenSpec change.
- First understand:
  - what the system does and for whom
  - expected scale
  - constraints: budget, hosting preferences, compliance, team size, skills
- **Decide only the hard-to-reverse choices:**
  - language and runtime
  - data store(s)
  - hosting and deploy model (including infrastructure-as-code tool)
  - auth model
  - top-level module boundaries
- For each choice, present 2–3 options with their trade-offs. **The user decides. Don't choose for them.**
- Everything else gets deferred explicitly: list it, don't decide it.

### 2. Write the ADRs in `docs/adr/`

- `0001-record-architecture-decisions.md` explains that the project uses ADRs, what they're for, and that accepted ADRs are never edited, only superseded.
- Then write one ADR for each decision from step 1, numbered in order.
- Keep each one to a page or less. Template:

  ```markdown
  # NNNN. <Decision title>

  - Status: Accepted | Superseded by NNNN
  - Date: YYYY-MM-DD

  ## Context
  <The forces at play: requirements, constraints, what makes this decision necessary now.>

  ## Options considered
  1. <Option> — <main pro / main con>
  2. ...

  ## Decision
  <What we chose, in one or two sentences.>

  ## Consequences
  <What becomes easier, what becomes harder, what we now have to do (including how it will be enforced, if applicable).>
  ```

### 3. Write `docs/architecture.md` (v0, about 2 pages max)

Sections:
1. **Purpose:** what the system does, in 3–5 lines.
2. **System context:** the users and external systems around it, as a Mermaid diagram (C4 level 1).
3. **Containers:** the deployable parts and data stores, and how they talk to each other, as a Mermaid diagram (C4 level 2).
4. **Deployment and infra:** where it runs, how it's deployed, and the IaC tool.
5. **Module boundaries:** which parts may depend on which.
6. **Quality requirements (candidates):** observable qualities the user agreed on, e.g. "responds within X ms p95", "deploys cause no downtime", "restorable within 1 h". Mark them *to become the `platform` spec in the first OpenSpec change*. Don't write them into `openspec/specs/` by hand: specs only enter through changes.
7. **Fitness functions (planned):** which automated check enforces each important rule, and with which tool. Examples: module boundaries with dependency-cruiser or eslint-plugin-boundaries (TS), import-linter (Python), ArchUnit (Java), arch-go (Go), plus infra checks and load tests. They'll be implemented as tasks in the first change, together with CI.
8. **Deferred decisions:** what has deliberately not been decided yet.
9. **ADR index:** links to every ADR.

### 4. Connect it to OpenSpec in `openspec/config.yaml`

Use the OpenSpec skill for this if you have it. Add only these architecture-related entries, keeping the existing `schema:` line. Other config additions will come separately.

```yaml
context: |
  Architecture lives outside OpenSpec: docs/architecture.md (current shape) and docs/adr/ (decisions).
  Before writing design.md, read both. A design that contradicts an accepted ADR must propose a new ADR that supersedes it instead.

rules:
  design:
    - If this change makes a hard-to-reverse decision (data store, hosting, auth, module boundaries, major dependency), add an ADR in docs/adr/ and reference it.
    - Reference the ADRs this design relies on.

operations:
  archive:
    guidance:
      - If this change altered the system's shape (components, data flow, deployment, boundaries), update docs/architecture.md before archiving.
      - Count the archived changes; on every 5th archive, remind the user to run an architecture review (compare recent design.md files with docs/architecture.md and add ADRs for undocumented decisions).
```

Run `openspec validate` afterwards if it checks config.

Lifecycle actions in OpenSpec can't block anything ("OpenSpec does not enforce action results as policy gates. Use CI"). That's why enforcement belongs in CI, which gets set up in the first change.

## Constraints

- The user makes the decisions. You facilitate and write them down.
- Keep the docs short: an agent reads them before every design, and verbose context makes output worse.
- Don't create anything under `openspec/specs/` or `openspec/changes/` in this task.
- Commit only when the user asks.

## Done when

- [ ] Discovery done; hard-to-reverse decisions made by the user, the rest listed as deferred
- [ ] `docs/adr/0001-record-architecture-decisions.md` plus one ADR per decision
- [ ] `docs/architecture.md` v0 with all 9 sections, including diagrams, candidate quality requirements and planned fitness functions
- [ ] `openspec/config.yaml` updated with the entries above
- [ ] Short summary for the user: decisions made, decisions deferred, what the first OpenSpec change (the walking skeleton) must include (platform spec, fitness functions, CI)
