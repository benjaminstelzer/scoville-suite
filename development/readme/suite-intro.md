# Scoville Suite

You ask an agent to fix a bug. It writes a patch, runs the tests and
reports success. Did any of those tests actually cover the bug?

Scoville helps the agent check the case you reported. If the work takes
several sessions, you can keep the decisions in the repository and give
the next agent a short account of what's still open.

Use this edition with Claude Code or another Agent Skills host. For Codex
desktop, use [Scoville Suite for Codex Mainloop](https://github.com/benjaminstelzer/scoville-suite-for-codex-mainloop).
It also includes Workflow, Ask and Setup.

Scoville measures chili heat. Adding more instructions to an agent is
easy. Figuring out which ones actually help takes a little longer.

| Skill | What it does |
| --- | --- |
| [Code](members/scoville-code/README.md) | Finds the cause of a bug, implements changes and checks the result. |
| [Plan](members/scoville-plan/README.md) | Records what you've decided, what you've finished and what's still open. |
| [UI](members/scoville-ui/README.md) | Builds and audits interfaces with the project's framework and design system. |
| [Handoff](members/scoville-handoff/README.md) | Gives you a prompt to continue unfinished work in another chat. |
| [Project Context Cleanup](members/scoville-project-context-cleanup/README.md) | Adds and revises project rules without losing what made them useful. |
| [Skillwriter](members/scoville-skillwriter/README.md) | Helps you write and review Skills and reusable prompts. |
| [Clear Prose](members/scoville-clear-prose/README.md) | Writes German and English text that you follow on the first reading. |
