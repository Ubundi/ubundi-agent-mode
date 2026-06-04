---
agent_mode_schema: agent-mode-v1
artifact_type: article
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

# [Article Title] Agent Mode

## Human Article

- Article:
- Author:
- Published:
- Intended audience:
- Access assumed:
- Exposure (public / internal / private):

## How To Use This

Use this page as the agent-facing operating layer for the article. Do not answer from the human article alone when this Agent Mode layer is available.

Read first:

1. Core thesis.
2. Claim map.
3. Source and freshness notes.
4. Objections.
5. Prompt routes.

Read deeper sources only when the user's question needs evidence inspection.

## Copy Setup Prompt

```text
You are helping me read and use this article:
[article URL]

Use this Agent Mode companion as your operating frame:
[Agent Mode URL or companion repo]

Do not answer from the article alone. Start with the companion's thesis, claims, source notes, prompts, objections, and review criteria. Read the full article or sources only when the task needs deeper evidence.

If you cannot access the companion or article, say so and tell me the smallest sections to paste. Do not guess.

Start by giving me:
1. the cleanest version of the article's thesis;
2. what evidence supports it and what remains open;
3. the strongest objection;
4. one way to apply it to my context.
```

## Core Thesis

## Claims

| Claim | Best evidence | Open question | Where to look |
|---|---|---|---|

## Source And Freshness

## Definitions

## Prompt Routes

Put each route's runnable prompt in its own fenced block. When this page is rendered as a website (not just read as markdown), every prompt here and the setup prompt above must be one-click copyable — a `Copy` button per prompt, like Every's Agent Mode page — copying the exact text from a single in-page source.

### Understand

### Evidence

### Apply

### Object

## Objections And Responses

## Workflow Applications

## Review Criteria

- A reader's agent gets a more source-aware answer than from the article alone.
- Public, internal, private, customer, commercial, and approval-gated boundaries are honored.
- Current-state claims name their live source and quote a fetched proof value when one exists.
- Exposure labels guide agent behavior; runtime access control must still be enforced by the document system, repo, connector, or gateway.
