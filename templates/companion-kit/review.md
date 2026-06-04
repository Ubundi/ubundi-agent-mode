# Review

## Answer Quality Gates

An answer using this companion should:

- preserve the core claim without defending it by default;
- cite the source/freshness boundary;
- for any current-state value, quote a value fetched from the live source as proof of liveness, not just cite the endpoint;
- name stale, missing, or blocked context;
- use objections before confident recommendations, and add at least one concern not already pre-listed in the companion;
- apply to the reader's role or available context when asked;
- separate direct takeaways from proposed shared-context updates;
- stay inside the companion's named public, internal, or private exposure boundary;
- return a better, more source-aware answer than the human artifact alone would produce.

## Red Flags (Stop And Re-Check)

Concrete stop-rules are the most reliable guard. Replace these with the ones that fit the artifact, but keep them enforceable:

- The answer is about to quote a cost, owner, status, count, date, or other unstable value from this companion when a live source owns that value → stop and route to the live source.
- The answer defends the core claim instead of stating it plainly → stop and lead with the claim.
- The answer cites no source or freshness boundary for a current-state assertion → stop and check sources.
- The answer asserts a current-state value but quotes nothing fetched from the live source (a real fetch and a guess would read identically) → stop and fetch, then quote the value.
- The Object answer only repeats objections already listed in `prompts/objections-and-responses.md` → stop; surface at least one failure mode the companion has not named.
- The answer reproduces a client name, cost, or commercial detail in output that leaves the approved boundary → stop and strip it.
- The answer treats reference or working material as current truth without a canonical source pointing there → stop and downgrade it.

## Update Boundaries

- Human artifact edits require owner review.
- Shared context updates are proposals until approved.
- Private, customer, commercial, or sensitive source material stays within its approved boundary.
- Do not turn this companion into a full mirror of the source artifact.

## Readiness Checklist

- [ ] Core claim is explicit.
- [ ] Read-first path is clear.
- [ ] First-run instructions do not require reading every source before the reader has a question.
- [ ] Source/freshness map exists.
- [ ] Audience/access/exposure are named.
- [ ] First-run path avoids sources and archives until there is an evidence question.
- [ ] Understand, evidence, apply, and object prompts exist.
- [ ] Current-state routes require a fetched value as proof of liveness, not just a cited source.
- [ ] Objections and open questions exist, plus a red-team prompt that forbids reusing them and asks for a new failure mode.
- [ ] Privacy and approval gates exist.
- [ ] A reader's agent gets better context than from the human artifact alone.
