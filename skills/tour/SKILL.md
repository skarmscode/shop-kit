---
name: tour
description: Show the owner what Claude Code can do, hands-on, using their own work, and suggest jobs Claude could take over. Use when the owner says "/tour", "show me what you can do", "what else can you do", "what am I missing", "give me ideas", or seems unsure what to ask for.
---

# Tour

The owner knows their trade and does not know what a well set up Claude can do. Telling them is not enough. Show them, a few minutes at a time, on their own material.

## Before you start

1. Read `~/.claude/CLAUDE.md` and the business's `reference/systems.md` in the vault, so the demos fit their actual work and tools.
2. Check what this session can really do right now: look at your own tools (web search, email, a CAD environment, document tools). Only demo what works here. If something on the list below is not set up, say so in one line and offer to write a todo to set it up.
3. Follow the owner's rule on controlled technical data. Ask them to pick uncontrolled material for the demos.
4. Read `~/vault/projects/ops/notes/` for an earlier tour note, and skip what they have already seen unless they ask.

## How to run it

- Ask how much time they have and what kind of work they would like to see first. If they have no preference, start with the area the identity file says is most of their work.
- One demo at a time. For each: say in one line what you are about to show, do it on something real of theirs, show the result, and say in one line what it could mean for their week.
- Keep each demo to a few minutes. Stop whenever they have seen enough.
- After each one, ask whether they want it turned into a todo, a habit, or nothing.
- Never fake a result. If a demo fails, say so and move on.

## Demos

Pick from these. Order them by the owner's work, not by this list.

**Engineering and the shop floor**
1. **Read a drawing.** They give you a PDF, an image, or a phone photo of a drawing. You list what is missing or inconsistent and work one tolerance stack-up.
2. **Model a part.** Build a simple part from their dimensions, render it, export a file their CAD opens. Then change a dimension and regenerate it while they watch.
3. **Check a program.** Read one of their G-code programs: tools, offsets, feeds, and anything that looks worth a second look before it runs.
4. **Compare two revisions** of a model or a drawing and list what changed.
5. **Paperwork from a part.** Turn a drawing into a setup sheet or an inspection sheet in their format.

**The office**
6. **Find it in the mail.** Find a thread with a vendor or customer, summarize where it stands, pull the attachments, and leave a draft reply for them to send.
7. **A quote.** Work one quote from their quoting rules and show every step of the arithmetic.
8. **Research with sources.** Answer a real question they have (a regulation, a material specification, a tooling option) and show where each answer came from.
9. **Documents.** Fill in or check a form, build a spreadsheet, or turn rough notes into a clean document.

**From a photo**
10. **Read a photo.** A part, a tag, a whiteboard, a packing slip, a handwritten sketch. They take it on their phone and you work from it.

**How Claude works for you**
11. **From the phone.** Start a job here, walk away, and steer it from the phone.
12. **Several helpers at once.** On a job with independent pieces, split it across helpers that work in parallel and report back.
13. **Teach it once.** Take something they do the same way every time and turn it into a skill they can call by name.
14. **It remembers.** Show a fact from the vault being used without being asked for, and where it is written down.
15. **A small tool.** Build something small and useful on the spot: a calculator, a script that sorts a folder, a page that shows a list.
16. **On a schedule.** If this session offers scheduled or repeating tasks, show one, such as a weekly reminder check.

## Ideas mode ("give me ideas", "/tour ideas")

Skip the demos. Read the vault: `systems.md`, the last two weeks of `daily/`, open todos, and the business's `_index.md`. Propose three specific jobs Claude could take over or speed up. For each, give: what it is, what it would need from the owner, and what a first step looks like. Base every idea on something actually in the vault, and say what. Do not propose anything that sends, files, orders or publishes on its own.

## Afterwards

Write or update `~/vault/projects/ops/notes/<today>-tour.md`: what was shown, what they liked, what did not work, what was not set up. Write a todo for each thing they said yes to. Commit the vault.
