# Ubundi Agent Mode

Ubundi Agent Mode is a standard for making important information surfaces readable by humans and usable by agents.

The human artifact still matters: article, PDF, company document, source pack, project page, docs folder, or information repo. Agent Mode adds a small operating layer so a reader's agent can quickly understand the claims, source basis, freshness, objections, workflows, review boundaries, and useful next prompts.

The goal is simple: a human should be able to give an artifact plus its Agent Mode layer to their own agent and get a better answer than if they pasted the human artifact alone.

The spine underneath it all: **a human frames the problem, the agent executes against good context, an expert reviews, and the learning is saved so it compounds.** Agent Mode is the layer that makes that loop fast.

This repo is built to be read with an agent. Point your agent at it first to understand Agent Mode as a context standard: what it is, why it exists, what claims it makes, where it can fail, and how to apply it. Once that context is loaded, the same agent can help you make another repo, document, PDF, article, deck, source pack, or work paper Agent Mode-ready.

It also dogfoods its own standard — see [claims.md](claims.md), [prompts/](prompts), and [review.md](review.md) for the repo treated as its own Level 3 companion.

## Start Here

Read these first:

1. [AGENTS.md](AGENTS.md) - how agents should use and extend this repo.
2. [claims.md](claims.md) - the claim map for Agent Mode itself.
3. [prompts/starter-prompts.md](prompts/starter-prompts.md) - routes for understanding, evidence, application, and objection.
4. [prompts/objections-and-responses.md](prompts/objections-and-responses.md) - the standard's strongest objections and red-team prompt.
5. [review.md](review.md) - answer-quality and readiness gates.
6. [docs/standard.md](docs/standard.md) - the core standard and weight classes.
7. [docs/artifact-chooser.md](docs/artifact-chooser.md) - pick the right Agent Mode layer for the artifact you have.
8. [docs/format-guide.md](docs/format-guide.md) - concrete layouts for repos, PDFs, docs, articles, source packs, decks, and work papers.
9. [templates/](templates) - reusable Agent Cards, sidecars, companion kits, and implementation-repo templates.

Read [sources/every-after-automation.md](sources/every-after-automation.md) only when you want the attribution and source basis for the Every pattern this adapts.

Use [docs/ubundi-rollout-map.md](docs/ubundi-rollout-map.md) only when planning an Ubundi rollout or adapting the standard across a team. It is not required for a public first run.

## The Core Distinction

There are two different kinds of agent readability:

| Type | Job | Typical Surface |
|---|---|---|
| Coding-agent-readable | Helps Codex, Claude, or another coding agent safely change a repo. | `AGENTS.md`, `CLAUDE.md`, exact commands, architecture notes, tests, branch rules. |
| Context-agent-readable | Helps a reader's agent extract, verify, apply, and question the meaning of an artifact. | Agent Card, sidecar, companion workflow kit, claim map, source/freshness map, prompt routes. |

This repo is about context-agent readability.

Root `AGENTS.md` files still matter in software repos, but they are not the whole Agent Mode pattern. If a repo is mostly code, keep root `AGENTS.md` as the coding/editing contract and put the context layer under `docs/meta/agent-mode/`, `docs/agent-mode.md`, or a sidecar next to the informational document.

## Use This Repo With Your Agent

Paste this into an agent when you want it to understand Agent Mode from this repo:

```text
You are reading the Ubundi Agent Mode repo as the Agent Mode context surface for Agent Mode itself.

Use this GitHub repo:
https://github.com/Ubundi/ubundi-agent-mode

Use the repo to understand:
- what Agent Mode is;
- why it exists;
- the distinction between coding-agent readability and context-agent readability;
- the weight classes;
- source, freshness, privacy, and review boundaries;
- objections and failure modes;
- how to apply the pattern to another artifact after you understand it.

Read first:
- README.md
- AGENTS.md
- claims.md
- prompts/starter-prompts.md
- prompts/objections-and-responses.md
- review.md
- docs/standard.md
- docs/format-guide.md

Do not answer from README.md alone. Treat claims.md as the claim map, prompts/ as the operating routes, and review.md as the quality gate. Read sources/ only when I ask for attribution, evidence, or freshness work.

If you cannot access this repo directly, say so and tell me to paste README.md, AGENTS.md, claims.md, prompts/starter-prompts.md, prompts/objections-and-responses.md, review.md, docs/standard.md, and docs/format-guide.md. Do not guess the standard from memory.

Start by explaining Agent Mode back to me in practical terms. Then ask whether I want to understand it, inspect the evidence, apply it to an artifact, or pressure-test it.
```

After your agent has that context, use one of these routes:

| Route | Use When | Read Next |
|---|---|---|
| Learn Agent Mode | You want the concept, claims, boundaries, and failure modes. | `claims.md`, `docs/standard.md`, `prompts/`, `review.md` |
| Apply Agent Mode | You want to make a specific artifact Agent Mode-ready. | `docs/artifact-chooser.md`, `docs/format-guide.md`, matching `templates/`, checklist |
| Audit Agent Mode | You want to review whether an existing layer is good enough. | `checklists/agent-mode-readiness.md`, `review.md`, relevant template |

## Apply It To Another Artifact

Paste this into an agent after it understands Agent Mode, or when you already know you want to apply the standard:

```text
You are helping me make an information surface context-readable for agents using Ubundi Agent Mode.

Use this repo as the context source for Agent Mode:
https://github.com/Ubundi/ubundi-agent-mode

Read first:
- README.md
- AGENTS.md
- claims.md
- prompts/starter-prompts.md
- prompts/objections-and-responses.md
- review.md
- docs/standard.md
- docs/artifact-chooser.md
- docs/format-guide.md
- templates/agent-card.md
- templates/sidecar.agent.md
- checklists/agent-mode-readiness.md

If the target is an implementation repo, keep root AGENTS.md for coding-agent behavior and put the context Agent Mode layer under docs/meta/agent-mode/ or the nearest docs/source surface.

If the target is a PDF, article, company document, source pack, deck, work paper, docs folder, or informational repo, choose the smallest useful Agent Mode layer: Agent Card, sidecar, or companion workflow kit.

If you cannot access this repo directly, say so and tell me to paste README.md, AGENTS.md, claims.md, prompts/starter-prompts.md, prompts/objections-and-responses.md, review.md, docs/standard.md, docs/artifact-chooser.md, docs/format-guide.md, and the one template that matches my target. Do not guess the standard from memory.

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
| [docs/research-application-roadmap.md](docs/research-application-roadmap.md) | How to apply the local research memo to confirm, tighten, and roadmap Agent Mode improvements. |
| [docs/liveness-protocol.md](docs/liveness-protocol.md) | Contract for live-source routes, proof values, unavailable-source behavior, and stop rules. |
| [docs/security-boundaries.md](docs/security-boundaries.md) | Protocol for exposure labels, runtime enforcement, tool boundaries, and boundary-safety review. |
| [docs/evaluation.md](docs/evaluation.md) | Manual rubric for comparing artifact-only output with artifact-plus-Agent-Mode output. |
| [docs/llms-txt-alignment.md](docs/llms-txt-alignment.md) | Optional discovery guidance for linking public Agent Mode pages from `llms.txt`-style indexes. |
| [docs/ubundi-rollout-map.md](docs/ubundi-rollout-map.md) | Optional Ubundi/team rollout planning map. Not required for outside users setting up one artifact. |
| [schemas/agent-mode-v1.schema.json](schemas/agent-mode-v1.schema.json) | Draft metadata schema for Agent Mode frontmatter and future validation. |
| [bin/ubundi-lint](bin/ubundi-lint) | Lightweight local linter for metadata, routes, liveness-route shape, and obvious bloat. |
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

`claims.md`, `prompts/`, `review.md`, and `sources/` are this repo treated as its own Level 3 companion kit. They are part of the main read path because the repo should teach Agent Mode before it asks an agent to apply the pattern elsewhere. `index.html` and [DESIGN.MD](DESIGN.MD) are the Agent Mode site and its design contract — read DESIGN.MD before any frontend work. For applying Agent Mode to a new artifact, use the Apply route above and the matching templates.

## Internal Pattern Source

An internal Ubundi implementation repo helped shape this standard end-to-end. The public templates here are the source-safe, reusable version of the patterns it surfaced — red-flags stop-rules, the source-class table, durable-vs-live routing, the persistent `Agent` affordance, and the canonical-source comment that keeps markdown and web context prompts in sync. See [examples/reference-implementation.md](examples/reference-implementation.md). The reference repo is internal, so treat it as pattern background rather than public proof.

## Source Basis

This standard is inspired by Every's `After Automation` article and companion Agent Mode repo:

- [Dan Shipper: After Automation](https://every.to/p/after-automation)
- [EveryInc/after-automation-agent-mode](https://github.com/EveryInc/after-automation-agent-mode)

This repo adapts the pattern to Ubundi context. It does not mirror the full Every article or PDF.
