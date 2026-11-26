# Production data

Default to no access and scope any approved reads or writes.

Choose production access separately from the [system profile](system-profile.md). Set the narrowest level that supports the work.

## Access levels

| Level | What the agent can do |
| --- | --- |
| `none` (default) | Work with test or synthetic data. |
| `read-only` | Read approved production data through a scoped read-only account or API. |
| `write-with-approval` | Execute a scoped write after a human approves that specific change. |
| `preapproved-write` | Execute named operations without approval per run. For example, recalculate derived metadata via a scoped API. |

Projects can choose different levels for different data and operations.

## Paste into CLAUDE.md / AGENTS.md

With no access, the block is one line:

```markdown
## Production data
- Access: none. Use test or synthetic data. If a task seems to need real data, stop and ask.
```

With access, use this one, and keep only the line for your level:

```markdown
## Production data
- Access: <read-only | write-with-approval | preapproved-write> to <scope>, approved by <who, link>.
- Use only the account or API set up for this. Treat everything outside the scope as no access.
- <write-with-approval> Get approval for each specific change before running it.
- <preapproved-write> Run only these operations: <list>. Log each change so it can be reversed.
```

## Setting up access

- A human creates and changes the account or API. Scope its permissions to the level and the operations chosen.
- The approval must cover use with the model, under the customer's data rules, and not only access to the data.
- For `preapproved-write`, document how a change is traced and reversed before the first run.

## Why

- Account and API permissions bound what the agent can see or change.
- Data that enters the model's context can reach the model provider. The approval covers that use as well as access to the data.
