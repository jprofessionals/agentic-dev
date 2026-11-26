# Contributing

Everyone at JPro can and should contribute. The bar is usefulness, not polish.

## What belongs here

- **Core guideline** (`guidelines/`): a rule we have seen work in real projects and expect to fit most of them.
  The core stays small.
- **Advanced practice** (`advanced/`): something a team can build on once the core is in place.
  It does not have to be proven at JPro, but someone must have tested it. Link the source.
- **Template** (`templates/`): something that saved you time and is not tied to one customer.
- **Resource** (`resources/`): a pointer to a tool or a source, internal or external, that changed how you work.

## What does not

- Customer names, code or anything under NDA. Generalise it first.
- Getting started with a tool: installation, licences, and what an employer or customer allows.
  This repo is public and starts from the project you already work in.
- Rules that only apply to one tool version. Link to the vendor docs instead.
- Opinions without a story or a source. "We tried X, it broke Y, now we do Z" beats "always do Z".

## How

1. Open a PR. Small PRs get merged faster.
2. For a new rule: one line the agent can follow, one line on why, and if you can, one line on where it helped.
3. For a new guideline: one paste section and a short "why". Keep the paste block as short as it can be, since
   the agent reads it in every session. The page around it is read once, when a project adopts it, and can run longer
   when it holds tables to choose from. Add the guideline to the right table in the README.
4. Tools, collections and reading go in `resources/`, with a "Checked" date.
5. If you disagree with a rule, open a PR that changes it and explain what you saw. Rules can be removed.
6. When a core rule turns out not to fit most projects, move it to `advanced/`. When an advanced practice has
   proven itself in several projects, move it to `guidelines/`.

## Style

- Write for an agent first and a human second: imperative, concrete, testable.
- Prefer "do X" over "don't do Y" when both work.
- Say each rule once. If another page needs it, link to it.
- No more than one level of headings below the title in guideline files.
- Keep paste blocks tool-neutral. They must work in Claude Code, Codex, OpenCode and Copilot CLI.
- Outside the paste block, mark anything that only one tool has as `Tool-specific (<tool>)`,
  and link to the [tool map](resources/tool-map.md) for the others.
- Mark a page or a section that is not settled as `Work in progress`, and say what is undecided.
