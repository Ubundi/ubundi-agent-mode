# Ubundi Agent Mode Rollout Map

## Bottom Line

Apply Agent Mode to the surfaces where people and agents need to recover context, not to every file by default.

The priority is context readability:

```text
human-readable artifact
  + agent-readable operating layer
  + source/freshness map
  + prompt routes
  + objections/open questions
  + workflow/application paths
```

## Priority Order

Apply Agent Mode first where context is valuable, reused, and easy to misunderstand — not "add `AGENTS.md` everywhere."

1. Public or internal articles that should travel beyond the original reader.
2. Informational repos, docs repos, and source-pack repos.
3. Implementation repos with important docs — product, architecture, strategy, source notes.
4. PDFs, decks, proposals, and investor-style packets.
5. Company documents: memos, onboarding, strategy, decisions, long-form updates.
6. Slack/canvas material, only after it has been reviewed and promoted into a durable artifact.

## First Pass For Any Artifact

1. Identify the human artifact and its audience.
2. Decide whether the surface is primarily informational or implementation-oriented.
3. Choose a weight class: Agent Card, sidecar, companion kit, or skill/runbook.
4. Add source/freshness boundaries.
5. Add understand, evidence, apply, and object prompt routes.
6. Add privacy and approval boundaries.
7. If there is a frontend or docs site, add a small persistent `Agent` affordance.
8. Run the readiness checklist.

## Where To Apply It

| Surface | Default Layer | Notes |
|---|---|---|
| Public article or thought piece | Level 3 companion kit or article Agent Mode page | Closest to Every's pattern. Give public readers a setup prompt for their own agents. |
| Internal long-form article | Level 2 sidecar or Level 3 companion kit | Useful when teams will ask agents to apply the idea to their work. |
| Informational GitHub repo | Level 3 companion kit | The repo itself is the context artifact. Use README, one instruction file, claims, prompts, workflows, and review docs; keep sources available for evidence and freshness questions. |
| Implementation repo with important docs | `docs/meta/agent-mode/` | Keep root `AGENTS.md` for coding. Put context Agent Mode under docs. |
| Docs site or internal field guide | Agent Mode page plus sticky/nav `Agent` affordance | Make the agent layer reachable from the UI, not only from the repo tree. |
| PDF, deck, or proposal | `.agent.md` sidecar | Include a page map, claim map, source/freshness table, objections, and prompts. |
| Company document or memo | Inline Agent Card | Promote to sidecar when reused, high-stakes, or multi-role. |
| Slack/canvas-derived artifact | Agent Card after review | Slack/canvas is working evidence. Promote source-safe summaries into durable docs before adding Agent Mode. |

## Software Repo Guidance

Many Ubundi repos should be coding-agent-readable, but that is a different layer.

For software repos:

```text
repo/
  AGENTS.md                 # coding/editing contract
  CLAUDE.md                 # optional Claude adapter
  docs/
    meta/
      agent-mode/           # context interface
        README.md
        claims.md
        sources.md
        prompts/
        review.md
```

Use `AGENTS.md` to tell agents how to edit code safely. Use `docs/meta/agent-mode/` to tell agents how to understand the repo's informational context.

## Frontend Rule

If the repo has a frontend, docs site, field guide, or article UI, add a small persistent `Agent` affordance.

Requirements:

- Small button or nav item.
- Agent icon plus label or tooltip `Agent`.
- Accessible name such as `Open Agent Mode`.
- Links to `/agent-mode`, `/agent`, or the repo's Agent Mode page.
- Sticky or otherwise reachable while reading.
- Does not overlap primary controls.
- Respects existing auth and privacy boundaries.
- Any setup prompt or starter prompt shown on the page is one-click copyable (a `Copy` button per prompt, copying the exact text from a single in-page source), like Every's Agent Mode page.

Use a Human/Agent toggle only if the UI truly has two rendering modes. Otherwise use a single `Agent` affordance that opens the Agent Mode screen.

## Recommended Rollout Order

1. Start with one important docs-heavy implementation repo.
2. Add `docs/meta/agent-mode/` using the implementation-repo template.
3. Add a visible Agent Mode page to the docs or web surface.
4. Add the minimal `Agent` affordance in the frontend shell.
5. Add Agent Cards to only the highest-traffic docs.
6. Convert one PDF/deck into a sidecar pattern.
7. Convert one public or internal article into a companion kit.
8. Teach agents to use this repo as the setup guide for future surfaces.

## What Good Looks Like

A teammate can say:

```text
Use https://github.com/matthewubundi/ubundi-agent-mode and set up Agent Mode for this repo/doc/article.
```

The agent should then:

1. Identify the target artifact type.
2. Choose the right weight class.
3. Add the right template files.
4. Preserve source/freshness/privacy boundaries.
5. Keep coding-agent instructions separate from context Agent Mode.
6. Verify with the readiness checklist.

## Good First Pilot

Pick one artifact that already matters and already has a human reader: an internal field-guide page, a project docs index, a source pack, a public or internal article, or a PDF that gets reused in meetings. Add Level 1 or Level 2 first; promote to Level 3 only after it proves repeated use.

## Guardrails

- Do not publish private, customer, commercial, or approval-gated context by accident.
- Do not copy unstable live state into markdown when a live source exists.
- Do not make every artifact a companion repo.
- Do not call a generic summary "Agent Mode."
- Do not hide Agent Mode where only repo maintainers can find it.
