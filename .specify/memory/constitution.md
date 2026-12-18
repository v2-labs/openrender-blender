<!--
Sync Impact Report:
Version change: 1.0.0 → 1.0.1 (PATCH: wording)
Modified principles:
  V. Blender Compatibility and Extension Conformance: Blender's temporary directory is an allowed write location
  VI. Minimal Runtime Dependencies: one pure-Python source, optionally built as one package per platform
Added sections: None
Removed sections: None
Templates requiring updates:
  ✅ .specify/templates/plan-template.md (no change needed)
  ✅ .specify/templates/tasks-template.md (no change needed)
  ✅ .specify/templates/spec-template.md (no change needed)
Follow-up TODOs: None
-->

# openrender-blender Constitution

openrender-blender is a Blender render-engine add-on that exports Blender scenes to RIB and renders them with
openRender, an external RenderMan-compliant renderer the user installs separately.

## Core Principles

### I. SOLID Architecture: Ports and Adapters

The code is split into two layers with a one-way dependency.

- **Core** (`openrender/core/`): pure Python. It holds the scene model, the translators, the RIB writer, job
  and process control, and the openRender version check. It **never imports `bpy`, `bmesh`, `mathutils`,
  `gpu` or any other Blender module**. It talks to the outside world only through interfaces (`typing.Protocol`)
  that it defines itself.
- **Adapters** (`openrender/blender/`): the `bpy` side. This covers the `RenderEngine`, operators, panels,
  property groups, handlers, and the readers that turn Blender data into core objects. An adapter only
  translates: it holds no rendering, export or policy logic.

The SOLID rules apply to every class and module:

- **S (single responsibility):** one reason to change per class or module. A translator per kind of Blender
  data, a writer per output format, one owner of the openRender process.
- **O (open/closed):** a new object kind, light kind, node or AOV is added by registering a new class in a
  registry. The dispatching code is not edited.
- **L (Liskov substitution):** every implementation of a Protocol honours its whole contract, so test doubles
  and real adapters are interchangeable. Contract tests run against both.
- **I (interface segregation):** Protocols are small and named for their client (`SceneSource`, `RibSink`,
  `ProcessRunner`, `ProgressSink`). No catch-all interface.
- **D (dependency inversion):** the core depends on its own Protocols. The adapters and the composition root
  (the add-on's `register()`) supply the implementations. Nothing in the core builds its own collaborators
  from global state.

**Enforced by a test:** an architecture test fails when a module under `openrender/core/` imports a Blender
module, or anything outside its allowed dependency list (the standard library and other core modules).

### II. Test-Driven Development (NON-NEGOTIABLE)

- Red, green, refactor. A test is written first, run, and seen to fail for the predicted reason. Only then is
  the code written. Then the code is refactored with the tests green.
- `tasks.md` puts each story's tests before its implementation, and the implement stage records the red run.
- **Three test tiers:**
  - *unit* (`tests/unit/`): pytest, without Blender, over the core, with test doubles for its Protocols;
  - *contract* (`tests/contract/`): one suite per Protocol, run against the doubles and against each real
    implementation;
  - *integration* (`tests/blender/`): pytest inside headless Blender (`blender -b --factory-startup`) over the
    adapters, and end-to-end renders with a real openRender.
- **Coverage:** at least 90% of the core's lines (pytest-cov). Every adapter is reached by an integration test.
- **Golden files:** RIB output is compared byte for byte with reviewed reference files. Re-capturing a
  reference, editing an existing test or loosening a tolerance needs the maintainer's approval, one case at a
  time, with the diff shown. A tolerance is never widened to make a test pass.
- A test that reads nothing must fail: every check proves it read its input.
- Tests and the build never call git.

### III. Clean Code

- **Names say what a thing is or does.** No abbreviations beyond the domain's own (RIB, AOV, DOF).
- **Functions are small and do one thing**, at one level of abstraction, with few arguments. A long parameter
  list becomes a value object.
- **No duplication:** knowledge has one home.
- **Comments say why, not what.** Public modules, classes and functions have docstrings.
- **Errors are explicit.** No bare `except`, no silently swallowed exception, no magic return values. Failures
  are typed exceptions or result values that carry a message the user can act on.
- **Immutable values by default:** frozen dataclasses for the scene model.
- **No dead code, commented-out code or speculative generality (YAGNI).**
- Every Python file carries the SPDX header `GPL-3.0-or-later`.

### IV. Out-of-Process Rendering

- openRender is an external program found through the add-on preferences, `ORENDERHOME` or `PATH`. Nothing
  renders inside Blender's process: no ctypes binding of renderer libraries, and no in-process RIB library.
- Communication goes through files (RIB, images), process arguments, standard streams and, once openRender
  offers them, its documented machine interfaces (JSON, the streaming display, the render session).
- **Blender's UI never blocks on the renderer.** Long work runs in a child process or a worker thread.
  Results reach `bpy` on the main thread only, through Blender's own mechanisms (the `RenderEngine` callbacks,
  `bpy.app.timers`). `bpy` data is never touched from another thread.
- Every render is cancellable. A cancelled or failed render leaves no child process and no stray temporary
  files behind.
- The renderer's errors and warnings reach the user through Blender's report system, never just a console.

### V. Blender Compatibility and Extension Conformance

- **Floor:** Blender 4.2 LTS. **Language:** Python 3.11 (the floor's bundled interpreter); no newer syntax
  or standard-library feature is used.
- Supported platforms: macOS arm64 and Linux x64.
- The add-on is a Blender extension (`blender_manifest.toml`): id `openrender`, name `openRender`, engine
  `bl_idname` `OPENRENDER`, maintainer "Juvenal A. Silva Jr.", licence `SPDX:GPL-3.0-or-later`. The id is
  never changed.
- Every release meets extensions.blender.org's rules: licence, platforms, declared permissions (files,
  network) with their reasons, no bundled binaries, and nothing written outside the user's chosen paths,
  Blender's extension user directory and Blender's temporary directory.
- Only public, documented `bpy` API is used. Something that differs between supported Blender versions is
  isolated behind one adapter function with a test per version.
- `register()`/`unregister()` are symmetric: unregistering leaves Blender as it found it.

### VI. Minimal Runtime Dependencies

At runtime the add-on depends only on the Python standard library and Blender's own modules. No wheels are
bundled and nothing is installed with pip. The extension is one pure-Python source for every platform; it may
be built as one package per platform (`--split-platforms`), each holding the same pure-Python code.
Development-only tools (section "Technology and Quality Constraints") are never shipped.

### VII. RenderMan Conformance and Deterministic Output

- The RIB the add-on writes follows the RenderMan Interface Specification 3.2. An openRender extension (a
  statement, an option or an attribute RISpec does not define) is used only where openRender documents it, and
  the export says so in a comment.
- Export is deterministic: the same scene and settings give the same bytes. That means a stable order of
  objects, materials and parameters, a fixed float format, and no timestamps, absolute temporary paths or
  hash-ordered output in the RIB body. This is what makes golden-file tests possible.
- Unsupported Blender features are reported once per export, by name, as warnings. They are never dropped
  silently.

### VIII. The openRender Version Contract

- The add-on declares the minimum openRender version it needs. That version is the openRender commit CI is
  pinned to.
- A spec that needs newer renderer features raises the minimum and the CI pin in the same pull request, and
  cites the openRender spec or issue that provides them.
- Before it renders, the add-on reads the installed openRender's version. Below the minimum it refuses to
  render, with a message that names both versions. Every capability the add-on relies on is checked, never
  assumed.
- A missing renderer capability is fixed in openRender, through its own spec or issue, never worked around in
  the add-on.

### IX. Observability and User-Facing Errors

- The core logs through the standard `logging` module under the `openrender` logger, never through `print`.
- Every failure the user can cause or fix (renderer not found, version too old, an unwritable path, an
  unsupported feature) produces one clear report that says what happened and what to do.
- A render keeps its RIB, the command line and openRender's log next to each other when the user enables
  "keep files", so a failed render can be reproduced outside Blender.

## Technology and Quality Constraints

- **Layout:** `openrender/` is the extension root (`blender_manifest.toml`, `__init__.py`), with `core/` and
  `blender/` beneath it. Tests live in `tests/unit/`, `tests/contract/` and `tests/blender/`, plus the
  architecture test. Development tooling is configured in `pyproject.toml`.
- **Tools (development only):**
  - ruff is the linter and formatter, and its configuration is the style;
  - pyright type-checks in strict mode for `core/` and basic mode for `blender/`, with `fake-bpy-module` stubs
    for the floor version;
  - pytest, with pytest-cov, runs the tests.
  A change is complete only when ruff, pyright and every test tier pass.
- **CI:** GitHub Actions on Linux x64. It runs lint, type checks and the unit and contract tiers, then the
  integration tier in headless Blender 4.2 LTS, the latest LTS and the latest release, against openRender built
  from the pinned commit (cached). The macOS arm64 tiers run locally before every pull request, and their result
  is reported in it.
- **CPU work:** every local CPU-heavy job (a test run that launches Blender, a render, a package build) goes
  through `~/.claude/bin/cpujob <label> <command>`, at most `-j4`, and `-j2` for long runs. Quick commands
  (git, ruff on one file, a single unit test) need no lock.

## Development Workflow

- **Spec-kit stages:** specify → clarify → plan → tasks → analyze → implement → converge. The checklist stage
  is not run unless the maintainer asks for it.
- **Always ask, never guess**, in every communication (the maintainer, other sessions, agents): an unknown
  or ambiguous fact, decision or intent is asked about, never assumed.
- **Decisions belong to the maintainer.** Every open decision goes to the maintainer as a question, with the
  recommended option first and the consequence of each option, above all in specify, clarify, plan, tasks and
  analyze. An unknown decision is never guessed.
- **One spec, one issue, one branch, one worktree, one pull request.** A spec's worktree is
  `../openrender-blender-worktrees/0NN-<name>` on branch `0NN-<name>`, created from the current `main`. The
  spec number is the one its issue carries. The main checkout is never edited.
- **Dependencies first:** a spec starts only when every spec and openRender issue it is blocked by is merged.
- **Commits:** the agent commits on the spec branch in the maintainer's name. That happens at the end of every
  stage and at the end of every `tasks.md` phase in implement and converge. Nothing is ever committed to `main`
  or to a release branch. Messages follow the repository's style (`type: summary`, a concise body, lines of at
  most 72 columns). They carry no header or footer of any kind, except a `Closes #N` line for an issue that
  commit closes: stage and phase commits carry none, and the final converge commit carries the spec's own
  issue and every other issue the spec resolves.
- **Pull request:** after converge, the final commit is made and a pull request is opened against `main` in
  the maintainer's name. Its body has a `Closes #N` line for every issue it resolves, the spec's own included.
  The maintainer reviews, adjusts and merges. CI must be green, and the macOS result reported.
- No task depends on the merge: no post-merge steps and no merge-commit hashes in any document.

## Governance

- This constitution overrides every other practice in the repository. `CLAUDE.md` holds the operating detail
  and must not contradict it.
- Every plan has a Constitution Check against Principles I–IX. A deviation is recorded in the plan's
  Complexity Tracking with its reason, and needs the maintainer's approval.
- Amendments are made by pull request, with the maintainer's approval and a Sync Impact Report. Versions use
  semantic versioning: MAJOR for a principle that is removed or redefined, MINOR for a new principle or a
  materially expanded one, PATCH for wording.

**Version**: 1.0.1 | **Ratified**: 2026-12-15 | **Last Amended**: 2026-12-17
