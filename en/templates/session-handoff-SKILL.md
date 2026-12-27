---
name: session-handoff
description: Update doc/HANDOFF.md and switch to a new session when a {{project name}} requirement is accepted or wrapped up. Use when the user says wrap up, handoff, switch session, or the context is too long, or when a requirement is ready to move on from.
whenToUse: The requirement has been accepted by the user; the user asks for a wrap-up or a new session; the same session is about to start an unrelated requirement; the context is clearly getting long and needs a break.
---

# Session wrap-up and handoff ({{project name}})

## When to wrap up

- The user says: wrap up, handoff, switch session, the context is too long
- A requirement is done and the user has accepted it -> wrap up; start the next requirement in a new session
- The user wants to start an unrelated new requirement in the same session -> wrap up first, then suggest a new session
- Do not wrap up: the user is still iterating on the same feature or the task is unfinished (unless the context is so long that a break is required)

## Process (in order)

1. Stop adding changes; leave the working tree compilable.
2. Run one minimal verification (`{{verification command}}`) and record the real result.
3. Update `doc/HANDOFF.md`, keeping the existing sections: Current status / Next steps / Recent changes / Recurring pitfalls / Verification / Version history; do not create a new file. If the project uses another handoff path / file name, follow the project.
4. Reply to the user with three things: the handoff file path, the suggested next step, and "You can start a new session now; read doc/HANDOFF.md and AGENTS.md first."

## Handoff writing

- Change "Last updated" at the top to today.
- In the status table, write only verifiable values; write "documented, not verified" when unsure.
- Point to `file:line`; do not paste code.
- State "unverified" when something has not been verified.

## New-session opening

The first message in a new session usually starts with "read doc/HANDOFF.md and continue". After reading it, restate the goal + next step (1-3 lines), confirm, and only then act. Do not re-read the whole repository.

## Do not

- Do not paste large blocks of code or whole files into the handoff.
- Do not write empty phrases such as "everything is fine" or "done".
- Do not change product code during wrap-up; update the handoff document only (unless the user asks for a quick fix).
