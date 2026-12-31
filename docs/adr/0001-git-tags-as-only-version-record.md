# 0001: Git tags are the only version record; install through the `skills` CLI

**Status:** Accepted

## Context

The full skill set was installed by a bash script with a hardcoded version and skill list. The script was not portable to Windows, and each release needed a pull request to bump the version, plus tooling to manage the bump. The only requirement is a way to install the full set at a given version, which the `skills` CLI already provides.

## Decision

Remove the install script and the release tooling. Install the full set by pointing `npx skills add` at `skills/engineering/` on a tagged ref, as documented in `README.md`. Do not store a version in any file: a release is a `vX.Y.Z` tag on `main`.

## Consequences

- Releasing needs no version-bump commit or pull request.
- Installation depends on the third-party `skills` CLI and its support for `tree/<ref>/<path>` URLs. The install script had the same dependency.
- `skills/engineering/` is a public interface. Moving or renaming it breaks the documented command, and any skill added there ships in the full set. Skills in `skills/utility/` are not part of the set.
- Tags up to `v1.1.1` still contain the old install script.
