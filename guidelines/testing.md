# Testing

Use the simplest test that catches the failure.

Agents write a lot of tests quickly. Many of them test the implementation, mock everything,
or assert what the code happens to do. Those tests break on every refactor and catch nothing.

## Paste into CLAUDE.md / AGENTS.md

```markdown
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
- Run: `<command>`. Integration: `<command, if used>`. E2E: `<command, if used>`.
```

## Keeping the suite clean

A test suite needs upkeep like any other code. The reason for touching a test decides what is allowed:

- **The test is red and in the way.** Never change, skip or delete it to get green. The agent says why it thinks the test is wrong, and asks.
- **The task removes or changes the behaviour.** The tests that cover it go or get rewritten in the same change, listed in the report.
  A test that only checks that the removed feature is gone can go too. Keep one where the absence is a requirement, such as access that must stay closed.
- **A refactor renames or moves what the test calls.** Update the test and leave its assertions as they are.
- **The suite has grown.** Too many tests, duplicates, tests of the wrong thing. This is its own task and never a side effect of another one.
  Run the [test audit](../templates/test-audit.md) when the suite gets slow or noisy, and after a large rewrite.

## Tests worth investing in

- A small test can pin down a calculation. An integration test can show whether a write survives a database
  round trip. An E2E test can prove a critical journey whose risk spans the full stack, at a higher cost in runtime and upkeep.
- **Property tests** state something that must always hold, and let a library throw thousands of inputs at it:
  round-trip (decode(encode(x)) = x), invariants (a balance never goes negative), idempotency
  (running twice = once), equivalence (optimised = naive). The inputs don't share the agent's blind spots.
  Libraries: [fast-check](https://fast-check.dev/) (JS/TS), [Hypothesis](https://hypothesis.readthedocs.io/en/latest/) (Python),
  [proptest](https://proptest-rs.github.io/proptest/) (Rust).
- **Mutation testing** changes the code on purpose and checks that a test fails. It reveals assertions that cannot fail.
- **Differential tests** use the old system as the oracle in a migration. Feed both the same generated inputs,
  or sampled inputs approved under [production data](production-data.md), normalise what doesn't matter (whitespace, ordering), and keep a list of approved differences.
  See [AI code migration](https://claude.com/resources/articles/ai-code-migration). During a migration or a rewrite that must keep behaviour,
  add a line to the block: `Add a differential test: old and new, same inputs, compare.`

Property and mutation testing need a library, CI time and upkeep. Decide as a team whether the project wants them,
and note the answer next to the test commands. The agent asks before adding the library, as for any [dependency](simplicity.md).

Tests that are flaky teach the agent to rerun instead of fix. Tests that are slow get run less often.
Run the heavy ones before commit, not on every edit.

## Why

- Tests coupled to public APIs survive a refactor; tests coupled to structure do not.
- An expected value computed with the same logic as the code is wrong in the same way as the code.
- A failing test first proves the fix and stops the regression.
- A test deleted because it is red hides a bug. A test kept after its behaviour is gone is noise.
- Mocks of your own code hide integration bugs. [Testcontainers](https://testcontainers.com/) makes real dependencies cheap.
- Sleeps and retries hide a flaky test's cause instead of fixing it.
- Running the tests is only part of it. See [verification](verification.md) for running the change itself.
- Source for the test kinds above: [Addy Osmani](https://x.com/addyosmani/status/2122590683055993308)
  on how the Claude Code team verifies agent work.
