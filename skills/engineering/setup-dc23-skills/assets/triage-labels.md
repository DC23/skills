# Triage Labels

The skills speak in terms of canonical roles: five **state** roles, three **category** roles, and three extra markers. This file maps them to the actual label strings used in this repo's issue tracker. Every triaged issue carries exactly one state and one category, except where a marker below says otherwise.

## State roles

| Role | Label in our tracker | Meaning                                  |
| ---- | -------------------- | ---------------------------------------- |
| `needs-triage`  | `needs-triage`  | Maintainer needs to evaluate this issue  |
| `needs-info`    | `needs-info`    | Waiting on reporter for more information |
| `ready-for-agent` | `ready-for-agent` | Fully specified, ready for an AFK agent  |
| `ready-for-human` | `ready-for-human` | Requires human implementation            |
| `wontfix`       | `wontfix`       | Will not be actioned                     |

## Category roles

| Role | Label in our tracker | Meaning                                              |
| ---- | -------------------- | ---------------------------------------------------- |
| `bug`         | `bug`         | Something is broken                                  |
| `enhancement` | `enhancement` | A feature or improvement requested by the community  |
| `roadmap`     | `roadmap`     | Planned work initiated by the maintainer             |

## Other markers

| Role | Label in our tracker | Meaning                                                      |
| ---- | -------------------- | ------------------------------------------------------------ |
| `question` | `question` | Parked in `needs-triage`: needs a grilling session before a state can be chosen |
| `epic`     | `epic`     | Tracks a body of sub-issues; no triage state applies         |
| `deferred` | `deferred` | Maintainer is ignoring this for now; sits on top of any state |

How each role is recorded (a label, a line in the issue file, ...) is described in `issue-tracker.md`.

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

Edit the right-hand column to match whatever vocabulary you actually use.
