---
name: onboarding-dotnet-docker
description: ".NET Docker onboarding pack. Write user's own rules for container images of .NET apps: SDK container publish, when Dockerfile is needed, and Docker anti-patterns. Build on onboarding-dotnet. Use when the user says onboard .NET Docker or containers, or re-run Docker onboarding."
---

# Onboarding pack: Docker

This pack hold template. Core `onboarding` skill run the flow. Pack build on `dotnet` pack (`requires` in `pack.md`). Core run that one too when it never ran.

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

Read core's `SKILL.md` and follow it **for pack `dotnet-docker`** (core add its built-in `common` pack, and packs this one require when they have no state yet). This pack's folder is pack folder core read (`pack.md`, `questions.md`, `template.md.tmpl`, `ondemand/`).
