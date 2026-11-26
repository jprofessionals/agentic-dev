# Domain anchoring

Shared glossary and a visible assumption log.

Agents fill gaps with plausible guesses. In a customer domain, plausible is often wrong:
"order", "case" or "customer" mean something specific, and the agent does not know it.

Start from the [templates](../templates/docs/domain/). They include a couple of example rows.

## Paste into CLAUDE.md / AGENTS.md

```markdown
## Domain
- Use the terms in `docs/domain/glossary.md` in new code, tests and messages, also where older code uses other words.
- If a domain term the task depends on is missing or ambiguous, ask. Do not invent a definition.
- For a gap in a business rule: ask when a wrong guess could give a wrong amount, expose personal or
  confidential data, or be hard to reverse. Otherwise check `docs/domain/assumptions.md`, make the assumption,
  log it there with date and status, and list it in your report. Never reuse a rejected assumption.
- Point to the source of a rule (ticket, document, person) when you can.
```

The glossary says what a word means, and the log holds business rules nobody has confirmed yet.
Technical choices that are costly to change, such as how to represent money or time, do not belong in the log.
The agent asks, and the answer goes in [locked choices](locked-choices.md).

## Why

- One word per concept, everywhere. A wrong domain term spreads through the codebase.
- Hidden guesses become hidden bugs. A log makes them reviewable, and a question is cheaper where a wrong guess is costly.
- Domain terms are often in the customer's language and the code in English. The glossary maps one to the other.
- Keep it short: a glossary of the 20 terms that matter beats a copy of the customer's wiki, because the agent reads it often.
