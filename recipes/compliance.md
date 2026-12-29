# Recipe: compliance paperwork

Goal: Claude knows which systems hold the regulated records and what is due when, and helps with drafts, checklists and deadlines. Claude does not file anything and does not change regulated records.

## Find out

1. Which software holds the bound book, and which handles transfer forms and background checks. Record the names. This kit has no connection to any of them; do not try to build one during onboarding.
2. Recurring obligations and their dates, read from the documents: license renewals, special occupational tax renewal, state filings, registration renewals, annual reports. Ask what has slipped before.
3. Which federal forms they file regularly, and how (the online portal or paper).
4. Who their compliance contacts are: an industry operations investigator, a compliance consultant, an attorney.

Record it in `systems.md` under Compliance.

## Set up deadline tracking

For each recurring obligation, write a todo with `recur:` (use `yearly` or `<n>y` for annual and multi-year renewals) and `due:` set from the date on the document, and a `snooze:` far enough ahead of the deadline to act on it (ask the owner how much warning they want). Put the renewal steps in the todo body as they describe them.

## What Claude does here

- Tracks deadlines and prepares checklists.
- Drafts letters, variance requests and form attachments for the owner to review and submit.
- Reads regulations and rulings and quotes them with the citation. This is research, not legal advice. Give the source, say when a point is unclear, and leave the decision to the owner and their advisors.
- Checks a document for internal consistency (names, dates, serial ranges, model designations) when asked.

## What stays out

- Customer records and anything linking a customer to a firearm stay in the bound book system. If something must be written down, it goes in `~/vault/private/` only.
- Claude does not log in to government portals or the bound book system, and does not enter or edit records there.

Done when: the section is written and every recurring obligation the owner named has a todo.
