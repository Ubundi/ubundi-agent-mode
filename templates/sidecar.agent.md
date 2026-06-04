---
agent_mode_schema: agent-mode-v1
artifact_type: document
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

# [Document Name] Agent Mode

Use this as `document-name.agent.md` when the main document should stay clean.

## How To Use This

- Human source:
- Intended readers / agents:
- Access assumed:
- Exposure (public / internal / private):
- Approved context surfaces:
- Private or excluded surfaces:
- Read-first files:
- Deeper evidence files:

## Copy Setup Prompt

```text
You are helping me read and use [document name].

Use this Agent Mode sidecar as your operating frame:
[sidecar path or URL]

Start with the human source and this sidecar. Do not answer from the human source alone. Use the sidecar to understand the claims, evidence, objections, workflow routes, and review criteria.

If you cannot access the human source or sidecar, say so and tell me the smallest sections to paste. Do not guess from memory.

Start by giving me:
1. the cleanest version of the core claim;
2. what matters most for my role or current work, if you have enough context;
3. one prompt I should run next.
```

## Core Claim / Decision

## Claims Map

- Claim:
  - Best evidence:
  - Strongest unresolved question:
  - Where to look:

## Source And Freshness

| Source | Status | Last checked | Notes |
|---|---|---|---|

Route unstable current-state values to their live source. For each live route, name the owning source, tool or connector, required proof value, unavailable-source behavior, and stop rule. Do not synthesize live state from stale markdown.

Do not copy private, customer, commercial, or approval-gated source text outside the exposure boundary named above. Exposure labels guide agent behavior; runtime access control must still be enforced by the document system, repo, connector, or gateway.

## Prompt Routes

### Understand

### Evidence

### Apply

### Object

## Objections And Open Questions

## Workflow Patterns

## Role-Specific Notes

- Executive:
- Operator:
- Research:
- Work:
- Personal agent:

## Review Criteria

## Proposed Context Deltas

Shared context updates are proposals until approved.
