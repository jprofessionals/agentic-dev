# Learn from misses

Track recurring misses and turn them into checks or reviewed rules.

Rules files, review checklists and test suites only grow if you let them. The useful ones
come from real misses; the rest cost context on every session.

## Paste into CLAUDE.md / AGENTS.md

```markdown
## Review and learning
- When reviewing, tag each finding: Important (must fix), Nit (optional) or
  Pre-existing (was already there; not the author's fault).
- When a review or bug reveals a miss that could recur, record it in the project's existing issue tracker.
  Keep one issue per pattern. Add the source PR or incident, what could have caught it, and the decision.
- Prefer an automated check when it can catch the miss. If a rule could have helped, propose one
  and explain what it would have made the agent do differently in that case. A human approves rule changes.
```

## Routine

- Look for patterns in human review comments and reverts. Repeated misses can justify a standing rule.
  For a serious incident, replay the originating PR to see if the proposed check or rule would have caught it.
- Put rules about judging a diff where the reviewer reads them, and link from the PR that adds the rule
  to the issue that explains it. Tool-specific (Claude Code): `REVIEW.md`, see
  [verification at scale](verification-at-scale.md). Other tools: [tool map](../resources/tool-map.md).
- Prune on a routine. The [context audit](../templates/context-audit.md) finds the rules that no longer earn their place.

## Why

- Severity tags say what must be fixed now. "Pre-existing" keeps an old bug from blocking a new change.
  Claude Code's Code Review uses these tags; see [customising it](https://code.claude.com/docs/en/code-review-customize).
- An issue retains the evidence and decision even if commits are squashed or the proposal is declined.
  Pruning keeps approved rules worth reading.
- Source: [Addy Osmani](https://x.com/addyosmani/status/2122590683055993308) on how the Claude Code team
  turns review comments, reverts and incidents into rules, and tidies them up on a routine.
