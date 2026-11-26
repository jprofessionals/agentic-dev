# Instructions for agents

This repository holds JPro's guidelines for agentic development. You are most likely here
because a consultant asked you to apply them to *another* project. Read this first.

## When applying guidelines to a project

1. Read the target project's existing `CLAUDE.md`, `AGENTS.md` and `README` before suggesting anything.
   Project and customer rules win over this repo.
2. Find or ask for the project's [system profile](guidelines/system-profile.md). It decides how much of the rest applies.
3. Propose changes as a short list: what you would add or change, and one line on why. Do not paste every guideline.
   Start with the core guidelines. Suggest an advanced practice only when the project already has the core in place.
4. Wait for approval before editing files in the target project.
5. Copy only the paste blocks the project needs, and add the source line from [the agent block](templates/agent-block.md).
6. Never install or update plugins, skills or hooks as a side effect. Do it only when asked, and say what you installed.
7. Never suggest installing a full workflow pack on top of another. See [skills and plugins](resources/skills-and-plugins.md).
8. Leave [production data](guidelines/production-data.md) access at `none` unless the project owner names the level and the scope.

## When editing this repository

Follow [CONTRIBUTING](CONTRIBUTING.md). In addition:

- Say each rule once. Each guideline owns its rules in its paste block; elsewhere, link to it.
- Keep paste blocks tool-neutral, and mark the rest as CONTRIBUTING describes.
- Keep the README and `resources/README.md` tables in sync with the files.
- When a paste block changes, update its copy in `templates/example-agents-file.md`.
- Check that relative links resolve and run `git diff --check` before finishing.
