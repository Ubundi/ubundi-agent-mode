# Ubundi Agent Mode Format Guide

## Bottom Line

Agent Mode works when it gives a reader's agent more than a document. It gives the agent a companion operating layer: setup prompt, read-first path, claim map, evidence routes, objections, workflow examples, and source boundaries.

Use this guide for GitHub repos, implementation-repo docs, PDFs, decks, company documents, articles, source packs, and work papers.

## Shared Requirements

Every Agent Mode surface should answer five questions:

1. What is this artifact?
2. What does it claim or decide?
3. What sources does it rest on, and how fresh are they?
4. What should the reader or their agent do with it?
5. What might be wrong, stale, private, or approval-gated?

Required pieces:

- Metadata: schema version, artifact type, exposure, access assumption, freshness, owner/reviewer, and supported routes.
- Clear human artifact.
- First-use setup prompt.
- Read-first path.
- Short claim map.
- Prompt routes for understanding, evidence, application, and objection.
- Source/freshness boundary.
- Review loop naming what can be used directly and what remains proposed.

## Format Choice

| Artifact Type | Default Agent Mode Surface | Use When |
|---|---|---|
| Informational GitHub repo or companion repo | Level 3 companion workflow kit | The repo mainly carries context, article support, source packs, or docs. |
| Implementation GitHub repo with important docs | `docs/meta/agent-mode/README.md`, `docs/agent-mode.md`, or `docs/INDEX.agent.md` plus normal root `AGENTS.md` | Agents need to understand repo meaning, but root `AGENTS.md` remains the coding contract. |
| PDF | `.agent.md` sidecar or linked companion kit | The PDF should stay polished for humans, but agents need page maps, claims, and source boundaries. |
| Deck, proposal, or packet | `.agent.md` sidecar | The slides should stay presentation-ready, but agents need slide maps, claims, source boundaries, and review prompts. |
| Company document | Inline `## Agent Card`; sidecar for high-stakes docs | Google Docs, Word docs, memos, strategy docs, onboarding docs, updates, and decision surfaces. |
| Public or internal article | Agent Mode page or companion repo | A reader may bring their own agent and should get better context than from article prose alone. |

Default to the smallest useful layer. Promote only when repeated use earns the extra surface.

For a quick first decision, use [artifact-chooser.md](artifact-chooser.md).

## Informational GitHub Repo

Use this for informational repos, docs repos, public source packs, and article companion repos.

```text
repo-name-agent-mode/
  README.md
  AGENTS.md or agent-instructions.md
  claims.md
  prompts/
    starter-prompts.md
    objections-and-responses.md
  workflows.md
  sources/
    public-sources.md
  review.md
```

`README.md` should include:

- what human artifact this repo supports;
- who the intended readers and agents are;
- what small set of files to read first;
- what files to read only for deeper evidence, citation, freshness, or review work;
- a copy-paste setup prompt;
- the first response the reader's agent should return.

Use one instruction file per companion. For a standalone git companion repo, prefer `AGENTS.md` so coding and research agents find the operating frame immediately. For a companion folder copied into another repo, use `agent-instructions.md` so it does not collide with the host repo's root coding contract. Do not ship both for the same surface.

The first-run path should usually mirror Every's bounded companion route: README, agent instructions, claims, starter prompts, objection prompts, and workflow examples. Source maps and deeper source folders should stay available without becoming the first response.

### GitHub Setup Prompt

```text
You are helping me read and use this GitHub context surface:
[repo or docs URL]

Use the Agent Mode files as your operating frame. Start with README.md and the listed read-first files. Do not answer from the repo tree alone, and do not treat root AGENTS.md coding instructions as the whole context layer.

If you cannot access the repo or its live data surfaces, say so and tell me the smallest set of files to paste. Do not guess current-state answers.

Start by giving me:
1. the cleanest version of the core claim or purpose;
2. the files that matter most for understanding the context;
3. what is fresh, stale, missing, or approval-gated;
4. one prompt I should run next.
```

## Implementation Repo With Context Docs

Use this when the repo is mostly software, but the docs carry important company or product context.

```text
repo/
  AGENTS.md
  CLAUDE.md
  docs/
    INDEX.md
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
    shared-shell.*    # add persistent Agent affordance when frontend exists
```

Jobs:

- `AGENTS.md`: how a coding agent should safely change the repo.
- `CLAUDE.md`: Claude-specific adapter, if used.
- `docs/meta/agent-mode/README.md`: how a reader's agent should understand and use the repo's informational docs.
- `claims.md`: short claim map with best source homes and overclaim boundaries.
- `sources.md`: source classes, freshness rules, current-state routes, and citation boundaries.
- `prompts/`: starter, application, evidence, and objection prompts.
- `review.md`: answer-quality gates and update boundaries.
- `web/agent-mode.html`: optional human-visible page exposing setup prompt and read path.

Do not call the whole repo Agent Mode just because agents can code in it. Agent Mode lives where context lives.

If live values live outside markdown, route agents to the live source instead of copying unstable values into the companion kit. Assume the intended agents can reach that source (an internal repo assumes internal readers' agents have access). Only when they genuinely cannot — a credentialed system, or a public reader's agent — say so instead of falling back to stale markdown.

Keep one canonical home for the setup prompt and read path. The `docs/meta/agent-mode/README.md` is the source of truth; if `web/agent-mode.html` also shows them, generate it from the README or have it point to the README. Do not maintain two hand-edited copies — they drift.

Keep the read-first path short: repo README, docs index, `claims.md`, starter prompts, objection prompts, and review boundaries. Route to `sources.md` only when the reader asks for evidence, citations, freshness, or source work, unless the first task is explicitly an evidence audit.

## Frontend Discovery Affordance

If the repo has a frontend, docs site, internal field guide, or public article UI, Agent Mode should be reachable without knowing the repo tree.

Add a minimal persistent affordance to the shared frontend shell:

- Use an agent icon plus the label or tooltip `Agent`.
- Link to the Agent Mode page, such as `/agent-mode`, `/agent`, or `web/agent-mode.html`.
- Keep it small, sticky, and always reachable while reading: bottom-center, bottom-right, or in the existing sticky nav depending on the product shell.
- Use existing design tokens and icon libraries.
- Make it keyboard accessible, screen-reader labeled, mobile safe-area aware, and non-overlapping with primary controls.
- Respect the same auth, privacy, and access boundaries as the page it opens.

A home-page tile or a single nav entry makes Agent Mode *discoverable* but not *persistent*. If the goal is reach-while-reading, use a sticky/floating affordance, or a nav item that renders on every reading page — not only a landing-page tile.

Do not hide Agent Mode only in a footer, README, search index, or deep docs tree. Do not use a large marketing card. Do not show a Human/Agent toggle unless the UI truly has two rendering modes; otherwise use a single `Agent` affordance that opens the Agent Mode screen.

For public docs sites, optional programmatic discovery can point to the same Agent Mode page from an `llms.txt`-style index. See [llms-txt-alignment.md](llms-txt-alignment.md). Treat that as discovery only; it does not replace the visible affordance or the site's access controls.

## PDF Format

Keep the PDF polished. Put the agent-operating layer beside it.

```text
document-name.pdf
document-name.agent.md
sources/
  source-map.md
  citations.md
```

The PDF should include a small Agent Mode pointer near the front or end:

```text
Agent Mode:
For agents reading this document, use the companion file:
[sidecar or companion URL]
```

The sidecar should include:

- page map;
- core claims;
- source/freshness table;
- citation and quote boundaries;
- strongest objections and open questions;
- prompts for summary, evidence inspection, and application;
- privacy and customer/commercial boundaries.

### PDF Setup Prompt

```text
You are helping me read and use this PDF:
[PDF URL or file path]

Use the Agent Mode sidecar as your operating frame:
[sidecar URL or file path]

Do not summarize from the PDF alone. First use the page map, claims, source/freshness notes, objections, and review boundaries.

If you cannot open the PDF or its sidecar, say so and tell me what to paste. Do not guess.

Start by giving me:
1. the cleanest version of the PDF's core claim;
2. the page ranges that matter most for my goal;
3. the strongest stale assumption or evidence gap;
4. one next prompt to run.
```

## Company Document Format

Use this for Google Docs, Word docs, internal memos, strategy docs, onboarding docs, project updates, decision memos, long-form Slack/canvas digests, and reusable work papers.

Default to an inline Agent Card. Use a sidecar when the document is high-stakes, reused across roles, or should stay clean for human readers.

```markdown
## Agent Card

**Core point:**

**Why it matters now:**

**Changed context:**

**Affected workflows / owners:**

**Sources / freshness:**

**First prompt to run:**

**Prompts to run:**
1. Summarize this for my role and current priorities.
2. What should change in my tasks, docs, or decisions?
3. What is the strongest objection, risk, or stale assumption?
4. What shared context update would you propose, if any?

**Boundaries:**
- Private notes stay private.
- Shared context updates are proposals until approved.
- If source context is stale, missing, or conflicting, say so before answering.
```

### Company Document Setup Prompt

```text
You are helping me read and use this document:
[document URL or title]

Use its Agent Card or Agent Mode sidecar as your operating frame. If there is no Agent Mode layer, say so and propose the smallest useful Agent Card before giving a confident answer.

Start by giving me:
1. the core decision or claim;
2. who or what workflow is affected;
3. what evidence is fresh, stale, or missing;
4. the next action or review question.
```

## Deck, Proposal, Or Packet Format

Use this for slide decks, proposals, board packets, investor-style packets, meeting handouts, and decision packets.

Keep the deck presentation-ready. Put the agent-operating layer beside it.

```text
deck-name.pdf or deck-name.pptx
deck-name.agent.md
sources/
  source-map.md
```

The sidecar should include:

- slide map;
- core claims, asks, or decisions;
- source/freshness table;
- citation and quote boundaries;
- strongest objections and open questions;
- prompts for summary, evidence inspection, decision support, and follow-up artifacts;
- privacy and customer/commercial boundaries.

### Deck Setup Prompt

```text
You are helping me read and use this deck, proposal, or packet:
[deck URL or file path]

Use the Agent Mode sidecar as your operating frame:
[sidecar URL or file path]

Do not answer from the slides alone. First use the slide map, claims, source/freshness notes, objections, and review boundaries.

If you cannot open the deck or its sidecar, say so and tell me what to paste. Do not guess.

Start by giving me:
1. the deck's core decision, claim, or ask;
2. the slide ranges that matter most for my goal;
3. the strongest stale assumption or evidence gap;
4. one next prompt to run.
```

## Article Format

This is closest to Every's pattern.

The article should stay elegant. The Agent Mode surface should carry:

- argument map;
- claim/evidence table;
- definitions;
- setup prompt;
- objections and responses;
- workflow prompts;
- source notes;
- review boundaries.

Implementation options:

```text
article-page/
  human article
  Agent button or tab

article-agent-mode/
  README.md
  AGENTS.md or agent-instructions.md
  claims.md
  prompts/
  workflows.md
  sources.md
  review.md
```

### Article Setup Prompt

```text
You are helping me read and use this article:
[article URL]

Use this Agent Mode companion as your operating frame:
[Agent Mode URL or companion repo]

Do not answer from the article alone. Start with the companion README, claims, source notes, prompts, objections, and review criteria. Read the full article or sources only when the task needs deeper evidence.

If you cannot access the companion or the article, say so and tell me what to paste. Do not guess.

Start by giving me:
1. the cleanest version of the article's thesis;
2. what evidence supports it and what remains open;
3. the strongest objection;
4. one way to apply it to my context.
```
