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

## Install

The bundled helpers need
Python 3.11 or later. If Python is missing, the agent stops at the step
that needs it and tells you why.

Use `gpt-6.2-sol` or Claude Opus 5.6 at medium reasoning effort or higher. Below
that, steps get skipped more often.

Give your agent this request.

```text
Install and enable the complete suite for all my projects from the packages/ directory of https://github.com/benjaminstelzer/scoville-suite.
Preserve personal settings and unrelated Skills. Ask before overwriting conflicting customizations.
Report the installed location and whether the host discovers every member.
```

If your host can't install from GitHub, download the repository and copy each
`packages/<name>/<name>/` directory into the host's Skills location. Don't mix
standalone and suite copies of the same Skill.

### Upgrading

Update all the Skills in your edition together. Keep your project settings
and leave unrelated Skills in place.

### Additional Scoville Skills

#### scoville-ask-for-codex

Scoville Ask gets independent advice from the advisers you choose. It runs in Codex and is installed on its own. Ask your Codex host:

```text
Install this Skill for all my projects from this exact package directory:
https://github.com/benjaminstelzer/scoville-ask-for-codex/tree/main/scoville-ask-for-codex
Preserve personal settings and unrelated Skills. Report the installed location
and whether the host discovers the Skill.
```

## Background

I started building these Skills because an agent could follow every rule
I gave it and still miss the point of the task. I try changes in my own
projects and turn recurring problems into test cases. The
[development notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/docs/README.md)
explain which ideas helped and which ones mostly added work.

## Deprecated

I've retired four Skills. In my tests, **Scoville Scribe Anti-AI-Slop**
and **Scoville Design Anti-AI-Slop** added too little to what current
models could already do.

**Scoville Research** and **Scoville Brainstorm** didn't give me the
results I wanted. There are already good tools for research and for
developing ideas.

## Developer links

Sources, tests and notes for every Skill live in this repository. The
[build guide](development/shared/build/fragments.md) covers builds and checks.

- **scoville-code**: [Source](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-code) | [Tests](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-code/development/tests) | [Notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-code/development/README.md)
- **scoville-plan**: [Source](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-plan) | [Tests](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-plan/development/tests) | [Notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-plan/development/README.md)
- **scoville-ui**: [Source](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-ui) | [Tests](https://github.com/benjaminstelzer/scoville-suite/blob/main/development/tests/test_build_suite.py) | [Notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-ui/development/README.md)
- **scoville-handoff**: [Source](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-handoff) | [Tests](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-handoff/development/tests) | [Notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-handoff/development/README.md)
- **scoville-project-context-cleanup**: [Source](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-project-context-cleanup) | [Tests](https://github.com/benjaminstelzer/scoville-suite/blob/main/development/tests/test_build_suite.py) | [Notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-project-context-cleanup/development/README.md)
- **scoville-skillwriter**: [Source](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-skillwriter) | [Tests](https://github.com/benjaminstelzer/scoville-suite/blob/main/development/tests/test_build_suite.py) | [Notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-skillwriter/development/README.md)
- **scoville-clear-prose**: [Source](https://github.com/benjaminstelzer/scoville-suite/tree/main/members/scoville-clear-prose) | [Tests](https://github.com/benjaminstelzer/scoville-suite/blob/main/development/tests/test_build_suite.py) | [Notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-clear-prose/development/README.md)

## License

The bundled Skills use the MIT license. Each package includes its `LICENSE` file.

