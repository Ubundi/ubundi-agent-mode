# [Artifact Name] Agent Mode

This companion kit helps a reader's agent understand, inspect, apply, and challenge:

- Human artifact:
- Intended readers:
- Intended agents:

## Read First

1. [agent-instructions.md](agent-instructions.md)
2. [claims.md](claims.md)
3. [sources.md](sources.md)
4. [prompts/starter-prompts.md](prompts/starter-prompts.md)
5. [prompts/objections-and-responses.md](prompts/objections-and-responses.md)
6. [workflows.md](workflows.md)
7. [review.md](review.md)

Read deeper source material only when the task calls for evidence work.

## Copy Setup Prompt

```text
You are helping me read and use [artifact name].

Use this Agent Mode companion as your source of operating context:
[companion URL or repo]

Read first:
- README.md
- agent-instructions.md
- claims.md
- sources.md
- prompts/starter-prompts.md
- prompts/objections-and-responses.md
- workflows.md
- review.md

Do not answer from the human artifact alone. Use the companion to understand the claims, source basis, objections, workflows, and review boundaries. Read deeper sources only when my question requires evidence work.

Start by giving me:
1. the cleanest version of the core claim;
2. what matters most for my role or current work, if you have enough context;
3. what is fresh, stale, missing, or approval-gated;
4. one prompt I should run next.
```

## What This Is Not

This companion is not a mirror of the human artifact. It is a context interface for agents.
