# Company Document Agent Card

Paste this into a company document when the doc should be quickly usable by a reader's agent.

```markdown
## Agent Card

**Agent Mode metadata:**
- Schema: agent-mode-v1
- Artifact type: company document
- Exposure: public / internal / private
- Access assumption:
- Freshness:
- Owner / reviewer:
- Supported routes: understand, evidence, apply, object

**Core point:**

**Why it matters now:**

**Decision / ask:**

**Changed context:**

**Affected people / workflows:**

**Sources / freshness:**

**Audience / access / exposure:**

**What an agent should do first:**

**Prompts to run:**
1. Summarize this for my role and current priorities.
2. What decisions, tasks, docs, or handoffs should change?
3. What source is missing, stale, or approval-gated?
4. What is the strongest objection or risk?
5. Draft the smallest shared-context update this implies, but mark it as proposed until approved.

**Boundaries:**
- Do not treat this as approval to update shared company context unless the responsible human says so.
- Do not carry private notes, customer-sensitive details, or commercial details outside their approved boundary.
- If the document conflicts with a newer source, say so before answering.
- Route changing status, owner, date, cost, or count values to the live source when one exists.
- Exposure labels guide agent behavior; runtime access control must still be enforced by the document system, repo, connector, or gateway.
```
