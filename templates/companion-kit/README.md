---
agent_mode_schema: agent-mode-v1
artifact_type: companion-kit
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

# [Artifact Name] Agent Mode

This companion kit helps a reader's agent understand, inspect, apply, and challenge:

- Human artifact:
- Intended readers:
- Intended agents:
- Access assumed (infer from the surface - e.g. internal repo: readers' agents have repo access):
- Exposure (public / internal / private):
- Approved context surfaces:
- Private or excluded surfaces:

## Read First

Start with only these files:

1. [agent-instructions.md](agent-instructions.md)
2. [claims.md](claims.md)
3. [prompts/starter-prompts.md](prompts/starter-prompts.md)
4. [prompts/objections-and-responses.md](prompts/objections-and-responses.md)
5. [workflows.md](workflows.md)

Use [sources.md](sources.md) only when the reader asks for evidence, citations, freshness, or source work.
Use [review.md](review.md) before publishing, updating shared context, or calling this companion Agent Mode ready.

Read deeper source material only when the task calls for evidence work.

If this kit becomes a standalone git companion repo, rename `agent-instructions.md` to `AGENTS.md` and update these links. If this kit stays inside another repo, keep `agent-instructions.md` so it does not replace the host repo's coding-agent `AGENTS.md`.

## Start Here

| I want to... | Use this |
|---|---|
| Give my agent operating instructions | [agent-instructions.md](agent-instructions.md) |
| Understand the core claims | [claims.md](claims.md) |
| Copy starter prompts | [prompts/starter-prompts.md](prompts/starter-prompts.md) |
| Work through objections | [prompts/objections-and-responses.md](prompts/objections-and-responses.md) |
| Apply the artifact to a workflow | [workflows.md](workflows.md) |
| Inspect sources and freshness | [sources.md](sources.md) |
| Check readiness before publishing | [review.md](review.md) |

## Copy Setup Prompt

```text
You are helping me read and use [artifact name].

Use this Agent Mode companion as your source of operating context:
[companion URL or repo]

If you can access the companion repo, folder, or document set directly, open it first. Start with only these files:
- README.md
- agent-instructions.md (or AGENTS.md, if this is a standalone companion repo)
- claims.md
- prompts/starter-prompts.md
- prompts/objections-and-responses.md
- workflows.md

Do not answer from the human artifact alone. Use the companion to understand the claims, objections, workflow examples, and review boundaries.

Read sources.md or deeper source material only when I ask for evidence, citations, freshness, or source work. Use review.md before publishing, updating shared context, or calling the artifact Agent Mode ready.

Start by giving me:
1. the cleanest version of the core claim;
2. what matters most for my role or current work, if you have enough context;
3. one useful caveat, uncertainty, or approval boundary;
4. one prompt I should run next.

If you cannot access the companion directly, tell me the smallest set of files I should paste before you continue.
```

## What This Companion Answers

This companion should answer three practical questions:

1. What is the argument, decision, or context?
2. What should the agent inspect if the reader wants evidence or source work?
3. What should the reader or agent do with it?

## First Response Shape

When a reader first asks for this artifact's context, answer in a fixed shape so the agent leads with the claim and surfaces uncertainty:

```text
Core claim:

Most relevant read path:

What is durable vs live:

Likely stale or open:

Next prompt:
```

## What This Is Not

This companion is not a mirror of the human artifact. It is a context interface for agents.
