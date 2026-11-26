# Context

Keep what the agent reads every session short, true and relevant.

The agent reads its instruction file in every session, whether the task needs it or not.
A stale or irrelevant line costs tokens, and it makes the lines that matter easier to miss.

## Paste into CLAUDE.md / AGENTS.md

```markdown
## Context
- This file holds what applies in most sessions. Detail for one kind of task lives in the files
  below. Read one when the task matches.
  - `<path>`: <when to read it>
- If a rule here is outdated or contradicts the code, say so instead of working around it.
- Before proposing a new rule for this file, check whether a type, a linter rule or a test
  can enforce it instead.
```

## Keeping it clean

- **One source file.** Keep the rules in `AGENTS.md`. Rules kept in two files drift apart.
  Tool-specific (Claude Code): it reads `AGENTS.md` when the project has no `CLAUDE.md`. If your version does not,
  add a `CLAUDE.md` that contains only `@AGENTS.md`. Other tools, and the catch with that import: [tool map](../resources/tool-map.md).
- **Three places for a rule.** Always loaded: the instruction file. On demand: linked documents, instruction
  files in subdirectories, skills. Enforced: types, linters, tests, CI. Move each rule as far down that list as it will go.
- **The test for a line.** Would the agent likely make a mistake without it? If not, cut it.
  Leave out what the code, the README or a tool's output already shows.
- **Size.** Keep the always-loaded file under 200 lines. Shorter is better.
- **Tools cost context too.** Each connected MCP server and installed skill adds a description to every session.
  Connect what the project uses, and [pick one workflow pack](../resources/skills-and-plugins.md).
- **One task per session.** Start a new session when the task changes. Where the tool has subagents,
  hand them the exploration, so the file dumps stay out of the main conversation.
- **Audit it.** Run the [context audit](../templates/context-audit.md) when you adopt these guidelines,
  and again every few months. A rule nobody can tie to a real mistake goes.

## Why

- Instructions compete for attention. The longer the file, the less reliably each rule is followed.
- A rule the code enforces cannot be skipped, and a rule in prose can. Lauren Tan's
  [pstack](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md) writes rules last for that reason.
- One source file means every tool on the team gets the same rules.
- Source for the size limit and the import: [How Claude remembers your project](https://code.claude.com/docs/en/memory).
