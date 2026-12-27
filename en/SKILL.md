---
name: project-doc-system
description: Establish and maintain a documentation system for AI-assisted development projects (AGENTS.md + doc/HANDOFF.md + optional project-specific handoff skill). Use it to initialize a project quick reference, record current status and next steps, capture recurring pitfalls, and run a wrap-up handoff after a requirement is accepted. Trigger when the user asks to initialize project docs, set up AGENTS.md, write a handoff, wrap up, switch sessions, notes that the context is too long, starts a new development project, or wants to reuse this documentation workflow.
whenToUse: A new project has no AGENTS.md or handoff document yet; scattered docs need to be turned into an operating contract for agents; a requirement has been accepted and the handoff should be updated before starting a new session; the same session is about to start an unrelated new requirement; the user explicitly asks to reuse this documentation workflow.
---

# Project documentation system (AGENTS.md + doc/HANDOFF.md)

## What this is

Write project docs as an **operating contract for the next agent**, not a knowledge archive. Three goals:

1. The next person (usually an AI in a new session) knows at the start what the project is, where it stands, and what to do next.
2. They know where to change things: file map, common change entry points, commands, hard rules.
3. They know where the traps are: past pitfalls written as short entries.

This workflow is not tied to a particular agent tool. Tools that auto-load `AGENTS.md` (such as DSH) will read it at session start; for tools that do not, tell the agent to read `AGENTS.md` and the handoff document first.

## File system

| File | Contents | When to read / update |
| --- | --- | --- |
| `<project root>/AGENTS.md` | Stable info: project one-liner, commands, file map, key semantics, hard rules, change entry points, known pitfalls, document index, session rules | Read at every session start; update immediately when a new fact, convention, or pitfall appears |
| `<project root>/doc/HANDOFF.md` | Volatile info: current status, next steps, recent changes, recurring pitfalls, verification, version history | Read first in a new session; update after a requirement is accepted / at wrap-up |
| `<project root>/doc/*.md` | Topic details: releases, architecture, integrations, deployment... | Read when needed; do not expand them inside AGENTS.md |
| The project's skills directory (DSH example: `.dsh/skills/session-handoff/SKILL.md`, optional) | This project's wrap-up process (specialized from the generic flow) | Triggered at wrap-up; if absent, use this skill's wrap-up process |

- If a tool uses another instruction filename (e.g. `CLAUDE.md`), follow the project's existing convention; do not keep two copies of the same content.
- The handoff directory is always `doc/` (not `docs/`; do not translate the folder name). Name the handoff file for the project language: `HANDOFF.md` in English, `交接.md` in Chinese. If the project already has its own handoff path, follow the project's convention.
- If the tool supports user-level + project-level instructions: put cross-project personal facts at user level and project conventions in the project-level AGENTS.md.
- **One fact in one place**: details live in topic docs; AGENTS.md holds a short summary plus a link. Do not duplicate the same pitfall in both AGENTS.md and the handoff.

## Bootstrap: when the project has no doc system yet

Read-only investigation first; then generate docs:

1. Read `README*`, `package.json` / `pyproject.toml` / `go.mod`, existing `doc/` or `docs/`, `Makefile` / scripts / CI config, directory layout, `git log -20`.
2. Write only what can be verified from code and files: commands, paths, directory layout, dependencies, test commands, data model.
3. Mark unknowns (project goals, forbidden actions, live state, external environments) as `TBD` and list them for the user.
4. Generate `AGENTS.md` (structure: [templates/AGENTS.template.md](templates/AGENTS.template.md)). Trim to the project; do not copy the template wholesale.
5. Generate `doc/HANDOFF.md` (structure: [templates/HANDOFF.md](templates/HANDOFF.md)). Write the real initial state; never invent "done".
6. Optional: create the project-specific wrap-up skill (template: [templates/session-handoff-SKILL.md](templates/session-handoff-SKILL.md)) in the project's skills directory. Skip it if the project already has one.
7. Self-check: every path and command in the docs exists and was run; links point to existing files; remove sentences with no information.

**If docs already exist, do not generate from scratch**:

- Read the existing `AGENTS.md` (or equivalent instruction file), `doc/HANDOFF.md`, README, and topic docs first.
- Merge incrementally only; preserve the user's existing rules, file names, and structure. Ask before conflicting or unclear changes; do not overwrite.
- If a wrap-up process already exists, use it; this skill does not replace it.

At minimum, "next steps" after bootstrap should include: ask the user to confirm `TBD` items and add project goals and constraints that must not be broken.

## Daily: during a session

- A new stable fact (architecture, command, convention, layout change) -> write it into the relevant AGENTS.md section.
- A recurring pitfall -> write it immediately under Known pitfalls or Recurring pitfalls, in one place only; link from the other.
- Live/environment state changes -> update Current status in the handoff doc; if not verified, write "documented, not verified".
- Requirement done and accepted -> run the wrap-up below. About to start an unrelated requirement in the same session -> wrap up first, then suggest a new session.

## Wrap-up: after a requirement is accepted

1. Stop adding changes; leave the working tree compilable / runnable.
2. Run one minimal verification (relevant unit test / typecheck / build, whichever is most relevant) and record the real result; write failures as failures.
3. Update `doc/HANDOFF.md`, keeping the existing sections and not creating a new file:
   - Current status (version, deployed content, changes in this round, verification result, environment)
   - Next steps (numbered list, specific to files / commands)
   - Recent changes (date + title + bullets; keep only recent entries, long history belongs to git)
   - Recurring pitfalls
   - Verification / scripts
   - Version history
4. Reply to the user with three things: the handoff file path, the suggested next step, and "You can start a new session now; read doc/HANDOFF.md and AGENTS.md first."

**Note**: "start a new session after wrap-up", "do not change product code during wrap-up", and "discuss before changing" are defaults; projects may change them. The project's own written rules win.

## New-session opening (fixed action for the next conversation)

After reading the project docs, do these three things before acting:

1. Read `doc/HANDOFF.md` and `AGENTS.md`. If the tool does not auto-load `AGENTS.md`, this is your first action.
2. Restate in 1-3 lines: the goal, current status, next step. If anything is inconsistent or `TBD`, ask first.
3. Do not re-read the whole repository; use the file map and change entry points as needed.

## Writing discipline

- **Four fact categories; do not mix them**: `Verified` (read / ran), `Documented` (old doc says so, not verified), `Inferred`, `TBD`. For live state (deployments, versions, production data, environments), docs are historical and may be stale.
- **Write operational information, not opinions**: commands that can be copied, `file:line` that can be located, conclusions that can be checked. Do not paste code into the docs.
- **Keep only what is current**: delete stale content; git holds history. Do not let docs become less trustworthy as they grow.
- **Say when something is unverified**: tests not run, a device not tested, production not checked — state it.
- **No secrets**: tokens, passwords, auth codes, connection strings, personal data do not go in docs; point to where they are stored instead.
- **Control length**: AGENTS.md should be scannable at a glance and lead straight to change entry points. When it grows, move details to `doc/` and link to them; automatically loaded instructions may have a byte budget, and long files can be truncated.
- **Delete empty sections**: remove headings with no content instead of leaving placeholders.

## When not to use

- One-off scripts or temporary exploration that does not need long-lived docs.
- The project already has a clear documentation standard: follow it; use this skill only when docs are missing or need a consistent format.
- Do not force the wrap-up process onto every task; keep doing the current task while the user is still iterating on the same feature.

## Copying to other projects

Copy the chosen language version (`SKILL.md` + `templates/`) into a skills directory supported by the target project / tool (for example, DSH project-level `.dsh/skills/project-doc-system/` or user-level `~/.dsh/skills/project-doc-system/`; for other tools, their skills directory; if the tool has no skills support, let the agent read `SKILL.md` or provide it as project instructions). Then in a new session in that project say:

> Use project-doc-system to initialize the documentation system for this project.

If the target project already has its own wrap-up process / handoff document, **follow the project's conventions first**; this skill only fills gaps and does not overwrite existing file names or rules.

## Templates

- [templates/AGENTS.template.md](templates/AGENTS.template.md)
- [templates/HANDOFF.md](templates/HANDOFF.md)
- [templates/session-handoff-SKILL.md](templates/session-handoff-SKILL.md) (optional)
