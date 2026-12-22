---
name: hedgehog-core-design
description: Use only when no flagged core fits a project that is still building something real — picks the stack and designs the layer sequence for it, and writes `.hedgehog/core.yaml`. Invoked by the `planner` agent on Phase 0's outcome 3, after the vendored BMAD shelf has run; don't run standalone and don't run when a flagged core fits.
---

# Hedgehog Core Design

Designs a core definition for a project no shipped core fits. Hedgehog
decides the architecture here (stack, layers, order, file scope,
verification) and shows it back for confirmation. The user is asked about
their product, never to pick a stack or design layers.

The output is one file, `.hedgehog/core.yaml`, in the format shipped cores
use (`hedgehog core check` enforces it; field reference:
https://github.com/skyf0xx/hedgehog/blob/master/AUTHORING-CORES.md).
Rationale goes to `.hedgehog/core-design.md`, since the loader parses a
narrow YAML subset and throws on anything outside it.

## When this runs

After `hedgehog-planning-intake`'s Phase 0: an architecture can't be
designed from a one-line description, and the drivers that decide it
(persistence, concurrency, deployment target, integration surface) are what
BMAD's brief and PRD elicit. `planner`'s Phase 0 reaches outcome 3 ("No
flagged core fits, but something is being built"), runs the BMAD shelf in
full, then opens this skill against that archive. Intent mining follows,
since the layer sequence must exist before `hedgehog plan` compiles against
it.

## Step 1 — name the system shape

Say what the project fundamentally is, in one line, before deriving
anything from it: a CLI, a library or SDK, a data pipeline, a browser
extension, a desktop app, a compiler or language tool, a bot or agent, a
game, an infrastructure/deploy tool. Pick the dominant one. A project
with several surfaces has one primary system and the rest are layers
inside it, not co-equal architectures.

This step catches a misrouted Phase 0: "a web app with a database behind
it" is `full-stack-app`, and a marketing page that grew a second page is
still `landing-page`. Say so and route back instead of authoring a
near-copy of a shipped core.

## Step 2 — pick the stack

Every run: read `references/step-02-pick-the-stack.md` for picking the stack: the default-stack table and the per-concern decisions.

## Step 3 — derive the layers

Read `.hedgehog/BMAD/` for what the system actually does, then decide the
layers it builds in. Read `00-manifest.md` first for which files the
archive holds: a compressed intake leaves `04-prd.md` as the only source
for this step, and where it doesn't settle something a layer boundary
depends on, ask rather than infer. A layer earns its place by owning a distinct
artifact that can be verified on its own. Order by dependency first (a
layer that another layer imports comes first), by contract second (a
layer that pins an external interface — a schema, a wire format, a public
API surface — comes before the layers that build against it, the way
`full-stack-app` puts `schema` before `contract` before everything else),
and by risk third (where two layers are still tied, build the one that
would invalidate the other if it went wrong first).

Start from the blueprint for the chosen system shape: a starting sequence.
Each blueprint names where it's safe to add, merge, or drop a layer and the
one boundary that has to hold; adapting at those points is expected. Record
the blueprint used and what changed in `core-design.md` (Step 6).

Each blueprint opens with a `pattern:` line, the architecture its
unadapted sequence asserts. **Re-derive it against the sequence this step
produces**: merging `io-adapter` into `domain` on `cli.md`, for instance,
collapses the boundary that made the declared value true. A shape off the
table gets no starting `pattern` and derives one the same way: the single
layer the design isolates as pure and testable, or the one everything
depends on and nothing depends outward from, is `hexagonal`; a strict
ordered sequence with no such layer is `layered`; where neither reduces
cleanly (no layer is more "the domain" than another) it is `none`, which is
honest and costs nothing. Step 4 makes the same call for `vertical-slice`
and `hedgehog-adopt` makes it when observing.

| System shape | Blueprint |
|---|---|
| CLI | [blueprints/cli.md](blueprints/cli.md) |
| Library / SDK | [blueprints/library-sdk.md](blueprints/library-sdk.md) |
| Data pipeline | [blueprints/data-pipeline.md](blueprints/data-pipeline.md) |
| Browser extension | [blueprints/browser-extension.md](blueprints/browser-extension.md) |
| Desktop app | [blueprints/desktop-app.md](blueprints/desktop-app.md) |
| Compiler / language tool | [blueprints/compiler-language-tool.md](blueprints/compiler-language-tool.md) |
| Bot / agent | [blueprints/bot-agent.md](blueprints/bot-agent.md) |
| Game | [blueprints/game.md](blueprints/game.md) |
| Infra / deploy tool | [blueprints/infra-deploy-tool.md](blueprints/infra-deploy-tool.md) |

A shape off this table derives its layers from this step's rules and the
BMAD brief, named in `core-design.md` as a judgment call.

Three rules with teeth, on every blueprint and every derived sequence
alike:

- **A layer with no executable verification is not a layer.** Fold it
  into its neighbour or drop it. `verify: manually inspect` is not a
  verify command, and the loader rejects an empty one outright.
- **A layer whose file scope overlaps another layer's is rejected.** Scope
  stops step N from rewriting step N−1's work and is what the scheduler
  reads to run tasks concurrently (`conflict.mjs`), so an overlap breaks
  both. The loader rejects only a missing scope and, on a module-axis core,
  a scope that omits `{module}`; it scans no pairs. Check every layer's
  glob against every other's before Step 5, not just its neighbour's.
- **Don't reproduce a shipped core's sequence under new names.** If
  schema → contract → repository → service → controller is genuinely
  right, Phase 0 picked the wrong outcome.

Four to seven layers is the usual range: fewer than three suggests a
shipped core or none, and more than eight means several layers are one
layer with internal steps. The list isn't final until Step 4, where a module
axis can add a cross-cutting layer.

## Step 4 — decide the module axis

Every run: read `references/step-04-module-axis.md` for deciding the module axis, including the fan-in dispatcher check.

## Step 4b — declare each layer's verify radius

Read `references/step-04b-verify-radius.md` for declaring each layer's verify radius.

## Step 4c — say where the push happens

Read `references/step-04c-push-point.md` for a layer that deploys, publishes, or acts outside the working tree.

## Step 4d — make the product's own surface reachable

Read `references/step-04d-reachability.md` for a published surface reached through an ingress, router, gateway, or supervisor.

## Step 5 — write `.hedgehog/core.yaml`

Every run: read `references/step-05-core-yaml.md` for writing `.hedgehog/core.yaml`.

## Step 6 — write `.hedgehog/core-design.md`

The rationale the engine doesn't read but the project needs: the system
shape and why; the stack and why (its default, or the constraint that
justified a substitution); Step 2's composition/error/config/entrypoint
decisions; the blueprint used and what changed (or that layers were derived
directly, and why); a line per layer on what it owns and why it sits where
it does; the module-axis decision; `pattern` and why (the blueprint's value,
or what about the adapted sequence changed it); and anything unresolved.
Written once and archival, like `.hedgehog/BMAD/`; later architecture
changes are Correction Protocol entries in the commit log.

## Confirm & Lock

Every task the graph ever compiles walks this sequence, and it is cheap to
change only until the file lands. Hard stop.

🔒 **Confirm & Lock**. Show, in full, not condensed:

- The system shape, in the one line from step 1.
- The stack: language, package manager, and named framework(s), plus
  whether it's the shape's default or a substitution — and if a
  substitution, the one-line constraint that justified it.
- Each layer in order: what it owns, its scope globs, its verify command,
  its commit message — each verify command's filter tokens already
  cross-checked against that same layer's scope globs (Step 5).
- The module-axis decision, named as such, with the consequence stated
  (intents × layers tasks, or one task per layer).
- `pattern`, in plain terms, not the bare word — *"these layers are
  ordered so that dependencies point inward: the domain layer is never
  allowed to depend on the adapters"* for `hexagonal`, *"each layer only
  depends on the one before it"* for `layered`, *"a module-axis project,
  so the pattern is vertical-slice: this whole sequence repeats once per
  module"* when Step 4 chose a module axis, or plainly that no single
  layer reduces to a direction for `none`.
- For any layer that deploys or publishes: where the push happens
  relative to that layer's commit (Step 4c) — or that no layer deploys.
- Which layer is the reachability gate and what each surface it checks
  asserts (Step 4d) — or that nothing published is reached through an
  arbitrator.
- That this is an authored core: the sequence was designed for this
  project, not battle-tested across many, and it carries the same
  enforcement as a shipped core but a weaker guarantee.
- If `.hedgehog/BMAD/00-manifest.md` records a compressed intake: that
  this architecture was designed from a brief and one batched round
  rather than from elicited drivers, so the stack and layer choices rest
  on thinner input than a full shelf run would give them. Name it here
  rather than in passing — it's part of what the user is accepting.

Then state plainly what happens on confirmation, before it happens:

> This writes `.hedgehog/core.yaml` and `.hedgehog/core-design.md`, then
> planning intake mines the PRD into intents against this layer sequence.
> Every task this project ever builds walks these layers in this order.
> Anything wrong — say so now; it's a normal edit before this point, and
> a Correction Protocol entry after. Confirm to proceed, or tell me what
> to change.

Wait for an explicit go-ahead. A revision is another design pass: update
the draft and re-run this stage, writing nothing until confirmation holds.
Once confirmed and written, control returns to `planner`, which runs
`hedgehog-planning-intake`'s Phase 1 mining against this core and hands off
to `bootstrap`. This skill's job ends at the two design files; the workspace
is `hedgehog-bootstrap-authored-core`'s to generate once Phase 1 mining and
Confirm & Lock have landed.
