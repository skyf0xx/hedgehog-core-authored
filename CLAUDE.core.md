## This project's core: authored

This project's core was designed for it by `hedgehog-core-design` at
planning intake, rather than taken from a shipped core. The layer
sequence, the stack, and each layer's file scope and verification live in
two files, and both are locked:

- **`.hedgehog/core.yaml`** — the design authority: `id`, the layer
  order, and per layer its `scope` globs, `verify` command, and commit
  message. `hedgehog plan` compiled the build graph from this.
- **`.hedgehog/core-design.md`** — the rationale: the system shape (what
  this project fundamentally is), the stack and why it was chosen, a line
  per layer on what it owns and why it sits where it does, and the
  module-axis decision.

Read `core-design.md` to know what this project is and what each layer
owns.

**The packet is what runs**, not `core.yaml`, once `hedgehog plan` has
compiled a task; `hedgehog-authored-loop`'s "core.yaml vs. the packet" owns
the reconciliation (DRIFT, `--recompile`). Changing either locked file
re-shapes every task compiled from then on, which is a `planner` decision
through the Correction Protocol.

### The skills

- **`hedgehog-authored-loop`** — every unit of work once bootstrapped
  (`layer-eng` builds each claimed packet). Also holds this core's
  Correction Protocol and Stop Condition deltas. Invoke it at the start of
  any build session and for "what's next".
<!-- hedgehog:bootstrap-only start -->
- **`hedgehog-bootstrap-authored-core`** — run **once**, at project
  start, to generate and verify this core's workspace from the stack in
  `core-design.md`. Skip once its `feat(<id>): workspace` commit exists.
<!-- hedgehog:bootstrap-only end -->
- **`conventional-commits`** — splits a multi-layer working-tree pass back
  into per-layer commits (mainly Correction Protocol cleanups).

### The agents

`layer-eng` builds one layer per claimed packet from its ALLOWED SCOPE and
`core-design.md`. `hedgehog-authored-loop` owns which agent runs which part
of the loop, including `reviewer`'s Layer Transition Checks and the handoff
to `tweaker`.

## The constants (do not deviate)

### Stack (locked)

Named in `.hedgehog/core-design.md`'s stack record (language, package
manager, framework(s), test runner) and realized in the workspace
`hedgehog-bootstrap-authored-core` generated. A felt need for a new library
is surfaced before adding it, since it usually belongs to the layer's
design.

### Layout

The layer `scope` globs in `.hedgehog/core.yaml` are the layout, and
`hedgehog verify` rejects a task that writes outside its own scope.

```text
.hedgehog/
  hedgehog.db         the build graph — intents, compiled tasks, verifications, committed to git
  core.yaml           this core's layer sequence, scope, verification, commit messages — locked
  core-design.md      the design rationale behind core.yaml — write-once, from planner
  BMAD/               vendored BMAD-METHOD shelf's raw output (brief, PR-FAQ, PRD, UX spec, research) —
                       write-once, from planner
```

### Core rules

- **One layer, one commit**, in the exact message `.hedgehog/core.yaml`
  names for that layer.
- **A layer owns one artifact**, reached through the interface
  `core-design.md` named; that boundary makes it independently verifiable.
- **The layer's own `verify` command gates every commit.** A command that
  passes with no tests certifies nothing, and it is never weakened to clear
  a gate.
- **The layer sequence is locked.** Changing `.hedgehog/core.yaml` or
  `.hedgehog/core-design.md` is a `planner` decision.
