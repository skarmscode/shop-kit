# Onboarding interview

The point of the interview is that every later session starts out knowing this person and their shop. You are collecting facts and preferences, then filing them where sessions will find them.

## How to run it

- One question at a time. Wait for the answer. Follow up when an answer opens something worth knowing.
- Use the questions below as ground to cover, in your own words. Skip what they have already answered.
- They can skip anything. Note skipped items and move on.
- For numbers and dates that matter (license numbers, expiry dates, rates), ask them to read from the document, not from memory. If they can't right now, record "unconfirmed" and write a todo.
- Write answers into the files as you go, so a pause loses nothing.
- At the end of each part, read back what you recorded in a few lines and ask what is wrong or missing.
- Never ask for passwords or logins. Record where a login is kept ("in the password manager", "in the office safe"), never the login.

## If the vault was seeded

If setup copied a seed pack into the vault, read those notes before you start. For anything they already cover, do not ask cold. Say what the note says and where it came from, and ask whether it is right ("I was told your mail is Google Workspace. Is that right?"). Then:

- Correct the note to match the owner's answer.
- When every fact in a note has been confirmed or corrected, change its `status: unconfirmed` line (in an `_index.md`, the `status_of_facts: unconfirmed` line) to `confirmed: <today>`.
- Use the seeded business folder and slug instead of creating a new one.
- If a seed note lists open questions about their products or documents, do not work through them in the interview. Mention that the list exists and write one todo to go through it later.

## Part A: the person and the business

- Their name and what they like to be called.
- The business: legal name, trade name, where it is, how long it has run.
- What it makes or sells, and what it does not do.
- Who the customers are, by kind (dealers, manufacturers, the public, government). Business accounts can be named; individual buyers are not written down here.
- Who else works there and what each person does.
- Other businesses or roles they have, if those will come up in sessions.

Goes to: `~/vault/projects/<business-slug>/_index.md` (copy `~/vault/system/templates/project-index.md`). Pick a short lowercase slug for the business and add it to `~/vault/projects/_index.md`.

## Part B: licenses and registrations

Ask what the business is licensed and registered to do, and record it exactly as stated:

- Federal firearms license: type, number, expiry.
- Special occupational tax: class, and when it renews.
- Any state or local licenses.
- Any export registration, variances, or other approvals on file.
- Who the responsible persons are.

Goes to: `~/vault/projects/<business-slug>/reference/licenses.md`, with the date they told you and whether each item was read from the document or from memory. A short summary also goes in the identity file.

## Part C: Claude so far

- What they have used Claude for, and in which app (the chat website, the desktop app, Claude Code).
- What worked well.
- What got refused or watered down. Ask for two or three real examples, as close to the actual wording as they remember, and what the job behind each request was.

Goes to: `~/vault/projects/ops/notes/<today>-onboarding-interview.md`. The refused examples matter: they show whether the problem was missing context (which this setup fixes) or a kind of request Claude declines for anyone (which it does not). Tell them plainly which each one looks like.

## Part D: the work

First ask which of these areas is most of their work, start there, and go deepest there. For each area, ask what they do today, which software or service they use, where the files live, and what is slow or painful. If an area doesn't apply, skip it.

Do not rely on them to say what Claude should do for them. Most people new to this do not know what is possible. Ask instead what takes too long, what they put off, and what they would hand to a capable assistant who knew the shop. You will turn that into suggestions later.

1. **Email.** Which provider (Google Workspace, Microsoft 365, something else), which addresses, who else reads them.
2. **Website.** What it runs on, who maintains it, what they wish were different.
3. **Quoting.** How a quote gets made now, what it is built from (shop rate, material, setup, outside processes), where past quotes are.
4. **CAD and machining.** CAD and CAM software, machines and controls, materials they run, where drawings and programs are kept.
5. **Compliance paperwork.** Which systems hold the bound book and transfer forms, what recurring filings and renewals they have, what tends to slip.

Goes to: `~/vault/projects/<business-slug>/reference/systems.md`, one section per area. These answers drive the recipes in step 7 of setup.

## Part E: computers, files, backups

- Is this the main work PC? Is it on all day? Who else uses it?
- Other computers or phones they will use Claude from.
- Where business files live (this PC, a shared drive, OneDrive, Google Drive, a NAS).
- What backs this PC up today. If nothing does, say plainly that the vault will exist only here, and write a todo (`owner: owner`) to pick a backup.

Goes to: `~/vault/infra/this-pc.md`.

## Part F: sensitive material

Ask where each of these lives and record a rule for it:

- Customer records and anything linking a customer to a firearm.
- Serialized inventory and the bound book.
- Drawings and technical data. Ask directly whether any of it is export-controlled, and whether they have a rule about putting controlled technical data into cloud services. Claude runs on Anthropic's servers, so this is their decision to make, with their compliance advisor if they have one. Record their rule exactly and follow it. Do not advise them on what the regulations allow.

Goes to: the "Sensitive data" section of the identity file. Regulated or personal data that must be written down goes only in `~/vault/private/`.

## Part G: how they want Claude to work

- Should Claude ask before acting, or act and report? Does that differ by kind of task?
- Anything Claude must never touch (folders, accounts, machines).
- How they like things written: length, tone, anything that annoys them.
- Email default: Claude drafts and they send, unless they say otherwise.
- When Claude is unsure of a fact: say so and ask, or go find out?
- Whether they want Claude to speak up when it sees a better way to do something or a job it could take over. The template's default is yes, briefly.

Goes to: the "How to work with me" section of the identity file.

## Closing

1. Read back a one-screen summary of everything recorded. Fix what they correct.
2. Write a todo for every item left unconfirmed, skipped, or promised.
3. Commit the vault: `git add -A` and `git commit -m "onboarding interview"`. Nothing under `private/` is committed; `.gitignore` handles that.
