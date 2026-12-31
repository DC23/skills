# Issue tracker: Local Markdown

Issues and PRDs for this repo live as markdown files in `docs/issues/`, committed to git.

## Conventions

- One feature or topic per directory: `docs/issues/<feature-slug>/`
- The PRD, if there is one, is `docs/issues/<feature-slug>/PRD.md`
- Open issues are `docs/issues/<feature-slug>/<NN>-<slug>.md`, numbered from `01` within each feature
- Closed issues live in `docs/issues/closed/<feature-slug>/`, so `docs/issues/` (outside `closed/`) shows only open work
- Refer to an issue by its path, or as `<feature-slug>#NN` (e.g. `auth#01`)
- Triage roles are recorded as lines near the top of each issue file, right under the title (see `triage-labels.md` for the role strings):
  - `Status:` the state role, e.g. `Status: needs-triage`. A closed issue has `Status: done` or `Status: wontfix`
  - `Category:` the category role, e.g. `Category: roadmap`
  - `Labels:` other markers, comma-separated, e.g. `Labels: question`. Omit the line when there are none
- Closing an issue: set `Status: done` (or `wontfix`), then `git mv` it to `docs/issues/closed/<feature-slug>/`, keeping its file name. A PRD moves there too once its feature has no open issues. Remove a feature directory left empty
- Numbers are never reused: the next number in a feature counts both `docs/issues/<feature-slug>/` and `docs/issues/closed/<feature-slug>/`
- Comments and conversation history append to the bottom of the file under a `## Comments` heading

## When a skill says "publish to the issue tracker"

Create a new file under `docs/issues/<feature-slug>/` (creating the directory if needed), using the next free number for that feature (open and closed).

## When a skill says "fetch the relevant ticket"

Read the file at the referenced path. A reference like `auth#01` may be open (`docs/issues/auth/`) or closed (`docs/issues/closed/auth/`): look in both.
