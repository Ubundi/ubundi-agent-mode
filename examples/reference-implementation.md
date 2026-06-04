# Implementation Repo Reference Pattern

This is the implementation-repo pattern for adding Agent Mode to software repos whose docs carry important context.

## Shape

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

## Lesson

An implementation repo can already be coding-agent-readable but still be weak as context for a reader's agent.

The fix is not to overload root `AGENTS.md`. The fix is to put the context companion where the docs live:

- root `AGENTS.md`: editing and verification contract;
- `docs/meta/agent-mode/`: meaning, claims, sources, prompt routes, review boundaries;
- `web/agent-mode.html`: human-visible setup prompt;
- sticky/nav `Agent` affordance: one-click discovery from the frontend.

## Live-State Rule

If the repo has live state in a database, dashboard, tracker, Slack/canvas, or API, Agent Mode should route agents to the live source instead of copying unstable values into markdown.

## Internal Pattern Source

This pattern was exercised end-to-end in an internal Ubundi implementation repo. Because that repo is not public, treat this page as pattern background rather than external proof. The public templates in this repo are the source-safe, reusable version of the ideas surfaced there:

- **Red-flags / stop-rules** in `review.md` (e.g. "answer quotes a cost or owner from markdown when a live source owns it → stop") — the strongest operational guard.
- **Source-class table** in `sources.md` that splits canonical / reference / working / live sources and says what each owns.
- **Durable-vs-live routing**: markdown owns durable facts, the live source owns current values, current-state questions route to the live source.
- **Persistent `Agent` affordance** injected by the shared shell so Agent Mode is reachable while reading any page, not only from a home tile.
- **Canonical-source comment** in `web/agent-mode.html` naming the markdown README as the source of truth, so the two copies of the setup prompt do not drift.

The reference repo is internal: describe and adapt these patterns; do not copy its client names, costs, or commercial detail into public or shared outputs.

## Portable Use

Use this pattern for any software repo whose docs carry important product, project, architecture, research, or source-pack context.
