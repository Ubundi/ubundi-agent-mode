---
agent_mode_schema: agent-mode-v1
artifact_type: deck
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

# [Deck / Proposal / Packet Name] Agent Mode

Use this sidecar beside a slide deck, proposal, board packet, investor-style packet, or meeting handout whose human format should stay clean.

## Artifact

- Artifact title:
- Artifact URL or file path:
- Audience:
- Intended agents:
- Exposure (public / internal / private):
- Last reviewed:

## Copy Setup Prompt

```text
You are helping me read and use this deck, proposal, or packet:
[deck URL or file path]

Use this Agent Mode sidecar as your operating frame:
[sidecar URL or file path]

Do not answer from the slides alone. First use the slide map, claims, source/freshness notes, objections, and review boundaries.

If you cannot open the deck or sidecar, say so and tell me what to paste. Do not guess.

Start by giving me:
1. the deck's core decision, claim, or ask;
2. the slide ranges that matter most for my goal;
3. the strongest stale assumption or evidence gap;
4. one next prompt to run.
```

## Slide Map

| Slide(s) | Purpose | Agent Notes |
|---|---|---|
| 1 | | |
| 2-3 | | |

## Core Claims / Decisions

| Claim or Ask | Best Slide(s) | Source Basis | Confidence | Open Question |
|---|---|---|---|---|
| | | | | |

## Sources / Freshness

| Source | What It Supports | Freshness | Live Source? | Boundary |
|---|---|---|---|---|
| | | | | |

Current-state values should come from the live source when one exists. For each live route, name the owning source, tool or connector, required proof value, unavailable-source behavior, and stop rule. Quote a fetched value as proof of liveness; do not rely on stale slide text for changing counts, costs, owners, statuses, timelines, or metrics.

## Prompts To Run

1. Summarize the deck's core ask, evidence, risks, and decision needed.
2. Which slides should I inspect first for my role?
3. What assumptions are stale, weak, or unsupported?
4. What would change if the strongest objection were true?
5. What follow-up artifact or decision memo should this produce?

## Boundaries

- Do not copy private, customer, commercial, or approval-gated material outside the named exposure boundary.
- Exposure labels guide agent behavior; runtime access control must still be enforced by the document system, repo, connector, or gateway.
- Proposed updates to shared context remain proposals until the responsible owner approves them.
- If source context is stale, missing, or conflicting, say so before answering confidently.
