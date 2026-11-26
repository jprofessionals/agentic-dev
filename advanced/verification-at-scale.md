# Verification at scale

Let the checks decide what needs a human.

For teams that already follow [verification](../guidelines/verification.md) and want to run more agents
with less manual review. Until your checks have earned that trust, a human reads every diff.

## Practices

- **Enforce the cheap checks.** Run the tests automatically when the agent stops, so a green suite is not left to memory.
  Tool-specific (Claude Code): a [hook](https://code.claude.com/docs/en/hooks), or a
  [`/goal`](https://code.claude.com/docs/en/goal) of a passing test suite. Other tools: [tool map](../resources/tool-map.md).
- **Checks triggered by the diff.** Keep a reliability checklist where each item has a trigger you can see in a diff,
  the check, and the incident behind it. Example: "stored message format changed → do old records still load?"
  The agent checks only the items that match, so nobody has to remember past outages.
- **One reviewer, tuned.** Instead of stacking reviewers, write down what to look for in this code, and let each
  review round build on the last. Read the rules from the base branch, so a change can't edit its own rules.
  Tool-specific (Claude Code): a `REVIEW.md`, see [Code Review on pull requests](https://code.claude.com/docs/en/code-review-pull-requests)
  and [customising it](https://code.claude.com/docs/en/code-review-customize). Other tools: [tool map](../resources/tool-map.md).
- **New gates start in observe mode.** Log what a gate would have blocked, check for false positives, then enforce.
  Let a commit carry a reason it wasn't verified, so the agent doesn't get stuck.
  The [secret scan](../guidelines/secrets.md) is the exception: it is never bypassed.
- **Review the reviewers.** Now and then, look at reverts and rejected PRs, and check whether the checks would have caught them.
  How to turn those misses into rules is in [learn from misses](learn-from-misses.md).

## Why

- Three rounds, then a human: failures decide what needs a person, so nobody has to read every diff.
- A gate that blocks on false positives gets switched off. Observe mode finds them first.
- Source: [Addy Osmani](https://x.com/addyosmani/status/2122590683055993308) on how the Claude Code team
  verifies agent work, and [Solving code review at Anthropic](https://claude.dev/blog/solving-code-review-at-anthropic/).
