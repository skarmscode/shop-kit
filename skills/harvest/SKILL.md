---
name: harvest
description: Turn finished work into lasting knowledge notes in the vault. The only way notes get written to the vault's knowledge/ folder. Use when the owner says "/harvest", "harvest that", or after a piece of work is finished and recorded in output/.
---

# Harvest

`~/vault/knowledge/` holds lasting facts, and this skill is the only thing that writes there. Read the "How notes flow" section of `~/vault/CLAUDE.md` first.

**Input:** a project name, a specific finished piece of work, a note path, or nothing. Nothing means: go through every `output/` note that has no `harvested:` line in its frontmatter.

## Steps

1. **Find the finished work.** Read the project's notes and decisions and the recent daily logs. Confirm it is actually finished. Harvest is for done work; if it is still in progress, say so and stop.
2. **Record it in `output/`** if there is no note yet: `output/YYYY-MM-DD-<project>-<slug>.md` from `~/vault/system/templates/output-note.md`.
3. **Pull out the lessons, not the story.** Ask: what did this work teach that a future session would otherwise have to find out again? Keep only lasting facts: how something actually works, a vendor's quirk, a rule that must hold, a mistake not to repeat. Status updates belong in `daily/`. Project state belongs in the project's `_index.md`. Raw material belongs in `reference/`. If nothing lasting was learned, say so and skip to steps 6 and 7. An empty harvest is a valid result.
4. **Write or update the knowledge notes.** One fact per note, from `~/vault/system/templates/knowledge-note.md`, with a title that stands on its own. Search `knowledge/` first and update an existing note before creating a near-copy. Every note needs `verified:`, `verify:` and `harvested-from:`.
5. **Link them.** Add each new note to `knowledge/_index.md`, and link it from the `output/` note and from the project's `_index.md` if sessions on that project should read it.
6. **Mark the source.** Add `harvested: <today>` to the `output/` note's frontmatter.
7. **Commit** the files you wrote and report: which facts were kept, and which were left out and why.

## Rules

- Nothing from `~/vault/private/` goes into a knowledge note.
- Follow the owner's rule on controlled technical data (in `~/.claude/CLAUDE.md`) before writing dimensions, drawings or process detail.
- Never record a fact you have not checked against the real thing or the owner's own statement. Say which it was in `verify:`.
