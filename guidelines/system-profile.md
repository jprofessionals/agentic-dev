# System profile

Say how far along the system is, what it handles and who relies on it, so the agent scales effort and care to match.

An agent cannot tell a weekend prototype from a bank's payment system unless you tell it.
Without a profile it guesses, and it usually guesses "medium" for everything.

The profile has three lines. **Stage** says how far along the system is, and scales effort.
**Handles** says what is at stake in the data, and sets floors that no stage lowers.
**Used by** says who relies on the system and what a failure costs them.

## Stage

| Stage | The system is | Posture |
| --- | --- | --- |
| `poc` | A proof of concept, spike or demo. The code is thrown away. | Move fast. Say what was skipped. If it will be shown, make the shown flow work. |
| `mvp` | A first real version. The code is kept, but nobody relies on it yet. | Build to keep. Key user flows must hold. |
| `pilot` | In trial use by a limited group who know it is a trial. | Never lose what users have entered. Keep changes reversible. Key user flows must hold. |
| `production` | In real use. People depend on it. | Never lose data. Keep changes small, reviewable and reversible. Behaviour the task does not change must hold. |

If parts of the system differ, name them on the line: `Stage: production (admin UI: mvp)`. The same works for Handles.
See [testing](testing.md) for how to scale coverage.

## Handles

List every tag that fits what the system processes for real. A POC that runs on synthetic data handles `none`,
until real data arrives.

| Tag | The system holds or moves |
| --- | --- |
| `none` | No real data about people, clients or money. Typical for a hobby project or a tool that only touches code. |
| `customer-data` | Non-public business data that belongs to the client or their users: orders, contracts, customer lists. |
| `personal-data` | Data about identifiable people (GDPR), including names and e-mail addresses of users. |
| `special-category-data` | Health, ethnicity, religion, biometrics and the other GDPR article 9 categories. Sick leave and union membership count. |
| `money` | Amounts, payments, accounting. |
| `confidential` | Trade secrets, unpublished research, classified material, data under a duty of secrecy. |

Keep only the floor lines for your tags when you paste the block.
A tag costs its floor line and nothing more. It does not ask for encryption, audit logs or other machinery,
so declare what the system really handles.
Whether the agent may see real data is a separate choice. See [production data](production-data.md).

## Used by

One or two sentences: who relies on the system, how often, and what a failure costs them. Examples:

- `Used by: only me. Nothing is lost if it breaks.`
- `Used by: 40 case workers at the client, daily. An hour down means paper routines. Wrong output means wrong decisions about people.`
- `Used by: the client's customers, around the clock. Downtime stops payments.`

## Paste into CLAUDE.md / AGENTS.md

```markdown
## System profile
- Stage: <poc | mvp | pilot | production>. <The posture for that stage, from the table>
- Handles: <none, or all that apply of: customer-data | personal-data | special-category-data | money | confidential>
- Used by: <who relies on it, how often, and what a failure costs them>
- Stage scales effort. Handles sets floors that no stage lowers.
- If any of the three lines is missing, ask before writing code. Never lower Stage or Handles without a human saying so.
- If real data of a kind not listed under Handles is about to enter the system, stop and ask for the profile to be updated.

Floors for what the system handles:
- customer-data, personal-data, special-category-data, confidential: keep real records out of logs,
  test fixtures and external services that are not approved for them.
- personal-data: unless the task asks for it, ask before adding a personal field, using one for a
  new purpose, or sending one to a new recipient.
- special-category-data: follow the personal-data floor, and ask before changing who can read the data.
- money: use exact decimal or integer minor units, never floating point. Ask before changing a
  calculation or a rounding rule that the task did not name.
- confidential: nothing leaves the approved environment. Ask before adding an external service,
  an upload or telemetry.
```

Record the exact choice behind a floor, such as the money type and rounding mode, under [locked choices](locked-choices.md).

## Why

- A hobby app and a payment system can both be in production, and a POC can hold real patient data.
  One scale cannot say both things.
- A system can be critical for the people who use it and still handle `none`. A sentence about who relies on it
  tells the agent that, and it gives more to reason from than a scale of low, medium and high.
- A few lines near the top are read before anything else, and one profile rarely fits a whole system.
- A wrong guess costs more than a question, and lowering the profile is a risk decision.
- The tags tell the agent where to be careful. They do not replace the customer's legal and security
  requirements. Link those from the profile when they exist.
