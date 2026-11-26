# Memory

There are many ways to give agents memory: per project, per agent, or across both.

## Claude Code (default)

See [How Claude remembers your project](https://code.claude.com/docs/en/memory). Two modes:

- **Manual (you):** `CLAUDE.md` files. Keep them short; see [context](../guidelines/context.md).
- **Auto memory (Claude):** on by default in local sessions. Each project gets its own memory in
  `~/.claude/projects/<project>/memory/`. Toggle and configure with `/memory`.

Run `/doctor` in Claude Code to check your setup.

## Claude agent memory

[Using agent memory](https://platform.claude.com/docs/en/managed-agents/memory): memory stores shared across sessions.

[Dreams](https://platform.claude.com/docs/en/managed-agents/dreams) is in research preview and needs an access request. Mentioned for awareness only.

## External memory systems

You can set up an external memory bank, with your own skills, to share memory across harnesses
(Claude Code, Codex, OpenCode, pi and others) and projects.

**Work in progress.** There are many options, and we have not settled on one to recommend.
If you run one in a real project, add what you saw in a PR.

## Your own notes

A [home repo](../templates/home-repo.md) keeps your notes, learnings and preferences in one place, apart from the projects.

## Further reading

- Lamis Mukta, [Learning while you sleep: beyond memory to dreaming](https://www.youtube.com/watch?v=tTcxVv8HHNw), AI Native DevCon, June 2026.

Checked: 2026-11-05
