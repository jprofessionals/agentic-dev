# Home repo

A small personal Git repo for agent rules, notes, prompts and shared skills. It points to your
project checkouts, which by default live beside the home repo or at their existing paths.

Use the [first-session prompt](#first-session) to get oriented in each project. With many repos,
see [grow out of it](#grow-out-of-it).

## Daily use

- **One project.** Start the agent in the project root or the root of its Git worktree, with a
  launcher that brings in your shared skills. This gives the session the project's own configuration,
  including its startup hooks. Use one worktree per feature when working in parallel.
- **Several projects or shared skills.** Start in the home repo. When a task spans projects, give
  the session access to the checkouts it needs. Make changes that depend on a project's hooks in a
  session started in that project. See [directory access in the tool map](../resources/tool-map.md).

See [launchers and shortcuts](#launchers-and-shortcuts) for a Claude Code setup.

## How it works

- The home repo holds what is yours: how you like to work, your notes, learnings, prompts and skills,
  and a short list of your projects.
- The project holds what is the project's. When the agent goes into a project, it reads that project's
  instruction file first, and the project's and the customer's rules win.
- Nothing from a customer project goes into the home repo: no code, no data, no secrets.
- `AGENTS.md` holds only rules, so you can share the repo. What is personal lives in `.config/home-repo.toml`,
  which is never committed. Others copy the example file and fill in their own.

## Project layouts

- **Standalone home repo (default).** Keep projects beside the home repo or at their existing paths.
  The home repo points to them, following [Matt Pocock's Home Repo Pattern](https://www.aihero.dev/the-home-repo-pattern).
  A project session has its own directory hierarchy and gets home-repo rules when you explicitly bring them in.
  A session started in the home repo may need explicit access to each checkout it uses.

  When asked to connect `owner/repo`, treat it as a GitHub repository. Reuse a local checkout after
  verifying its Git remote. If a clone is needed and the user hasn't specified a destination, suggest
  `../repo` beside the home repo and ask whether to use it or another path. Wait for their choice
  before cloning. Register the checkout path in `.config/home-repo.toml`.
- **Emulated monorepo (alternative).** Keep separate Git repos under `projects/<name>/` and ignore
  `projects/` in the home repo. Everything is under one workspace root and can be reached without extra
  directory flags. A workspace-scoped sandbox can cover every checkout at once, and discovery tools
  that respect Git ignore rules can skip those folders.

Both layouts use the same project list. To switch, update the checkout paths in `.config/home-repo.toml`
and adjust directory access as needed. For nested checkouts, add `projects/` to the home repo's `.gitignore`.
We may revisit the default as we gain experience with both layouts.

## Launchers and shortcuts

**Tool-specific (Claude Code).** Keep shared skills in the home repo's `.claude/skills/`. The project
launcher below adds that repo and passes its `AGENTS.md` explicitly. If your version needs `CLAUDE.md`
when starting directly in the home repo, make that file contain `@AGENTS.md`. See [context](../guidelines/context.md).

In local tests with Claude Code 2.1.331, `--add-dir` made the home repo's skills visible in a project
session, and `--append-system-prompt` brought in its `AGENTS.md`. Starting in a nested checkout did
not pick up home skills or instructions by directory ancestry alone. In a home-repo session,
automatic discovery skipped a Git-ignored project checkout.

Anthropic documents that `/add-dir <path>` can bring in another project's skills, commands and subagents.
Hooks load from the primary project configuration. `/cd` can switch that configuration, while
`CLAUDE_PROJECT_DIR` stays anchored to the starting project.
[Claude Code permissions](https://code.claude.com/docs/en/permissions#working-directories).

Save this as `bin/claude-project` in the home repo. It keeps the current directory, so you can also
run it with `sh /path/to/home-repo/bin/claude-project` from a feature worktree.

```sh
#!/bin/sh
set -eu

home_repo=$(CDPATH= cd -- "$(dirname -- "$0")/.." && pwd -P)
home_rules=$(cat "$home_repo/AGENTS.md")
exec claude --add-dir "$home_repo" \
  --append-system-prompt "Home repo: $home_repo

$home_rules" "$@"
```

Copy `.config/home-repo.example.toml` to `.config/home-repo.toml` and fill in the home name, project names
and paths. Run this from the home repo with Python 3.11 or later. It creates `./.agent-claude` in each
registered checkout and adds `agent-<home>-<project>` and `agent-<home>` to `~/.local/bin`, where `<home>`
is `[home] name`. Each project's local Git exclude file keeps its launcher out of commits.

```sh
python3 - <<'PY'
from pathlib import Path
import re
import shlex
import subprocess
import tomllib

home_repo = Path.cwd()
with (home_repo / ".config/home-repo.toml").open("rb") as config:
    settings = tomllib.load(config)
home_name = settings.get("home", {}).get("name")
if not home_name:
    raise SystemExit("Set [home] name in .config/home-repo.toml")
projects = settings.get("projects", [])
shortcut_dir = Path.home() / ".local/bin"
shortcut_dir.mkdir(parents=True, exist_ok=True)


def check_name(name):
    if not re.fullmatch(r"[A-Za-z0-9][A-Za-z0-9_-]*", name):
        raise SystemExit(f"Use a name with letters, digits, hyphens or underscores: {name}")


def install(path, commands):
    script = "#!/bin/sh\nset -eu\n" + commands + "\n"
    try:
        with path.open("x") as file:
            file.write(script)
    except FileExistsError:
        if path.is_symlink() or not path.is_file() or path.read_text() != script:
            raise SystemExit(f"Move the existing file before installing: {path}")
    path.chmod(0o755)


check_name(home_name)
quote = shlex.quote
project_launcher = quote(str(home_repo / "bin/claude-project"))
for entry in projects:
    name = entry["name"]
    check_name(name)
    project = (home_repo / Path(entry["path"]).expanduser()).resolve()
    if not (project / ".git").exists():
        raise SystemExit(f"Expected a Git checkout root: {project}")
    exclude = Path(subprocess.check_output(
        ["git", "-C", str(project), "rev-parse", "--path-format=absolute", "--git-path", "info/exclude"],
        text=True,
    ).strip())
    exclude.parent.mkdir(parents=True, exist_ok=True)
    with exclude.open("a+") as file:
        file.seek(0)
        if "/.agent-claude" not in file.read().splitlines():
            file.write("\n/.agent-claude\n")

    launcher = project / ".agent-claude"
    shortcut = shortcut_dir / f"agent-{home_name}-{name}"
    install(launcher, f'cd {quote(str(project))}\nexec sh {project_launcher} "$@"')
    install(shortcut, f'exec {quote(str(launcher))} "$@"')

install(shortcut_dir / f"agent-{home_name}", f'cd {quote(str(home_repo))}\nexec claude "$@"')
PY
```

Add `export PATH="$HOME/.local/bin:$PATH"` to your shell startup file if needed. With the home name
`work` and a project named `my-project`, run `agent-work-my-project` from anywhere or `./.agent-claude`
inside its checkout. Run `agent-work` for shared or cross-project work. Rerun setup after adding a project.
If a checkout moves, remove its generated launcher and shortcut before rerunning setup.

**Tool-specific (Codex).** Start in the project and ask the agent to read the home repo's `AGENTS.md`.
Use a user-level skills directory for skills shared across projects. The CLI describes `--add-dir` as
adding writable directories. See the [tool map](../resources/tool-map.md) for skills and file access.

## Work and personal

Start with one home repo for work. If you also use agents privately, make a second home repo from the same skeleton.
Never use one home repo for both. Keep the two on separate accounts and separate remotes.

When work splits into areas that share little, such as internal tools, one customer and agent tooling, you can
make one home repo per area. Give each its own `[home] name`, so their shortcuts differ. List each project in
one home repo only: setup refuses to replace a checkout's `.agent-claude` that another home repo wrote.

Put preferences that apply to all your home repos at user level, so none of them has to repeat them.
Tool-specific (Claude Code): `~/.claude/CLAUDE.md`. Other tools: [tool map](../resources/tool-map.md).

## Files

```text
home-repo/
├── AGENTS.md
├── .gitignore                       contains .config/home-repo.toml
├── .config/
│   ├── home-repo.example.toml       committed
│   └── home-repo.toml               your copy, never committed
├── bin/                            optional launchers
└── notes/
```

`AGENTS.md`:

```markdown
# Home repo

This is my base for shared skills and cross-project work. Project sessions start in the project.

## Start of session
- Read `.config/home-repo.toml` in the home repo for my preferences, paths and projects.
  If it is missing, copy `.config/home-repo.example.toml` to it and ask me to fill it in.

## Going into a project
- Find project paths in `.config/home-repo.toml`. Resolve relative paths from the home repo.
- Before working in a project, read its instruction file (`AGENTS.md` or `CLAUDE.md`) and its README.
  Its rules, and its customer's, win over this file.
- Run git and the project's commands inside the project's directory.
- In a project session, stay in that project. In a cross-project session, use only the projects I name.
- Make changes that depend on project hooks from a session started in that project.
- When I ask to connect a project, use the path or repository I give you. Ask if you need more to identify it.

## What belongs here
- Only what is mine: preferences, notes, learnings, prompts and skills.
- Never copy anything from a customer project here: no code, no data, no secrets.
- Save a learning here only when it holds across projects. Propose a learning about one project
  in that project's files instead.

Guidelines: https://github.com/jprofessionals/agentic-dev (applied <date>)
```

`.config/home-repo.example.toml`:

```toml
[home]
name = "<short name, unique among your home repos, used in shortcut names>"

[me]
role = "<role, and the kind of work I do>"
preferences = [
  "<language>",
  "<how much to ask before acting>",
  "<what evidence to show me>",
]

[paths]
notes = "notes/"
prompts = "<where my own prompts live>"
skills = "<where my own skills live: a directory your tool loads, see the tool map>"

[[projects]]
name = "<name>"
path = "../<name>"   # or an absolute path, or "projects/<name>" for a nested checkout
about = "<one line on what it is>"
```

The stage of a project lives in its own [system profile](../guidelines/system-profile.md), so the list does not repeat it.

## First session

Start a project session and give the agent this prompt once for each project:

```text
Read this project's instruction file and README first. Its rules win over the home repo's.
Then, without changing anything, explain:
1. What it is, and who relies on it.
2. How to run it and its checks.
3. What matters before changing anything: its system profile, rules that are easy to break,
   and anything in its instructions that looks out of date.
```

## Grow out of it

**Work in progress.** With many repos, or when projects need their own long-lived agents, one home base
gets in the way. The next step is an agent per project, with the agents coordinating among themselves:
through [agent mail](https://github.com/jprofessionals/agent-mail), shared calls, a protocol of your own,
or a tool such as [Buzz](https://buzz.xyz/). [agent-dashboard](https://github.com/jprofessionals/agent-dashboard)
lets you follow long-running agents and answer them in one place.

Undecided: which of these to recommend, and at how many projects the switch pays off.
If you run one in a real project, add what you saw in a PR.
