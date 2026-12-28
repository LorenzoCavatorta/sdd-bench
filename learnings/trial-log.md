# OpenSpec trial: observation log

The trial project is the `learning_and_sharing` repo; active work is on the `System-Setup` branch/worktree.
The Brain session watches it **read-only**. It compares what it sees with the plan in [openspec-greenfield.md](openspec-greenfield.md) §3.

## Plan checklist

| # | Plan step | Status |
|---|---|---|
| 0 | Architecture session: first ADRs + `docs/architecture.md` v0 (see [architecture-in-sdd.md](architecture-in-sdd.md)) | not started |
| 1 | `config.yaml` with context and rules (discovery, `@openspec` test tags, record learnings) | not yet: default template, `context`/`rules` still commented out |
| 2 | First change is a walking skeleton | not started |
| 3 | Start with 1–2 capabilities | not started |
| 4 | Changes small enough to review in one sitting | not started |
| 5 | No code fixes outside a change | not started |
| 6 | `BACKLOG.md` | not yet |
| 7 | "Reviewed: <date>" in each proposal | not started |
| 8 | Trial log for each archived change | this file |

## Observations

### 2026-12-28: initial snapshot
- The repo has one commit (`22e5ecd`, README only). The `System-Setup` worktree has run `openspec init`:
  - `openspec/config.yaml` with `schema: spec-driven`
  - empty `specs/` and `changes/archive/`
  - nothing committed yet
- **Skills were installed globally** (`~/.agents/skills`, the default scope), not inside the project.
  - The OpenSpec skills now appear in *every* Claude session, including this one.
  - The project doesn't record which skill version it was built with. `--scope project` would put them in `.agents/skills/` inside the repo, where they're versioned with it.
  - `[question]` Is it worth reproducibility over time?
- `config.yaml` also has an **`operations`** key (guidance for apply/archive). It's a better home than `rules` for two of our additions:
  - `operations.apply`: "record anything learned during apply in design.md or the spec"
  - `operations.archive`: "before archiving, confirm every scenario has a test tagged `@openspec`"
