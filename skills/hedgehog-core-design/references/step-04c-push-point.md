## Step 4c — say where the push happens

Part of the `hedgehog-core-design` skill: `../SKILL.md` holds the other steps and the overall flow; the steps moved out of it are the sibling `step-*.md` files in this directory. `../blueprints/` holds the per-shape layer blueprints.


Skip this if no layer in the sequence deploys, publishes, or otherwise
acts on a system outside the working tree. For every layer that does,
answer one question before Step 5 and record the answer in
`core-design.md`: **where does the push happen, relative to this layer's
commit?**

The gate's own ordering forces the question. `hedgehog verify` runs the
layer's verify command and writes the commit only if it passes, and
nothing in the tool pushes — so at the moment the command judges the
world, the files the layer just wrote are in the working tree and nowhere
else: not committed, not on a remote. A verify that asks a system to read
those files out of a git repository is asking about files that
demonstrably do not exist yet.

That makes a deployment model whose source of truth is the committed
repository — GitOps: ArgoCD, Flux — circular on the first run of any
layer that introduces manifests, and it fails silently rather than
loudly. The controller syncs the revision it can see, finds no manifests,
manages zero resources, and reports healthy; an empty set is trivially
healthy. A verify that asks "is the application healthy?" gets yes and
commits a vacuous claim. A continuous-sync policy (ArgoCD's `automated`,
`selfHeal`) compounds it: it reverts whatever the verify command applied
out of band — including on revisions moved by later commits that never
touched the manifests — and a verify that re-applies the controller's own
Application manifest re-arms that policy on every run.

Two answers are expressible under this discipline:

- **The layer applies directly** — `kubectl apply`, `helm upgrade`, a
  registry push — and its verify asserts against what it just applied.
  The repository records what was deployed; it is not what
  deploys. No reconciliation controller with an automated sync policy
  belongs in any layer's committed output, since it will revert the layer
  that applied out of band.
- **The push is an out-of-band step between two layers** — a person or CI
  pushes after layer N commits, and layer N+1's verify assumes it
  happened. The graph cannot represent that step, schedule it, or check
  it ran, so name it in `core-design.md` as a manual precondition of
  layer N+1 and expect the first clean run to stop there until someone
  performs it.

A third answer — the deployed state is reconciled from the committed
repository, and the verify judges that reconciled state — is not
expressible: it requires a commit before the verify that gates the
commit. Choose a model that applies directly rather than designing a
layer around it.
