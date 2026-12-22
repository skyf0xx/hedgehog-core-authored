## Step 5 — write `.hedgehog/core.yaml`

Part of the `hedgehog-core-design` skill: `../SKILL.md` holds the other steps and the overall flow; the steps moved out of it are the sibling `step-*.md` files in this directory. `../blueprints/` holds the per-shape layer blueprints.


The loader parses `id`, `pattern`, and a `layers` list of flat maps.
Every layer needs all five fields — `depends_on` is omitted only on the
first layer:

```yaml
id: cli-tool
pattern: vertical-slice
layers:
  - id: command-model
    scope: ["src/commands/{module}/**"]
    verify: "pnpm test {module}-command && pnpm typecheck"
    commit: "feat({module}): command model"
  - id: domain
    depends_on: command-model
    scope: ["src/domain/{module}/**"]
    verify: "pnpm test {module}-domain"
    commit: "feat({module}): domain"
  - id: adapter
    depends_on: domain
    scope: ["src/adapters/{module}/**"]
    verify: "pnpm test {module}-adapter"
    commit: "feat({module}): adapter"
```

`pattern` here is `vertical-slice`, not `cli.md`'s own `hexagonal` —
every scope glob above carries `{module}`, so this example is a
module-axis project (Step 4 above), which always writes
`vertical-slice` regardless of what the blueprint declared. A linear,
no-module-axis CLI would carry `cli.md`'s `hexagonal` forward instead
(or `layered`/`none`, re-derived, if adaptation changed the shape).

Constraints the loader and compiler impose, all of them silent failures
if missed:

- **`commit` is required in practice**, though `validateCore` doesn't
  check it. `hedgehog plan` writes `commit_message` from it for every
  task (`src/db/plan.mjs`); a layer without one compiles to a task with
  an empty commit message, and the Correction Protocol and `hedgehog why`
  both hang off commit shape. Use the conventional-commit form every
  other core uses: `feat({module}): <layer>`, or `feat(<project>):
  <layer>` on a linear chain.
- **Parser limits.** `scope` is an inline list on one line, a layer's
  fields are flat, and `depends_on` names one existing layer in an
  acyclic chain. `hedgehog core check` reports a violation of any of
  these, and the field reference is
  https://github.com/skyf0xx/hedgehog/blob/master/AUTHORING-CORES.md.
- **`once: true` marks a cross-cutting layer** — one task for the whole
  build instead of one per intent (Step 4) — so it carries no `{module}`
  in any field.
- **`verify` must prove the layer's own claim, not just exit clean.** A
  command that runs but asserts nothing (`tsc --noEmit` alone on a layer
  whose job is behavior, a `test -s` on a file nothing checks the content
  of) passes on an empty implementation. Pair typecheck/build commands
  with a test command that exercises the layer's actual output whenever
  the layer produces behavior, not just types.
- **A layer whose output a framework compiles must run that build in its
  `verify`.** A typechecker and a test runner are not the framework's
  build: they are different module resolvers, reading different config,
  applying different rules. Code can typecheck clean and pass every test
  and still be unbuildable — a relative import written with an explicit
  `.js` extension resolves under `NodeNext` and fails under a
  bundler-style `moduleResolution`, and only the framework's own build
  says so. The blast radius is what makes this silent rather than slow:
  these builds are usually all-or-nothing across the app, so one
  unbuildable file blocks the artifact for every other route too, and it
  surfaces layers later as "nothing deploys" rather than "this layer is
  wrong". Put `next build` / `astro build` / `vite build` / `expo export`
  / whatever the chosen framework's build command is into that layer's
  `verify` alongside the typecheck and the tests, and declare what the
  build reads as `verify_radius` (Step 4b) — a whole-app build reads the
  whole app, not just this layer's scope.
- **A `verify` filter token must cross-check against that same layer's
  `scope`.** When `verify` includes a test-runner filter string (`pnpm
  test <token>`, `pnpm test <token1> <token2> ...`), each token is a
  claim that some file matching the layer's own `scope` globs exists and
  will run under that filter. Neither the loader nor the test runner
  checks this — a token with zero matching scope paths is a silent
  no-op (the runner contributes zero tests for a filter that matches
  nothing rather than failing on an empty match set), and a scope-listed
  test file with no filter token covering it never runs at all under
  `verify`, both invisible until `hedgehog verify` rejects a legitimate
  file as out-of-scope or a coverage gap ships unnoticed. For every
  layer, walk each filter token in `verify` and confirm at least one
  path in that layer's `scope` list would match it, and walk `scope`'s
  own test-file paths back to confirm each has a covering token — fix
  both directions (add the missing scope path, or add the missing
  filter token) before Step 6, not after a build discovers the gap live.
- **A layer that declares a wider `verify_radius` must run a `verify`
  that reaches that far.** The radius is a claim that this layer's verify
  run *reads* that whole set, and the scheduler serializes other tasks
  against exactly that claim (`conflict.mjs`); a `verify` that runs only
  its own scope's specs collects the serialization without doing the
  reading. For every layer with a `verify_radius`, answer yes or no:
  **for each path in my radius that lies outside my `scope`, does some
  part of my `verify` command actually execute against it?** If no,
  widen the command (drop the path filter, run the package's whole
  suite; the radius already serializes those tasks, so this costs
  runtime, not concurrency) or narrow the radius to what the command
  reads; prefer widening. `hedgehog core check` warns on the form it can
  see, a wider radius whose `verify` path arguments all sit inside
  `scope`. A filter expressed as a flag (`--testPathPattern={module}`,
  `-t <name>`) is invisible to it, so on those the answer is yours.
- **A per-module layer's `verify` must distinguish the module it runs
  for.** `hedgehog core check` warns when a layer's `scope` carries
  `{module}` and its `verify` has neither a `{module}` token nor a path
  argument inside that scope, and abstains on a layer that declares
  `verify_radius`. Sharpest on a `deploy` layer applying manifests
  against a fixed path: six modules' deploy tasks would assert the
  identical claim six times rather than each module's own deployment.
- **A reachability layer's `verify` asserts the product answers, not
  that a layer deployed.** The tail `once: true` layer Step 4d calls for
  is the one place a `verify` command is about the whole build rather
  than its own scope, so the usual scope/filter cross-checks above have
  nothing to say about it. Its command makes a real request through the
  arbitrator to each intent's primary surface and asserts a response
  only the intended backend could produce. Its `scope` is whatever
  fixture or script the check itself lives in — a layer that writes
  nothing still needs a scope glob it may write, since `hedgehog verify`
  rejects writes outside it.
- **Declare the binaries `verify` needs, in `requires`.** Optional, an
  inline list alongside `scope`/`verify`/`commit`
  (`requires: ["terraform", "kubectl"]`), and only for tools that come
  from outside the workspace — a binary the project's own package
  manager installs is already guaranteed by the lockfile, but
  `terraform`, `docker`, `kubectl`, `psql`, `gh` and friends are not.
  `hedgehog status` reports any declared binary it can't find before a
  build starts, and `hedgehog verify` refuses to run that layer's
  command rather than letting the shell answer `exit 127`. This matters
  because `verify` runs in a *non-interactive* shell: a tool in
  `~/.local/bin` that a person's login profile puts on PATH is often
  absent from the PATH an agent's shell inherits, so the same core
  verifies green by hand and fails opaquely under the agent that
  actually runs the build.

Check the file before showing it back:

```bash
hedgehog core check .hedgehog/core.yaml
```

A `core.yaml` that throws at load time is the one failure mode that
strands a project with no path forward; it exits 1 and names the error.
Lint warnings print and leave the exit code at 0, so read each one.
`hedgehog core show` prints the layers as resolved: a field the parser
dropped shows up as an empty string or `[]`, and a `{module}` you meant
to include is visible in the globs or absent from them. The check does
not run the filter/scope cross-check above or the pairwise scope check
in Step 3, so do those by hand against that output before moving on.
