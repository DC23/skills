# Provenance

Forked from [`setup-matt-pocock-skills`](https://github.com/mattpocock/skills/tree/main/skills/engineering/setup-matt-pocock-skills) by Matt Pocock (MIT licence).

Changes from upstream:

- Targets `DOMAIN_DICTIONARY.md` instead of `CONTEXT.md`
- Drops multi-context layout option (DC23 ecosystem is always single-context)
- Adds seed files for `docs/handoffs/TEMPLATE.md`, `docs/agents/adr.md`, and `docs/agents/plans.md`
- References DC23 skill names (`grill-with-docs`, `domain-review`, `begin-coding`) rather than mattpocock equivalents
- Triage labels cover the three category roles and the `question` / `epic` / `deferred` markers, not only the five states (Section B, `assets/triage-labels.md`)
- Local markdown tracker defaults to `docs/issues/` with a `closed/` folder, never-reused numbers, `<feature>#NN` references, and `Status:` / `Category:` / `Labels:` lines (`assets/issue-tracker-local.md`); `.scratch/` is the older default
- GitHub tracker's list command includes issue and comment dates, so skills can judge an issue's age (`assets/issue-tracker-github.md`)
- `assets/plans.md` adds "Closing a plan": finished or superseded plans move to `docs/plans/closed/`, with a callout saying what replaced them
- `assets/adr.md` holds the "When to write an ADR" rule, the single source that `grill-with-docs`, `domain-review` and `project-handoff` point to
