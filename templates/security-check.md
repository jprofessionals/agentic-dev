# Security check

A prompt that makes an agent interview you about a project's security, and fit the security baseline to it.
Run it from inside the project. It works in any agent that can read files.
The agent asks and proposes. It does not edit and it does not build.

**Work in progress.** The [security baseline](../guidelines/security.md) has been tried in a project. This check is newer and less tested.

The baseline is general so that it fits most projects. This check makes it precise for one.
Run it when you adopt the baseline, and again when one of these happens:

- The stage changes, or the system profile gets a new Handles tag.
- The system becomes reachable from the internet, or gets a new kind of user.
- A new integration sends data out of the system.
- An incident or a scan finding shows something the block did not cover.

```text
Fit the security baseline to this project. Do not edit anything and do not build anything.
Interview me, then propose.

Start from the "Security baseline" block in this project's instruction file. If the project has
none, read the block in guidelines/security.md at https://github.com/jprofessionals/agentic-dev
(use `gh` if you can't read it directly). If you cannot get it, ask me to paste it before you start.

1. Read the project's instruction file, including its system profile. Then look at how the
   system is exposed: entry points, login and roles, what it stores, what it sends to other
   systems, how it is deployed, and how packages are updated and scanned.

2. Tell me in a few lines what you found: who can reach the system and from where, and the
   worst realistic outcome given what the profile says under Handles and Used by.

3. Ask me what you could not find out, one question at a time, most important first. Give the
   answer you would guess for each. Typical questions: who the users are and how they log in,
   whether the system is reachable from the internet, who may see or change what, which
   security requirements the customer has, and who should get an alert.
   Ask at most ten questions. Stop when another answer would not change your proposal.

4. Propose:
   - The security block for this project. Drop the baseline lines that do not apply, fill in
     the placeholders, and add at most five lines of its own. Name the mistake each added
     line prevents. The block must not grow longer than the baseline.
   - What a check should enforce instead of a rule, cheapest first.
   - Changes to the system profile, if my answers show that Stage, Handles or Used by is wrong.
   - The gaps between today's code and the block, most serious first, each with a rough cost.
   - What you left out on purpose, and why.
```
