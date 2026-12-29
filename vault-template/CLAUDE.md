# Vault conventions

This vault is the business's working memory: a set of plain notes that Claude reads from and writes into. It holds the why, the current state, and how things work. Business files themselves (drawings, programs, spreadsheets, the bound book) stay where they already live; the vault points at them.

## When sources disagree

the real thing (the file, the system, the document) > a project's `_index.md` > `knowledge/` > Claude's own memory.
When unsure, check the real thing instead of trusting a note.

A note whose frontmatter says `status: unconfirmed` or `status_of_facts: unconfirmed` is second-hand: someone else wrote it about this business. Check each fact in it with the owner before relying on it, and change the line to `confirmed: <date>` once every fact has been checked.

## Do not touch

`.git/`, `.obsidian/`, `system/`, any `archive/` folder. Read `private/` only when a task needs it.

## How notes flow

inbox → projects → output → knowledge. Notes move forward through these stages.

1. **Capture** goes to `inbox/`. No organizing. Anything that is not a daily-log line, not work on an active project, and not a harvest lands here first. Inbox items should be promoted or deleted within a week.
2. **Work** goes to `projects/<name>/` (`notes/`, `research/`, `decisions/`, `reference/`, `todos/`).
3. **Finished work** gets one note in `output/YYYY-MM-DD-<project>-<slug>.md`: what was finished and where it lives.
4. **Lessons** go to `knowledge/`, and only through the `/harvest` skill. A knowledge note is a fact worth keeping that a future session would otherwise have to rediscover.

Raw material (price lists, manuals, exported data) goes in `reference/` or a project's `reference/`, never in `knowledge/`.

## Where Claude writes

- Undecided capture: `inbox/`.
- Daily log: `daily/YYYY-MM-DD.md`, appended to, a few lines per session.
- Project work: straight into `projects/<name>/`.
- This PC, the network, other machines: `infra/`.
- `knowledge/`: through `/harvest` only.

## Every note Claude writes starts with frontmatter

```
---
author: agent
created: YYYY-MM-DD
source: <the skill or session that wrote it>
---
```

## Knowledge notes stay checkable

Every note in `knowledge/` also carries `verified: <date>`, `verify: <how to re-check it>` and `harvested-from: <the note it came from>`. If a fact looks stale, re-check it.

## Finding things

This file → the top `_index.md` → the folder's `_index.md` → the note. Keep each `_index.md` current when you add something a later session will need to find.

## Naming

Give notes titles that stand on their own (`Quoting: shop rate rules`, not `Rules`).

## Security

- Never write passwords, API keys or logins anywhere in the vault. Write where the login is kept.
- Individual buyers, any customer's personal contact details, anything linking a person to a firearm, and other regulated or personal data go only in `private/`. Naming a business the shop deals with (a dealer, a supplier, a company it machines for) in ordinary notes is fine. That folder is excluded from git and must never be copied or synced anywhere without the owner's say-so.
- Follow the owner's rule on controlled technical data (in `~/.claude/CLAUDE.md`, "Sensitive data") before writing drawings, dimensions or process detail into any note.

## Todos

A todo is one small file in `projects/<name>/todos/` (catch-all: `projects/ops/todos/`). Copy `system/templates/todo.md`. The frontmatter is the contract:

- `status: open | in-progress | done | dropped | paused`
- `owner: claude | owner | external` (whose move it is)
- `created:` and optional `due:` and `done:`, always as `YYYY-MM-DD`, never as words
- `snooze: YYYY-MM-DD` to hide it until that date
- `priority: high | medium | low`
- `blocked: YYYY-MM-DD <reason>` when waiting on something
- `recur: daily | weekly | monthly | yearly | <n>d | <n>y` for repeating todos
- `tags: [todo, <project>]`

The filename is a short unique slug. The body is the context and what "done" means, written so a fresh session could do it without the original conversation. Finishing a repeating todo means creating the next one, with `due` and `snooze` both moved forward by the interval. Done todos older than two weeks move to `todos/archive/`. Capture through the `/todo` skill; never leave a reminder as a line in a note.
