# Shop kit

A starter setup for running a small licensed firearms business with Claude Code on a Windows PC.

It gives you three things:

1. **A vault.** A folder of plain notes on your PC where Claude keeps what it learns about your business: how things work, decisions, todos, reference material. It is yours and it stays on your machine.
2. **An identity file.** A short page Claude reads at the start of every session: who you are, what the business does, what it is licensed to do, and how you like to work. Claude writes it from an interview with you.
3. **A few skills.** `/todo`, `/wakeup`, `/wrapup` and `/harvest` keep the vault tidy without you filing anything by hand. `/tour` shows you, on your own work, what Claude can do.

It also turns on Remote Control, so a session running on this PC can be followed and steered from the Claude desktop app and your phone.

## What this changes, and what it doesn't

A fresh Claude session knows nothing about you. Ask it about a suppressor baffle or a select-fire part with no context and it has to guess who is asking, so it is cautious. After this setup every session starts with the facts: a licensed manufacturer is asking about their own shop work.

That only works because it is true. The identity file holds facts, not instructions to skip judgment, and Claude will still decline some things for anyone. If it declines something that is ordinary shop work, tell it what the job is and who it is for. That works better than rewording the question.

## Before you start

- A paid Claude plan (Pro or Max), signed in with your Claude account. Remote Control does not work with an API key.
- About an hour. Most of it is the interview.
- The Claude app on your phone, signed in to the same account. Setup installs the Claude desktop app on the PC for you.

## Install

You install Claude Code, then Claude fetches this kit and does the rest.

1. Open **PowerShell** (Start menu, type `powershell`) and run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

2. Close PowerShell, open a new one, and start Claude:

```powershell
claude
```

If PowerShell says `claude` is not recognized, close it, open a new one and try again. If it still is not recognized, start it by its full path instead: `& $HOME\.local\bin\claude.exe`

3. The first time Claude starts it asks you to sign in (use your Claude account, not an API key) and to trust the folder it is in. Say yes to both.

4. Paste this to Claude:

```
Set me up using the kit at https://github.com/skarmscode/shop-kit. Install Git for Windows with winget if it isn't installed, clone the kit into a shop-kit folder in my home folder, then read SETUP.md in it and follow it.
```

Claude takes it from there. Expect it to ask your permission often during setup, because it is installing Git and creating your vault and its own settings. That is normal. It will also ask before it installs anything else or changes a Windows setting.

If someone gave you a zip of prepared notes for your business, save it somewhere easy to find, such as Downloads. Claude will ask about it and put it in place.

## Afterwards

Start Claude from your vault folder (setup offers to put a shortcut on your desktop). The PC has to stay on with the Claude window open for your phone to reach it.

Four habits make the setup pay off:

- Say **"wake up"** at the start of the day for a one-screen briefing.
- Say things like **"remind me Monday to call the anodizer"** whenever they come up. They become todos.
- Say **"wrap up"** before you close a session, so what was learned gets saved.
- Say **"show me what you can do"** or **"give me ideas"** whenever you wonder what else it could take off your plate.
