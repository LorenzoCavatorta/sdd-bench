# OpenSpec on a greenfield project

_2026-12-28._ Sources: the OpenSpec docs (setup, project-config, concepts), GitHub Discussion #617, two dev.to articles, and an HN thread. I checked every quote below myself. A research agent's summary contained invented details (a `scenario-tests.json` file, a "bootstrap change" pattern), and I removed them.

**Short answer:** there's no special greenfield mode. It's the same loop, and `openspec/specs/` starts empty and grows with each change you archive. I found no independent write-up of a real greenfield project, so the plan in §3 is my own proposal, built from the general advice.

## 1. What the sources say `[solid]`

**Official**
- A contributor in #617: "OpenSpec is not brownfield-only. It's brownfield-*first*, which means it doesn't require an upfront baseline."
- **Project context** goes in `openspec/config.yaml`:
  - `context` holds facts and constraints the agent always receives.
  - `rules` holds per-artifact instructions (e.g. `proposal:`, `design:`, `tasks:`).
  - Docs: "Keep rules short. Everything here lands in the agent's context, and verbose rules can make the output worse." Don't include things the agent can find by reading the code.
- **Splitting specs:** by feature area (`auth/`), component (`api/`) or bounded context (`ordering/`), with one `spec.md` per area.
- **Spec vs design:** a spec covers only externally observable behaviour: inputs, outputs, errors, constraints. Library choices and class names go in `design.md`. Their test: "If implementation can change without changing externally visible behavior, it likely does not belong in the spec."
- **Format:**
  - Requirements look like `### Requirement: <name>` followed by "The system SHALL …".
  - Scenarios look like `#### Scenario: <name>` followed by GIVEN/WHEN/THEN lines.
  - Most changes should be "Lite": short requirements, clear scope, a few acceptance checks. "Full spec" is for API changes, migrations, security work, and cross-team changes.

**rosidotidev, dev.to, Part 1** (theory, OpenSpec v2.0, 2026-11-15). Pitfalls:
- "A scenario must use exactly four hashes (`####`): with three it is silently ignored."
- "Before propose, do not clear blindly." Until you run propose, the decisions exist only in the chat.
- "A MODIFIED requirement must contain the whole requirement: what you leave out disappears at archive." **This matters a lot for keeping the living spec accurate.**
- Their sample `config.yaml` puts the stack, the test commands (`npm run check` must pass) and the artifact language in `context`.

**rosidotidev, Part 2** (an existing app this time, 2026-11-21). After 6 changes they had 6 capabilities, 61 requirements and 148 scenarios. What OpenSpec didn't give them:
- **"No backlog."** Deferred work has nowhere to live.
- **"No approval gate."** `openspec status` shows which files exist, not whether they were reviewed.
- **"Some knowledge stays in the log."** What you learn during apply is lost unless you write it down.

**Aleksei Aleinikov, "I ran the same ticket 32 times"** (dev.to, 2026-12-24). Runs were unattended with no review, which isn't how the tool is meant to be used.
- `openspec init` added 23 files and about 15,000 words of instructions.
- Tokens went up 63–70%, and each ticket produced about 2,300 words across 7 files.
- His verdict: "the living spec is the only artifact in this test that stays useful after the ticket is closed." He recommends OpenSpec for ongoing work by more than one person.

**HN thread** (204 points, Sep 2026). There are skeptics on exactly our goal:
- mactavish88: "long-lived specs in the repo are useless, but the OpenSpec change process is super valuable."
- mafro, after using it on two large projects: "I've completely ditched the specification part… the code IS the specification."
- mmargenot: "Whenever I spend less than 20-30 minutes actively discussing the spec with the agent, the quality of implementation rapidly drops."
- QwenGlazer9000: "My org also adopted openspec, massive downgrade in workflow."

## 2. What this means for us

- Your trial tests exactly what the skeptics doubt: **are long-lived specs worth keeping?** Plain OpenSpec relies only on discipline to keep the spec accurate. The test tagging we added gives a mechanical check, which is what the skeptics' setups lacked.
- Two gaps you have to fill yourself: a backlog, and a record of what was reviewed.

## 3. Proposed greenfield plan (my take, not from a source)

0. **Architecture session first:** write the first ADRs and a v0 of `docs/architecture.md`, deciding only the hard-to-reverse choices. See [architecture-in-sdd.md](architecture-in-sdd.md).
1. **Before `openspec init`:** choose the stack yourself and write a short `config.yaml`:
   ```yaml
   context: |
     <stack, one line>. <where code lives>.
     Tests: <test command> must pass before a task is ticked.
     Specs describe observable behaviour only; tech choices go in design.md.
   rules:
     proposal:
       - Start with rules, examples and open questions (example mapping) before requirements.
     tasks:
       - Every scenario gets at least one test tagged `// @openspec <capability>#<scenario>`.
       - Last task: record anything learned during apply in design.md or the spec.
   ```
2. **Change 1 is a "walking skeleton":** the thinnest piece of real, user-visible behaviour that runs end to end. Project scaffolding goes in as tasks inside it, and the stack decisions go in its `design.md`. A scaffold-only change has no behaviour to put in a spec.
3. **Start with 1–2 capabilities.** Split a `spec.md` only when it gets hard to read, and name capabilities by feature area.
4. **Keep each change reviewable in one sitting.** Spend the 20–30 minutes on the spec before applying.
5. **Never fix code outside a change.** If you have to, follow it with a small change that updates the spec. When you modify a requirement, rewrite all of it.
6. **Keep a `BACKLOG.md` (or use issues)** for deferred work, since OpenSpec has none.
7. **Mark what you reviewed:** e.g. a "Reviewed: <date>" line in `proposal.md` before apply.
8. **Keep a trial log for each archived change:**
   - Does the spec still match the code?
   - Did the tag check pass?
   - What did you have to fix?
