# Agent Mode Readiness Checklist

Use this before calling an artifact Agent Mode ready.

## Core

- [ ] The human artifact is clear and still useful without the agent layer.
- [ ] The Agent Mode layer says what artifact it supports.
- [ ] The reader knows which files or sections to read first.
- [ ] The agent is told not to answer from the human artifact alone when a companion exists.
- [ ] The core claim, decision, or purpose is explicit.
- [ ] The source basis is named.
- [ ] Source freshness, staleness, or uncertainty is visible.
- [ ] Privacy, commercial, customer, or approval boundaries are named.

## Prompt Routes

- [ ] Understand route exists.
- [ ] Evidence route exists.
- [ ] Apply route exists.
- [ ] Object route exists.
- [ ] At least one prompt asks the agent to inspect the reader's real context when available.
- [ ] At least one prompt asks for the strongest objection or stale assumption.

## Artifact Fit

- [ ] The chosen weight class is the smallest useful layer.
- [ ] The Agent Mode layer is smaller and easier to navigate than the full artifact.
- [ ] Repeated or high-stakes use justifies any sidecar or companion kit.
- [ ] If this is an implementation repo, root `AGENTS.md` is not treated as the whole Agent Mode surface.
- [ ] If this is a frontend/docs site, a minimal `Agent` affordance makes the Agent Mode page reachable from normal reading pages.

## Review

- [ ] A reader's agent would produce a better answer than from the human artifact alone.
- [ ] The answer would be more source-aware, not just more polished.
- [ ] Proposed shared-context updates are framed as proposals until approved.
- [ ] The layer does not copy sensitive or private source text into the wrong boundary.
- [ ] External sources are linked and summarized, not over-quoted.
