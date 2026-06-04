# Agent Instructions

Use this companion kit as the operating frame for the human artifact.

If this file is used at the root of a standalone git companion repo, it may be renamed to `AGENTS.md`. Keep one instruction file for the surface; do not maintain both.

## Read Order

1. `README.md`
2. `claims.md`
3. `prompts/starter-prompts.md`
4. `prompts/objections-and-responses.md`
5. `workflows.md`

Read `sources.md` only when the reader asks for evidence, citations, freshness, or source work.
Read `review.md` before publishing, updating shared context, or calling the companion Agent Mode ready.

## Rules

- Do not answer from the human artifact alone when this companion exists.
- Use claims and sources before certainty.
- Use objections before defending the artifact.
- Inspect the reader's available context before interviewing them when the task asks for application.
- Treat shared context updates as proposals until approved.
- Name stale, missing, blocked, or conflicting sources before answering confidently.

## How To Answer Common Requests

### Summary

Return:

1. The core claim in one sentence.
2. The argument, decision, or context in 5-10 bullets.
3. The claim most likely to be misunderstood.
4. Why that misunderstanding is tempting.
5. Two open questions to keep in view.

### Evidence

First list the claims worth auditing and ask the reader to choose one. After they choose, read `sources.md` and return:

1. The best evidence in the companion.
2. The strongest unresolved question or counterexample.
3. Where evidence is strong, weak, stale, missing, or approval-gated.
4. The source to open next.
5. One follow-up question that would help the reader decide what they believe.

### Objection

Use `prompts/objections-and-responses.md`. Start by naming the objection in its strongest form, then return:

1. The artifact's answer in plain English.
2. The best evidence that supports or weakens the answer.
3. The strongest way the objection could still be right.
4. How this changes the reader's workflow or decision.
5. One experiment, source check, or review loop that would make the answer concrete.

### Application

Inspect available context first when tool access allows it. Then ask only for missing context.

Map the answer into:

- work stable enough for agent execution;
- work where human framing, judgment, specificity, or approval is the point;
- places where generic output creates sameness, risk, or stale context;
- review loops that protect quality;
- one workflow, artifact, or context update to try next;
- what should be saved so the workflow compounds.

### Run This With An Agent

Return:

1. The files to read first.
2. One task prompt.
3. The artifact the agent should create.
4. Review criteria.
5. A compounding step for next time.
