## Step 4d — make the product's own surface reachable

Part of the `hedgehog-core-design` skill: `../SKILL.md` holds the other steps and the overall flow; the steps moved out of it are the sibling `step-*.md` files in this directory. `../blueprints/` holds the per-shape layer blueprints.


Skip this only if nothing the project publishes is reached through an
**arbitrator**: an ingress, a router, a gateway, a reverse proxy, a
process supervisor — anything that decides which backend answers a
request, and that no layer publishing a surface owns. For every
module-axis core with one, add a `once: true` **reachability layer** at
the tail, `depends_on` the last per-module layer, whose `verify` makes a
real request to each intent's primary surface and asserts something
specific about the answer.

Every other check in this skill judges one layer against its own claim.
This one exists because the defect it catches belongs to no layer. On a
module axis each layer's `scope` is a disjoint per-module subtree, so an
API layer choosing a route and a web layer choosing a screen path make
independent choices that only ever meet in the arbitrator's config —
owned by a third layer that knows neither. Each layer is individually
correct, each verify passes in isolation, and the request 404s. That is
a whole-graph property, and only a task that runs after the whole graph
can hold it.

This defect is specific to a module axis: it needs two or more
independently-scoped layers making choices that could disagree at the
arbitrator, and a module axis is what produces more than one such choice.
A linear chain mines the project as a single intent (Step 4) — one
surface, not several that could disagree with each other — so this
failure mode cannot occur there, and a linear chain behind an arbitrator
(a reverse proxy doing nothing but TLS termination or path routing to one
backend, say) needs no reachability layer: its own per-layer `verify`
commands already prove the one surface it publishes.

What the layer asserts is the intent's `outcome` read back from outside:
the route answers, with a status and a body that could not come from the
wrong backend. Assert something the *other* side of the arbitrator
cannot produce — a JSON shape, a header, a field the API returns and the
web app does not. A bare 200 is satisfied by the fall-through app's own
200, which is the exact confusion this layer exists to detect.

The tail position is doing real work here, and the same three properties
that make `once: true` right for a composition seam (Step 4) make it
right here:

- **One task, after everything.** `depends_on` the last per-module layer
  makes it wait on *every* module's copy, so it runs once, with the
  whole product standing up.
- **Re-entrant by construction.** When `planner`'s Re-entry pass adds a
  module to a finished build, that module's task becomes a prerequisite
  of this already-complete layer, so `hedgehog plan` reopens it — a new
  module's surface gets checked for reachability without anyone
  remembering to ask.
- **It closes the graph's own claim.** Without it, "every task complete"
  is a statement about tasks. With it, the last task completing means
  the product answers.

Two failure modes to design out. The layer must carry no `{module}`
anywhere — `validateCore` rejects a `once` layer that does — so it
enumerates the surfaces it checks in one command rather than
substituting a module in. And it needs the arbitrator's routing to
already be applied, which makes it strictly later than the deploy layer,
never merged into it: a deploy layer verifies its own manifests landed,
which is what six green deploy layers over a 404 already looked like.

Record in `core-design.md` which layer is the reachability gate and what
each surface it checks is asserting.
