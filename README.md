# onboarding skills

A core skill plus packs that set up personal instructions for five coding agents: Claude Code, GitHub Copilot, Codex, Cursor and Antigravity.

| Skill | What it is |
|---|---|
| `onboarding` | **Core** (required). Runs the flow for every installed pack. Ships the built-in `common` pack: rules that fit every stack (git attribution, PR blast radius and coverage, PR self-review before opening, PR review rules, session titles, TDD, test style, Testcontainers). |
| `onboarding-dotnet` | .NET base pack, needed by every `onboarding-dotnet-*` pack: .slnx, NuGet, formatting, CI quality gate, Slopwatch, and the .NET tooling setup. Its `SKILL.md` also holds .NET 11 facts: runtime, library, SDK, ASP.NET, EF Core and compiler changes, each tagged .NET 10 or 11-only |
| `onboarding-dotnet-csharp` | C# language features, records, pattern matching, type design, nullable, concurrency |
| `onboarding-dotnet-extensions` | Dependency injection, options, `ILogger` logging and health checks, TimeProvider |
| `onboarding-dotnet-refit` | Outgoing HTTP calls with Refit (needs `-extensions`) |
| `onboarding-dotnet-efcore` | EF Core migrations, queries and writes, plus migration setup actions |
| `onboarding-dotnet-messaging` | Outbox, idempotent consumers, events and background jobs (needs `-extensions`) |
| `onboarding-dotnet-aspnetcore` | Shared web API rules: errors, hardening, auth, rate limits, caching, Scalar (needs `-extensions`) |
| `onboarding-dotnet-fastendpoints` | Endpoints with FastEndpoints (needs `-aspnetcore`). Pick one endpoint pack |
| `onboarding-dotnet-minimalapi` | Endpoints as minimal APIs (needs `-aspnetcore`). Pick one endpoint pack |
| `onboarding-dotnet-controllers` | Endpoints as MVC controllers (needs `-aspnetcore`). Pick one endpoint pack |
| `onboarding-dotnet-hosting` | Aspire or plain ASP.NET Core app host, OpenTelemetry (needs `-aspnetcore`) |
| `onboarding-dotnet-docker` | Container images for .NET apps |
| `onboarding-dotnet-tests` | TUnit, xUnit v3 or NUnit, NSubstitute, AwesomeAssertions, Verify, coverage, Stryker.NET |

- **Packs are chosen by install.** Install only the packs you use. The skill never looks at project files to choose a pack, so you can run onboarding before the project exists.
- **Shared rules:** `common` always runs, even when you run a single pack. Put a rule there when it isn't about one stack.
- **First run:** asks each pack's questions, then writes:
  - a short always-on rules file per pack: source `.onboarding/<pack>.md`, plus a native copy for each agent it detects
  - the longer rules as on-demand personal skills (`personal-dotnet-tests`, `personal-pr-review`, ...): source `.onboarding/skills/<skill>.md`, plus a skill folder per agent (`.claude/skills/`, `.agents/skills/`)
- **On demand:** an agent sees only a skill's name and description until a task needs it, so the full rule set (about 16k words for every .NET pack) doesn't sit in every session. Rules that must never be missed, such as security rules, stay in the always-on file.
- **Re-run:** reports what changed from the defaults, from the last run, or by hand. Then it asks again, with the current answers pre-filled.
- **Git:** everything it writes is git-ignored by a `.gitignore` inside the same folder. The one exception is a small marked hook block in `AGENTS.md`, which Codex needs.

## Install

Uses the [`skills` CLI](https://github.com/vercel-labs/skills).

```powershell
npx skills add dominik246/onboarding-skill --skill onboarding onboarding-dotnet
```

- `--skill` picks the skills. Always include `onboarding` (the core). A pack whose `requires` pack is missing offers to install it on its first run.
- `-a claude-code codex cursor` picks agents. Leave it out to choose from a list.
- `-g` installs globally (your home folder) instead of into the project.

More commands:
```powershell
npx skills add dominik246/onboarding-skill --list
```
```powershell
npx skills update
```

If you install a pack without the core, the pack installs the core itself the first time you run it.

Ready-made .NET sets (add `-g` for global):

```powershell
npx skills add dominik246/onboarding-skill --skill onboarding onboarding-dotnet onboarding-dotnet-csharp onboarding-dotnet-extensions onboarding-dotnet-efcore onboarding-dotnet-aspnetcore onboarding-dotnet-fastendpoints onboarding-dotnet-hosting onboarding-dotnet-docker onboarding-dotnet-tests
```
A web API with FastEndpoints, EF Core, Aspire and Docker. Swap `onboarding-dotnet-fastendpoints` for `-minimalapi` or `-controllers`, and add `-refit` or `-messaging` when the API calls other APIs or uses a queue.

```powershell
npx skills add dominik246/onboarding-skill --skill onboarding onboarding-dotnet onboarding-dotnet-csharp onboarding-dotnet-extensions onboarding-dotnet-tests
```
A library, console app or worker without a web API.

## Run

`onboarding` runs all installed packs. `onboarding-dotnet` runs every installed .NET pack; `onboarding-dotnet-efcore` (or any other pack) runs that pack and the packs it needs that never ran. Start one by name:

| Agent | Start a skill by name | Or just ask |
|---|---|---|
| Claude Code | `/onboarding-dotnet` | "run onboarding" picks it from the description |
| Copilot CLI | `/onboarding-dotnet` in the prompt ("Use /onboarding-dotnet"); `/skills` lists them | yes, from the description |
| Copilot in VS Code | type `/` in chat and pick `/onboarding-dotnet` | yes, from the description |
| Codex (CLI and IDE) | `$onboarding-dotnet` in the prompt, or `/skills` to pick one | name the skill: Codex matches skills by name, so say "onboarding-dotnet", not "set me up" |
| Cursor | type `/` and pick `/onboarding-dotnet` | yes, from the description |
| Antigravity (app and CLI) | `/onboarding-dotnet`; `/skills reload` after installing | yes, or say the skill's name |

Antigravity's IDE docs don't say how to start a skill by hand; asking for it by name should work there too.

## Add a pack

1. Copy a small pack such as `skills/onboarding-dotnet-refit/` to `skills/onboarding-<id>/`. Keep one technology per pack.
2. Edit `pack.md` (`id`, `title`, `version`, and `requires` or `exclusive` if needed), `questions.md`, `template.md.tmpl` (short always-on rules) and `ondemand/personal-<id>.md.tmpl` (the rest, with a `description` that says when to load it).
3. Change the `name` and `description` in `SKILL.md`.

See `skills/onboarding/references/packs.md` for the layout.
