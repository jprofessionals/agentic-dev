# Security baseline

Name the security that every system gets, so the agent builds that and proposes the rest.

"Be secure" has no limit. An agent told only that fills it with whatever it can imagine: encryption layers,
audit logs, tooling nobody asked for. An agent told nothing skips the login check on the one endpoint that matters.
A short baseline gives both a floor and a ceiling.

Use it for anything that has users or listens on a network. A command-line tool that only reads local files can skip it.

The block is a default that fits most projects, so it cannot be precise for yours. Run the
[security check](../templates/security-check.md) to fit it: the agent interviews you, drops the lines that do not apply
and proposes the few that are specific to the project. Run it again when the stage, the data or the exposure changes.

## Setting it up

Move what a check can do out of the agent's hands:

1. **Keep packages current.** Turn on [Dependabot](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-version-updates)
   or [Renovate](https://docs.renovatebot.com/), so updates arrive as pull requests.
2. **Scan for known vulnerabilities in CI.** Use the scanner your ecosystem has, and let a finding fail the build.
3. **From pilot on, send errors and downtime to someone.** Name who gets the alert in the block.

## Paste into CLAUDE.md / AGENTS.md

```markdown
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
  scan run in <Dependabot or Renovate, and CI>. Never suppress a finding without approval.
- Log logins, denied access and admin changes: who, what and when.
  From pilot on, errors and downtime raise an alert to <who>.
- In a poc, keep the app off the internet or behind one shared login, and say what was skipped.
```

The ceiling is in the [simplicity](simplicity.md) block: the agent proposes other security work with its cost,
and builds it only when a task or the customer asks.
Credentials have their own rules in [secrets](secrets.md), and what the data demands is in the floors of the [system profile](system-profile.md).
The customer's own security requirements come on top. Link them from the profile.

## Why

- A named baseline can be reviewed and checked. "Real prevention" cannot.
- Access checked only in the UI is open to anyone who calls the API directly.
- A task rarely states the access policy of the endpoints it touches. Closing a public one breaks its callers,
  and opening a private one exposes data at once. Both are a decision for a human.
- Home-made crypto and session handling fail in ways a framework has already fixed.
- Most known vulnerabilities arrive through packages. An update bot and a scan catch them without anyone remembering to look.
- A security log answers who did what after something has gone wrong.
- Story: when we set up a new mvp project, we kept `Handles: none` partly from fear that a higher tag would
  set off encryption, audit logs and privacy tooling. The open-ended rule was the problem, not the tag.
