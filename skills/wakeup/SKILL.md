---
name: wakeup
description: Start-of-day briefing from the vault. Use when the owner says "wake up", "/wakeup", "morning", "start of day", or "what's on my plate".
---

# Wake up

Get the owner oriented in one screen. This skill reads and reports. It writes nothing.

## Steps

1. **Todos.** Read every file in `~/vault/projects/*/todos/` (not `archive/`). Keep those with `status: open` or `in-progress` whose `snooze:` date is today or earlier, or absent.
2. **Sort them.** Overdue first, then due in the next seven days, then high priority, then the rest. Split by whose move it is: the owner's, Claude's, waiting on someone else.
3. **Recent work.** Read the last two or three files in `~/vault/daily/` for threads left open.
4. **Inbox.** List anything in `~/vault/inbox/` older than seven days. It should be promoted to a project or deleted.
5. **Vault state.** Run `git -C "$HOME/vault" status --short`. If there are uncommitted changes from an earlier session, say so.

## The briefing

Keep it to one screen:

- **Needs you today:** the owner's overdue and due-soon todos, one line each.
- **Claude can do now:** todos owned by `claude` that are not blocked. Offer to start on the top one.
- **Waiting on others:** one line each, with how long it has been blocked.
- **Left open last time:** from the daily log, only if there is something.
- **Housekeeping:** stale inbox items or uncommitted vault changes, only if there are any.
- **One idea:** at most one line, and only when something in the vault points to a job Claude could take over that the owner has not asked for. Say what it is based on.

When a section is empty, leave it out. Summarize; do not dump whole files.
