# Objections And Responses

## How To Use

Use these prompts before defending the artifact. The goal is better judgment, not automatic agreement.

## Objection Prompt

```text
Use the companion's claims, source map, and review criteria. Steelman the strongest objection to the core claim. Then separate:
1. objections answered by existing evidence;
2. objections that remain live;
3. evidence or workflow tests that would resolve the dispute.
```

## Risk Prompt

```text
What could go wrong if we applied this artifact too aggressively? Name the privacy, source-freshness, operational, stakeholder, and maintenance risks. Return mitigations and approval gates.
```

## Stale Assumption Prompt

```text
Which assumptions in this artifact are most likely to become stale? For each, name the source that would verify or falsify it.
```

## Red-Team Prompt (Independent Objection)

```text
Do not reuse any objection already listed in this companion. Find a failure mode it has not named — a way the core claim could be wrong, a missing source, an unverified current-state value, or a context the kit does not cover. Name it, say what evidence would confirm it, and what would refute it.
```

Use this to test whether the companion produces independent skepticism or only recites its own caveats. An answer that can only restate the listed objections has not been pressure-tested.
