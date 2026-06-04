# Artifact Chooser

Use this page when you have an artifact and need to decide which Agent Mode layer to add.

Start with the smallest layer that lets a reader's agent answer:

1. What is this artifact?
2. What does it claim, decide, or explain?
3. Which sources matter, and how fresh are they?
4. What should the reader or their agent do with it?
5. What might be wrong, stale, private, or approval-gated?

## Quick Choice

| Artifact | Default Layer | Template |
|---|---|---|
| Short update, memo, company doc, Google Doc, Word doc | Level 1 Agent Card | [`templates/agent-card.md`](../templates/agent-card.md) or [`templates/company-document-agent-card.md`](../templates/company-document-agent-card.md) |
| Reusable document, work paper, decision memo, research note | Level 2 sidecar | [`templates/sidecar.agent.md`](../templates/sidecar.agent.md) |
| PDF report, white paper, handout | Level 2 PDF sidecar | [`templates/pdf-sidecar.agent.md`](../templates/pdf-sidecar.agent.md) |
| Deck, proposal, board packet, investor-style packet | Level 2 deck sidecar | [`templates/deck-sidecar.agent.md`](../templates/deck-sidecar.agent.md) |
| Public article or thought piece | Level 3 companion kit or article page | [`templates/article-agent-mode.md`](../templates/article-agent-mode.md) or [`templates/companion-kit/`](../templates/companion-kit/) |
| Informational GitHub repo, docs repo, source pack | Level 3 companion kit | [`templates/companion-kit/`](../templates/companion-kit/) |
| Software repo with important docs | Context kit under docs, plus normal root agent instructions | [`templates/implementation-repo/`](../templates/implementation-repo/) |
| Repeated agent behavior derived from the context | Level 4 skill or runbook | Use only after the context layer has repeated use |

## Promotion Rules

Default to Level 1. Promote only when one of these is true:

- The artifact will travel outside its original meeting, team, or thread.
- Multiple roles need to apply it differently.
- Source freshness, privacy, or approval boundaries matter.
- The human artifact should stay clean, but agents need claims, page maps, prompts, or review gates.
- The same workflow will be repeated enough that a companion kit or skill will save real time.

Size guardrails:

- Level 1 Agent Card: one screen, roughly 150-300 words.
- Level 2 sidecar: usually under 1,500 words unless page, slide, or source maps need more room.
- Level 3 companion kit: only when read-first routing matters; source archives stay out of the first-run path.
- Level 4 skill/runbook: only after repeated agent behavior proves a static context layer is not enough.

## Stop Rules

- Do not create a companion kit for an ordinary note when an Agent Card would work.
- Do not copy the full human artifact into the agent layer.
- Do not publish private, customer, commercial, or approval-gated material into a public layer.
- Do not copy unstable live state into markdown when a live source owns it.
- Do not treat root `AGENTS.md` as the whole context layer for a software repo.
- Do not promote to Level 3 because it feels more complete; promote because review, reuse, public travel, or live-source boundaries require it.

## First Agent Prompt

```text
Use Ubundi Agent Mode to choose the smallest useful layer for my artifact.

Artifact:
[paste link, path, title, or short description]

Start by telling me:
1. the artifact type;
2. the intended readers and agents;
3. the exposure class: public, internal, or private;
4. the recommended weight class and why;
5. the exact template or files to start from;
6. source/freshness/privacy boundaries I should preserve.
```
