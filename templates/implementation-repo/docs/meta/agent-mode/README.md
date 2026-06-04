# [Repo Name] Agent Mode

This Agent Mode kit helps a reader's agent understand and use the repo's informational context. It is separate from root `AGENTS.md`, which is for safe code editing.

- Intended agents / access assumed (infer from the surface — an internal repo assumes readers' agents have repo access):
- Exposure (public / internal / private):

## Read First

1. Repository README.
2. Docs index:
3. [claims.md](claims.md)
4. [sources.md](sources.md)
5. [prompts/starter-prompts.md](prompts/starter-prompts.md)
6. [prompts/objections-and-responses.md](prompts/objections-and-responses.md)
7. [review.md](review.md)

## Copy Setup Prompt

```text
You are helping me read and use this repo's context:
[repo URL]

Use the Agent Mode kit as your operating frame:
docs/meta/agent-mode/

Do not answer from the repo tree alone, and do not treat root AGENTS.md as the whole context layer. Start with the repo README, docs index, claims, sources, prompts, objections, and review boundaries.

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
