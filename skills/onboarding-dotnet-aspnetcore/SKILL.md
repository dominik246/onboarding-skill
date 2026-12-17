---
name: onboarding-dotnet-aspnetcore
description: "ASP.NET Core onboarding pack. Write user's shared web API rules: error handling with ProblemDetails, production hardening, auth, rate limiting, caching, Scalar. Pair with one endpoint pack (onboarding-dotnet-fastendpoints, -minimalapi or -controllers). Builds on onboarding-dotnet-extensions. Use when the user says onboard ASP.NET Core, or re-run ASP.NET Core onboarding."
---

# Onboarding pack: ASP.NET Core

This pack hold the template. Core `onboarding` skill run the flow. Pack build on `dotnet-extensions` pack (`requires` in `pack.md`). Core run that one too when it never ran.

## Step 1: Make sure the core is installed

Core is folder named `onboarding` with a `SKILL.md` inside. Look for it in this order:
1. next to this pack: `../onboarding/SKILL.md`
2. project: `.agents/skills/onboarding/`, `.claude/skills/onboarding/`, `.cursor/skills/onboarding/`, `.github/skills/onboarding/`
3. global: `onboarding/` in `~/.agents/skills/`, `~/.claude/skills/`, `~/.copilot/skills/`, `~/.cursor/skills/`, `~/.gemini/config/skills/`, `~/.gemini/skills/`

Found: go to Step 2.

Missing: install it, same scope as this pack. Pack under home folder is global.
```
npx skills add dominik246/onboarding-skill --skill onboarding -a <your agent> -y
```
- Add `-g` if this pack is global.
- `<your agent>` is your own id in the `skills` CLI: `claude-code`, `codex`, `github-copilot`, `cursor`, `antigravity` or `antigravity-cli`.
- If you not know that name, or command fail: show command to user, ask them to run it, stop.

After install, look again. Still missing: stop and say so.

## Step 2: Hand over to the core

Read core `SKILL.md` and follow it **for pack `dotnet-aspnetcore`** (core add its built-in `common` pack, plus packs this one require when they have no state yet). This pack folder is the pack folder core read (`pack.md`, `questions.md`, `template.md.tmpl`, `ondemand/`).
