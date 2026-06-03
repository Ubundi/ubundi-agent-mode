# First Motive Pilot Pattern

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

## Portable Use

Use this pattern for any software repo whose docs carry important product, project, architecture, research, or source-pack context.
