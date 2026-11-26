# Agent block

There is no separate agent block to keep in sync. Each guideline has one
"Paste into CLAUDE.md / AGENTS.md" section; build your project's block from the ones you need.

1. Start with the [system profile](../guidelines/system-profile.md) block.
2. Add the core blocks that fit, usually in this order:
   [context](../guidelines/context.md), [simplicity](../guidelines/simplicity.md), [goals](../guidelines/goals.md),
   [testing](../guidelines/testing.md), [verification](../guidelines/verification.md), [domain](../guidelines/domain.md),
   [locked choices](../guidelines/locked-choices.md), [security baseline](../guidelines/security.md),
   [secrets](../guidelines/secrets.md), [production data](../guidelines/production-data.md).
3. Add an advanced block, such as [learn from misses](../advanced/learn-from-misses.md), only when the team is ready for it.
4. End with a source line and the date you applied the guidelines, so an agent can check for updates later:

```markdown
Guidelines: https://github.com/jprofessionals/agentic-dev (applied <date>)
```

See [two complete examples](example-agents-file.md): a small tool, and a system that handles money and personal data.

Keep the rules in one file, as [context](../guidelines/context.md) describes. The [tool map](../resources/tool-map.md) shows which file each tool reads.

Or let an agent do it: see [Using this repo with an agent](../README.md#using-this-repo-with-an-agent).
