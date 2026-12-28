# Spec-as-source: is it happening?

_2026-12-28._ Sources: a research agent, plus my own checks of the Tessl blog, the CodeSpeak site, and Spec Kit's `spec-driven.md`.

**Short answer:** no, not for general software. Tessl and CodeSpeak, the two tools built around the idea, have both moved away from it. Spec Kit describes it as a goal but doesn't implement it. It only works where specs are written in a formal language that a machine can check (e.g. AWS's work with Lean). That's a narrow use.

## 1. Who tried it and what happened

- **Tessl** `[solid]`
  - In 2025 it ran a private beta with one spec per code file and generated code marked "GENERATED FROM SPEC - DO NOT EDIT". This was Böckeler's example of spec-as-source.
  - It now sells a platform for managing agent instruction files ("skills"). The site no longer mentions the old framework, and no retirement announcement was found.
  - Their post "We solved the wrong half of software factories" (2026-12-18) doesn't mention the old framework either. Its argument: AI has made code generation cheap, and the problem nobody has solved is managing the knowledge that guides agents (versioning it, testing it, measuring whether it works). Quote: "evals are to skills what unit tests are to code." My reading: this is their indirect explanation for the pivot.
- **CodeSpeak** (Andrey Breslav, creator of Kotlin)
  - `[tentative, from my memory, not re-checked]` In 2025 it was pitched as writing software in plain-English specs that get compiled into code.
  - `[solid]` Today it's pre-launch with a waitlist. It records what you intended in your agent chats, turns that into requirements linked to the code, and lets you review and then confirm each requirement was built. That makes it spec-anchored, not spec-as-source.
- **GitHub Spec Kit** `[solid]`
  - Its design doc `spec-driven.md` states spec-as-source outright: "Specifications don't serve code—code serves specifications." "Pivots become systematic regenerations rather than manual rewrites." "Maintaining software means evolving specifications."
  - The tool itself doesn't do this. Code is generated once per feature and then edited freely, and there's no "regenerate" step.
- **Sean Grove (OpenAI), "The New Code" talk, mid-2025** `[tentative, from my memory]`
  - Argued that the spec is the valuable artifact and code is a lossy translation of it.
  - The talk was influential, but no product built on it was found.

## 2. Where it does work: formal, machine-checked specs

- `[tentative, agent-reported]` At AWS, LLMs write formal specs and proofs in Lean 4 for parts of the Aurora database protocol, and the Lean proof checker verifies every step.
- Verus (for Rust) and Dafny take the same approach: LLMs help write the formal annotations, and a checker proves the code matches them.
- **Why it works there:** a formal spec has an exact meaning, so a machine can check whether the code satisfies it. You can regenerate the code any number of times and the checker rejects the wrong versions. A plain-English spec can't be checked like that.
- **Middle ground:** generate tests from the spec. Kiro says it creates property-based tests from its requirements (vendor claim). This makes plain-English specs partly checkable.

## 3. Main objections

- **Non-determinism:** the same spec produces different code each time it's generated. Böckeler saw this with Tessl even at the level of a single file.
- **It's been tried before:** generating code from models (UML / MDD) in the 2000s failed. Böckeler warns that spec-as-source risks getting both problems at once, in her words "inflexibility *and* non-determinism".
- **Nothing to check against:** a plain-English spec has no precise meaning, so there's no reliable way to confirm that regenerated code still does what the spec says.
- **No production evidence:** no public case study of a team running a system this way was found.

## 4. How it has evolved (2025 → late 2026)

- **2025:** the idea had momentum: Grove's talk, the Tessl beta, CodeSpeak, Spec Kit's design doc.
- **2026:** both dedicated tools moved to spec-anchored or neighbouring problems. New tools (OpenSpec, CodeSpeak today) choose spec-anchored.
- **Where the effort went:** making specs and instructions *stay accurate and be checked*. Examples: Tessl's evals for skills, OpenSpec's living spec, and CodeSpeak's "confirm the requirement was built".

**My take:**
- Spec-as-source for general software is blocked on one thing: an automatic way to check that code matches the spec. Generating code from a spec is already easy.
- If it arrives, it will probably come from spec-anchored setups with strong automated checks: tests derived from every requirement, and formal methods for critical parts. Once those checks reliably catch regressions, regenerating code from the spec becomes safe.
- So the tools to watch are the ones that **verify code against the spec**, not the ones that generate code from it.

## 5. What this means for the OpenSpec trial (idea to test)

(This is essentially BDD / Specification by Example. See [sdd-and-bdd.md](sdd-and-bdd.md) for the lessons from BDD.)

- OpenSpec requirements come with WHEN/THEN scenarios, and each scenario maps naturally to a test.
- Rule to try: **every scenario in `openspec/specs/` has at least one automated test that names it.**
- If the rule holds, the living spec stops being just documentation and becomes something you can check. That's one step closer to spec-as-source without depending on any tool.
- Things to learn from the trial:
  - How hard the rule is to keep.
  - Whether it catches the spec drifting from the code.

## Signals to watch

- Tessl blog: any return to spec-to-code generation.
- CodeSpeak launch: what it actually ships.
- Spec Kit releases: any "regenerate from spec" or "check code against spec" command.
- Kiro: property-based tests generated from requirements.
- Thoughtworks Radar Vol. 36 (expected around Apr 2027).
- AWS automated reasoning work (Lean, Verus).
- Böckeler / martinfowler.com follow-ups.
