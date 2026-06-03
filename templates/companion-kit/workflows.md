# Workflows

Use this file to turn the artifact into practical human-agent work. Workflows should show the frame the human owns, the execution the agent can perform, the review loop, and what gets saved for next time.

## Workflow Map

| Workflow | Human frame | Agent execution | Output | Review gate | Reusable artifact |
|---|---|---|---|---|---|

## Apply To My Work

When asked to apply this artifact:

1. Inspect the reader's available context before interviewing them, if tool access allows it.
2. Identify affected decisions, docs, tasks, or workflows.
3. Separate direct recommendations from proposed shared-context updates.
4. Name source gaps and review gates.
5. Return the smallest useful next action.

## Example Workflow

- Trigger:
- Human frame:
- Agent execution:
- Agent output:
- Human review:
- Reusable artifact:
- Shared context update, if approved:

## Workflow Prompt

```text
Use this companion to audit my work.

First inspect any available non-sensitive context about how I actually work: project folders, docs, issue lists, pull requests, meeting notes, calendars, local instructions, or other connected tools.

Then return:
1. the strongest workflow opportunity;
2. the human frame;
3. the agent execution step;
4. the review loop;
5. the reusable artifact we should create;
6. what we should avoid because it is generic, risky, stale, or not worth the coordination cost.
```
