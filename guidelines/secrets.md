# Secrets

Keep secrets out of the agent's reach, and let checks catch the ones that slip through.

An agent reads what is in the working directory, and what it reads goes to the model provider. It also commits fast.
A rule in prose stops neither, so set up the checks first. The paste block covers what the checks cannot.

This is about credentials: keys, tokens and passwords. Confidential data is a tag in the [system profile](system-profile.md).

## Setting it up

The strongest measure comes first:

1. **Keep secrets out of the working directory.** Use a secret store and inject the values when the app starts.
   A file that is not there cannot be read by a tool, a shell command or a script.
   Where the project has a `.env`, keep it in `.gitignore` and commit an `.env.example` with fake values.
2. **Scan before the commit and in CI.** A secret scanner in a pre-commit hook stops the commit. The same scan in CI
   catches a commit that skipped the hook. [gitleaks](https://github.com/gitleaks/gitleaks) ships both a pre-commit hook and a GitHub Action.
   Its README says it now gets security patches only, and the Action asks organisations for a licence key. Any maintained scanner does the job.
   On GitHub, [push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection) blocks a push that contains a known secret format, where it is enabled.
3. **Deny the agent the files that remain.** Tool-specific (Claude Code): add rules such as `Read(./.env)` to `permissions.deny`
   in `.claude/settings.json`. Other tools: [tool map](../resources/tool-map.md).
   No tool's deny rule is complete. A script the agent writes can still open the file, which is why step 1 comes first.

## Paste into CLAUDE.md / AGENTS.md

```markdown
## Secrets
- Refer to secrets by name. Never print, log or paste a secret value, and never dump the whole environment.
- A secret scan runs on <pre-commit and CI>. If it fails, stop and say so. Never bypass it.
```

## Why

- What the agent reads enters its context and reaches the model provider. Treat a secret the agent has read as leaked, and rotate it.
- A committed secret stays in the history. Stopping the commit is far cheaper than cleaning the history and rotating the secret.
- A check cannot be skipped the way a rule in prose can. The block is two lines because the hooks carry the rest.
- Printing and logging happen inside the session, where no scanner looks. That part needs the rule.
