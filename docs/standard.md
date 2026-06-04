# Ubundi Agent Mode Standard

## Bottom Line

Ubundi Agent Mode is a standard for making important information surfaces context-readable to agents while keeping them useful to humans.

The document, article, source pack, project page, docs folder, deck, work paper, or information repo stays human-readable first: clear prose, context, decisions, sources, owners, and next actions. Agent Mode adds a small operating layer so a reader's agent can understand what the surface is for, which sources matter, which prompts to run, what review loop applies, and what must not be updated or shared without approval.

The goal is not to make humans write for agents. The goal is to make valuable human context easier for agents to retrieve, apply, stress-test, and compound.

The spine to keep in view: **a human frames the problem, the agent executes against good context, an expert reviews, and the learning is saved so it compounds.** Every layer in this standard exists to make some part of that loop faster or safer.

## Core Distinction

There are two different meanings of "agent-readable." Ubundi Agent Mode is mainly about the second one.

| Type | Job | Typical Surface |
|---|---|---|
| Coding-agent-readable | Helps Codex, Claude, or another coding agent safely change the repo. | `AGENTS.md`, `CLAUDE.md`, exact commands, architecture notes, tests, branch rules. |
| Context-agent-readable | Helps a reader's agent extract, verify, apply, and question the context in a document, article, source pack, project page, docs folder, deck, work paper, or informational GitHub repo. | Agent Card, `*.agent.md` sidecar, companion workflow kit, claim map, source/freshness map, prompt routes. |

Both matter, but they are not the same product. A repo can be coding-agent-readable while still being weak as context for an employee's agent, a customer's agent, or a public reader's agent.

`AGENTS.md` tells agents how to work in a repo. Agent Mode tells agents how to work with the meaning of an information surface.

## Scope Boundary

Use Ubundi Agent Mode only for surfaces whose job is to carry context.

Good targets:

- companion repos for articles or public explanations;
- docs-only repos;
- `docs/` folders, source packs, READMEs, project pages, and research notes inside implementation repos;
- public/internal pages that explain a product, thesis, system, workflow, or decision;
- PDFs, decks, company documents, work papers, onboarding docs, and decision memos.

Do not treat a whole implementation repo as Agent Mode just because agents can code in it. For implementation repos, keep coding-agent instructions in `AGENTS.md` / `CLAUDE.md`, and apply Agent Mode only to the informational docs that a reader's agent should be able to understand.

## Audience, Access, and Exposure

Infer these from where the layer lives, and assume the context the surface implies. Context is needed and should be assumed — over-hedging is its own failure. Do not add fallbacks, disclaimers, or "if you cannot reach this" caveats for access the intended audience plainly has.

- **Intended agents and access.** Read them off the surface. An internal repo or internal docs site assumes internal readers whose agents have repo access — build for that and do not caveat it. Only add explicit no-access handling when the surface genuinely reaches agents that may lack access: public articles, public companion repos, or live data behind a system that even an authorized reader's agent cannot call without credentials.
- **Setup-prompt fallback.** Include a graceful fallback (say so, name what to paste, do not guess) for surfaces that can reach agents without access. For a strictly internal surface where access is assured, a fallback is optional, not required.
- **Exposure.** Classify the surface public, internal, or private, and keep the layer inside that class. An internal surface can name internal and client context freely; the boundary that still matters is external-facing output — the agent should not reproduce client names, costs, or commercial detail in anything that leaves the approved boundary. Agent Mode concentrates a surface's meaning into a few highly extractable files, so the layer's exposure class is the whole story's exposure class.

Every needed a setup-prompt fallback and a public-reader framing because its surface was public. A private internal repo does not — assume the access its readers have, and keep the always-true rule: do not answer from the artifact alone.

Exposure labels guide agent behavior; they are not access control. Public/internal/private separation must still be enforced by the runtime surface: repository permissions, document sharing, filesystem access, connector scopes, gateway rules, or a human approval path. An Agent Mode layer should name the boundary clearly, but it must not pretend markdown can prevent access by itself. Use [`docs/security-boundaries.md`](security-boundaries.md) for the reusable boundary protocol.

## Metadata Contract

Every reusable Agent Mode layer should expose a small metadata block so a future schema, linter, or human reviewer can inspect the same basics.

Required fields:

- schema version: `agent-mode-v1`;
- artifact type;
- exposure: public, internal, or private;
- access assumption;
- freshness;
- owner or reviewer;
- supported routes: understand, evidence, apply, object.

Inline Agent Cards can use a short `Agent Mode metadata` section. Sidecars and standalone Agent Mode pages should use frontmatter when the format supports it.

## Source Basis

Every's `After Automation` companion repo is the model to adapt, not copy wholesale. It gives the reader's agent:

- a short README explaining purpose, setup prompt, and start-here router;
- agent instructions for how to work with the material;
- a short claim map with evidence, unresolved questions, and where to look next;
- starter prompts for understanding, evidence inspection, and workflow application;
- objection prompts that steelman the counterargument before applying the idea;
- case studies or workflows that turn the argument into practical patterns;
- public source notes for deeper inspection;
- a boundary between the companion kit and the full essay/source material.

The companion repo answers three practical questions:

1. What is the argument?
2. What should the agent inspect?
3. What should the reader do with it?

That is the pattern to preserve for Ubundi. Agent Mode should not be a markdown mirror of the human artifact. It should be a context interface that routes the reader's agent toward the right claim, evidence, objection, workflow, and review loop.

## Every-Shaped Companion Kit

When a Ubundi artifact deserves Level 3 treatment, use an Every-shaped companion kit:

```text
artifact-agent-mode/
  README.md
  AGENTS.md or agent-instructions.md
  claims.md
  prompts/starter-prompts.md
  prompts/objections-and-responses.md
  workflows.md or case-studies/workflows.md
  sources.md or sources/public-sources.md
  review.md
```

The README should include a copy-paste setup prompt that tells the reader's agent:

- which human artifact this companion serves;
- which small set of files to read first;
- not to answer from the human artifact alone;
- to read source maps or deeper source material only when the reader asks for evidence, citations, freshness, or source work;
- when to inspect the reader's available workspace before interviewing them;
- a fallback for when the agent cannot access the repo, source, or live data: say so and name the smallest set of files to paste, rather than guessing;
- what first response to return.

For implementation repos, use this shape instead:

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
```

The root `AGENTS.md` stays the coding and editing contract. It can point to `docs/meta/agent-mode/README.md` for context-reading work, but it should not carry the whole prompt kit.

**Naming default:** use `AGENTS.md` for the agent-instructions file in any git repo, since that is the convention coding agents already look for. Use `agent-instructions.md` only in a non-repo companion folder or document set where there is no coding-agent contract for `AGENTS.md` to be confused with. Pick one per surface; do not ship both.

When copying the companion-kit template into a folder inside another repo, keep `agent-instructions.md` so it does not collide with the host repo's coding contract. When turning that kit into a standalone companion repo, rename the file to `AGENTS.md`, update the README links, and keep the instructions focused on context use rather than code editing.

If the repo has a frontend, docs site, or field guide, Agent Mode should also be discoverable from the human UI. Add a minimal persistent `Agent` affordance to the shared shell: a small sticky/floating button or navbar item with an agent icon, accessible label, and link to the Agent Mode page. It should feel quiet, always reachable while reading, and not like a marketing CTA.

**Copyable prompts.** If the frontend displays the setup prompt or any starter/role prompts, each one must be one-click copyable — a `Copy` button per prompt that puts the exact prompt on the clipboard, the way Every's Agent Mode page does. A reader should never have to hand-select prompt text. Copy the full prompt from a single in-page source (so it cannot drift from what is shown), and confirm the copy (e.g. a brief "Copied" state).

## When To Use It

Use Ubundi Agent Mode for information surfaces that future humans or agents will need to understand, reuse, or act on.

Good candidates:

- public or internal articles where a reader may ask their own agent to understand, challenge, or apply the piece;
- internal product or project repos with strategy, architecture, data-engine, source-pack, and project-status docs;
- company-agent current-state summaries, route packets, decision surfaces, and context-pack updates;
- research briefs, evidence audits, vendor/source triage, and technical synthesis;
- reports, work papers, deck prep, docs, and artifact handbacks;
- long-form leadership updates, team updates, postmortems, and decision memos;
- onboarding docs, runbooks, recurring workflow guides, and internal website pages;
- GitHub repos or folders meant primarily to carry context.

Skip it for:

- throwaway Slack replies;
- private notes that should not become shared operating context;
- raw captures that have not been reviewed;
- sensitive commercial/customer material that cannot safely be summarized for agents;
- docs where the next action is obvious and no repeated retrieval is expected.

## Weight Classes

| Level | Use For | Surface | Required Pieces |
|---|---|---|---|
| Level 1: Agent Card | Ordinary important updates and docs. | Inline `## Agent Card` section. | Core point, why it matters, changed context, affected workflows/owners, prompts, boundaries. |
| Level 2: Sidecar | Reusable or higher-stakes docs where the human doc should stay clean. | `document-name.agent.md`. | Agent Card plus claims, source/freshness map, role prompts, review criteria, context-delta rules. |
| Level 3: Companion Workflow Kit | Strategy shifts, source packs, onboarding, product docs, public articles, or workflows reused across roles. | `README.md`, `AGENTS.md` or `agent-instructions.md`, `claims.md`, `prompts/`, `workflows.md`, `sources.md`, `review.md`. | Setup prompt, start-here router, claim map, source notes, objections, workflow examples, review and approval gates. |
| Level 4: Skill / Runbook | Repeatable agent behavior derived from informational context. | `SKILL.md`, repo `AGENTS.md`, or live agent workspace guidance. | Use skill-writing guidance first; keep always-loaded files lean and put procedures in skills/runbooks. |

Default to Level 1. Promote only when repeated use justifies the extra surface.

Size guidance:

- Level 1 should usually fit in one screen or roughly 150-300 words.
- Level 2 should usually stay under 1,500 words unless it includes page or slide maps.
- Level 3 should stay navigable through read-first files and should not force source archives into the first-run path.
- Level 4 should be created only after repeated behavior proves the context layer is not enough.

Promote beyond Level 1 only when repeated use, high stakes, public travel, multi-role use, source freshness, or approval boundaries justify the added surface.

## Standard Prompt Routes

Each Agent Mode surface should support at least these four routes:

| Route | Human Question | Agent Job |
|---|---|---|
| Understand | What is the cleanest version of this? | Extract claims, decisions, affected owners, and current implications. |
| Evidence | What supports this, and what is uncertain? | Check source links, freshness, confidence, missing evidence, and strongest unresolved question. For any current-state value, fetch the live source and show proof of liveness (below). |
| Apply | What should change in my work? | Produce role-specific tasks, doc updates, context deltas, and workflow changes. |
| Object | What might be wrong or risky? | Steelman objections, name failure modes, and propose review/eval criteria. Add at least one concern the layer has not already pre-listed (independent objection, below). |

For Ubundi or another organization, add role-specific routes when useful:

- Executive mode: decision needed, risks, current status, options, and next action.
- Operator mode: workflows, owners, checklists, and handoffs that should change.
- Research mode: claims to verify, source gaps, confidence, and follow-up sources.
- Work mode: artifact to create, destination surface, acceptance criteria, verification.
- Personal-agent mode: what changes for the owner's private tasks/context, with no outward sharing unless approved.

## Two Rules That Make Routes Verifiable

Two failure modes survive an otherwise good Agent Mode layer because a faked answer and a real one look identical. Both rules force the agent to leave evidence, so a human can tell the difference.

### Proof Of Liveness

A current-state answer must show a concrete value fetched from the live source — a count, a row, a status, a timestamp, a named line item — not just cite the endpoint, dashboard, or tracker. Citing the source proves the agent *knew where to look*; quoting a fetched value proves it *actually looked*. An agent that reconstructs a plausible live state from stale markdown produces an answer indistinguishable from a real fetch unless the layer demands the evidence.

This is why the routing rule "answer current-state from the live source" is not enough on its own. Pair every live-source route with a proof-of-liveness requirement, and make the absence of a fetched value a stop-rule in `review.md`. Use [`docs/liveness-protocol.md`](liveness-protocol.md) for the route shape: live source, tool or connector, required proof value, unavailable-source behavior, and stop rule.

### Independent Objection

The objections file primes the agent with pre-listed objections, so an Object answer can be recital — the layer's own skepticism reflected back — rather than independent judgment. Require the Object route to surface at least one failure mode the layer has not already named, and provide a red-team prompt that explicitly forbids reusing the listed objections. This tests whether the layer produces critical thinking or only recall. A kit that can only return its own caveats has not been pressure-tested; it has been read aloud.

## Agent Use Rule

When an agent reads a long-form update, work paper, source pack, project note, or company document:

1. Read the human document first.
2. Look for an inline `## Agent Card`.
3. If there is no card, look for a linked `*.agent.md` sidecar, `docs/agent-mode.md`, or a companion workflow kit with `AGENTS.md` or `agent-instructions.md`.
4. If a companion kit exists, start with its read-first files before opening all source material.
5. Use the Agent Mode layer as the operating frame, not as a replacement for the source.
6. Check source freshness and boundaries before making current-state claims.
7. Produce role-specific output.
8. Treat shared context updates as proposals until the responsible human or context owner approves them.

If no Agent Mode layer exists and the doc is important, suggest the smallest useful Agent Card rather than inventing a heavy companion repo.

## Review Standard

Before treating a document as Agent Mode ready, check:

- Can a reader's agent identify the core claim or decision in under a minute?
- Does it name the source basis and freshness boundary?
- Does it tell the agent what to read first and what to read only for deeper evidence?
- Does the first-run path avoid forcing the agent to read all sources before the reader has a concrete question?
- Does it include understand, evidence, apply, and object prompts?
- Does it name privacy, customer, commercial, or approval boundaries?
- For current-state values, does the layer require proof of liveness — a fetched value, not just a cited source?
- Does the Object route ask for at least one failure mode beyond the layer's own pre-listed objections?
- Would the agent produce better context than if it only saw the human artifact?
- Is the Agent Mode layer smaller and more navigable than the full artifact?
- Does the layer expose the required metadata fields for its weight class?
- Has the human artifact changed since the Agent Mode sidecar, claim map, or source map was reviewed?
- In implementation repos, does root `AGENTS.md` stay separate from the context layer?
- If there is a frontend or docs site, is Agent Mode visible from normal reading pages?
- If the frontend shows the setup prompt or starter prompts, is each one one-click copyable?

## Failure Modes

Avoid:

- treating `AGENTS.md` repo-readiness as the whole of Agent Mode;
- copying the whole human artifact into the agent layer;
- hiding Agent Mode in deep folders with no setup prompt;
- making every note a Level 3 companion kit;
- removing uncertainty to make the artifact sound smoother;
- letting public-facing Agent Mode leak private company context;
- ignoring the surface's audience, access, and exposure — or the opposite, hedging for access the audience plainly has;
- shipping a public or external-reaching setup prompt with no fallback for when the agent cannot reach the source;
- routing current-state questions to a live source the intended agents genuinely cannot reach, without saying so;
- accepting a current-state answer that cites a live source but quotes no fetched value, so a real fetch and a fabricated one look identical;
- treating the Object route as satisfied when the agent only recites the layer's own pre-listed objections instead of finding a new one;
- duplicating the setup prompt across markdown and a web page so the two drift;
- showing prompts on a frontend that a reader has to hand-select instead of copy with one click;
- calling generic summaries "Agent Mode."

The value is changed action, better review, and context that compounds.
