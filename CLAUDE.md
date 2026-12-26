# Fihriya

You are working on **Fihriya**: a local-first research platform where AI agent roles write a
reviewed, submission-ready research paper under human control. This repository is a fork of
**Pi** (`upstream` = github.com/earendil-works/pi, MIT): Pi is the agent engine; Fihriya is
the branded distribution plus the research workflow built on it.

The name honours Fatima al-Fihriya, founder of the world's oldest university.

## What Fihriya is (product spec)

A CLI + web app running entirely on the researcher's machine:

- **Three agent roles** (names brandable per install; defaults to be decided):
  **Author** reads sources, extracts evidence, writes the paper and figures.
  **Reviewer** independently verifies claims against sources, files issues, gives
  revise/pass verdicts. **Librarian** searches, retrieves sources from official
  channels only, files them with SHA-256 digests.
- **A human decision layer**: the researcher approves step gates, answers agent
  questions (always multiple choice, never free text), writes binding remarks on the
  paper; invited collaborators remark through personal links. Agents never approve,
  never close, never submit.
- **Files as the only record**: every handoff is a ticket, report, checkpoint or
  version in the project workspace; the web app renders them live. Review runs in
  rounds (R001, R002, …); an issue closes only when the Reviewer has independently
  verified the fix ("verified means resolved").
- **Honesty mechanics as defaults**: a claim ledger mapping every number to a source
  page, figures rebuilt by script with asserted count identities, a readiness list
  against the target venue's rules, no claims of human work that did not happen.
- **Any model per role**: Pi's providers, subscription logins (ChatGPT, Copilot,
  Google Ultra, …), API keys, local models. The **Librarian can run on the user's
  Claude Code licence** through the supported headless CLI
  (`claude -p --output-format stream-json`); Claude in Chrome is an *attended* mode
  for gated sources, never synthetic-keystroke automation.

### Architecture

```
fihriya CLI ── orchestrator daemon (rounds, remarks, questions, approvals, issues,
   │            readiness, ledger, builders: LaTeX/tectonic, Word/pandoc, figures)
   │            + local web app on 127.0.0.1
   └── agent adapters, one subprocess per role, one contract:
        spawn(role, workspace, model, brief) · prompt · event stream
        (turn start/end, tool summaries, usage) · interrupt · transcript on disk
        ├── Pi adapter:  this engine, --mode rpc  (Author, Reviewer, …)
        └── Claude Code adapter:  claude -p --output-format stream-json (Librarian)
```

Project workspace: `paper/` `evidence/` `library/` `record/` `.fihriya/` (SQLite state,
transcripts). No cloud, no telemetry, no credentials of our own: Pi and Claude Code keep
their own auth stores. Optional private GitHub repo mirrors the record (issues included).

### UX north star

The home screen always answers "what is the next action, and whose is it?". One wizard
(15 minutes): pick a template (systematic review first; it is proven end to end), name
the roles, connect models per role (detect `claude` on PATH, offer Pi subscription
logins), optional GitHub. Then a directed loop: decisions arrive as multiple-choice
cards; the paper page shows round-level tracked changes, remarks on selection, and
Word/PDF export; the review record stays one click away.

## What to build in this fork (phase P0)

1. **Branded distribution**: build this package under the Fihriya name (binary name,
   session directory, user-agent) the way the existing "Feynman" build rebrands Pi.
   Keep it a build-time configuration, not a source fork of names.
2. **Role packages**: ship the role briefs, the checkpoint protocol (round, task, step,
   state, signal), the PROVIDER_AWARE rules and the multiple-choice question contract
   as first-class Pi extensions + skills under `packages/`, so role behaviour is code,
   not prompt folklore.
3. **RPC surface for the orchestrator**: verify `--mode rpc` exposes what the
   orchestrator needs (checkpoint events, per-turn usage/cost, queue introspection,
   clean interrupt). Add the smallest missing events; upstream-friendly design.
4. **Adapter conformance harness**: a test that drives any adapter (Pi RPC, Claude
   Code stream-json) through the same scripted round and asserts the contract.

The orchestrator and web app themselves live in a separate repository (prototype:
`ai_researcher/`, spec: `ai_researcher/product/SPEC.md`); this fork only carries what
must live inside the engine.

## Engineering ground rules

- **Stay rebasable.** Upstream moves fast. Isolate changes in new modules/packages;
  never reformat or restructure upstream files wholesale. Sync:
  `git fetch upstream && git rebase upstream/main` (resolve, run checks, force-push).
- **Checks are the law**: `npm ci && npm run build && npm run check` must pass before
  any commit. Node >= 20. The repo's own AGENTS.md and CONTRIBUTING.md apply on top of
  this file.
- Engine docs: `packages/coding-agent/docs/` (RPC: `rpc.md`, SDK: `sdk.md`, providers:
  `providers.md`, `custom-provider.md`, extensions: `extensions.md`, skills:
  `skills.md`). Read them before touching the respective area.
- Small commits, one concern each, imperative messages. No secrets in code or logs.
- When a decision is ambiguous (naming, UX, scope), stop and ask the human with
  concrete options rather than choosing silently. The product decisions still open are
  listed in `ai_researcher/product/SPEC.md` section 8.
