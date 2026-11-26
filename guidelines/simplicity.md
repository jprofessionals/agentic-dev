# Simplicity (YAGNI and KISS)

Ask for the smallest thing that works.

Agents often overcomplicate: they add structures, safeguards and abstractions the app does not need
for its actual use. Complexity arrives early, and someone pays to read, change and debug it for years.

## Paste into CLAUDE.md / AGENTS.md

```markdown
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
```

The security and privacy rules the exception points to are the [security baseline](security.md), [secrets](secrets.md)
and the floors in the [system profile](system-profile.md). Paste the ones the project needs.

## Why

- Martin Fowler, [YAGNI](https://martinfowler.com/bliki/Yagni.html): speculative features and abstractions carry a lasting cost in harder change and debugging.
- Google, [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html): warns against over-engineering, while still asking for careful thought about concurrency.
- Small diffs are reviewable diffs, and every dependency is a long-term commitment.
- "Security always gets real prevention" has no limit, so the agent over-builds. Named rules plus
  "propose the rest" keep the floor and add a ceiling.
