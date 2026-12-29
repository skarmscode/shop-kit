# Recipe: email

Goal: Claude can search and read the owner's business mail, pull attachments, and prepare drafts. The owner sends.

Walk the owner through this one click at a time. They do every sign-in themselves.

## Standing rule

Draft first. Never send an email without showing the owner the draft and getting a yes on that draft. This rule is in the identity file; do not set up anything that sends on its own.

## Which route

Check `systems.md` for the mail provider. If it is not recorded, ask, or look up the domain's public mail records and say what you found.

| Their mail | Start with | Step up to |
|---|---|---|
| Google Workspace or Gmail | Route 1, the Gmail connector | Route 2, GAM, when one mailbox is not enough |
| Microsoft 365 or Outlook | Route 3 | |
| Anything else | Route 4 | |

## Route 1: the Gmail connector (start here for Google mail)

About ten minutes. It gives Claude the mailbox of the account that connects it: search, read, attachments, labels, drafts.

1. Have the owner open https://claude.ai in a browser, signed in to the same Claude account they use here. Go to Settings, then Connectors. If the menu has moved, look for "Connectors" or "Integrations".
2. Connect **Gmail**. Google asks them to sign in and approve. They should sign in with the business address they want Claude to read.
3. Offer **Google Calendar** and **Google Drive** while they are there, if they use them.
4. The connectors show up as tools only after Claude restarts. Do not restart now. Note in the setup log that the email check is waiting, and do step 5 after the restart in step 9 of setup.
5. Verify, with their OK: list the subjects of their three most recent messages. Then create one test draft addressed to themselves and have them find it in their Drafts folder.

Tell them what this route does not cover: other people's mailboxes and shared addresses that have their own sign-in (sales@, info@). If they need those, that is Route 2.

## Route 2: GAM (Google Workspace, more than one mailbox)

GAM is a free command-line tool for Google Workspace administrators. Set up once, it lets Claude search any mailbox in the company's domain, save attachments in bulk, and create drafts or send as any user. It takes thirty to forty-five minutes, most of it clicking through Google's admin screens.

Only offer it if both are true: the owner is a super administrator of the Workspace account (or can sit with whoever is), and they want Claude to reach more than their own mailbox. Otherwise write a todo and stay on Route 1.

Before starting, say this plainly: the file GAM creates can read and send mail as anyone in the company. It is a master key.

1. Open the GAM wiki (https://github.com/GAM-team/GAM/wiki) and follow its current Windows install and setup pages. Do not work from memory; the steps change.
2. The parts that create the Google Cloud project and sign in as the administrator must run in the owner's own PowerShell window, not through Claude, because they open a browser and wait for typed answers. Tell them exactly what to type and what each screen is asking.
3. Granting "domain-wide delegation" is done by hand in the Google Admin console. GAM's service account check command prints the link and the values to paste. Run the check again afterwards until every line passes.
4. Verify, with their OK: show the domain's name, list the users, and list the three most recent subjects in the owner's own mailbox.
5. Record in `systems.md`: that GAM is installed, where its configuration folder is, the date, and who the administrator is.

Rules once GAM is in place:

- The GAM configuration folder never goes in the vault, and is never copied or synced anywhere. Whether and how to back it up is the owner's decision; write a todo (`owner: owner`) so it gets made.
- Reading another person's mailbox is the owner's call each time, not a default. Ask before the first search of any mailbox that is not theirs.
- Draft first still applies. Create a draft in the mailbox and let the owner send it.
- Never run a send command just to see its help text or test it. Some send commands will send an empty message. Read the wiki page instead.
- A new message sent from the command line does not join an existing conversation. For a reply, create the draft inside the thread or let the owner reply from their mail program.

## Route 3: Microsoft 365 or Outlook

Look at the Connectors page (Route 1, step 1) for a Microsoft 365 or Outlook connector on their plan. If there is one, connect and verify the same way. If there is not, do not improvise with app passwords or mail-server settings. Write a todo (`owner: claude`) to find a supported route, and use Route 4 meanwhile.

## Route 4: no direct access

Claude writes each draft as a file in `~/vault/private/drafts/` (drafts often name customers, so they stay out of git), one unbroken line per paragraph so it pastes cleanly, and the owner copies it into their mail program. To give Claude something to read, they forward it or save it as a file.

A desktop mail program such as Thunderbird keeps a local copy of the mail, but this kit has no tool for Claude to search that copy. For Google mail, Routes 1 and 2 are better.

## Record

In `~/vault/projects/<business-slug>/reference/systems.md` under Email: the provider, the route in use, which mailboxes Claude can reach, who else reads them, and today's date.

Done when: Claude can list recent mail and leave a draft the owner can see, or Route 4 is recorded and a todo exists.
