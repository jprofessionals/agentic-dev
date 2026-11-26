# Agentic development at JPro

Short, concrete guidelines for working with coding agents. The paste blocks work the same in
Claude Code, Codex, OpenCode and Copilot CLI.
These are defaults, not laws. Take what helps your project and your customer, and skip the rest.

This repo is a starting point for the project you already work in. How to get a tool installed,
licensed and approved is outside its scope.

## Start here

1. Declare a [system profile](guidelines/system-profile.md) for the project.
2. Add the core paste blocks the project needs to your `AGENTS.md`. Few projects need all eleven.
   See [the agent block](templates/agent-block.md).
3. Run the [context audit](templates/context-audit.md) to check what your agent is given each session.
4. Add `docs/domain/` from [templates](templates/docs/domain/) if the project has a domain worth naming.

Example: a small internal tool with no personal or client data gets `Stage: production`, `Handles: none` and a `Used by` line,
plus the [simplicity](guidelines/simplicity.md) and [verification](guidelines/verification.md) blocks.
Add the [domain block](guidelines/domain.md) if project-specific terms are easy to misread.
See [two complete examples](templates/example-agents-file.md).

Or let an agent do it. See [Using this repo with an agent](#using-this-repo-with-an-agent).

New to agents, or working across a handful of projects? Use a [home repo](templates/home-repo.md) for shared skills
and cross-project sessions, and start in the project for single-project work.

## Core guidelines

The minimum we expect to work for most projects. We are trying it out in our own projects now. Each has one block to paste into `CLAUDE.md`/`AGENTS.md`, and a short "why".

| Guideline | In one line |
| --- | --- |
| [System profile](guidelines/system-profile.md) | Say how far along the system is, what it handles and who relies on it, so the agent scales effort and care to match. |
| [Context](guidelines/context.md) | Keep what the agent reads every session short, true and relevant. |
| [Simplicity (YAGNI and KISS)](guidelines/simplicity.md) | Ask for the smallest thing that works. |
| [Testing](guidelines/testing.md) | Use the simplest test that catches the failure. |
| [Domain anchoring](guidelines/domain.md) | Shared glossary and a visible assumption log. |
| [Locked choices](guidelines/locked-choices.md) | Write down the technical choices that are settled, and let the code enforce them. |
| [Goals, not tasks](guidelines/goals.md) | Give a goal and acceptance criteria, not a recipe. |
| [Verification](guidelines/verification.md) | Run relevant checks, exercise the change, and show the evidence. |
| [Security baseline](guidelines/security.md) | Name the security that every system gets, so the agent builds that and proposes the rest. |
| [Secrets](guidelines/secrets.md) | Keep secrets out of the agent's reach, and let checks catch the ones that slip through. |
| [Production data](guidelines/production-data.md) | Default to no access and scope any approved reads or writes. |

The [context audit](templates/context-audit.md) and the [test audit](templates/test-audit.md) are prompts that make an agent
check a project against these guidelines and report what to change.
[Challenge the task](templates/challenge-the-task.md) settles the open questions before the agent starts working,
the [security check](templates/security-check.md) fits the security baseline to one project,
and [run and verify locally](templates/docs/run-locally.md) is a skeleton for how to start and drive the app.

## Advanced

Practices to build on once the core is in place. Others have tested them and the sources are linked,
but not all are proven across our own projects.

| Practice | In one line |
| --- | --- |
| [Verification at scale](advanced/verification-at-scale.md) | Let the checks decide what needs a human. |
| [Learn from misses](advanced/learn-from-misses.md) | Track recurring misses and turn them into checks or reviewed rules. |

## Resources

Useful, but not rules. See [resources](resources/README.md) for the tool map, skills and plugins, large codebases,
fewer input tokens, memory, AI software factories, other agents and tools, and further reading.

This repo says *how we work*. JPro's *tools* (skills, plugins, hooks) live elsewhere:
[agent-toolbox](https://github.com/jprofessionals/agent-toolbox) is where new ones are tried out with evals,
and [shared-skills](https://github.com/jprofessionals/shared-skills) holds the ones that have proven themselves.
Both are only visible inside JPro for now.

## Using this repo with an agent

From inside your project, give your agent a prompt like this:

> Read the guidelines in https://github.com/jprofessionals/agentic-dev (use `gh` or `glab` if you
> can't read it directly). Compare this project's `CLAUDE.md`/`AGENTS.md` with them. Propose the
> smallest set of changes that would help, explain why for each, and wait for my approval before editing.

The agent-facing instructions are in [AGENTS.md](AGENTS.md).

## Contributing

Open a PR. Keep it short: a rule an agent can follow, and one line on why.
A core rule earns its place by working in real projects. An advanced practice needs a source that has tested it.
Details in [CONTRIBUTING](CONTRIBUTING.md).

## License

[MIT](LICENSE).
