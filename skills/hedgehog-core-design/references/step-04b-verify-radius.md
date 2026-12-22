## Step 4b — declare each layer's verify radius

Part of the `hedgehog-core-design` skill: `../SKILL.md` holds the other steps and the overall flow; the steps moved out of it are the sibling `step-*.md` files in this directory. `../blueprints/` holds the per-shape layer blueprints.


For each layer, ask: does this layer's `verify` command only read files
inside its own `scope`, or does it also read, or typecheck, a wider
package or project? A test runner scoped by filename or filter token
usually stays inside `scope`. A typecheck or build step often doesn't —
`tsc` has no per-module isolation, so a command like `pnpm nx test db --
src/schema/{module}/` typechecks the whole `packages/db` project on
every run, regardless of which module's tests it filters to.

Where the verify command reads wider than `scope`, declare that wider set
as `verify_radius` explicitly. Where it truly only touches its own scope,
leave `verify_radius` undeclared — it defaults to `scope` when unset
(`conflict.mjs`'s `verifyRadius()`), which is the optimistic default:
absent a declaration, the scheduler assumes a layer's verify command
reads nothing outside what it writes.

Get this wrong in either direction and the failure isn't symmetric. An
over-wide radius is a performance bug: it needlessly serializes two tasks
that could safely run together, since the scheduler treats any overlap in
declared radius as a conflict — nothing breaks, work just runs slower
than it has to. A too-narrow radius is a correctness bug: it tells the
scheduler two tasks are safe to co-run when the verify command actually
reads files outside its declared scope, which can produce a false pass or
a flaky verify when a neighboring in-flight task's files get picked up
mid-run.

Worked example: a Drizzle schema layer scoped to
`packages/db/src/schema/{module}/**` with `verify: "pnpm nx test db --
src/schema/{module}/"` looks module-scoped by its test filter, but
the command typechecks all of `packages/db`, not just that module's
files. Its true verify radius is the whole package —
`verify_radius: ["packages/db/**"]` — not just its own scope glob, so two
modules' schema tasks correctly serialize against each other on that
radius even though their scopes don't overlap.

A declared radius must contain the layer's own `scope` — `validateCore`
rejects one that provably doesn't (a concrete path in `scope` that no
radius glob matches), and `hedgehog status` warns where containment can't
be decided either way, because `conflict.mjs` compares scope against
scope and radius against radius and never one against the other, so a
radius missing part of its scope hides the case where one task writes a
file another task's verify reads. Having declared a radius here, Step 5's
last constraint is where you check that the `verify` command actually
reaches it.
