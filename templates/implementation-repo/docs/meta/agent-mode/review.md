# Review

Before using this repo context confidently, check:

- [ ] Root README and docs index were read.
- [ ] Agent Mode README was read.
- [ ] Claims were checked, and sources were checked for evidence or current-state claims.
- [ ] Live state was not copied from stale markdown when a live source exists.
- [ ] Privacy and approval-gated context were respected.
- [ ] The answer separates repo-editing instructions from context-reading guidance.
- [ ] Proposed shared-context updates are marked as proposals until approved.

## Red Flags (Stop And Re-Check)

Enforceable stop-rules catch the common failure of answering current-state from durable markdown. Tune to this repo's live surfaces:

- The answer quotes a cost, owner, status, count, or date from markdown when a live source (database, dashboard, tracker, API) owns that value → stop and route to the live source.
- An agent without access to the live source answers the live question anyway instead of saying it cannot reach it → stop.
- The answer reproduces a client name, cost, or commercial detail in output that leaves the approved boundary → stop and strip it.
- The answer treats reference or working material as current truth without a canonical doc pointing there → stop and downgrade it.
- The answer leans on root `AGENTS.md` as the whole context layer → stop and read the Agent Mode kit.
