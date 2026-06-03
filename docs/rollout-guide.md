# Ubundi Agent Mode Rollout Guide

## Bottom Line

Apply Agent Mode first where context is valuable, reused, and easy to misunderstand.

The rollout is not "add `AGENTS.md` everywhere." The rollout is "make important context easier for agents to read, verify, apply, and challenge."

## Priority Order

1. Public or internal articles that should travel beyond the original reader.
2. Informational repos, docs repos, and source-pack repos.
3. Implementation repos with important docs, especially product, architecture, strategy, and source notes.
4. PDFs, decks, proposals, and investor-style packets.
5. Company documents: memos, onboarding docs, strategy docs, decision docs, long-form updates.
6. Slack/canvas material after it has been reviewed and promoted into a durable artifact.

## First Pass For Any Artifact

1. Identify the human artifact and its audience.
2. Decide whether the surface is primarily informational or implementation-oriented.
3. Choose a weight class: Agent Card, sidecar, companion kit, or skill/runbook.
4. Add source/freshness boundaries.
5. Add understand, evidence, apply, and object prompt routes.
6. Add privacy and approval boundaries.
7. If there is a frontend or docs site, add a small persistent `Agent` affordance.
8. Run the readiness checklist.

## Implementation Repo Pattern

Use this when the repo is software but the docs carry important context:

```text
repo/
  AGENTS.md
  CLAUDE.md
  docs/
    meta/
      agent-mode/
        README.md
        claims.md
        sources.md
        prompts/
          starter-prompts.md
          objections-and-responses.md
        review.md
  web/
    agent-mode.html
```

Root `AGENTS.md` remains the coding-agent contract. The Agent Mode kit lives in the docs/source surface.

## Informational Repo Pattern

Use this when the repo itself is the context artifact:

```text
repo/
  README.md
  AGENTS.md
  agent-instructions.md
  claims.md
  prompts/
    starter-prompts.md
    objections-and-responses.md
  workflows.md
  sources.md
  review.md
```

## Review Questions

Before broad rollout, ask:

- Does this save a future reader or agent from reconstructing context?
- Does it make uncertainty more visible?
- Does it avoid leaking private context?
- Does it create a useful prompt route for real work?
- Is the maintenance cost justified by reuse?

## Good First Pilot

Pick one artifact that already matters and already has a human reader:

- an internal field-guide page;
- a project docs index;
- a source pack;
- a public or internal article;
- a PDF that gets reused in meetings.

Add Level 1 or Level 2 first. Promote to Level 3 only after the artifact proves repeated use.
