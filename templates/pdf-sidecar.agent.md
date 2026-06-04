---
agent_mode_schema: agent-mode-v1
artifact_type: pdf
exposure: public | internal | private
access_assumption:
freshness:
owner_reviewer:
supported_routes:
  - understand
  - evidence
  - apply
  - object
---

# [PDF Name] Agent Mode

## How To Use This

- Human PDF:
- Intended readers / agents:
- Access assumed:
- Exposure (public / internal / private):
- Read first:
- Read only for deeper evidence:
- Private or excluded context:

## Copy Setup Prompt

PDFs usually travel, so this prompt keeps the access fallback by default. Drop the fallback line only if this sidecar is strictly internal and every intended agent is assured access to the PDF (see `docs/standard.md` Audience, Access, and Exposure).

```text
You are helping me read and use this PDF:
[PDF URL or file path]

Use this Agent Mode sidecar as your operating frame:
[sidecar URL or file path]

Do not summarize from the PDF alone. First use the page map, claims, source/freshness notes, objections, and review boundaries.

If you cannot open the PDF or its sidecar, say so and tell me what to paste. Do not guess.

Start by giving me:
1. the cleanest version of the PDF's core claim;
2. the page ranges that matter most for my goal;
3. the strongest stale assumption or evidence gap;
4. one next prompt to run.
```

## Page Map

| Pages | Topic | Agent use |
|---|---|---|

## Core Claims

## Source And Freshness

| Source | Status | Last checked | Notes |
|---|---|---|---|

Route unstable current-state values to their live source. For each live route, name the owning source, tool or connector, required proof value, unavailable-source behavior, and stop rule. Do not synthesize live state from stale PDF text.

Keep citations and quotes inside the exposure boundary named above. Exposure labels guide agent behavior; runtime access control must still be enforced by the document system, repo, connector, or gateway.

## Prompt Routes

### Understand

### Evidence

### Apply

### Object

## Citation And Quote Boundaries

## Objections And Open Questions

## Review Boundaries

- Shared context updates are proposals until approved.
- Do not copy private, customer, commercial, or approval-gated source text outside the named exposure boundary.
