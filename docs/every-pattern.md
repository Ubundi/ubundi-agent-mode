# What We Learn From Every's Agent Mode

## Source

- Article: [Dan Shipper, "After Automation"](https://every.to/p/after-automation)
- Companion repo: [EveryInc/after-automation-agent-mode](https://github.com/EveryInc/after-automation-agent-mode)

This repo adapts the pattern. It does not mirror the full article or reproduce the source PDF.

## The Pattern

Every's Agent Mode is useful because it does not ask an agent to infer everything from the human article.

It gives the agent:

- a start-here README;
- a setup prompt a human can paste into a coding or research agent;
- instructions on which small set of files to read first;
- a claim map;
- prompts for understanding, inspecting evidence, applying the argument, and working through objections;
- case studies or workflow examples;
- a boundary between the companion repo and deeper source material.

The article remains a human reading experience. The companion repo becomes the agent-facing operating layer.

Every's first-pass route is deliberately bounded. The agent reads the README, instructions, claim map, starter prompts, objection prompts, and workflow examples before opening the full essay or public source notes. Deeper sources come after the reader asks to inspect evidence.

## The Core Move

Do not duplicate the human artifact.

Instead, add a context interface:

```text
human-readable artifact
  + agent-readable operating layer
  + source/freshness map
  + prompt routes
  + objections/open questions
  + workflow/application paths
```

## What Ubundi Should Preserve

1. Give agents a read-first route.
2. Tell agents when not to answer from the human artifact alone.
3. Map claims to evidence and unresolved questions.
4. Include prompts that force application, not just summary.
5. Include objections so agents do not defend the artifact by default.
6. Keep source boundaries explicit.
7. Make the agent layer visible from the human UI when there is a site or frontend.

## Alignment Checks

An Ubundi Agent Mode surface is aligned with Every's pattern when:

- the first-use prompt tells the agent exactly which files to read first;
- sources are available, but not forced into the first response unless the reader asks for evidence;
- the companion answers: what is the argument, what should be inspected, and what should be done with it;
- objections and open questions are first-class, not an afterthought;
- workflow examples separate human framing, agent execution, expert review, and reusable artifacts;
- the human artifact stays readable without becoming a repository dump;
- the Agent Mode affordance is visible from the human article, site, docs page, or frontend when one exists.

Avoid over-aligning by copying Every's content or exact repo shape when the artifact needs a smaller Agent Card or sidecar.

## What Ubundi Should Adapt

Every's companion is article-shaped. Ubundi needs the same pattern across more surfaces:

- informational GitHub repos;
- docs folders inside implementation repos;
- PDFs and decks;
- company documents;
- internal field guides;
- public/internal articles;
- source packs and work papers.

The shared test is: a reader's agent should return a more accurate, source-aware, useful answer than it would from the human artifact alone.
