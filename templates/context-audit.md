# Context audit

A prompt that makes an agent audit what it is given at the start of every session in a project.
Run it from inside the project. It works in any agent that can read files and run commands.
The agent reports and proposes. It does not edit.

See [context](../guidelines/context.md) for the rules it checks against.

```text
Audit this project's agent context. Be strict: a line stays only if you can name the mistake
it prevents. Do not edit anything. Report, then wait for my approval.

1. Inventory. List every file your tool loads at the start of a session here: instruction files
   (AGENTS.md, CLAUDE.md, .github/copilot-instructions.md and similar) in this directory, in parent
   directories and at user level, plus the files they import. Give the line count of each.
   List the enabled skills and MCP servers separately, since their descriptions are loaded too.

2. Sort every line of the always-loaded files into exactly one group:
   - Keep: the agent would likely make a mistake without it. Name the mistake.
   - Enforce: a type, a linter rule, a test or a hook could catch it. Name the cheapest one.
   - Move: it matters for one kind of task only. Name the file it should live in and when to read it.
   - Delete: duplicated, obvious from the code or README, too vague to act on, or about finished work.
   - Wrong: it contradicts the code or another rule. Show both sides.

3. Verify the facts. Check every command, path, script and tool the files mention. Run the ones
   that only read or test. Look up, and do not run, anything that deploys, deletes or writes
   outside this repository. Report each one that is missing or fails.

4. Look for gaps: no system profile, no command for running the tests and checks, or a rule
   that points to a file that does not exist.

5. Compare the instruction files with each other. Report every rule that appears in more than
   one of them, and where the copies differ.

Report:
- A table with file, lines now and lines after your proposal.
- The lines in each group, with file and line number and your evidence.
- The three changes that would help most.

If the project has no instruction file, say so. Then propose a short one: the system profile
with the values left for me to fill in, the verified commands to build, test and check, and at
most five rules that are not obvious from the code, each with the mistake it prevents.
```
