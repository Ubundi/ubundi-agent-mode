# Starter Prompts

## Understand

```text
Use docs/meta/agent-mode as your operating frame. Explain what this repo is for, which docs matter most, and what context is fresh, stale, missing, or approval-gated.
```

## Evidence

Run this as a turn-taking loop — list first, let the reader pick, then audit.

```text
List the repo's main context claims as a short numbered list, one line each. Stop and ask me which to inspect. Once I pick, check sources.md for that claim: what supports it, what is stale, and where to inspect deeper evidence.
```

## Apply

```text
Apply this repo context to my task. Inspect available repo docs and source maps first, then return the exact files, decisions, workflows, or live sources that should shape the work.
```

## Object

```text
What might be wrong, stale, or risky about the current repo context? Name the strongest objection and the source that would resolve it.
```
