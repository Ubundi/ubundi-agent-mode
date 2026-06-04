---
agent_mode_schema: agent-mode-v1
artifact_type: implementation-repo-context-kit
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

# [Repo Name] Agent Mode

This Agent Mode kit helps a reader's agent understand and use the repo's informational context. It is separate from root `AGENTS.md`, which is for safe code editing.

- Intended agents / access assumed (infer from the surface - an internal repo assumes readers' agents have repo access):
- Exposure (public / internal / private):
- Approved context surfaces:
- Private or excluded surfaces:

## Read First

1. Repository README.
2. Docs index:
3. [claims.md](claims.md)
4. [prompts/starter-prompts.md](prompts/starter-prompts.md)
5. [prompts/objections-and-responses.md](prompts/objections-and-responses.md)
6. [review.md](review.md)

Read [sources.md](sources.md) only when the reader asks for evidence, citations, freshness, source work, or a current-state route.

## Copy Setup Prompt

```text
You are helping me read and use this repo's context:
[repo URL]

Use the Agent Mode kit as your operating frame:
docs/meta/agent-mode/

Do not answer from the repo tree alone, and do not treat root AGENTS.md as the whole context layer. Start with the repo README, docs index, claims, prompts, objections, and review boundaries. Read sources.md only when I ask for evidence, citations, freshness, source work, or a current-state route.

If you cannot access the repo or the live systems named by the kit, say so and tell me the smallest set of files or exports to paste. Do not guess current-state values.

Start by giving me:
1. the cleanest version of what this repo is for;
2. the docs that matter most for understanding it;
3. what source context is fresh, stale, missing, or approval-gated;
4. one prompt I should run next.
```

## Read Only When Needed

Keep the read-first path short and push everything else here, so the agent reaches for these only on demand:

| Need | Read |
|---|---|
| Live current-state values | live tracker / database / dashboard / API |
| Deeper evidence or citations | sources.md, then the cited docs |
| Provenance / prior material | reference or archive docs |
| Implementation detail | the relevant code or schema |

## First Response Shape

When a reader first asks for this repo's context, answer in a fixed shape:

```text
Core claim:

Most relevant read path:

What is durable vs live:

Likely stale or open:

Next prompt:
```

## Boundary

Use live source systems for changing state. Do not copy unstable values into this kit when the repo has a live tracker, database, dashboard, or source-of-truth API.

Keep this kit in the same exposure class as the repo or docs it describes. Internal details may guide internal answers, but customer, commercial, or approval-gated details must not cross into external-facing output without owner approval.

Exposure labels guide agent behavior; runtime access control must still be enforced by repository permissions, document sharing, connector scopes, gateway rules, or human approval.
