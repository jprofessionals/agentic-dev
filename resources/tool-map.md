# Tool map

The same concept in the four agents these guidelines target. Paste blocks are tool-neutral.
Where a guideline says "Tool-specific", look up the other tools here.

| Concept | Claude Code | Codex | OpenCode | Copilot CLI |
| --- | --- | --- | --- | --- |
| Instruction file | `CLAUDE.md`. `AGENTS.md` when there is no `CLAUDE.md` (v2.1.277 and later). | `AGENTS.md` | `AGENTS.md`, else `CLAUDE.md` | `AGENTS.md`, `CLAUDE.md` and `.github/copilot-instructions.md` |
| User-level instruction file | `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md`, or under `$CODEX_HOME` | `~/.config/opencode/AGENTS.md`, else `~/.claude/CLAUDE.md` | `~/.copilot/copilot-instructions.md` |
| Files in subdirectories | Loaded on demand | Loaded from root to working directory at startup | Loaded on demand | Loaded for directories on the path of the file in work |
| Directories outside the start directory | `--add-dir`, `/add-dir` or `permissions.additionalDirectories`. Their `CLAUDE.md` loads only with `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`, and never via `additionalDirectories`. Their `AGENTS.md` never loads. | `workspace_roots` in a permission profile in `config.toml` (beta). Loading their `AGENTS.md` is not documented. | Allowed by default, controlled by the `external_directory` permission. Loading their instruction files is not documented. List them under `instructions`. | `--add-dir` or `/add-dir`. Loading their instruction files is not documented. `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` adds `AGENTS.md` files. |
| Settings, hooks and skills in a subdirectory | Settings and hooks do not load. `/cd` into the directory loads them. Skills load once the agent reads a file there. | Not loaded. Config, hooks and skills are read from the project root down to the working directory. | Not loaded. Config and skills are searched from the working directory upwards. | Not documented. Repository hooks load at startup or after `/cd` into a repository. |
| Import another file | `@path` | None documented | `instructions` list in the config | `@relative/path` |
| Skills (loaded on demand) | `.claude/skills/` | `.agents/skills/` | `.opencode/skills/`, `.claude/skills/`, `.agents/skills/` | `.github/skills/`, `.claude/skills/`, `.agents/skills/` |
| Hooks (run a command on an agent event) | `.claude/settings.json` | `.codex/hooks.json` | Plugins in `.opencode/plugins/`. A stop event is not confirmed. | `.github/hooks/*.json` |
| Deny reading a file | `permissions.deny` in `.claude/settings.json`, such as `Read(./.env)`. Covers the read tool and common file commands, not scripts. | A `deny` entry in a permission profile in `config.toml` (beta), enforced by the sandbox. Not confirmed for a project-level file. | Read rules in `opencode.json`. Asks before reading `*.env` by default. Shell commands are not covered. | Nothing at project level. `--deny-tool='read(.env)'` for one session, or content exclusion set by an admin. |
| Subagents | Yes | Yes | Yes | Yes |
| Completion goal | `/goal` | `/goal` | None found | `/goal` |
| Review rules | `REVIEW.md`, read by the managed Code Review service | A `## Code Review Rules` section in `AGENTS.md`, read by review on GitHub | None found | `REVIEW.md`, read by code review on GitHub.com |
| MCP servers | `.mcp.json` | `.codex/config.toml` | `opencode.json` | `.mcp.json` or `.github/mcp.json` |

Copilot CLI reads both `AGENTS.md` and `CLAUDE.md`, and it follows imports. A `CLAUDE.md` that imports `AGENTS.md` therefore
loads the rules twice there. A single `AGENTS.md` with no `CLAUDE.md` avoids it.

No skills directory is read by all four. `.claude/skills/` reaches Claude Code, OpenCode and Copilot CLI.
`.agents/skills/` reaches Codex, OpenCode and Copilot CLI.

## Sources

- Claude Code: [instruction files](https://code.claude.com/docs/en/memory), [skills](https://code.claude.com/docs/en/skills),
  [hooks](https://code.claude.com/docs/en/hooks), [subagents](https://code.claude.com/docs/en/sub-agents),
  [goal](https://code.claude.com/docs/en/goal), [code review](https://code.claude.com/docs/en/code-review), [MCP](https://code.claude.com/docs/en/mcp),
  [permissions](https://code.claude.com/docs/en/permissions), [settings](https://code.claude.com/docs/en/settings).
- Codex: [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [skills](https://learn.chatgpt.com/docs/build-skills),
  [hooks](https://learn.chatgpt.com/docs/hooks.md), [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents.md),
  [goal](https://learn.chatgpt.com/docs/long-running-work.md), [review rules](https://learn.chatgpt.com/docs/third-party/github.md),
  [MCP](https://learn.chatgpt.com/docs/extend/mcp.md), [permissions](https://learn.chatgpt.com/docs/permissions),
  [config](https://learn.chatgpt.com/codex/config-file/config-basic.md).
- OpenCode: [instructions](https://opencode.ai/docs/instructions/), [skills](https://opencode.ai/docs/skills/),
  [plugins](https://opencode.ai/docs/plugins/), [agents](https://opencode.ai/docs/agents/), [MCP](https://opencode.ai/docs/mcp-servers/),
  [permissions](https://opencode.ai/docs/permissions/), [config](https://opencode.ai/docs/config/).
- Copilot CLI: [custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions),
  [skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills), [hooks](https://docs.github.com/en/copilot/concepts/customizations/hooks),
  [hooks reference](https://docs.github.com/en/copilot/reference/hooks-reference),
  [commands](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference),
  [review instructions](https://docs.github.com/en/copilot/reference/custom-instructions-support),
  [MCP](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers),
  [allowing tools](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools),
  [content exclusion](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/content-exclusion).

Checked: 2026-11-20, against the vendors' documentation. Not tested in each tool.
The rows on user-level files, directories outside the start directory, and subdirectories: 2026-11-24.
