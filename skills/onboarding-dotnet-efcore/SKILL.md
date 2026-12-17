---
name: onboarding-dotnet-efcore
description: EF Core onboarding pack. Write user's own EF Core rules (migrations, parameterized queries, model, queries and writes), turn CA1707 off in migration folders and offer dedicated migration service. Build on onboarding-dotnet. Use when the user says onboard EF Core, or re-run EF Core onboarding.
---

# Onboarding pack: EF Core

This pack hold template and setup actions (`setup.md`: turn CA1707 off in EF Core migration folders it find, and offer dedicated migration service when migrations exist without one). Core `onboarding` skill run the flow. Pack build on `dotnet` pack (`requires` in `pack.md`). Core run that one too when it never ran.

## Step 1: Make sure the core is installed

Core is folder named `onboarding` that hold `SKILL.md`. Look for it in this order:
1. next to this pack: `../onboarding/SKILL.md`
2. project: `.agents/skills/onboarding/`, `.claude/skills/onboarding/`, `.cursor/skills/onboarding/`, `.github/skills/onboarding/`
3. global: `onboarding/` in `~/.agents/skills/`, `~/.claude/skills/`, `~/.copilot/skills/`, `~/.cursor/skills/`, `~/.gemini/config/skills/`, `~/.gemini/skills/`

Found: go to Step 2.

Missing: install it with same scope as this pack. Pack under home folder is global.
```
npx skills add dominik246/onboarding-skill --skill onboarding -a <your agent> -y
```
- Add `-g` if this pack is global.
- `<your agent>` is your own id in `skills` CLI: `claude-code`, `codex`, `github-copilot`, `cursor`, `antigravity` or `antigravity-cli`.
- Don't know that name, or command fail: show command to user, ask them to run it, and stop.

After install, look again. Still missing: stop and say so.

## Step 2: Hand over to the core

Read core's `SKILL.md` and follow it **for pack `dotnet-efcore`** (core add its built-in `common` pack, and packs this one require when they have no state yet). This pack's folder is pack folder core read (`pack.md`, `questions.md`, `template.md.tmpl`, `ondemand/`, `setup.md`).
