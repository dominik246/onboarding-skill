# Packs

Pack is its own skill named `onboarding-<pack>`. It holds questions and template for one area (for example .NET or EF Core) and leans on this core skill to run them.

## Pack layout

```
onboarding-<pack>/
  SKILL.md            # checks the core is installed, then hands over to it
  pack.md             # marker + metadata (below)
  questions.md        # question bank; may hold no questions
  template.md.tmpl    # stub: short always-on rules, with {{question_id}} placeholders and if blocks (below)
  ondemand/           # optional: one file per on-demand skill (below)
    <skill>.md.tmpl
  setup.md            # optional: setup actions that change the project (see below)
```

Keep pack to one tech (EF Core, FastEndpoints, Docker), so user installs only what project uses and each agent loads only those rules.

## Stub or skill: where a rule goes

Stub loads in every session. Skill loads only when agent picks it from its `description`. So keep stub short and put the rest in a skill.

Put rule in **stub** when missing it once does real harm, or when it must apply before agent knows task needs the skill:
- security and data-loss rules (secrets, auth, raw SQL, never run as root)
- rules that decide whether a file gets made at all (no Dockerfile for a plain API)
- rules that fire on a CLI command, not a file edit (`dotnet package add`, `dotnet test`)
- rules that apply on every change (TDD, no AI credit in commits)

Write stub rule as one short line. Same rule may also sit in skill with full detail.

End stub with one line per skill that says when to load it, so agents that pick skills weakly still get pointer: ``Load the `personal-dotnet-tests` skill before you write, change or run tests.``

## Cross-references

Rule needs another rule? Name heading and where it lives:
- in a stub: `see "Local tool manifest" in the .NET instructions`
- in a skill: ``see "Error handling" in the `personal-dotnet-aspnetcore` skill``

## ondemand/<skill>.md.tmpl format

```
---
name: personal-<pack>[-<topic>]
description: "Use when ... Also when you run `dotnet ...`."
---
# Body, same syntax as template.md.tmpl
```

- File name equals `name` plus `.md.tmpl`. Names unique across all packs; start with `personal-` and pack id (`common` pack: `personal-` plus topic, like `personal-pr-review`).
- `description` says when to load skill: CLI commands first (agents may cut long skill lists), then tasks and file kinds. Quote it. At most 1,024 chars (see `targets.md`).
- Body uses same placeholders and if blocks as `template.md.tmpl`, and same answers.
- Frontmatter has no placeholders or if blocks.

## template.md.tmpl format

- `{{question_id}}` gets replaced with answer.
- If block keeps its text only when answer matches:
  ```
  <!-- if tool_runtime = docker -->
  ...text...
  <!-- end if -->
  ```
- `=` only. Never nest if blocks. Many answers: one block per value.
- Need two answers? Join conditions with `and` in one block (`<!-- if test_framework = xunit and snapshot_tests = yes -->`). Block kept only when every condition holds.
- `bool` answer is `yes` or `no`.
- Line that holds only a `<!-- ... -->` comment gets dropped on render. To show a comment as part of a rule, put it inside backticks on a line of text.

## questions.md format

One block per question:
```
## <question_id>
- prompt: <what to ask the user>
- type: text | choice | bool
- options: <only for choice: a | b | c>
- default: <default value>
- when: <optional: only ask if <other_id> = <value>>
```

- `question_id` is placeholder name in `template.md.tmpl` (`{{question_id}}`).
- Change a `default`, or bump `version` in `pack.md`: it shows in re-run change report. Bump `version` whenever `template.md.tmpl` or `ondemand/` changes.
- Question that only turns a whole tech on or off is better as own pack.

## questions.md extras

- `default_from: <value> when <condition>`: on first run, offer `<value>` as default when condition holds, for example when a setting is already on. Question may have several; first whose condition holds wins. `defaults_snapshot` still stores plain `default`.

## setup.md format

One section per action:
```
## <action_id>
- mode: silent | ask
- scope: project | any   # any = also runs in global scope
- check: <how to tell it's already in place>
- apply: <exact steps>
- record: <what to save in state.packs.<pack>.actions.<action_id>>
```

Action may read run's answers (for example `coverage_report = yes`) to pick what it writes.

Optional `## doctor` section: table of read-only health checks (check, how, not ok when) core runs on every re-run (Step 2c in core `SKILL.md`). Not an action. Records nothing in `actions`.

`pack.md`:
```
id: dotnet-fastendpoints
title: FastEndpoints
version: 0.1.0
requires: dotnet-aspnetcore   # optional: pack ids, comma-separated
exclusive: endpoints          # optional: group name
```

- `requires`: packs this one builds on. Core runs pack only when packs it requires are installed, and runs them first (core `SKILL.md`, Step 1). Name only direct needs; core follows chain.
- `exclusive`: packs with same group are alternatives (FastEndpoints, minimal APIs, MVC controllers). More than one installed: core asks which to use.

## The built-in `common` pack

- Lives inside core, at `common/` next to core's `SKILL.md`, so search below doesn't find it. Always add it.
- Holds rules that fit every stack. Put rule there when it isn't about one language or tool.
- Id `common` is reserved. No other pack may use it.

## Finding installed packs

Pack is installed if folder with a `pack.md` sits in one of these skill folders. Check them all; `skills` CLI often puts packs next to core.

- next to this core skill: `../*/pack.md`
- project: `.agents/skills/*/pack.md`, `.claude/skills/*/pack.md`, `.cursor/skills/*/pack.md` and `.github/skills/*/pack.md` (Copilot)
- global:
  - `~/.agents/skills/*/pack.md`
  - `~/.claude/skills/*/pack.md`
  - `~/.copilot/skills/*/pack.md`
  - `~/.cursor/skills/*/pack.md`
  - `~/.gemini/config/skills/*/pack.md`
  - `~/.gemini/skills/*/pack.md`

Same pack id shows twice (say, project and global)? Use higher `version`, and mention duplicate in one line.

## Install commands

Repo is `dominik246/onboarding-skill`.

```
npx skills add dominik246/onboarding-skill --skill onboarding onboarding-dotnet
npx skills add dominik246/onboarding-skill --list
```

README lists ready-made pack sets (FastEndpoints web API, a library, and so on).

- Add `-g` for a global install.
- Add `-a <agent>` to pick which agents get it: `claude-code`, `codex`, `github-copilot`, `cursor`, `antigravity` (or `antigravity-cli`).
