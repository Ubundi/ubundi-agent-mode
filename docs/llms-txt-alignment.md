# llms.txt Alignment

Use this when a public docs site, article site, or informational repo already publishes, or plans to publish, an `llms.txt`-style index.

`llms.txt` is an emerging Markdown convention for giving agents a curated site map and links to LLM-readable resources. Treat it as optional discovery, not as guaranteed crawler behavior or access control.

Primary reference: [llms.txt proposal](https://llmstxt.org/).

## How Agent Mode Fits

Agent Mode is not a replacement for `llms.txt`.

- `llms.txt` helps an agent discover important pages.
- Agent Mode helps an agent use a specific artifact: claims, sources, freshness, prompt routes, objections, and boundaries.

Use `llms.txt` to point to public Agent Mode pages or sidecars when that helps discovery.

## Recommended Shape

For a public site:

```markdown
# [Site or Project Name]

> Short description of what this site is and which readers it serves.

## Agent Mode

- [Agent Mode overview](/agent-mode.md): Start here for claims, source/freshness boundaries, prompt routes, and review rules.
- [Liveness protocol](/docs/liveness-protocol.md): How changing values should be verified.
- [Evaluation rubric](/docs/evaluation.md): How to compare artifact-only and artifact-plus-Agent-Mode output.

## Docs

- [Human docs home](/docs/): Human-readable documentation.
```

For a single public article or report:

```markdown
## Agent Mode

- [Article Agent Mode](/article.agent.md): Claims, source notes, objections, and prompts for this article.
- [Human article](/article): The human-readable article.
```

## Rules

- Link only public Agent Mode surfaces from a public `llms.txt`.
- Keep private/internal sidecars out of public discovery files.
- Use short descriptions that tell agents when to open the Agent Mode layer.
- Keep `llms.txt` as a router; do not paste full sidecars into it.
- Do not imply that `llms.txt` grants permission to access private sources.

## Frontend Discovery

Pair programmatic discovery with a quiet human-visible affordance.

- Public/docs sites can link Agent Mode from `llms.txt`.
- Reading pages should still expose a small persistent `Agent` affordance when the UI supports it.
- Both routes should land on the same canonical Agent Mode page or sidecar.
