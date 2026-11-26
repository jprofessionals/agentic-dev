# Verification

Run relevant checks, exercise the change, and show the evidence.

Without a way to verify, you have to check everything yourself, and you can only run one or two agents.
With a strong feedback loop, you define what "done" looks like and review the evidence.

## Paste into CLAUDE.md / AGENTS.md

```markdown
## Verification
- Start with the fastest relevant checks. Verify the changed behavior through the entry point
  its users or callers rely on. Follow the project's documented way to start and drive the app.
- Keep existing checks effective. If the change requires updating a check or its configuration,
  explain why and verify that it still catches the failures it is meant to catch.
- Report what you ran, the result, and any checks you could not run.
- If a check still fails after three attempts to fix the cause, stop and bring in a human.
  Say which check failed and what you tried.

How to start and drive the app: <command or path to the description>
```

## Setting it up

- **Match the check to the change.** Call the changed API, run the CLI with a sample input, or check the links
  in edited documentation. For a UI change, exercise the affected flow in a browser or simulator.
- **Write down how to run the app.** How to start it, drive it and tell that it works, as close to the code
  as you can. Start from the [template](../templates/docs/run-locally.md).
  Make it fast and reliable: it is your smoke test harness. For web, the agent can drive the app
  through Playwright or the [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/).
  Tool-specific (Claude Code): make it a `verify` skill in `.claude/skills/verify/`, see
  [verification loops with skills](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills).
  Other tools: [tool map](../resources/tool-map.md).
- **Then build on it.** Hooks, checks triggered by the diff, a tuned reviewer and gates are in
  [verification at scale](../advanced/verification-at-scale.md).

## Why

- Fast checks shorten the feedback loop. Running an updated check against a known failure shows it still works.
- Three attempts, then a human: a check that keeps failing needs a decision, not another retry.
- When a check pulls in a human, it should say why, so they don't have to work it out from the diff.
- Source: [Addy Osmani](https://x.com/addyosmani/status/2122590683055993308) on how the Claude Code team
  verifies agent work.
