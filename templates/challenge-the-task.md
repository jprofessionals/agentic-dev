# Challenge the task

A prompt that makes an agent question a task before any work starts. It finds what is unclear, asks you,
and writes the task back as a goal with acceptance criteria.
Run it from inside the project. It works in any agent that can read files.
The agent asks and proposes. It does not write code.

See [goals](../guidelines/goals.md) for why. The questions the agent would otherwise stop for during the work
come up here, while you are still there to answer them.

```text
I am about to give you the task below. Do not start on it. Find what is unclear or missing,
so we can settle it before the work starts.

Task: <the task>

1. Read the project's instruction file, including its system profile, and the code the task touches.

2. Restate the task as a goal: who needs what, and why. List the acceptance criteria you could
   check yourself. Mark each one you had to guess.

3. Go through the rules in the instruction file. List every question they would make you stop
   and ask during this task. Typical ones: a missing profile line, a domain term or business rule
   the task depends on, a technical choice that is not settled, a new dependency, a new personal
   field, a changed calculation, a need for real data.

4. Challenge the task itself. Is there a smaller change that meets the goal? What would make this
   the wrong thing to build? What could it break for the people who rely on the system?

5. Ask me the questions that would change what you build, most important first. Give the answer
   you would choose for each, and why. Leave out what you can find by reading the code.

When I have answered:
- Write the task back as a goal with acceptance criteria and constraints, ready to hand over.
- List the answers that belong in the project's files, such as the profile, the glossary or the
  locked choices, so the next task does not ask again. Do not edit those files yet.
```
