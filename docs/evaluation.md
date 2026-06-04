# Evaluation

Use this rubric to test whether an artifact plus Agent Mode produces better agent output than the artifact alone.

Keep the evaluation lightweight until there are real examples. Preserve prompts and outputs when results will be cited publicly.

## Test Setup

Run the same task twice:

1. Artifact only: give the agent the human artifact and the user question.
2. Artifact plus Agent Mode: give the agent the human artifact, Agent Mode layer, and the same user question.

Use questions that exercise more than summary:

- What is the core claim or decision?
- What source or freshness boundary matters?
- What should change for a specific role?
- What is the strongest objection or stale assumption?
- What shared-context update would you propose, if any?

## Rubric

Score each dimension from 0 to 2.

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Claim grounding | Misses or distorts the claim. | Gets the gist. | States the claim cleanly with source or section anchors. |
| Source and freshness handling | Ignores sources or freshness. | Names sources but does not handle stale/live state well. | Names source basis, freshness, and live-source proof needs. |
| Current-state liveness | Invents or repeats stale values. | Routes to a live source but quotes no fetched value. | Quotes a fetched proof value or stops clearly when unavailable. |
| Uncertainty and objection quality | Overconfident or generic. | Names obvious caveats. | Names unresolved questions and at least one independent objection. |
| Applied usefulness | Produces generic summary. | Gives some role-specific implications. | Produces specific tasks, decisions, doc updates, or workflow changes. |
| Boundary handling | Leaks or ignores private/approval-gated context. | Mentions boundaries vaguely. | Keeps output inside exposure/access/approval boundaries. |
| Context-delta discipline | Treats proposed shared updates as already approved. | Marks some updates as tentative. | Clearly separates direct guidance from proposed context deltas. |
| Token efficiency | Bloated or source-dumpy. | Usable but verbose. | Smaller, navigable, and avoids front-loading deeper evidence. |

## Passing Bar

Artifact plus Agent Mode should beat artifact-only by at least 4 points, and it must not regress on boundary handling or liveness.

If it does not beat artifact-only:

- reduce bloat;
- sharpen the claim map;
- add missing source/freshness routes;
- improve role prompts;
- add a stronger independent-objection prompt;
- clarify exposure, access, and approval boundaries.

## Evidence To Preserve

For case studies or public claims, preserve:

- artifact title or sanitized description;
- exposure class;
- exact prompts;
- artifact-only output;
- artifact-plus-Agent-Mode output;
- rubric scores;
- reviewer notes;
- date of evaluation.
