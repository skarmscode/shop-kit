---
name: todo
description: Capture, complete, or snooze a vault todo. Use for "/todo <text>", "/todo done <text>", "/todo snooze <text> <when>", and whenever the owner mentions a commitment or reminder in conversation ("remind me Monday to...", "we need to...", "don't let me forget...").
---

# Todo

The lowest-effort way into the vault's todo convention. Read the "Todos" section of `~/vault/CLAUDE.md` if you have not this session.

## Capture ("/todo <text>" or said in conversation)

1. Turn any date into `YYYY-MM-DD`, always the next future occurrence ("Monday" said on a Monday means next week). If the date is unclear, ask one short question. No date is fine.
   - "by Friday" or "before Friday" is a deadline: use `due:`.
   - "on Monday", "remind me Monday", or anything that should not come up before then: use `snooze:` (add `due:` too if there is also a hard deadline).
2. Pick the project from context (default `ops`) and the owner:
   - phone calls, approvals, logins, physical tasks: `owner`
   - things Claude can build, check or draft: `claude`
   - waiting on someone else: `external`, plus `blocked: <today> <who or what>`
3. Search the open todos first (`projects/*/todos/`). If one already covers it, update that one instead.
4. Write `~/vault/projects/<project>/todos/<slug>.md` from `~/vault/system/templates/todo.md`. The slug is a short lowercase title with dashes; if it exists anywhere in the vault, add `-2`. The body is the title, two to six lines of context from the conversation, and what "done" means, so a fresh session could do it cold.
5. Confirm in one line: `Captured <slug> under <project> (owner: <owner>, <date if any>)`.
6. Commit only that file, giving its path relative to the vault with forward slashes: `git -C "$HOME/vault" add <file>` then `git -C "$HOME/vault" commit -m "todo: capture <slug>" -- <file>`.

## Complete ("/todo done <text>")

Match the text against open todos by slug and title. Exactly one match: set `status: done` and `done: <today>`. More than one: list them and ask. Never guess. If the todo has `recur:`, create the next one now: same content, new `created`, and `due` and `snooze` both moved forward by the interval (`yearly` and `<n>y` count in years). For a license or registration renewal, ask for the new date on the renewed document instead of assuming the interval. Commit both files.

## Snooze ("/todo snooze <text> <when>")

Same matching. Set `snooze:` to the date. Leave `due:` alone; if the snooze lands after the deadline, say so. Confirm: `Snoozed <slug> until <date>`. Commit the file the same way as a capture.

## Rules

- Dates live in the frontmatter as `YYYY-MM-DD`. Never write "Monday" into a file.
- One todo per file. Never add a list of todos to a note.
- Nothing from `~/vault/private/`, no individual customer's name, and no logins in a todo title.
