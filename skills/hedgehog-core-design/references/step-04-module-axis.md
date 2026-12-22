## Step 4 — decide the module axis

Part of the `hedgehog-core-design` skill: `../SKILL.md` holds the other steps and the overall flow; the steps moved out of it are the sibling `step-*.md` files in this directory. `../blueprints/` holds the per-shape layer blueprints.


Answer explicitly, because it changes the shape of the whole graph:

- **Module axis** (like `full-stack-app`) — the layer chain instantiates
  once per intent. Every scope glob, verify command, and commit message
  that differs per module carries the `{module}` placeholder, which
  `hedgehog plan` fills with the intent's id (`src/db/plan.mjs`). The
  graph is intents × layers tasks. **This is the `pattern: vertical-slice`
  decision, not a second one** — a module axis writes `vertical-slice`
  onto `core.yaml` (Step 5), full stop, overriding whatever Step 3 carried
  from the blueprint. The two can't disagree because they're one answer
  read twice: `validateCore` would reject a `vertical-slice` declaration
  with no `{module}` anywhere, so a mismatch here is a load-time failure
  waiting to happen, not just an inconsistency.
- **Linear chain** (like `landing-page`) — one pass total, no `{module}`
  anywhere. The graph is one task per layer. Mine the project as a single
  intent. `pattern` here is whatever Step 3 carried forward (re-derived
  for the actual sequence, `hexagonal`/`layered`/`none`) — a linear chain
  never writes `vertical-slice`; there's no module for it to describe.

Choose a module axis when the project has repeating units of domain work
that each walk the same layers (entities, commands, resources,
integrations). Choose a linear chain when the project is built once,
front to back.

Getting this wrong is the most common failure. A module-axis core whose
scopes omit `{module}` gives every intent identical scope globs, so
intent A's task may write intent B's files and the scope enforcement that
justifies authoring a core at all disappears. Check every glob before
writing the file.

On a module axis, also **ask explicitly whether the stack implies
cross-cutting infrastructure no single module should own** — a shared
background script coordinating state across every module's tabs (a
browser extension), a shared event bus, global app state. Every layer in
Step 3 instantiates once per intent; this is the thing that doesn't fit
that shape, and left undesigned it either gets deferred with no owner or
bolted onto whichever module's layer needs it first, quietly widening
that layer's scope past what it was designed to own.

If yes, add it to Step 3's layer sequence as its own layer, before the
file is written — a layer whose `scope` is a fixed path with no
`{module}` placeholder, marked **`once: true`**. Name it for what it owns
(e.g. `background-infra`), give it its own `verify` command, and record
in `core-design.md` why no single module was made to own it.

`once: true` is the cardinality declaration, and on a module axis it is
not optional for such a layer. Without it the layer still instantiates
per intent: six modules compile six identical `terraform apply` tasks,
five of them replaying work the first one already did, and the commit log
attributes shared infrastructure to whichever module happened to compile
first. With it the layer compiles exactly one task, id `<LAYER>` with no
module prefix, owned by the core rather than by any intent — and the
dependency edges resolve across the boundary in both directions: a
per-module layer that `depends_on` it waits on the single task, and a
`once` layer that `depends_on` a per-module layer waits on *every*
module's copy. That makes a head `once` layer a gate on the whole build
and a tail one a join after every module has landed.

Two rules follow from compiling one task. A `once` layer must carry no
`{module}` anywhere — scope, verify, commit, or verify_radius — since
there is no module to substitute; `validateCore` rejects it outright. And
a core cannot be all `once` layers: at least one layer has to be
per-intent, or no intent compiles anything.

A `once` layer that sits *below* per-module layers is re-entrant by
design, and that shapes what belongs in one. When `planner`'s Re-entry
pass adds a new module to a finished build, the new module's task becomes
a prerequisite of that already-complete layer, so `hedgehog plan` reopens
it and says so — otherwise the graph would report the build done with the
new module never deployed. Design such a layer to be safe to run more
than once: `terraform apply` and `kubectl apply` are, a migration that
assumes a fresh database is not.

`once` and `exclusive` are different axes and often both apply.
`once: true` is *how many tasks compile*; `exclusive: true` is *whether
the one that compiled may run alongside anything else*. Shared
infrastructure that mutates live state (`terraform apply`, `kubectl
apply`) usually wants both.

Also ask, separately: **does the design have a seam between two specific
modules** — module A declares a port it doesn't implement, module B
binds it; a shared root/composition file; an `exports` list one module
must extend for another. On a module axis this file sits outside every
per-module scope by construction, same as shared infra, but the fix
differs: give it its own `once: true` tail layer, `depends_on` both
modules, that writes the binding and verifies it — not just a shared
`join`-style layer that only typechecks. Left unnamed, the module built
first ships with the port unbound, and whoever needs it later either gets
blocked or silently duplicates the dependency locally. Record which
module pairs are dependent and which layer closes each seam in
`core-design.md`.

### Watch for a fan-in dispatcher file

A **fan-in dispatcher file** is a single file — a background or
dispatcher entrypoint, a permissions manifest array, a registration
list, a hand-maintained switch statement — that structurally needs small
additive edits from many later intents or layers, even though the scope
model locks it to one, usually early or middle, layer. It differs from
the composition seam above in shape: a seam is closed once, by one tail
layer, after two specific modules; a fan-in dispatcher file keeps
accepting small edits indefinitely, from intents that don't exist yet
when the layer that owns it goes `complete`.

Avoid this shape where the stack allows it: prefer a generated dispatch
table that later layers extend through a data file, over a
hand-maintained switch statement or array that every later intent has to
edit directly. Where the stack doesn't support that, design the append
point deliberately and name the file as a fan-in dispatcher in
`core-design.md`, so a later intent needing to add one small case or
entry to it has a named target rather than discovering the constraint
mid-build. `hedgehog-authored-loop`'s documented escape hatch for a
narrow, obviously-correct out-of-scope commit is the sanctioned path for
making that addition once the owning layer is already `complete` — it
does not need a full Correction Protocol pass for a single case or entry.

Also budget for a gap between what a layer's own `verify` command
certifies and what a repo-wide commit gate (a pre-commit hook running
`tsc --noEmit` across a different tsconfig, a lint step scanning the
whole repo) enforces. A layer whose `verify` command only reads its own
package or module can pass cleanly while a repo-wide type check still
fails at commit time — for example, a layer that adds a case to a typed
union without updating a fan-in dispatcher's exhaustiveness switch
elsewhere in the repo. A locked file with repo-wide type-checking
implications should be flagged in `core-design.md` as one that may fail
at the commit gate rather than at its own layer's verify step, so this
surfaces as an expected, named gap rather than a build-time surprise.
