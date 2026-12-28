# SDD and BDD (Behaviour-Driven Development)

_2026-12-28._ The BDD background and lessons sections come from my own knowledge `[tentative]`. The "State of the art" section was checked online the same day: GitHub issues and repos, arXiv abstracts, and the blogs themselves.

## The connection

The idea in [spec-as-source.md](spec-as-source.md) §5 ("every spec scenario has a test that names it") is essentially BDD:
- **BDD** (Dan North, ~2006): describe behaviour as Given/When/Then scenarios and make them run as tests. Tools: Cucumber, SpecFlow, Behave.
- **Specification by Example** (Gojko Adzic, 2011): when the examples are executable, the spec becomes "living documentation", because it can't go stale without a test failing.
- **OpenSpec scenarios** (WHEN/THEN) and **Kiro's EARS requirements** (WHEN ... THE SYSTEM SHALL) are close to Gherkin's format. SDD tools, however, stop at writing the scenarios. They don't make them run.

**Takeaway:** spec-anchored SDD with executable scenarios is BDD again, with an AI agent writing the implementation and the test glue.

## Why BDD often went wrong (lessons to carry over)

- **It became a testing tool instead of a shared language.** Developers wrote the scenarios alone, and business people never read them. Cucumber's creator, Aslak Hellesøy, called Cucumber "the world's most misunderstood collaboration tool".
- **Glue code was expensive to maintain.** Every Given/When/Then line needs a "step definition" in code. These grew large, got duplicated, and broke easily.
- **Scenarios described the UI, not the behaviour.** Click-by-click scenarios broke on every UI change and hid what actually mattered.
- **Suites got slow.** End-to-end scenarios slowed CI down, so people ran them less, and the spec drifted.

## What AI changes

- **Glue code gets cheaper.** An agent can write and update step definitions. Research says it isn't solved yet, though: BrinAI, below, gets 45% of scenarios running.
- **The scenarios are also the agent's instructions.** BDD never had this second use.
- **The collaboration problem stays.** If only the developer and the agent read the spec, you're back to "a testing tool with extra steps".
- **Bad scenarios get worse.** An agent will generate as many UI-level, brittle scenarios as you allow, so keeping scenarios about behaviour matters more than before.

## State of the art (checked online)

**Short answer:** this is an emerging direction, and a small one. None of the main SDD tools runs scenarios as tests out of the box. The pieces exist as community extensions, one well-known practitioner's workflow, and a few research papers. OpenSpec is currently building a light version of exactly the idea we discussed.

### In the SDD tools `[solid]`

**OpenSpec** (from its GitHub issues):
- **Full Gherkin/Cucumber integration has been declined for now.**
  - Issue #508 (opened Jan 2026) was closed as "not planned" in Aug 2026 and moved to Discussions #1551.
  - The reason given by a contributor: "Full Gherkin syntax was very verbose, especially when adding it to markdown files. Specs would become too large and very hard to skim and read."
- **Executable specs via step definitions** (a proposed `openspec test` command) were also moved to discussion: #987 → Discussions #1581.
  - Users disagreed: "if specs aren't executable they lose so much value."
- **A lighter version is in progress.** Issue #900 is open, and #2446 (Dec 2026) was folded into it.
  - Tests point to scenarios with a comment such as `// @openspec <capability>#<scenario>`. The design is merged (PR #2029).
  - `list --scenarios --json` and a coverage report are being implemented.
  - Maintainer, on what the existing `validate` command can't do: "validate checks that a spec is well formed, not that it is still true."
  - On 2026-12-23 a maintainer suggested turning this into a bigger "spec ↔ code ↔ tests" traceability project.
- **Community attempts:**
  - `bddfirst` (github.com/cuikexi/bddfirst) compiles Gherkin into tests next to OpenSpec. It has 1 star and no activity since Aug 2026.
  - A custom schema that generated `.feature` files broke the OpenSpec CLI (reported in #508).
- `givn` (github.com/buster/givn, "strict, Gherkin-based TDD for AI coding agents"): 3 stars, active 2026-12-28. Its author on HN: "openspec specs are almost BDD scenarios, they are not executed to prove a connection between specs and code." The quote comes from the agent and I didn't check it; the repo itself I did check.

**Spec Kit** (community extensions):
- `spec-kit-bdd` (Rubén Soler, github.com/RSginer/spec-kit-bdd):
  - turns a spec into `.feature` files
  - scaffolds step definitions in Python, JS, Ruby, Java and C#
  - produces a requirement ↔ scenario coverage matrix

  Its first submission to the catalog was rejected because of a bug. Whether it's listed now is unclear.
- "Agent BDD" (Bernard Paques, uses pytest-agent-bdd) was added to the catalog in Dec 2026. It has a different purpose: Gherkin tests that check what an AI agent does (which tools it calls). It's for testing agents, not for building software.

**Others:**
- Kiro: property-based tests generated from requirements (vendor claim), no Gherkin.
- Cucumber/SmartBear and Reqnroll: no AI-agent features found `[tentative]`.

### Practitioner: Matt Wynne (co-creator of Cucumber) `[solid]`

- His post "What a time to be alive" (2026-12-23) describes his workflow.
- He uses three Claude Code skills from github.com/mattwynne/skills (15 stars, active):
  - `bdd-discovery`: the agent runs an example-mapping session with you before any Gherkin is written.
  - `bdd-formulation`: writes or reviews the Gherkin scenarios.
  - `bdd-automation`: turns the agreed scenarios into running tests, one at a time.
- He has the LLM check that the domain terms he defined match the wording in the scenarios.
- He runs the same scenarios against the domain layer, the API and the UI.
- Quote: "BDD's executable specifications are a great tool for keeping your agents on rails."
- The discovery step targets BDD's old failure: the agent acts as the facilitator of the conversation, not just as a test writer.

### Research

`[solid]` from the arXiv abstracts:
- **BrinAI** (arXiv 2611.38338, Nov 2026): agents generate the step definitions.
  - 45% of 171 scenarios ran correctly, against 12.9% for the best baseline, at 18× the cost.
  - The glue layer is still the hard part.
- **BDD workflow for formally verified hardware** (arXiv 2609.15318, Sep 2026): Gherkin-style controlled language used as the LLM's input.
  - Produced 2.48× better functional correctness than other LLM methods.
  - Structured scenarios are a better LLM input than prose.
- **Requirements as Oracle / SATER** (arXiv 2612.22161, Dec 2026): agents generate acceptance tests from requirements. It comes with a new benchmark (RAW).

`[tentative]`, reported by the agent and not checked:
- An Oct 2026 benchmark found 82.8% of LLM-written tests passed, but only 33.8% actually checked the behaviour (measured with mutation testing).
- An Apr 2025 industrial case study of LLM-generated Gherkin: users found 95% of the scenarios helpful.

### People to follow

| Who | Where | Why |
|---|---|---|
| Matt Wynne | mattwynne.net | Most active on exactly this; publishes working skills `[solid]` |
| Liz Keogh | lizkeogh.com | Rare posts. "A Third Conversational Pattern in BDD" (Jan 2026) adds a question for AI systems: at which point should a human confirm a decision? `[solid]` |
| Kent Beck | newsletter.kentbeck.com (the "Tidy First?" Substack) | TDD view of coding with AI ("augmented coding", "genie"). Recent posts are broader than BDD `[solid]` |
| Birgitta Böckeler | martinfowler.com, "Exploring Gen AI" series | Best critical voice on SDD tools `[solid]` |
| Gojko Adzic | gojko.net | Author of *Specification by Example*. Recent writing is about AI and product roles, not BDD + AI `[tentative]` |
| GitHub threads | OpenSpec #900, Discussions #1551 and #1581 | Where OpenSpec's direction on this is being decided |

Kent Beck's is the only actual Substack. The others are personal blogs.

### My take

- This is a real direction but still early. It isn't built into any tool by default.
- OpenSpec chose lightweight traceability (`@openspec` tags in tests) over full Gherkin, for readability. That matches my recommendation below, and it's being built now.
- Matt Wynne's discovery step is worth copying. It addresses BDD's oldest failure: scenarios that only developers read.
- Research warns that "a test exists" doesn't mean "the test checks the behaviour". Tagging coverage alone won't catch weak tests. Mutation testing is the stronger check.

## Two ways to apply this in the OpenSpec trial

| | Lightweight traceability | Full BDD |
|---|---|---|
| How | Ordinary tests carry `// @openspec <capability>#<scenario>`; a check makes sure every scenario has one | Scenarios written as `.feature` files and run by Cucumber (or similar) |
| Spec format | OpenSpec as-is | Needs mapping OpenSpec scenarios to Gherkin, or keeping both in sync (OpenSpec declined to support this) |
| Drift protection | Partial: a test exists but may not match the scenario's wording | Strong: the scenario text *is* the test |
| Cost | Low; matches OpenSpec's planned coverage report (#900) | Step-definition layer to maintain (cheaper with an agent, not free) |

**My take:**
- Start with lightweight traceability, using OpenSpec's `@openspec` comment format from day one so its coverage report works on your tests once it ships.
- Borrow Matt Wynne's discovery step for writing scenarios.
- Add mutation testing later if the tests turn out to be weak.
