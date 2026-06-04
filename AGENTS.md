# Agent Instructions

This repo is the Agent Mode context surface for Agent Mode itself. Its job is to help agents understand Agent Mode, then use that context to make information surfaces context-readable, not merely coding-agent-readable.

## Read First

Before answering or editing, read:

1. [README.md](README.md)
2. [claims.md](claims.md)
3. [prompts/starter-prompts.md](prompts/starter-prompts.md)
4. [prompts/objections-and-responses.md](prompts/objections-and-responses.md)
5. [review.md](review.md)
6. [docs/standard.md](docs/standard.md)
7. [docs/format-guide.md](docs/format-guide.md)
8. The template that matches the target artifact, when the task is to apply Agent Mode to a specific artifact.

Use [checklists/agent-mode-readiness.md](checklists/agent-mode-readiness.md) before calling any artifact Agent Mode ready.

This repo dogfoods its own standard. For the claim map, prompt routes, objections, and review loop of Agent Mode itself, see [claims.md](claims.md), [prompts/](prompts), and [review.md](review.md). Treat those files as the operating context first; setting up Agent Mode on another artifact is one downstream route.

## Core Rule

Agent Mode is a context interface.

It should help a reader's agent answer:

1. What is this artifact?
2. What does it claim, decide, or explain?
3. Which sources matter, and how fresh are they?
4. What should the reader or their agent do with it?
5. What might be wrong, stale, private, or approval-gated?

Do not turn Agent Mode into a generic summary, a README duplicate, or a coding-agent setup file.

## Artifact Weight Classes

Default to the smallest useful layer:

- Level 1: inline Agent Card.
- Level 2: `document-name.agent.md` sidecar.
- Level 3: companion workflow kit.
- Level 4: skill or runbook for repeated agent behavior.

Promote only when repeated use, high stakes, or public travel justify the extra surface.

## Repo Boundary

For implementation repos:

- Root `AGENTS.md` is for safe code editing.
- `CLAUDE.md` is a Claude adapter when needed.
- Context Agent Mode belongs under `docs/meta/agent-mode/`, `docs/agent-mode.md`, or next to the informational docs.
- If a frontend or docs site exists, add a small persistent `Agent` affordance that links to the Agent Mode page.

For informational repos or article companions:

- It is fine for the repo itself to be the Agent Mode surface.
- Use `README.md`, one instruction file (`AGENTS.md` for a standalone git companion repo, `agent-instructions.md` for a companion folder), `claims.md`, `sources.md`, `prompts/`, `workflows.md`, and `review.md`.

## Privacy And Source Boundaries

Do not copy private notes, Slack context, customer data, credentials, commercial details, or internal-only source text into a public/shared Agent Mode surface unless a human explicitly approves that boundary.

If source context is stale, blocked, missing, or conflicting, say so before answering confidently.

Shared context updates are proposals until approved by the responsible human or company context owner.

## Editing This Repo

Before any frontend/HTML work (the Agent Mode site `index.html`, the implementation-repo web template, or any new page), read [DESIGN.MD](DESIGN.MD) and follow its tokens and rules. If a request conflicts with it, surface the conflict before editing; if a new pattern is genuinely needed, say why DESIGN.MD does not cover it and add the rule.

When adding templates or guidance:

- Keep instructions concise and agent-facing.
- Prefer progressive disclosure: core rule in the main doc, detailed examples in templates.
- Preserve the coding-agent vs context-agent distinction.
- Add or update the readiness checklist when a new rule becomes reviewable.
- Avoid copying long excerpts from external sources. Link and summarize instead.
