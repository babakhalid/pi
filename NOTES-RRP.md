# RRP fork notes

This is our fork of Pi (github.com/babakhalid/pi, upstream earendil-works/pi, MIT).
Purpose: adapt the engine to the RRP product (ai_researcher/product/SPEC.md):

- Branded build (the "Feynman" precedent: a renamed distribution of this package).
- Role packages: ship the Author/Reviewer/Librarian briefs, checkpoint protocol and
  PROVIDER_AWARE rules as built-in extensions + skills per role.
- RPC-mode additions our orchestrator needs (if any gaps appear): checkpoint events,
  cost/usage surfacing per turn, queue introspection.
- Keep the fork rebasable: changes in `packages/coding-agent` behind small, isolated
  modules; upstream tracked via the `upstream` remote (`git fetch upstream && git rebase`).

Build: `npm ci && npm run build` (Node >= 20). Bundle: packages/coding-agent/dist/bundle.
Docs: packages/coding-agent/docs (same as the installed release).
