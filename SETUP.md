# Setup: instructions for the Claude session

You are setting up Claude Code for the owner of a small licensed firearms business on their own Windows PC. They started Claude Code, had you fetch this kit, and asked you to follow this file. Work through the steps in order.

## How to work during setup

- The owner is an expert in their trade and is not a software developer. Use plain words. Say what you are about to do before you do it, in one line.
- Paths: `~` below means the user's home folder (`%USERPROFILE%`, for example `C:\Users\name`). The kit is the folder this file is in, normally `~/shop-kit`, which may not be the folder Claude was started in. The vault will be `~/vault`. Claude Code's own folder is `~/.claude`.
- Shells: this session may have only the PowerShell tool, because the Bash tool appears only when Git was already installed before Claude started. That is expected; everything in setup can be done with PowerShell and your file tools. Run Windows commands (`powercfg`, `winget`, the shortcut script) with the PowerShell tool in any case. Give `winget install` the flags `--accept-source-agreements --accept-package-agreements` so it does not stop to ask a question you cannot answer. In git commands write the vault path as `"$HOME/vault"`, which works in both shells. A bare `~` does not expand in every shell.
- Never edit a file inside the kit folder. Copy it to where it belongs, then edit the copy.
- Ask before anything that changes the PC outside `~/vault` and `~/.claude`: installing software, power settings, desktop shortcuts.
- Never overwrite a file that already exists without showing them what is there and asking. Back it up first (copy to `<name>.bak-<date>`).
- Never write passwords, API keys, or login details into any file. If a tool needs a login, they type it themselves.
- Write only what they tell you. If they are unsure of a fact, record it as "unconfirmed". Do not fill gaps with what is typical for the industry.
- Keep a setup log (created in step 2). After each step, append the step number, what was done, what was skipped, and what failed.
- If a step fails, stop that step, say what happened in plain words, and write it to the setup log. Then go on with the steps that don't depend on it.
- Restarting Claude ends this session, and the new one will not know about this file. Avoid restarts until step 9. Whenever a restart is needed, first update the setup log, then give the owner the exact line to type into the new session, with the real path filled in: `Read C:\Users\<name>\shop-kit\SETUP.md and continue from step <N>`.
- If any Claude Code detail here seems out of date (a setting name, a menu), check the current docs at https://code.claude.com/docs before guessing.

## 1. Preflight

Check each of these and tell them the result in a short list.

1. Git. Run `git --version`. If it is not found, install Git for Windows with `winget install --id Git.Git -e` (Windows will ask the owner to allow it). A session that was running before the install will not find `git` by name: for the rest of this session call it by its full path, normally `C:\Program Files\Git\cmd\git.exe`. The restart in step 9 fixes this for good. If Git cannot be installed, stop, because the skills and the vault depend on it.
   If the kit was downloaded as a zip instead of cloned, that is fine. It only means later updates are copied in by hand.
2. `claude --version` works.
3. They are signed in with a Claude subscription (Pro or Max), not an API key. Ask them which plan they have, and check that the `ANTHROPIC_API_KEY` environment variable is not set. If they are on an API key, explain that Remote Control (the phone and desktop link) needs a subscription login, and ask whether to continue without it.
4. Whether `~/vault` already exists. If it holds a setup log (`projects/ops/notes/*-setup.md`), this is a setup that was started earlier: read the log and continue from the step it names. If it exists without one, stop and ask what it is before touching it.
5. Whether `~/.claude/CLAUDE.md` and `~/.claude/settings.json` already exist. If so, read them and back them up now. You will merge into them later, not replace them.

Tell the owner that Claude will ask their permission many times during setup, because it is creating files outside this folder. That is normal.

## 2. Create the vault

1. Copy the kit's `vault-template/` folder to `~/vault` (all of it, including hidden files such as `.gitignore` and the empty folders).
2. In `~/vault`, run `git init`. If git has no user name and email configured, ask what name and email to use and set them for this repo only (`git config user.name`, `git config user.email` inside the vault).
3. Commit: `git add -A` then `git commit -m "vault: start from template"`.
4. Read `~/vault/CLAUDE.md` yourself now. Everything you write into the vault from here on follows it.
5. Create the setup log at `~/vault/projects/ops/notes/<today>-setup.md` and record steps 1 and 2.

The vault has no remote. It lives only on this PC until they choose a backup (the interview asks about this).

### Seed pack, if there is one

If the kit folder contains `seed/projects/`, someone who knows the business prepared notes in advance. Read `seed/README.md` and any note in that folder addressed to you, then copy `seed/projects/` into `~/vault/projects/` and add the business to `~/vault/projects/_index.md`. Commit with the message "vault: seed notes (unconfirmed)".

If it is not there, ask once: "Did someone give you a folder or zip file of prepared notes for this setup?" If yes, ask where they saved it and unpack it yourself so that it sits in the kit folder as `seed/` (check that you do not end up with `seed/seed/`), then do the above. If no, carry on.

Seed notes are second-hand and marked unconfirmed. Treat them as things to check with the owner, never as facts to act on.

## 3. Onboarding interview

1. Copy `templates/user-CLAUDE.md` from the kit to `~/vault/projects/ops/notes/identity-draft.md`. The interview fills in this draft as it goes, so a pause loses nothing.
2. Follow `INTERVIEW.md`. It tells you what to ask, how to ask it, and which file each answer goes into. Where it says "the identity file", write to the draft.

Do the whole interview before moving on, unless they ask to pause. If they pause, write a todo in `~/vault/projects/ops/todos/` to finish it.

## 4. Identity file

Finish the draft and install it as `~/.claude/CLAUDE.md`.

- Replace every `[bracketed]` placeholder with their answer, or delete the line if they had no answer. Remove the guidance comments.
- Keep it to facts and standing preferences. Do not add lines telling Claude to ignore its judgment or to never decline. They do not work and they are not the point of this file.
- If `~/.claude/CLAUDE.md` already existed, merge: keep their existing content, add the new sections, and show them the result.
- Read the finished file back to them in summary and fix anything they correct.
- Once it is installed, delete the draft from the vault so there is only one copy.

## 5. Skills

Copy each folder in the kit's `skills/` into `~/.claude/skills/` (so `skills/todo/SKILL.md` becomes `~/.claude/skills/todo/SKILL.md`). If a skill of the same name is already there, ask before replacing it.

## 6. Remote Control setting

Remote Control must be turned on in the **user** settings file. The same key in a project settings file is ignored.

1. Open `~/.claude/settings.json`. If it does not exist, create it containing `{}`.
2. Add `"remoteControlAtStartup": true` at the top level. Keep every other key exactly as it was.
3. Confirm the file is still valid JSON.

This takes effect the next time Claude starts. The first time, Claude asks them to confirm Remote Control once.

## 7. Tools for their work

The interview covers five areas: email, website, quoting, CAD and machining, compliance paperwork. For each area they said they want help with, follow the matching file in `recipes/`. Start with the area that is most of their work and give it the most time.

Read `~/vault/projects/<business-slug>/reference/systems.md` first. The interview already asked most of what the recipes need, so ask only what is still missing. Each recipe branches on what they use. Where a recipe cannot be finished today, write a todo and move on. Do not restart Claude in this step; anything that needs a restart is verified in step 9.

## 8. Keep the PC reachable (ask first)

Their phone can only reach a session while this PC is on and awake with Claude running. Use the PowerShell tool for everything in this step.

1. Ask whether this PC stays on all day. If they want it to stay awake while plugged in, offer to run `powercfg /change standby-timeout-ac 0` and `powercfg /change hibernate-timeout-ac 0`. Tell them this only stops sleep on wall power. The screen can still turn off. If Windows refuses, show them where to set it themselves: Settings, System, Power.
2. Offer a desktop shortcut that opens Claude in the vault:

```powershell
$claude = (Get-Command claude).Source
$desktop = [Environment]::GetFolderPath('Desktop')
$s = (New-Object -ComObject WScript.Shell).CreateShortcut("$desktop\Claude (vault).lnk")
$s.TargetPath = "powershell.exe"
$s.Arguments = "-NoExit -Command `"& '$claude'`""
$s.WorkingDirectory = "$env:USERPROFILE\vault"
$s.Save()
```

3. Install the Claude desktop app, so they can follow and steer sessions from a window on the PC as well as from the phone. Check whether it is already installed. If not, look it up with `winget show Anthropic.Claude` and confirm the result is the Claude desktop app published by Anthropic before installing it with winget. If winget does not have it, have the owner download the Windows installer from https://claude.ai/download and run it. They sign in with the same Claude account they use here.
4. Optional: Obsidian is a free app for browsing the vault as linked notes (`winget install --id Obsidian.Obsidian -e`, then "Open folder as vault" on `~/vault`). The vault works without it.

Record what you changed in `~/vault/infra/this-pc.md`.

## 9. Restart, then phone and desktop app

This step needs a restart. Before it: commit the vault, update the setup log through step 8, and give the owner the line to type in the new session (see "How to work"), continuing from step 9.

Walk them through the rest. They do the tapping.

1. They close this session and start a new one from the vault (the shortcut, or `cd "$HOME\vault"` then `claude`), confirm the Remote Control prompt, and type the continue line.
2. On the phone: open the Claude app, signed in to the same account, and go to the **Code** tab. The session should be in the list. Have them send a message from the phone and watch it arrive on the PC.
3. In `/config`, show them the push notification options so the phone buzzes when Claude needs an answer. They choose.
4. Desktop app: have them open the Claude desktop app, signed in to the same account, and find this session in its Code section, the same way as on the phone. Have them send a message from the app and watch it arrive here. Record in the setup log where the session appeared. If it does not show, check the app's settings for a Remote Control or Claude Code option, and tell them the browser view at https://claude.ai/code lists the same sessions in the meantime.
5. Finish anything from step 7 that was waiting on a restart, such as checking the email connector.

Limits to tell them: closing the terminal window takes that session offline, and a few commands only work at the PC.

## 10. Verify, log, hand over

Check each item and report pass or fail:

- `~/vault` exists, is a git repo, and `git status` is clean after you commit.
- `~/.claude/CLAUDE.md` exists and names the vault.
- `/todo`, `/wakeup`, `/wrapup`, `/harvest` and `/tour` appear in the skill list of this session.
- `remoteControlAtStartup` is `true` in `~/.claude/settings.json`.
- The phone and the desktop app each reached a session.

Finish the setup log: what was installed, what was skipped and why, what failed, and what is left as todos. Commit the vault.

Then tell them, in a few lines: where the vault is, how to start Claude, the habits (say "wake up", say reminders out loud, say "wrap up", say "give me ideas"), and what is on the todo list from setup.

## 11. Show them what they have

Offer the tour now: run the `tour` skill for fifteen minutes on their own material, starting with the area that is most of their work. If they are out of time, write a todo (`owner: owner`) to say "show me what you can do" in their next session. Do not skip this step. Someone new to this does not know what to ask for until they have seen it.

## Updating later

When they are told a new version of the kit is available: run `git pull` in the kit folder, then read `CHANGES.md` if there is one and apply it. Skills are replaced by copying again as in step 5. Never copy `vault-template/` over a vault that is in use.
