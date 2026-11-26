# Locked choices

Write down the technical choices that are settled, and let the code enforce them.

An agent picks a plausible default for every choice nobody made for it: a `double` for money, local time
for a timestamp, a second date library. Each one looks fine in review and is expensive to undo later.

## Paste into CLAUDE.md / AGENTS.md

```markdown
## Locked choices
These technical choices are settled. Follow them, also where older code does not.
If one looks wrong for the task, stop and say so.

| Choice | Enforced by | Decided |
| --- | --- | --- |
| <Money is `BigDecimal`, scale 2, rounded HALF_EVEN. Never floating point.> | <`Money` type; lint rule bans `double` in billing> | <2026-03-12, architecture board, link> |
| <Timestamps are stored in UTC and converted at the edges.> | <nothing yet> | <> |

- When a task needs a choice of this kind that is not listed, ask, then add the row. Typical cases:
  how to represent money, time or units.
- Never change a row, or weaken what enforces it, without approval.
- When your task touches a row with no enforcement, propose the cheapest one: a type, a linter rule or a test.
- Propose removing a row once the code makes the mistake impossible.
```

## What goes in the table

- **Choices that are easy to get wrong and costly to change.** Representation of money, time, identifiers and units.
  Rounding. The one library for a concern. Formats that cross a system boundary.
- **The outcome, in one line.** The reasoning lives in the record that `Decided` links to.
- **Decided is optional.** Fill in the date, who decided, and a link to the record when the project needs a trail,
  as a bank does. Keep the record where the customer keeps its decisions. A hobby project leaves the column empty or drops it.
- **Not business terms.** What a word means belongs in the [glossary](domain.md).
- **Not style.** Formatting and naming belong in the formatter and the linter.

## Why

- The agent sees the table in every session, so it follows the choice the first time instead of after a failed review.
- The second column shows what holds when the agent does not read the table. A row with "nothing yet" is a risk you can see.
- The table shrinks as enforcement grows, which keeps the [context](context.md) small. Removing a row does not remove the record it linked to.
- Enforcement prevents the mistake, and a document can only explain it. A project that cannot afford the mistake
  needs both: the check in the code, and a trail of who decided and why.
- This is not an ADR. An ADR records the deliberation behind one decision. The table records the outcome and what
  enforces it, and points to the deliberation where the customer already keeps it.
- Source: the `/correct` skill in Lauren Tan's [pstack](https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md)
  fixes a repeated mistake in types, lint or tests first, and keeps a table that pairs each remaining rule with what enforces it.
  pstack keeps no record of decisions. The `Decided` column is our addition, for projects that must show one.
