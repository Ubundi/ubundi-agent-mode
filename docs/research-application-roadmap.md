# Research Application Roadmap

Use this doc to turn [`docs/research.txt`](research.txt) into concrete improvements to Ubundi Agent Mode.

The research memo is a planning input, not a source of public proof. Before citing its external claims in public-facing docs, verify the cited source directly and add the source to [`sources/`](../sources/).

## Bottom Line

The research confirms the repo's core direction: Agent Mode is strongest when it stays distinct from coding-agent instructions, uses the smallest useful layer, routes agents through claims and sources, and forces proof of liveness and independent objection.

The main improvement path is to make those ideas more enforceable:

1. Add a small machine-readable metadata contract to Agent Cards and sidecars.
2. Define liveness, security, and freshness rules as reusable protocols, not only prose guidance.
3. Add lightweight validation before building heavy tooling.
4. Prove the north-star test with repeatable before/after evaluations.

## Application Log

### 2026-06-04

Applied the first implementation slice:

- Added metadata fields to the core Agent Card, company document card, sidecar, PDF, deck, article, companion-kit, and implementation-repo context templates.
- Added [`docs/liveness-protocol.md`](liveness-protocol.md).
- Added [`docs/evaluation.md`](evaluation.md).
- Added [`docs/security-boundaries.md`](security-boundaries.md).
- Added [`docs/llms-txt-alignment.md`](llms-txt-alignment.md).
- Added [`schemas/agent-mode-v1.schema.json`](../schemas/agent-mode-v1.schema.json).
- Added [`bin/ubundi-lint`](../bin/ubundi-lint).
- Updated the standard, artifact chooser, readiness checklist, and review loop for metadata, size guidance, security boundaries, liveness route shape, representation drift, and evaluation.

## What The Research Confirms

| Repo idea | Current home | Research application |
|---|---|---|
| Coding-agent readability and context-agent readability are separate products. | [`docs/standard.md`](standard.md), [`claims.md`](../claims.md) | Keep root `AGENTS.md` focused on safe repo work. Keep Agent Mode surfaces focused on claims, sources, freshness, review boundaries, and prompt routes. |
| Weight classes prevent context bloat. | [`docs/standard.md`](standard.md), [`docs/artifact-chooser.md`](artifact-chooser.md) | Add explicit size and promotion guidance so Level 1 remains the default and Level 3 does not become the reflex. |
| Current-state values need live-source routing. | [`docs/standard.md`](standard.md), [`review.md`](../review.md) | Turn "proof of liveness" into a declared verification contract with expected fetched values and fallback behavior. |
| Agent layers should surface uncertainty. | [`prompts/`](../prompts), [`review.md`](../review.md) | Add a scoring/checklist item for unresolved questions, missing evidence, and confidence boundaries. |
| Frontend discovery matters. | [`docs/format-guide.md`](format-guide.md), [`templates/implementation-repo/web/agent-affordance.md`](../templates/implementation-repo/web/agent-affordance.md) | Add optional HTTP/link discovery guidance later, while preserving the quiet human UI affordance. |

## What The Research Challenges

### Folder Location Is Not Security

Current guidance says to infer audience, access, and exposure from where the layer lives. Keep that as a usability rule, but add a harder boundary: prompt instructions are not access control.

Apply this by adding explicit exposure and security metadata to templates, then documenting that runtimes must enforce access through filesystem, network, connector, or gateway controls.

### Proof Of Liveness Needs An Execution Shape

The repo already requires a fetched value, not just a cited source. The research adds a useful pressure: an agent can still fake a plausible value unless the route names the live source, tool, expected output shape, and stop rule.

Apply this by creating a liveness protocol that says:

- what live source owns the state;
- what tool or connector can verify it;
- what concrete value must be quoted;
- what counts as an unavailable source;
- what the agent must not synthesize.

### "Better Than Pasting The Artifact Alone" Needs A Rubric

The north-star test is clear but subjective. The repo should keep it as the memorable principle, then add a review rubric that makes it inspectable.

Useful dimensions:

- claim grounding;
- factual recall;
- stale/current-state handling;
- uncertainty and objection quality;
- token efficiency;
- whether proposed shared-context changes are marked as proposals.

## Roadmap

### Phase 1: Make The Existing Standard More Precise

Do this first. It improves the repo without creating maintenance-heavy tooling.

| Work | Files | Done when |
|---|---|---|
| Add required metadata fields to Agent Card and sidecar templates. | [`templates/agent-card.md`](../templates/agent-card.md), [`templates/sidecar.agent.md`](../templates/sidecar.agent.md), PDF/deck/company templates | Templates include artifact type, exposure, access assumption, freshness, owner/reviewer, schema version, and supported routes. |
| Add size and promotion constraints. | [`docs/standard.md`](standard.md), [`docs/artifact-chooser.md`](artifact-chooser.md), [`checklists/agent-mode-readiness.md`](../checklists/agent-mode-readiness.md) | Level 1 and Level 2 have explicit length guidance; Level 3 requires repeated use, high stakes, or public travel. |
| Add security-boundary language. | [`docs/standard.md`](standard.md), template boundary sections | The standard says exposure labels guide agents, but runtime access control must enforce private/internal/public separation. |
| Add representation-drift checks to review guidance. | [`review.md`](../review.md), [`checklists/agent-mode-readiness.md`](../checklists/agent-mode-readiness.md) | Review asks whether the human artifact changed without the sidecar or claim map being reviewed. |

Status: applied on 2026-06-04 for the core templates, companion-kit template, implementation-repo context template, and docs named above. Other specialized templates should adopt the same metadata block when added.

### Phase 2: Add Protocol Docs

These should stay short and agent-facing.

| Work | Files | Done when |
|---|---|---|
| Liveness protocol. | `docs/liveness-protocol.md`, sidecar templates | A current-state route declares source, tool, required proof value, unavailable-source behavior, and no-mock-data stop rule. |
| Security boundaries. | `docs/security-boundaries.md`, template boundaries | Public/internal/private labels and allowed-tool expectations are standardized without pretending markdown enforces security. |
| Evaluation rubric. | `docs/evaluation.md`, [`review.md`](../review.md) | The north-star test has a repeatable before/after checklist and scoring rubric. |
| Discovery alignment. | `docs/llms-txt-alignment.md`, frontend affordance template | Public/docs-site Agent Mode pages can be linked from `llms.txt`, HTTP headers, or a quiet UI affordance. |

Status: liveness protocol, security boundaries, evaluation rubric, and discovery alignment docs applied on 2026-06-04.

### Phase 3: Make It Checkable

Only build tools after the protocol docs settle.

| Work | Files | Done when |
|---|---|---|
| JSON Schema for metadata. | `schemas/agent-mode-v1.schema.json` | Templates validate against one schema for required metadata and route fields. |
| Lightweight linter. | `bin/ubundi-lint`, `package.json` or project-local script docs | The linter catches missing metadata, missing routes, broken source/freshness fields, and obvious overlength layers. |
| Optional sync hook. | `hooks/pre-commit-sync.*`, `docs/freshness.md` or protocol doc | A sample hook warns when a primary artifact changes without reviewing its sidecar. It should be opt-in, not a default hard block. |

Status: metadata schema and lightweight linter applied on 2026-06-04. Optional sync hook remains deferred.

### Phase 4: Prove It With Examples

Use real or sanitized artifacts. Do not invent impressive-looking benchmarks without preserved prompts and outputs.

| Work | Files | Done when |
|---|---|---|
| Before/after case studies. | `case-studies/` | Each case shows raw artifact prompt, Agent Mode prompt, outputs, rubric score, and review notes. |
| Evaluation harness. | `scripts/ubundi-eval.*`, `docs/evaluation.md` | A repeatable script compares artifact-only vs artifact-plus-Agent-Mode answers using the repo rubric. |
| Tool-specific runbook templates. | `templates/skill-runbook.md`, optional Cursor/Claude/Codex examples | Level 4 examples exist but do not blur the distinction between context layer and coding-agent setup. |

## Claim-Level Application

| Claim | Research status | Repo action |
|---|---|---|
| 1. Agent-readable splits into coding-agent and context-agent surfaces. | Supported | Preserve wording. Optionally add "execution context" and "cognitive/context layer" as alternate labels, but do not replace the plain distinction. |
| 2. Most surfaces need the smallest useful layer. | Supported | Add length guidance and promotion checks. Keep "default to Level 1" prominent. |
| 3. Current-state values route to live sources. | Needs refinement | Add the liveness protocol and explicit unavailable-source behavior. |
| 4. The layer must surface uncertainty. | Supported | Add review checks for confidence, unresolved questions, and missing evidence. Avoid forcing every answer into verbose hedging. |
| 5. Audience/access/exposure are inferred from location. | Partially supported | Keep inference as a UX default, but add explicit metadata and runtime enforcement guidance. |
| 6. The pattern generalizes across artifact types. | Supported | Keep format-specific templates. Avoid a single flat schema that erases PDF/deck/repo differences. |
| 7. Frontends should expose Agent Mode. | Supported | Add optional programmatic discovery guidance after the UI affordance is stable. |
| 8. Artifact plus Agent Mode should beat artifact alone. | Partially supported | Add evaluation rubric, then case studies. |

## Recommended First Implementation Slice

Start with this small, reviewable slice:

1. Update the Agent Card and sidecar templates with frontmatter metadata.
2. Add `docs/liveness-protocol.md`.
3. Update the readiness checklist for metadata, security-boundary language, length guidance, and representation drift.
4. Add `docs/evaluation.md` with a manual rubric, not a script yet.

This absorbs the research's highest-value critiques while keeping the repo usable as a standard rather than turning it into an unfinished toolchain.

## Do Not Apply Yet

Defer these until the smaller contracts are proven:

- full automated sidecar generation from PDFs or websites;
- mandatory pre-commit blocking hooks;
- heavyweight multi-agent scoring pipelines;
- tool-specific templates that make Agent Mode look like Cursor, Claude, or Codex configuration instead of a context standard;
- public claims that rely only on `docs/research.txt` without direct source verification.

## Verification

Before calling this roadmap applied:

- The templates expose the metadata needed for a future schema.
- The liveness protocol makes fabricated live values easier to detect.
- The checklist catches bloat, drift, missing exposure labels, and missing route proof.
- The evaluation rubric can compare artifact-only and artifact-plus-Agent-Mode answers.
- Public-facing claims derived from the research memo have direct verified sources in [`sources/`](../sources/).
