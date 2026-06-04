# Ubundi Agent Mode

Ubundi Agent Mode is a standard for making important information surfaces readable by humans and usable by agents.

The human artifact still matters: article, PDF, company document, source pack, project page, docs folder, or information repo. Agent Mode adds a small operating layer so a reader's agent can quickly understand the claims, source basis, freshness, objections, workflows, review boundaries, and useful next prompts.

The goal is simple: a human should be able to give an artifact plus its Agent Mode layer to their own agent and get a better answer than if they pasted the human artifact alone.

The spine underneath it all: **a human frames the problem, the agent executes against good context, an expert reviews, and the learning is saved so it compounds.** Agent Mode is the layer that makes that loop fast.

This repo is built to travel: clone it, point an agent at it, and set up Agent Mode for your own surface in minutes. It works for Ubundi audiences and for outside teams that want the same pattern for their own repos, documents, PDFs, articles, source packs, decks, or other context-heavy artifacts.

It also dogfoods its own standard — see [claims.md](claims.md), [prompts/](prompts), and [review.md](review.md) for the repo treated as its own Level 3 companion.

## Start Here

Read these first:

1. [AGENTS.md](AGENTS.md) - how agents should use and extend this repo.
2. [docs/standard.md](docs/standard.md) - the core standard and weight classes.
3. [docs/artifact-chooser.md](docs/artifact-chooser.md) - pick the right Agent Mode layer for the artifact you have.
4. [docs/format-guide.md](docs/format-guide.md) - concrete layouts for repos, PDFs, docs, articles, source packs, decks, and work papers.
5. [templates/](templates) - reusable Agent Cards, sidecars, companion kits, and implementation-repo templates.
6. [sources/every-after-automation.md](sources/every-after-automation.md) - source note for the Every pattern this adapts.

Use [docs/ubundi-rollout-map.md](docs/ubundi-rollout-map.md) only when planning an Ubundi rollout or adapting the standard across a team. It is not required for a public first run.

## The Core Distinction

There are two different kinds of agent readability:

| Type | Job | Typical Surface |
|---|---|---|
| Coding-agent-readable | Helps Codex, Claude, or another coding agent safely change a repo. | `AGENTS.md`, `CLAUDE.md`, exact commands, architecture notes, tests, branch rules. |
| Context-agent-readable | Helps a reader's agent extract, verify, apply, and question the meaning of an artifact. | Agent Card, sidecar, companion workflow kit, claim map, source/freshness map, prompt routes. |

This repo is about context-agent readability.

Root `AGENTS.md` files still matter in software repos, but they are not the whole Agent Mode pattern. If a repo is mostly code, keep root `AGENTS.md` as the coding/editing contract and put the context layer under `docs/meta/agent-mode/`, `docs/agent-mode.md`, or a sidecar next to the informational document.

## Copy Setup Prompt

Paste this into an agent when you want it to use this repo to set up Agent Mode for another artifact:

```text
You are helping me make an information surface context-readable for agents using Ubundi Agent Mode.

Use this repo as your setup guide:
https://github.com/matthewubundi/ubundi-agent-mode

Read first:
- README.md
- AGENTS.md
- docs/standard.md
- docs/artifact-chooser.md
- docs/format-guide.md
- templates/agent-card.md
- templates/sidecar.agent.md
- checklists/agent-mode-readiness.md

If the target is an implementation repo, keep root AGENTS.md for coding-agent behavior and put the context Agent Mode layer under docs/meta/agent-mode/ or the nearest docs/source surface.

If the target is a PDF, article, company document, source pack, deck, work paper, docs folder, or informational repo, choose the smallest useful Agent Mode layer: Agent Card, sidecar, or companion workflow kit.

If you cannot access this repo directly, say so and tell me to paste README.md, docs/standard.md, docs/artifact-chooser.md, and the one template that matches my target — do not guess the standard from memory.

Start by giving me:
1. the cleanest version of what the target artifact is for;
2. which Agent Mode weight class it needs and why;
3. the exact files or sections you would add;
4. the source/freshness and privacy boundaries to preserve;
5. one implementation prompt I should run next.
```

## Repo Map

| Path | Use For |
|---|---|
| [docs/standard.md](docs/standard.md) | Core principles, scope, weight classes, prompt routes, and guardrails. |
| [docs/artifact-chooser.md](docs/artifact-chooser.md) | Public-first router for choosing the right layer for a repo, document, PDF, article, deck, source pack, or work paper. |
| [docs/format-guide.md](docs/format-guide.md) | Exact shapes for GitHub repos, implementation repos, PDFs, company documents, articles, source packs, decks, and work papers. |
| [docs/every-pattern.md](docs/every-pattern.md) | What to learn from Every's `After Automation` Agent Mode pattern. |
| [docs/ubundi-rollout-map.md](docs/ubundi-rollout-map.md) | Optional Ubundi/team rollout planning map. Not required for outside users setting up one artifact. |
| [templates/agent-card.md](templates/agent-card.md) | Inline Agent Card template. |
| [templates/sidecar.agent.md](templates/sidecar.agent.md) | Sidecar template for a clean human artifact. |
| [templates/companion-kit/](templates/companion-kit) | Every-shaped companion repo/folder template. |
| [templates/implementation-repo/](templates/implementation-repo) | Template for adding Agent Mode to docs inside a software repo. |
| [templates/pdf-sidecar.agent.md](templates/pdf-sidecar.agent.md) | PDF sidecar template. |
| [templates/deck-sidecar.agent.md](templates/deck-sidecar.agent.md) | Deck, proposal, and packet sidecar template. |
| [templates/company-document-agent-card.md](templates/company-document-agent-card.md) | Company document Agent Card template. |
| [templates/article-agent-mode.md](templates/article-agent-mode.md) | Article Agent Mode page template. |
| [checklists/agent-mode-readiness.md](checklists/agent-mode-readiness.md) | Review checklist before calling something Agent Mode ready. |
| [claims.md](claims.md), [prompts/](prompts), [review.md](review.md) | This repo dogfooded as its own Level 3 companion kit. |
| [sources/](sources) | Source notes and attribution. |
| [examples/](examples) | Applied patterns and internal pattern-source notes. |

Most root-level files are not on the Start Here path on purpose. `claims.md`, `prompts/`, `review.md`, and `sources/` are this repo treated as its own Level 3 companion kit (the worked example of the shape you set up elsewhere). `index.html` and [DESIGN.MD](DESIGN.MD) are the Agent Mode site and its design contract — read DESIGN.MD before any frontend work. For setting up Agent Mode on a new artifact, follow Start Here and the templates; reach for the rest only when dogfooding, building the site, or auditing.

## Internal Pattern Source

An internal Ubundi implementation repo helped shape this standard end-to-end. The public templates here are the source-safe, reusable version of the patterns it surfaced — red-flags stop-rules, the source-class table, durable-vs-live routing, the persistent `Agent` affordance, and the canonical-source comment that keeps markdown and web setup prompts in sync. See [examples/reference-implementation.md](examples/reference-implementation.md). The reference repo is internal, so treat it as pattern background rather than public proof.

## Source Basis

This standard is inspired by Every's `After Automation` article and companion Agent Mode repo:

- [Dan Shipper: After Automation](https://every.to/p/after-automation)
- [EveryInc/after-automation-agent-mode](https://github.com/EveryInc/after-automation-agent-mode)

This repo adapts the pattern to Ubundi context. It does not mirror the full Every article or PDF.
