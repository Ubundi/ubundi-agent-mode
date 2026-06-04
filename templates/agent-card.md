# Agent Card Template

Use this when a document, memo, update, work paper, source note, article, or informational repo doc should stay human-readable while giving agents a context-readable operating layer.

```markdown
## Agent Card

**Agent Mode metadata:**
- Schema: agent-mode-v1
- Artifact type:
- Exposure: public / internal / private
- Access assumption:
- Freshness:
- Owner / reviewer:
- Supported routes: understand, evidence, apply, object

**Core point:**

**Why it matters now:**

**Changed context:**

**Affected workflows / owners:**

**Sources / freshness:**

**Audience / access / exposure:**

**First prompt to run:**

**Prompts to run:**
1. Summarize this for my role and current priorities.
2. What should change in my tasks, docs, or decisions?
3. What is the strongest objection, risk, or stale assumption?
4. What shared context update would you propose, if any?

**Boundaries:**
- Private notes stay private.
- Shared context updates are proposals until approved.
- If source context is stale, missing, or conflicting, say so before answering.
- Do not copy customer, commercial, or approval-gated details outside the named exposure boundary.
- Exposure labels guide agent behavior; runtime access control must still be enforced by the document system, repo, connector, or gateway.
```
