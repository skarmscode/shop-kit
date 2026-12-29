---
name: wrapup
description: End-of-session housekeeping. Saves what the session learned into memory, the identity file and the vault, then commits the vault. Use when the owner says "wrap up", "/wrapup", "end of session", or "before I go".
---

# Wrap up

Save what this session produced into the right place, so the next session starts with it.

## Principle

Save only what is lasting and not obvious. Put each thing in one place and link to it instead of repeating it. Correct what is now stale and delete what turned out wrong; do not only add. Touch only what this session was responsible for. When there is nothing worth saving in a category, say so and skip it.

## What goes where

| The thing | Where |
|---|---|
| Who the owner is, how they like to work, corrections they gave | Claude's memory, or `~/.claude/CLAUDE.md` if it should apply to every session |
| How the business works, decisions and their reasons, vendor and customer process | the vault, under `projects/<name>/` |
| Something finished | one note in the vault's `output/` |
| A commitment or reminder | a vault todo |
| What happened today | a few lines in the vault's `daily/<today>.md` |

## Steps

1. **Look back over the session.** List what was learned, decided, built or changed; what the owner corrected and why; what existing notes are now wrong; and what was left unfinished.
2. **Memory.** Save lasting preferences and corrections, following your normal memory rules. Update an existing memory before creating a new one. Remove any that this session proved wrong.
3. **Identity file.** If the owner gave a standing instruction that should apply everywhere, add it to `~/.claude/CLAUDE.md`. Write only the current truth: replace a stale line outright, with no "this used to be" history. Show the owner any change to this file.
4. **Vault.** Follow `~/vault/CLAUDE.md`.
   - Append a few lines to `daily/<today>.md`: what was done and what is open.
   - Put project knowledge in the project's `notes/`, `decisions/` or `reference/`, and update its `_index.md` if the current state changed.
   - Add an `output/` note for anything finished.
   - Flip todos this session completed to `status: done` with `done: <today>`. Capture a todo for each open thread.
5. **Commit the vault.** Run `git -C "$HOME/vault" status --short` and look at the list before staging. Stage only what this session wrote, then commit with a short message. If the vault has a remote, ask before pushing. Nothing under `private/` is ever staged.
6. **Clean up.** Stop anything this session started and left running (a local server, a watcher).
7. **Report.** A short list: what was saved where, what is open, and anything the owner needs to do.

Honor a scope hint if the owner gives one ("just the vault", "don't touch the identity file").
