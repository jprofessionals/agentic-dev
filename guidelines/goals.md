# Goals, not tasks

Give a goal and acceptance criteria, not a recipe.

A step-by-step recipe makes the agent follow your plan even when it is wrong.
A goal with clear criteria lets it find the path and tell you when it is done.

## Paste into CLAUDE.md / AGENTS.md

```markdown
## Goals
- Before writing code, check the task against the rules in this file. Ask every question they require
  in one round, each with the default you would choose. Include anything that keeps you from saying
  what done looks like.
- For larger work, add a short plan to that round and wait for review. A poc needs no plan.
- If a question comes up later, keep working on the parts that do not depend on the answer.
- Report whether each acceptance criterion was met, missed, or unchecked.
  Tie each result to the available verification evidence.
```

## Writing a good goal

State who needs what and why, list criteria the agent can check itself, and name the constraints.

```text
Goal: Users get a clear error when uploading a file over 10 MB, instead of a timeout.
Done when:
- Uploading an 11 MB file returns 413 with a message the UI shows.
- Existing upload tests pass; one new test covers the limit.
Constraints: Do not change the storage layer. No new dependencies.
```

## Get better at it

- Ask your agent to go through your past sessions and show where a goal would have worked better than the concrete task you gave.
- Run [challenge the task](../templates/challenge-the-task.md) before you hand over a task. It settles the open
  questions first and rewrites the task as a goal with criteria. Make it a skill if you use it often.
- Tool-specific (Claude Code): [`/goal`](https://code.claude.com/docs/en/goal) keeps the agent working until a condition holds.
  Other tools, and where each one keeps its skills: [tool map](../resources/tool-map.md).

## Why

- The "why" lets the agent make sensible trade-offs; boundaries prevent creative detours.
- Fixing a plan is cheaper than fixing code.
- Questions asked in one round before the work starts cost one interruption. The same questions asked
  one by one stop the agent again and again.
- A report against criteria, with evidence, makes the result reviewable in a minute.
  How the agent gets that evidence is in [verification](verification.md).
