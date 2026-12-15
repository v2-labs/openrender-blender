# openrender-blender

A Blender render-engine add-on (an extension, Blender 4.2 LTS and newer) that exports Blender scenes to RIB and
renders them with openRender (https://github.com/juvenal/openrender), installed separately by the user.
GPL-3.0-or-later. Maintainer: Juvenal A. Silva Jr.

The rules are in `.specify/memory/constitution.md`. This file holds the operating detail and never contradicts
the constitution.

## Status

The repository holds the constitution and the spec-kit setup. No code yet. The specs are the issues titled
`Spec 001` ... `Spec 010` (#1 to #10) on the Blender Roadmap project (v2-labs project #2). Spec 001 (engine skeleton and
F12 through RIB export) comes first.

## Architecture in one paragraph

Ports and adapters (constitution I). `openrender/core/` is pure Python. It holds the scene model, the
translators, the RIB writer, process control and the version check, and it never imports `bpy` (an
architecture test enforces this). `openrender/blender/` holds the `bpy` adapters: the `RenderEngine`, operators,
panels, property groups and readers. They only translate. `openrender/__init__.py`'s `register()` is the
composition root that wires adapters to the core's Protocols. openRender always runs as a child process
(constitution IV).

## Tooling (development only, never shipped)

- Python 3.11: Blender 4.2's interpreter is the language floor.
- ruff (lint and format), pyright (strict for `core/`, basic for `blender/`, `fake-bpy-module` stubs), pytest
  with pytest-cov. Configuration lives in `pyproject.toml`, which spec 001 creates.
- Test tiers: `tests/unit/` (no Blender), `tests/contract/` (one suite per Protocol), `tests/blender/` (inside
  headless Blender: `blender -b --factory-startup --python ...`), `tests/golden/` (reviewed RIB references).
- CPU-heavy jobs go through `~/.claude/bin/cpujob <label> <command>`: any run that launches Blender or
  openRender, the full suite, and packaging. Use at most `-j4`, and `-j2` for long runs; never `-j8`, because
  the machine is a fanless M2. Long jobs run in the background with a log file.

## Spec-kit agent rules

The per-stage agents (`speckit-<stage>-agent`, in the maintainer's `~/.claude/agents/`) are project-neutral.
They read this section before every stage.

- Stages: specify → clarify → plan → tasks → analyze → implement → converge. **No checklist stage** unless the
  maintainer asks for one.
- Work only inside the spec's worktree, `/Volumes/Projects/Development/CLI/openrender-blender-worktrees/0NN-<name>`
  on branch `0NN-<name>`. The coordinator creates both by hand from the current `main`
  (`git worktree add ../openrender-blender-worktrees/0NN-<name> -b 0NN-<name> origin/main`, run in the main
  checkout `/Volumes/Projects/Development/CLI/openrender-blender`). Never edit the main checkout.
- The spec number comes from the issue's title, `Spec 0NN: ...`, **never from the issue number**: issues and
  pull requests share GitHub's counter, so they drift apart after #10. Pass the number explicitly (the
  `create-new-feature.sh --number 0NN --short-name <name>` form), and name the spec directory
  `specs/0NN-<name>`. Never let sequential numbering choose it. Before `specify`, check that every blocker of
  the issue is merged (GitHub's "blocked by", including openRender issues). If one is not, stop and report.
- Before designing, read the constitution, this file, the spec's issue body, and its draft in
  `/Volumes/Projects/Development/CLI/openrender-worktrees/blender-integration-drafts/openrender-blender/`
  (the drafts may hold open questions the issue body does not).
- **Always ask, never guess**, in every communication: with the maintainer, with other sessions and with
  agents. When a fact, a decision or an intent is unknown or ambiguous, ask; never fill the gap with an
  assumption. Every open decision goes to the maintainer as a question with 2–4 options, the recommended one
  first, each with its consequence. This applies above all in specify, clarify, plan, tasks and analyze.
- **Commits:** commit on the spec branch, in the maintainer's name (the checkout's git identity). Commit at
  the end of every stage, and at the end of every `tasks.md` phase in implement and converge. **Never commit to
  `main` or to a release branch.** Never push to them, rebase them or rewrite their history.
- **Messages:** clean and concise, matching the history: a `type: summary` subject (`docs:`, `feat:`, `fix:`,
  `test:`, `refactor:`, `chore:`) and a body of at most 72 columns that says only what the commit changes.
  **No header or footer of any kind** (no `Co-Authored-By`, no `Claude-Session`, no "Generated with"). The one
  allowed footer is `Closes #N`, for an issue that commit closes:
  - stage and phase commits carry no footer;
  - the final commit at the end of converge ends with a `Closes #N` line for the spec's own issue and for every
    other issue the spec resolves;
  - a fix commit that resolves a bug carries that bug's `Closes #N`.
  Nowhere else may a message use a closing keyword. Check every draft:
  `grep -niE "(fix|close|resolve)[a-z]* *#[0-9]" msg.txt`.
- **Pull request:** after converge, make the final commit, push the spec branch and open a pull request against
  `main` in the maintainer's name. The body is short, with a `Closes #N` line for every issue it resolves, the
  spec's own included. Report the CI result and the local macOS run. The maintainer merges; never merge it
  yourself.
- TDD (constitution II): a red run that fails as predicted, then the code. Never widen a tolerance. A golden
  re-capture or an edit of an existing test needs the maintainer's approval, case by case, with the diff shown.
- Tests and the build never call git.
- Never write a task that depends on the merge: no post-merge steps, no merge-commit hashes.
- Run implement's build and test jobs in the foreground when they fit in 10 minutes. Don't spawn helper agents
  just to run CPU jobs.
- A missing openRender capability is filed against openRender (the `pbr-work-milestone` session owns its
  specs). Never work around it in the add-on (constitution VIII).

## Sessions

- `openrender-blender` owns this repository.
- `pbr-work-milestone` owns openRender's specs. The renderer work this add-on needs is openRender 061, 062 and
  067 to 072, issues juvenal/openrender#323, #324 and #349 to #354.
- `orender-dispatch` owns `v2-labs/orender-dispatch`, the farm and dispatch side (spec 009 here talks to it).

Announce an edit of this file or of the constitution to those sessions after the commit.

## Known gotchas

None yet. Number them as they are found, never delete one, and correct one with a dated note.
