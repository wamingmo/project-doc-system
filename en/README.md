# Project Doc System · English

A documentation system for AI-assisted development: **`AGENTS.md` + `doc/HANDOFF.md`**.

中文版：[../zh/README.md](../zh/README.md)

## Why

Most project docs are written as a knowledge base for humans: architecture overviews, usage notes, design background. They are useful, but what an AI session needs most is different — an **operating contract for the next person taking over**:

- At the start of a session: what the project is, where it stands, what to do next.
- Where to change things: file map, change entry points, commands, hard rules.
- Where the traps are: past pitfalls written down as short entries.

This skill fixes that document structure and, importantly, **when it gets updated**: not when someone remembers, but at the moment a requirement is accepted and the session is wrapped up. The next session starts with the current state.

## File system

| File | Contents | When to read / update |
| --- | --- | --- |
| `AGENTS.md` | Stable info: project one-liner, commands, file map, key semantics, hard rules, change entry points, known pitfalls, document index, session rules | Read at session start; update immediately when a new fact, convention, or pitfall appears |
| `doc/HANDOFF.md` | Volatile info: current status, next steps, recent changes, recurring pitfalls, verification, version history | Read first in a new session; update after a requirement is accepted / at wrap-up |
| `doc/*.md` | Topic details: releases, architecture, integrations, deployment... | Read when needed; do not expand them inside AGENTS.md |

Generated at the root of the target project:

```text
project/
├─ AGENTS.md
└─ doc/
   └─ HANDOFF.md
```

If the project already has `AGENTS.md`, a handoff document, or its own documentation rules: **read first, merge incrementally, do not overwrite**; ask when unsure.

> The handoff directory is always `doc/` (not `docs/`, and the folder name is not translated). The English handoff file is `doc/HANDOFF.md`; the Chinese version uses `doc/交接.md`.

## Install

1. Pick a language version and copy its contents into a skills directory supported by your agent tool. Make sure `SKILL.md` ends up at the skill root.

```bash
# Example: DSH, project-level; run from the repository root
mkdir -p .dsh/skills/project-doc-system
cp -r en/. .dsh/skills/project-doc-system/
```

- **DSH project-level**: `.dsh/skills/project-doc-system/`
- **DSH user-level**: `~/.dsh/skills/project-doc-system/`
- **Other tools**: use their skills directory; if the tool has no skills support, ask the agent to read `SKILL.md` directly or provide its contents as project instructions.

## Quick start

1. In a new session in the target project, say:

   > Use project-doc-system to initialize the documentation system for this project.

2. It reads the project first (README, config, layout, git log) and creates `AGENTS.md` and `doc/HANDOFF.md` using only verifiable content. Anything uncertain is marked `TBD` and listed for you.
3. Keep developing as usual. After a requirement is accepted, say:

   > Wrap up / hand off / switch session

   It stops changes, runs one minimal verification, updates the handoff document, and tells you a new session can start.
4. A new session should start by reading `doc/HANDOFF.md` and `AGENTS.md`. If your tool auto-loads `AGENTS.md`, confirm it is still current.

## Files in this folder

```text
en/
├─ README.md
├─ SKILL.md                   # main workflow for the agent
└─ templates/
   ├─ AGENTS.template.md      # generates the target project's AGENTS.md
   ├─ HANDOFF.md              # generates doc/HANDOFF.md in the target project
   └─ session-handoff-SKILL.md # optional project-specific wrap-up skill template
```

`AGENTS.template.md` is intentionally not named `AGENTS.md`: some tools auto-load any file named `AGENTS.md` as instructions, so a template under a skill package would be misread. Copy/rename it to `AGENTS.md` at the target project root when generating docs.

## Design notes

- **Three layers**: `AGENTS.md` = stable conventions; handoff document = current state; other docs under `doc/` = details read on demand. No single file has to carry everything.
- **One fact in one place**, with links elsewhere.
- **Evidence discipline**: Verified / Documented / Inferred / TBD. Live state may be stale; say so when unverified.
- **Update timing**: wrap-up updates the handoff after a requirement is accepted; new pitfalls and conventions are written back immediately.
- **A handoff is not a status report**: write only information that can be executed or verified; do not paste code; do not write "everything is fine".
- **Existing projects are safe**: merge first, never overwrite; ask when unsure.
- **No secrets**: tokens, passwords, auth codes, connection strings, and personal data do not go in the docs.

## Notes

- Agent tools differ in whether they auto-load `AGENTS.md`. If yours does not, tell the agent at the start of a session to read `AGENTS.md` and the handoff document.
- This workflow suits long-running projects; one-off scripts do not need it.
- "Start a new session after wrap-up", "discuss before changing", and "do not change product code during wrap-up" are defaults and can be adjusted in the project's own `AGENTS.md`.

## License

MIT © wamingmo
