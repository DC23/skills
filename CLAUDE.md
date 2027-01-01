# Skills Repository

A personal collection of Claude Code skills, developed and maintained by DC23.

## What This Repo Is

Each skill lives in `skills/<category>/<name>/` and contains at minimum a `SKILL.md` — the instruction file loaded when the skill is invoked. Some skills include a `PROVENANCE.md` noting upstream sources.

Skills installed into the Claude Code harness live in `.claude/skills/`. The `skills/` directory is the source of truth; `.claude/skills/` is a build artefact populated by the `skills` CLI (see `README.md` for the command). Never edit `.claude/skills/` directly.

## Skill Structure

```
skills/<category>/<name>/
  SKILL.md        # Required. Frontmatter + workflow instructions.
  PROVENANCE.md   # Optional. Upstream attribution and licence notes.
```

Frontmatter fields in `SKILL.md`:

- `name` — matches the directory name and the slash command
- `description` — used by the harness to decide when to auto-invoke; be specific
- `argument-hint` — shown in the UI when the user invokes the skill with arguments
- `disable-model-invocation` — set `true` to prevent recursive model calls (useful for review/audit skills)

## Working on Skills

**Always edit `skills/`, never `.claude/skills/`.** Both directories contain `SKILL.md` files with identical names — `.claude/skills/` is what the harness invokes at runtime, but `skills/` is what gets edited. Source changes reach the installed copy only when the skills are reinstalled. If an issue, brief, or acceptance criterion says "update both files", that is wrong — flag it and edit only the source.

Use `/skill-creator` to create, edit, evaluate, or benchmark skills. It handles the full lifecycle: drafting, evals, description optimisation, and packaging.

Use `/review-plugin` before installing any third-party skill.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues on `DC23/skills`. See `docs/agents/issue-tracker.md`.

Issues derived from the upstream skills repo go stale within months: recheck them against current upstream before acting.

### Triage labels

Uses the canonical state, category and marker labels with default strings. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: `docs/DOMAIN_DICTIONARY.md`, `docs/adr/` for decisions. See `docs/agents/domain.md`.

## GitHub Instructions

The `main` branch is protected — all changes must be made in a feature branch and merged via pull request.

Agents may push a feature branch and open a pull request for it, then stop. The user reviews and merges every pull request: agents must not approve, merge, or enable auto-merge, even if the token permits it.

Releases follow semver. Tag `vX.Y.Z` on the main commit to release, then push the tag. The tag is the only version record — there is no version in the repo to bump. See `docs/adr/0001-git-tags-as-only-version-record.md`.

## Conventions

- British English in skill prose
- Keep skill instructions focused — one skill, one job
- Reference upstream sources in `PROVENANCE.md`, not in `SKILL.md`
- Eval output goes in `.claude/evals/` (gitignored)
