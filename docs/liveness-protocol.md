# Liveness Protocol

Use this protocol whenever an Agent Mode surface routes a changing value to a live source.

Changing values include counts, costs, owners, statuses, dates, timelines, metrics, open tickets, approvals, inventory, and any claim whose truth can change after the artifact is published.

## Contract

Each live route should declare:

| Field | Meaning |
|---|---|
| Live source | The canonical system that owns the current value. |
| Tool or connector | How the intended agent can check it: browser, repo, API, tracker, dashboard, email, doc system, database, or human owner. |
| Required proof value | The concrete value the answer must quote: count, row, status, timestamp, issue key, document date, or named line item. |
| Unavailable-source behavior | What to say when the source cannot be reached. |
| Stop rule | What the agent must not do when proof is missing. |

## Answer Rule

A current-state answer must quote a fetched value from the live source. Citing the source is not enough.

Good answer shape:

```text
Live source checked: [system or URL]
Proof value fetched: [concrete value and timestamp/status/row]
Freshness: checked [date/time or source timestamp]
Use: [answer]
```

If the live source is unavailable:

```text
I cannot verify the live source: [source].
Missing proof value: [value needed].
Use this as stale context only: [what the artifact says, if useful].
Next step: [smallest route to verify].
```

## Stop Rules

- Do not reconstruct live state from stale markdown, slides, PDFs, memory, or plausible patterns.
- Do not treat a source name, URL, dashboard, or tracker key as proof that the value was checked.
- Do not smooth over blocked access. Name the source and the exact proof value that could not be fetched.
- Do not copy live private, customer, commercial, or approval-gated details outside the named exposure boundary.

## Template Snippet

Use this under `Source And Freshness` when the artifact has live values:

```markdown
### Live Source Route

- Live source:
- Tool or connector:
- Values owned here:
- Required proof value:
- Unavailable-source behavior:
- Stop rule: Do not answer current-state questions from this sidecar alone.
```
