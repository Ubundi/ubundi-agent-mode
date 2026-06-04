# Agent Mode Readiness Checklist

Use this before calling an artifact Agent Mode ready.

## Core

- [ ] The human artifact is clear and still useful without the agent layer.
- [ ] The Agent Mode layer says what artifact it supports.
- [ ] The layer includes required metadata: schema version, artifact type, exposure, access assumption, freshness, owner/reviewer, and supported routes.
- [ ] The reader knows which files or sections to read first.
- [ ] The agent is told not to answer from the human artifact alone when a companion exists.
- [ ] The core claim, decision, or purpose is explicit.
- [ ] The source basis is named.
- [ ] Source freshness, staleness, or uncertainty is visible.
- [ ] Privacy, commercial, customer, or approval boundaries are named.

## Audience, Access, And Exposure

- [ ] The intended agents and their access are inferred from the surface (e.g. internal repo -> internal readers whose agents have repo access). The layer assumes that access rather than caveating it.
- [ ] Current-state routes are reachable by the intended agents. Where they genuinely are not (public surface, or a credentialed system the reader's agent cannot call), the layer says so.
- [ ] Current-state routes require proof of liveness: the answer must quote a value fetched from the live source (count, row, status, timestamp), not merely cite the endpoint. Citing a source is not evidence it was read.
- [ ] Live-source routes name the source, tool or connector, required proof value, unavailable-source behavior, and stop rule.
- [ ] The surface is classified public, internal, or private; the layer stays in that class and constrains only what crosses into external-facing output.
- [ ] Exposure labels are treated as guidance for agents, not access control. Repository, document, connector, gateway, or human approval controls enforce the actual boundary.
- [ ] Public or external-reaching setup prompts include a fallback for inaccessible sources. (Optional for a strictly internal surface where access is assured.)
- [ ] The setup prompt has one canonical home; any duplicate (e.g. a web page) is generated from it or points to it, so they cannot drift.
- [ ] The instruction file naming matches the surface: standalone git companion repos use `AGENTS.md`; companion folders or document sets use `agent-instructions.md`; the same surface does not ship both.

## Prompt Routes

- [ ] Understand route exists.
- [ ] Evidence route exists.
- [ ] Apply route exists.
- [ ] Object route exists.
- [ ] At least one prompt asks the agent to inspect the reader's real context when available.
- [ ] At least one prompt asks for the strongest objection or stale assumption.
- [ ] A red-team prompt forbids reusing the layer's pre-listed objections and asks for a failure mode it has not already named (independent objection).

## Artifact Fit

- [ ] The chosen weight class is the smallest useful layer.
- [ ] The Agent Mode layer is smaller and easier to navigate than the full artifact.
- [ ] Level 1 fits roughly in one screen; Level 2 stays concise unless maps require length; Level 3 is justified by repeated use, high stakes, public travel, or multi-role/source-boundary needs.
- [ ] The first-run path does not require reading `sources.md`, archives, or deeper evidence before the reader has a concrete evidence/freshness question.
- [ ] Repeated or high-stakes use justifies any sidecar or companion kit.
- [ ] If this is an implementation repo, root `AGENTS.md` is not treated as the whole Agent Mode surface.
- [ ] If this is a frontend/docs site, a minimal `Agent` affordance makes the Agent Mode page reachable from normal reading pages. A home tile or one-off link is discovery only; for reach-while-reading, use a sticky affordance or a nav item that renders on every reading page.
- [ ] If the frontend displays the setup prompt or any starter/role prompts, each one is one-click copyable (a `Copy` button per prompt that copies the exact text from a single in-page source), the way Every's page is — not hand-selected text.

## Review

- [ ] A reader's agent would produce a better answer than from the human artifact alone.
- [ ] The answer would be more source-aware, not just more polished.
- [ ] The human artifact has not changed without reviewing the Agent Mode layer, claim map, and source/freshness map for drift.
- [ ] Artifact-only vs artifact-plus-Agent-Mode output can be compared with the evaluation rubric when the artifact is high-stakes or public.
- [ ] Proposed shared-context updates are framed as proposals until approved.
- [ ] The layer does not copy sensitive or private source text into the wrong boundary.
- [ ] External sources are linked and summarized, not over-quoted.
