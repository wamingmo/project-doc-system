# {{Project name}} · Project context

> A quick reference for AI agents: **read this file first, then read specific files as needed; do not read the whole repository.**
> Last updated: {{YYYY-MM-DD}} ({{current status in one sentence; e.g. "1.4.8 packaged, pending upload; source includes unreleased work"}})
>
> Usage: replace `{{…}}` with real content and delete sections that do not apply. Write only verified facts; mark anything uncertain as `TBD`.

## 0. Evidence rules (hard)

- **Discuss before changing**: when you find a problem, share your assessment and a proposal first; wait until the user explicitly says "go ahead / fix it / do it" before changing code, docs, or packaging. Read-only investigation is always allowed. For an obvious small bug, state the conclusion and ask first. (Default convention; adjust per project.)
- For **live / real-world state** (deployments, versions, production data, environments), documentation is historical context and **may be stale**. When citing it, write "documented, not verified" and do not treat it as a conclusion.
- If there is no evidence, say "uncertain; need X to confirm". Do not wrap guesses in "probably / should be / likely" as conclusions. If corrected, admit it immediately and update the docs.
- Separate **Verified / Documented (unverified) / Inferred** in answers; never base troubleshooting on inferred facts.

## 1. One-liner

{{What the project does, for whom, current stage; max three lines}}

## 2. Commands

```bash
{{Only verified commands: install / dev / test / build / package / checks}}
```

> Note: {{commands that need a special environment and cannot run in a sandbox, CI, or offline environment}}

## 3. File map

| Path | Responsibility |
| --- | --- |
| `{{path}}` | {{one-line responsibility}} |

{{Key entry points and "do not change from here" notes}}

## 4. Key semantics / data model

{{Core objects and their fields, state machines, permission rules, compatibility constraints; if the project uses schema / migrations, state that schema changes require a migration + tests + old-data regression}}

## 5. Hard rules

1. {{Rules that can be checked mechanically or must be followed: units, ID generation, permission checks, module boundaries...}}
2. {{...}}

## 6. Common change entry points

| If you want to change... | Files / steps |
| --- | --- |
| {{requirement type}} | `{{path 1}}` → `{{path 2}}` → `{{tests}}` |

## 7. Known pitfalls (recurring)

- {{symptom → cause → correct approach; one per line; only pitfalls actually hit, no speculation}}

## 8. Verification

| How | Covers | Notes |
| --- | --- | --- |
| `{{command}}` | {{scope}} | {{what is not covered / unverified}} |

{{Which verification items are "documented" or "unverified" right now}}

## 9. Document index

- [doc/HANDOFF.md](doc/HANDOFF.md) (**read this first in a new session**)
- {{other topic docs}}

## 10. Technical choices (settled; do not reopen)

| Area | Choice | Rejected |
| --- | --- | --- |
| {{area}} | {{choice}} | {{rejected alternative + one-line reason}} |

## 11. Session rules

- After a requirement is accepted, follow the wrap-up process in [doc/HANDOFF.md](doc/HANDOFF.md) and start a new session (follow a project-specific wrap-up skill when one exists).
- Write new facts, conventions, and pitfalls back into the relevant section of this file immediately.
