# Example instruction files

Two complete files built from the paste blocks: a small tool, and a system that handles money and personal data.
Both projects are made up. Copy the shape, and take the wording from the guidelines.

The guidelines own the blocks. If a block here differs from its guideline, the guideline is right.

## A small tool

A profile, two blocks and a source line. About 40 lines.

```markdown
# docs-linkcheck

CLI that checks the links in our documentation. Python, no database.

## System profile
- Stage: production. Never lose data. Keep changes small, reviewable and reversible.
  Behaviour the task does not change must hold.
- Handles: none
- Used by: the docs team, in CI on every pull request. If it breaks, pull requests are blocked until someone fixes it.
- If any of the three lines is missing, ask before writing code. Never lower Stage or Handles without a human saying so.
- If real data of a kind not listed under Handles is about to enter the system, stop and ask for the profile to be updated.

## Keep complexity proportionate

Use the simplest design that meets current requirements. Judge risk by this
project's real context (load, users, trust boundaries, concurrent writers,
criticality, how easily failures are noticed and fixed), not by what can be imagined.

- Handle failures that are observed or likely. Don't add locking, retries,
  fallbacks, validation layers or abstractions for merely theoretical ones.
- For unlikely, low-impact, recoverable failures: state the assumption and
  accepted risk in one line and move on. Don't build monitoring or recovery
  machinery to avoid a small fix.
- Prefer cheap, well-known correctness tools (atomic writes, DB constraints)
  over custom mechanisms.
- Touch only what the task needs. Follow the patterns already in the codebase.
- Ask before adding a dependency.

Exception: simplicity never removes a security or privacy rule in this file,
and irreversible data loss always gets real prevention. Propose other security
work with its cost, and build it only when a task or the customer asks.
Low traffic is not proof of safety, and logging is not a safeguard.

## Verification
- Start with the fastest relevant checks. Verify the changed behavior through the entry point
  its users or callers rely on. Follow the project's documented way to start and drive the app.
- Keep existing checks effective. If the change requires updating a check or its configuration,
  explain why and verify that it still catches the failures it is meant to catch.
- Report what you ran, the result, and any checks you could not run.
- If a check still fails after three attempts to fix the cause, stop and bring in a human.
  Say which check failed and what you tried.

How to start and drive the app: `uv run linkcheck docs/`, and `uv run pytest` for the tests.

Guidelines: https://github.com/jprofessionals/agentic-dev (applied 2026-11-20)
```

## A system that handles money and personal data

All eleven core blocks, with only the lines that fit this project. About 130 lines, well under the limit in [context](../guidelines/context.md).

```markdown
# Invoicing service

Creates and sends invoices for the client's subscription customers. Kotlin, Spring Boot, PostgreSQL.

## System profile
- Stage: production (reporting module: poc). Never lose data. Keep changes small, reviewable and reversible.
  Behaviour the task does not change must hold.
- Handles: customer-data, personal-data, money
- Used by: 12 accountants at the client, daily. A wrong amount becomes a wrong invoice to their customer.
  An hour down delays invoicing and loses nothing.
- Stage scales effort. Handles sets floors that no stage lowers.
- If any of the three lines is missing, ask before writing code. Never lower Stage or Handles without a human saying so.
- If real data of a kind not listed under Handles is about to enter the system, stop and ask for the profile to be updated.

Floors for what the system handles:
- customer-data, personal-data: keep real records out of logs, test fixtures and external services
  that are not approved for them.
- personal-data: unless the task asks for it, ask before adding a personal field, using one for a
  new purpose, or sending one to a new recipient.
- money: use exact decimal or integer minor units, never floating point. Ask before changing a
  calculation or a rounding rule that the task did not name.

## Context
- This file holds what applies in most sessions. Detail for one kind of task lives in the files
  below. Read one when the task matches.
  - `docs/migrations.md`: before changing the database schema
  - `docs/invoice-formats.md`: before changing what is sent to a customer
- If a rule here is outdated or contradicts the code, say so instead of working around it.
- Before proposing a new rule for this file, check whether a type, a linter rule or a test
  can enforce it instead.

## Keep complexity proportionate

Use the simplest design that meets current requirements. Judge risk by this
project's real context (load, users, trust boundaries, concurrent writers,
criticality, how easily failures are noticed and fixed), not by what can be imagined.

- Handle failures that are observed or likely. Don't add locking, retries,
  fallbacks, validation layers or abstractions for merely theoretical ones.
- For unlikely, low-impact, recoverable failures: state the assumption and
  accepted risk in one line and move on. Don't build monitoring or recovery
  machinery to avoid a small fix.
- Prefer cheap, well-known correctness tools (atomic writes, DB constraints)
  over custom mechanisms.
- Touch only what the task needs. Follow the patterns already in the codebase.
- Ask before adding a dependency.

Exception: simplicity never removes a security or privacy rule in this file,
and irreversible data loss always gets real prevention. Propose other security
work with its cost, and build it only when a task or the customer asks.
Low traffic is not proof of safety, and logging is not a safeguard.

## Goals
- Before writing code, check the task against the rules in this file. Ask every question they require
  in one round, each with the default you would choose. Include anything that keeps you from saying
  what done looks like.
- For larger work, add a short plan to that round and wait for review. A poc needs no plan.
- If a question comes up later, keep working on the parts that do not depend on the answer.
- Report whether each acceptance criterion was met, missed, or unchecked.
  Tie each result to the available verification evidence.

## Testing
- Scale coverage to the stage: smoke-test a poc, and cover the key user flows from mvp on.
  At any stage, test the calculations and access rules for what the system profile lists under Handles.
- Choose the simplest test that catches the failure: a local test for local behaviour, an integration
  test when the risk is in how components work together, E2E only for the most critical user flows.
- Assert observable behaviour through the public interface. Mock only external systems, time and randomness.
- Never compute an expected value with the logic under test. Use a literal, or an independent
  source such as the old system or a property that must always hold.
- Bug fix: reproduce the bug with a failing test, then fix it. In a poc, reproducing it by hand is enough.
- Change or delete a test only when the task changes or removes the behaviour it covers. List each one
  and the reason in your report. Updating a test for a rename or a move is fine when its assertions stay
  the same. Otherwise never change, skip or delete a test to get a passing run: say why you think the
  test is wrong, and ask.
- Flaky test: find the root cause. No sleeps, no retries until green. If you can't find it, ask.
- Run: `./gradlew test`. Integration: `./gradlew integrationTest`. E2E: not used.

## Verification
- Start with the fastest relevant checks. Verify the changed behavior through the entry point
  its users or callers rely on. Follow the project's documented way to start and drive the app.
- Keep existing checks effective. If the change requires updating a check or its configuration,
  explain why and verify that it still catches the failures it is meant to catch.
- Report what you ran, the result, and any checks you could not run.
- If a check still fails after three attempts to fix the cause, stop and bring in a human.
  Say which check failed and what you tried.

How to start and drive the app: `docs/run-locally.md`

## Domain
- Use the terms in `docs/domain/glossary.md` in new code, tests and messages, also where older code uses other words.
- If a domain term the task depends on is missing or ambiguous, ask. Do not invent a definition.
- For a gap in a business rule: ask when a wrong guess could give a wrong amount, expose personal or
  confidential data, or be hard to reverse. Otherwise check `docs/domain/assumptions.md`, make the assumption,
  log it there with date and status, and list it in your report. Never reuse a rejected assumption.
- Point to the source of a rule (ticket, document, person) when you can.

## Locked choices
These technical choices are settled. Follow them, also where older code does not.
If one looks wrong for the task, stop and say so.

| Choice | Enforced by | Decided |
| --- | --- | --- |
| Money is `BigDecimal`, scale 2, rounded HALF_EVEN. Never floating point. | `Money` type; lint rule bans `double` in `billing` | 2026-03-12, architecture board, ARCH-41 |
| Timestamps are stored in UTC and converted at the edges. | nothing yet | 2026-04-02, tech lead |

- When a task needs a choice of this kind that is not listed, ask, then add the row. Typical cases:
  how to represent money, time or units.
- Never change a row, or weaken what enforces it, without approval.
- When your task touches a row with no enforcement, propose the cheapest one: a type, a linter rule or a test.
- Propose removing a row once the code makes the mistake impossible.

## Security baseline
- Require login for new endpoints by default. Check access on the server for every request,
  not only in the UI.
- Before widening or restricting access to an existing endpoint, say who gains or loses access
  to what and who needs to be told, and get approval.
- Give users, services and tokens the least access that works. Expose only the endpoints and
  ports that users need.
- Use the framework's safe patterns: its login and session handling, parameterised queries,
  output escaping, CSRF protection. Never write your own crypto or session handling.
- Pick maintained, widely used packages and lock their versions. Updates and a vulnerability
  scan run in Renovate and CI. Never suppress a finding without approval.
- Log logins, denied access and admin changes: who, what and when.
  From pilot on, errors and downtime raise an alert to the on-call developer.

## Secrets
- Refer to secrets by name. Never print, log or paste a secret value, and never dump the whole environment.
- A secret scan runs on pre-commit and in CI. If it fails, stop and say so. Never bypass it.

## Production data
- Access: read-only to the invoice archive replica, approved by the client's system owner, see `docs/access.md`.
- Use only the account or API set up for this. Treat everything outside the scope as no access.

Guidelines: https://github.com/jprofessionals/agentic-dev (applied 2026-11-20)
```
