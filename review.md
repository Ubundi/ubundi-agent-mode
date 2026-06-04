# Review — Ubundi Agent Mode

The review loop for the standard itself. Run this before calling the repo Agent Mode ready or recommending it to a team.

## Answer Quality Gates

An answer that uses this repo should:

- name the target artifact's weight class and why, before proposing files;
- preserve source/freshness and privacy boundaries from the artifact's own context;
- separate direct guidance from proposed shared-context updates (proposals until approved);
- prefer the smallest useful layer over the most complete one;
- for any current-state value, quote what was fetched from the live source, not just cite it (proof of liveness);
- when objecting, add at least one concern the artifact has not already pre-listed (independent objection);
- return a more source-aware result than the artifact pasted alone would.

## Red Flags (Stop And Re-Check)

- About to recommend a Level 3 companion kit for an ordinary doc → stop; default to L1.
- About to treat root `AGENTS.md` as the whole Agent Mode layer → stop; that is coding-agent readability, not context.
- About to copy the human artifact wholesale into the agent layer → stop; it is a context interface, not a mirror.
- About to add no-access fallbacks or disclaimers for access the audience plainly has → stop; over-hedging is a failure too.
- About to ship a public layer that reproduces internal client/cost/commercial detail → stop and strip it.
- About to accept a current-state answer that cites a live source but quotes no fetched value → stop; a real fetch and a guess read identically without it.
- About to accept an Object answer that only echoes this file's listed objections → stop; require a failure mode it has not named.

## Readiness Checklist (this repo)

- [x] Core distinction (coding-agent vs context-agent) stated and held throughout.
- [x] Claim map exists (`claims.md`).
- [x] Read-first path and a turn-taking evidence loop exist (`prompts/starter-prompts.md`).
- [x] Objections are first-class (`prompts/objections-and-responses.md`).
- [x] Source basis and attribution are explicit (`sources/`).
- [x] Audience/access/exposure guidance exists (`docs/standard.md`).
- [x] Internal implementation background is documented without requiring public readers to inspect private material (`examples/reference-implementation.md`).
- [ ] Per-artifact claim *content* is, by nature, supplied by each implementer — not something the standard repo can pre-fill.

See `checklists/agent-mode-readiness.md` for the general per-artifact checklist.
