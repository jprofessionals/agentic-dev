# Test audit

A prompt that makes an agent audit a project's test suite: what to keep, rewrite, merge and remove, and what is missing.
Run it from inside the project. It works in any agent that can read files and run commands.
The agent reports and proposes. It does not edit.

See [testing](../guidelines/testing.md) for the rules it checks against. For a large suite, name the part to audit.

```text
Audit this project's tests. Do not edit anything. Report, then wait for my approval.

1. Baseline. Read the project's instruction file, its system profile and the test configuration.
   Run the test command and record: the command, pass, fail and skip counts, wall time, and the
   five slowest tests. If the suite cannot run here, say what is missing and continue by reading.

2. For each test, or each test file in a large suite, name the fault it would catch and the
   assertion that catches it. Then sort it into exactly one group:
   - Keep: it protects behaviour someone relies on.
   - Rewrite: the behaviour matters, but the test checks how the code is built (mock calls,
     private methods, internal structure), or it computes its expected value with the logic under test.
   - Merge: another test catches the same fault at the same level. Name the one to keep.
   - Remove: it covers behaviour that is gone, it only checks that a removed feature is still
     gone, or it cannot fail.
   Slow, skipped or similar-looking is not a reason to remove a test. Keep a test for an absence
   that is a requirement, such as access that must stay closed. When in doubt, keep the test
   and say what evidence is missing. There is no quota.
   Propose removing one of these only with the evidence from step 3: a test for access, privacy,
   money, a migration or concurrency, a regression test from a real incident, or a test that pins
   behaviour before a refactor.

3. Verify "cannot fail" before you claim it. In a scratch copy, break the behaviour the test
   claims to cover and run that test. It must pass on the correct code and fail on the broken code.
   A compile error or a broken fixture proves nothing.

4. Missing. List what has no test that would fail: the calculations and access rules for what the
   system profile lists under Handles, and the key user flows. Propose the simplest test for each.

5. Skipped and flaky tests. List each one, with how long it has been that way if the history shows it.

Report:
- The baseline from step 1.
- A table of the Rewrite, Merge and Remove candidates with file, the evidence, and what still
  protects the behaviour afterwards.
- The missing tests, most important first.
- The three changes that would help most, and what they would save.
```
