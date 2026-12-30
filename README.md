# check-before-install

A free skill for Claude Code and Codex. Before your assistant installs something from the internet, it checks the code first. If nothing stands out, it installs it and tells you in one line. If something doesn't belong there, it stops and tells you why in plain words.

## Set it up

Paste this into Claude Code or Codex:

> Open this repository and read every file in it first. Explain in plain English what it does and what it would change on my computer. If it does only what it says, copy the folder `skill/check-before-install` into my personal skills folder (`~/.claude/skills` for Claude Code, `~/.agents/skills` for Codex). Then add this line to my global instructions file (`~/.claude/CLAUDE.md` or `~/.codex/AGENTS.md`): "Before you add, install, update, clone or run any code from the internet, use the check-before-install skill first."

It needs Python 3.8 or newer. There is nothing else to install.

To remove it, delete that folder and that line.

## What it does

1. **Looks.** It downloads a copy as plain text and runs none of it. It checks the public list of known malware, how long this version has been out, what would run by itself, what changed since an older version, and text hidden from you but not from your assistant. Unless you ask for a certain version, it picks the newest one that has been public for three days.
2. **Decides.** Your assistant reads whatever stood out and asks one thing: does this need to do that to be what it says it is?
3. **Installs exactly what it checked.** On npm, nothing in the package runs until the installed files have been compared with the checked ones.

It works with npm, whole projects that have a `package-lock.json`, PyPI (Python), GitHub and other git addresses, downloads, folders, and AI skills and plugins.

## What it doesn't do

- It can miss things. A patient attacker who hides one small flaw in normal-looking code can still get through. "Checked" never means "safe".
- It can't read finished programs, like an app you download. It says so when it meets one.
- For well-known packages it reads the lines that are new since an older version, not all of it again.
- Popular packages that come along with the one you asked for are looked up on the malware list, not read.
- It hasn't been proven against real attacks. It's new.
- It depends on your assistant following the instructions. It isn't a lock.
- For pnpm, yarn and bun it can't compare the installed files afterwards.

## What leaves your computer

The names and versions of public packages go to npm, PyPI and OSV.dev, which keeps the malware list. For a GitHub project, its address goes to GitHub. Nothing else is sent, and there is no account or tracking.
