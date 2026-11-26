# Fewer input tokens

Less noise in the context means cheaper runs and sharper agents.
What belongs in the instruction file is covered in [context](../guidelines/context.md). This page lists tools.

- [RTK (Rust Token Killer)](https://github.com/rtk-ai/rtk) condenses shell output from commands like Git and test runners before it reaches the agent.
  Try `rtk git status` directly, or follow the setup instructions for your agent. Use `rtk bypass git status` for full output and `rtk gain` for estimated token savings.

Checked: 2026-11-18
