---
name: hedgehog-bootstrap-authored-core
description: Use once, at the start of a new Hedgehog project on an authored core (`hedgehog-core-design` wrote `.hedgehog/core.yaml`), to generate a verified workspace for the stack `hedgehog-core-design` chose. Runs as the `bootstrap` agent's only move on this core, and closes Bootstrap.
---

# Hedgehog Bootstrap — authored core

Lands the workspace for a project whose core `hedgehog-core-design`
designed. This skill is the first thing that writes a workspace for the
project; `hedgehog init` scaffolds nothing core-specific. The stack varies
per project (`hedgehog-core-design`'s Step 2 stack table), so the workspace
is generated live from the ecosystem's own tooling and verified before it
is committed.

## Steps

### 1. Confirm this hasn't already run

A `feat(<id>): workspace` commit matching `.hedgehog/core.yaml`'s `id`
(`git log --oneline --grep="^feat("`), or a root config file the stack
would produce (`wxt.config.ts`, `pyproject.toml`), means this already ran:
stop. A workspace that looks wrong is a Correction Protocol case against
the specific file.

### 2. Fill in `CLAUDE.md`'s core section

`init` landed root `CLAUDE.md` with `{{CORE_SECTION}}` unfilled. Write this
package's `CLAUDE.core.md` in its place and leave every other line alone,
including the `{{PROJECT_NAME}}`/`{{PROJECT_SUMMARY}}` values `planner`
filled. An already-filled placeholder makes this a no-op.

### 3. Read the stack choice

Read `.hedgehog/core-design.md`'s Step 2 record (language, package
manager, framework(s), test runner) and `.hedgehog/core.yaml`'s `id` and
`layers`. They are the only inputs: the stack was locked at
`hedgehog-core-design`'s Confirm & Lock.

### 4. Generate the workspace

Scaffold the stack named in `core-design.md` at the repo root with that
ecosystem's official generator (the getting-started page's), which encodes
the conventions, lockfile, and config layout it expects. Where a framework
ships a generator (WXT, Electron, a web framework) that is the entry point;
where the language's toolchain is the generator (`cargo`, `go mod`, `uv`,
`pnpm`), that is. Generator names and flags change between releases, so
confirm the current invocation in the tool's documentation first.

By the end of this step the workspace has, whatever the stack:

- A dependency manifest and lockfile, with the framework(s) and test
  runner from `core-design.md` installed.
- A test runner wired to a command, so a layer's `verify` can call it.
- A build or typecheck command, where the language has one.
- Source directories that the layer `scope` globs in `.hedgehog/core.yaml`
  actually match.

Strip generator output that collides with Hedgehog's root conventions (its
own `AGENTS.md`, `CLAUDE.md`, `README.md`, or workspace manifest), which
shadow the real ones.

For a stack with a host-API surface tests must mock (browser extension
`browser.*`/`chrome.*`, React Native native modules, any platform API the
runtime lacks under the test runner), lay down one shared, composable mock
fixture at bootstrap and wire it into the test runner's setup, so a later
layer adopting a host API extends it in one place instead of hand-rolling
`vi.mock(...)` per test file.

A gap between the workspace and `.hedgehog/core.yaml` (a `verify` command
naming a test runner the generator didn't wire, a `scope` glob for a
directory the stack doesn't produce) is closed by wiring what the locked
design expects. A design the stack can't satisfy is stopped and reported.

### 5. Install and verify

Install dependencies, then walk every layer in `.hedgehog/core.yaml` in
order and check its toolchain:

- **`verify` contains no literal `{module}`** (a linear-chain core, or a
  module-axis core's `once: true` layer — `validateCore` guarantees a
  `once` layer never carries `{module}`): run the command as written
  against the freshly generated workspace. It should pass clean.
- **`verify` contains a literal `{module}`** (a module-axis core's
  per-intent layer): don't run it as written. `hedgehog plan` fills
  `{module}` with an intent id at compile time (`src/db/plan.mjs`), after
  Bootstrap, so the literal string would reach the shell unresolved. Run the
  test runner and typecheck/build commands it names with the module-filter
  arguments and tokens stripped (`pnpm test {module}-command && pnpm
  typecheck` becomes `pnpm test && pnpm typecheck`). Passing with zero
  matching tests confirms the toolchain wiring; the real command first runs
  against content once its first task builds.

These checks confirm the toolchain wiring before any layer builds on it. A
failure names a missing test runner, a script the generator didn't add, a
missing path, or a stray `{module}` left in the stripped command. Fix step
4 or the stripped command and re-run.

### 6. Commit

```
feat(<id>): workspace
```

using `.hedgehog/core.yaml`'s `id`. One commit closes Bootstrap. State that
`hedgehog-authored-loop` owns everything from here.

## Constraints

- Run once per project, as the `bootstrap` agent's only move on an authored
  core.
- The stack, layer sequence, and every `core.yaml` field are locked at
  `hedgehog-core-design`'s Confirm & Lock; a stack or layer that proves
  wrong during generation is a Correction Protocol case through `planner`.
- No domain content in the generated workspace (business logic, a first
  layer's files): that is the first build task.
