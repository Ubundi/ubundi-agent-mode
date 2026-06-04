# After Automation — Pattern Digest

This is a short, agent-friendly note about why Every's `After Automation` pattern matters to this repo.

Read the original sources for the argument itself:

- [Dan Shipper, "After Automation"](https://every.to/p/after-automation)
- [EveryInc/after-automation-agent-mode](https://github.com/EveryInc/after-automation-agent-mode)

For attribution and source boundaries, see [`sources/every-after-automation.md`](../sources/every-after-automation.md). This file is not a substitute for the article or Every's companion repo.

## What We Adapt

Every's companion pattern shows that a public article can travel better when it has a small agent-facing layer beside it:

- a setup prompt;
- a read-first path;
- claim and source maps;
- prompts for understanding, evidence inspection, application, and objections;
- workflow examples;
- review and source boundaries.

The important move is not to mirror the article. The move is to give a reader's agent enough operating context to inspect, apply, and challenge the human artifact.

## Why It Matters Here

Ubundi Agent Mode applies the same publishing pattern to more artifact types:

- informational GitHub repos;
- docs folders inside implementation repos;
- PDFs and decks;
- company documents;
- public or internal articles;
- source packs and work papers.

The reusable test is simple: an artifact plus its Agent Mode layer should produce a more source-aware, useful answer than the artifact alone.

For the actual standard, use [`docs/standard.md`](standard.md), [`docs/artifact-chooser.md`](artifact-chooser.md), and [`docs/format-guide.md`](format-guide.md).
