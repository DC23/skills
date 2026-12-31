# skills

Personal collection of skills, tailored to how I work.

## Installation

Requires Node.js. Run from the root of the project you want to install into, replacing `vX.Y.Z` with a [released version](https://github.com/DC23/skills/tags):

```bash
npx skills add https://github.com/DC23/skills/tree/vX.Y.Z/skills/engineering --skill "*" --agent claude-code --yes
```

This installs every engineering skill at that version. To upgrade, run it again with a newer version. Change `--agent` to target a different agent.

## Engineering

Skills for software development workflows. The priority is quality over speed, and staying in the loop on what the agent builds. See the [Engineering skills README](skills/engineering/README.md) for the thinking behind them.

- [setup-dc23-skills](skills/engineering/setup-dc23-skills/) — Bootstrap a new project with the DC23 engineering skill configuration: issue tracker, triage labels, domain docs, and handoff template.
- [begin-coding](skills/engineering/begin-coding/) — Start a coding session by loading project context, domain model, and session conventions, then confirming the baseline test state.
- [grill-with-docs](skills/engineering/grill-with-docs/) — Stress-test a plan against the project's established domain language and documented decisions; updates the domain dictionary and ADRs inline as terms resolve.
- [to-issues](skills/engineering/to-issues/) — Break a plan into independently-grabbable vertical-slice issues on the project issue tracker.
- [tdd](skills/engineering/tdd/) — Test-driven development with a red-green-refactor loop.
- [project-handoff](skills/engineering/project-handoff/) — Summarise the current session and update project documents so work can continue efficiently in a fresh session.
- [domain-review](skills/engineering/domain-review/) — Work through pending domain candidate terms one at a time, promoting, rejecting, or deferring each into the domain dictionary.
- [triage](skills/engineering/triage/) — Move issues through a triage state machine: classify, reproduce, grill, brief, and close.

## Utility

General-purpose skills not tied to a specific workflow or domain.

- [review-plugin](skills/utility/review-plugin/) — Review a third-party Claude Code plugin or skill for security, intrusiveness, and trustworthiness.
