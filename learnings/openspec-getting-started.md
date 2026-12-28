# OpenSpec: getting started

_2026-12-28._ Sources: OpenSpec README, openspec.dev/docs/quickstart and openspec.dev/docs/cli, all read the same day. `[solid]` unless tagged.

## Mechanics

1. **Install** (Node.js 22.20+): `npm install -g @fission-ai/openspec@latest`. Homebrew, pnpm, bun and an install script are also available.
2. **Set up the project:** run `openspec init` in the repo. It creates `openspec/specs/`, which holds the living spec, and `openspec/changes/`, which holds work in progress.
3. **The loop for each change** (in Claude Code; `/openspec` is a single entry point that sends each request to the right step):
   1. **Explore:** ask in plain words, e.g. "help me explore how X should work". The agent reads the code but doesn't write any.
   2. **Propose:** `/openspec Propose a change to …` creates `openspec/changes/<name>/` with `proposal.md`, `specs/` (the delta), `design.md` and `tasks.md`.
   3. **Review:** edit the files yourself, or tell the agent what's missing.
   4. **Apply:** in a *fresh* session, say "Apply the <name> change". The agent works through the checkboxes in `tasks.md`, and you can resume the same way in later sessions.
   5. **Archive:** once every box is checked, say "Archive the <name> change". The delta merges into `openspec/specs/`, and the folder moves to `openspec/changes/archive/<date>-<name>/`.
4. **Useful CLI commands:**
   - `openspec view`: a dashboard of specs and changes.
   - `openspec validate`: checks structure only, not whether the spec is still true.
   - `openspec list --specs`
   - `openspec show <spec> --json`
5. **Doc inconsistency:** the README names separate commands (`/openspec-explore`, `/openspec-propose`), with more available via `openspec config profile`. The quickstart uses the single `/openspec` entry point instead. Check which one your install actually has.

## Not covered by the docs

- **Starting on an existing codebase:** there's no guidance on writing the first `openspec/specs/` for one. The docs say specs "grow organically as changes are archived". `[question]` Is it enough to write specs only for the areas each change touches, or should you write a baseline for the core first?
- **Scenario-to-test checking:** not in the CLI yet. `list` has no `--scenarios` flag (that's still in progress in issue #900). Until it ships, a small grep script can do the check.

## Our three additions (decided 2026-12-28, see [sdd-and-bdd.md](sdd-and-bdd.md))

1. **Discovery before propose:** during explore, have the agent list the rules, examples and open questions first (example mapping). Matt Wynne's `bdd-discovery` skill is a model to follow.
2. **Tag tests:** every test carries `// @openspec <capability>#<scenario>`. Make it a project rule so the agent does it during apply. Add a script that fails if any scenario has no tag.
3. **Mutation testing, later:** to check that tagged tests actually test something. Which tool depends on the language: Stryker (JS/TS), mutmut (Python), PIT (Java).

## Trial setup

- Run the trial in a separate worktree or session. This Brain session only keeps notes.
- Keep a short log for each archived change:
  - Does `openspec/specs/` still match what the code does?
  - Did anything change outside the workflow?
  - How long did the review take?
- Bring the log back here.
