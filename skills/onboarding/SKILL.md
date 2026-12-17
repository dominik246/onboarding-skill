---
name: onboarding
description: Core onboarding engine. Sets up or re-checks user's personal agent rules, project or global, for every installed onboarding pack (onboarding-dotnet, onboarding-dotnet-tests, ...). First run asks each pack's questions, then writes a short always-on rules file per pack plus on-demand personal skills for the longer rules, as native copies per coding agent (Claude Code, Copilot, Codex, Cursor, Antigravity). Re-run does health check, reports what changed, asks again with current answers pre-filled. Use when the user says onboard, onboarding, set me up, or re-run setup.
---

# Onboarding (core)

You set up personal rules that every coding agent loads, from source files per pack.
Work only by reading and writing files. No scripts.

Each pack has two parts, so agent doesn't carry every rule in every session:
- **stub** (`template.md.tmpl`): short rules that always load.
- **on-demand skills** (`ondemand/<skill>.md.tmpl`, optional): longer rules, written as personal agent skills. Agent loads one only when task matches its `description`.

Core ships one built-in pack, **`common`** (folder `common/` next to this file). It holds rules that fit every stack: git attribution, PR body and review rules, test coverage, session titles, TDD and test rules. Every run has it. All other questions and rules come from installed **packs**.

Files next to this SKILL.md:
- `references/targets.md`: where each agent's copy goes, its frontmatter, and agent detect signs
- `references/state-schema.md`: format of `state.json`
- `references/packs.md`: what a pack looks like and how to find packs
- `common/`: built-in `common` pack (`pack.md`, `questions.md`, `template.md.tmpl`, `ondemand/`, `setup.md`)

## Terms

- **repo root**: nearest folder upward that holds `.git`. None: current folder.
- **`<root>`**: repo root in project scope, `~` in global scope.
- **`<pack>`**: pack id from its `pack.md`, for example `dotnet`.
- **managed block**: text between `<!-- onboarding:start -->` and `<!-- onboarding:end -->`.
  - Skill only ever writes inside managed blocks.
  - Text outside markers is user's. Always keep it.
- **same text**: when you compare, ignore line-ending diffs (CRLF vs LF) and trailing whitespace.

## How to ask questions

- Agent has structured question tool (for example `AskUserQuestion` in Claude Code)? Use it. Offer default or current answer as first option.
- No such tool? Ask in plain chat, one question at a time. Show default in brackets.

## Packs are chosen by install, never by detection

- Run every installed pack. Installed means user wants it. Two fields in `pack.md` limit this (see `references/packs.md`):
  - **`requires`:** pack runs only when packs it requires are installed, and runs after them.
  - **`exclusive`:** of installed packs that share an `exclusive` group, only the one user picks runs.
- Never look at project files (`.csproj`, `package.json`, ...) to choose, add or skip a pack. User may run onboarding before project exists.
- Called from a pack skill ("run for pack X"): handle that pack plus `common`, plus each pack X requires (direct or through another) that has no entry in state yet. Pack skill may name more packs (base pack names packs built on it); handle each same way. Leave other packs' files and state alone.
- `common` always in run. Never chosen, skipped or removed.

## Step 1: Find packs and state

1. **Find installed packs** as `references/packs.md` says. List them in one line, `common` first.
   - None besides `common`: tell user to install one, show command from `packs.md`, and stop.
2. **Look for both state files.**
   - Project: `<repo root>/.onboarding/state.json`
   - Global: `~/.onboarding/state.json`
3. **Choose scope.**
   - Project state exists: project scope. Mention global state in one line if it also exists.
   - Only global state exists: ask whether to set up this project or re-check global.
   - Neither exists: ask, `project` as default, `global` as other choice.
4. **Check pack links** (`requires` and `exclusive` in each `pack.md`).
   - **Required pack missing:** name it, show install command from `references/packs.md` with this run's scope, offer to run it. Then look for packs again. Repeat until nothing missing, since new pack may require another. Still missing: leave out every pack that needs it, direct or through another, and say so in one line.
   - **Exclusive group:** more than one installed pack shares a group? Ask which one to use. Offer first the one in `state.exclusive.<group>`. Record pick there. Others are left out of run; one with files from earlier run is handled like pack no longer installed (item 5). Only one pack in group: record it there, no ask.
   - **Order:** Steps 2a to 3b go pack by pack: `common` first, then each pack after packs it requires, else in order of pack id.
5. **Choose mode for each pack.**
   - Pack is in chosen state file's `packs` with a `source_text`: **re-run** that pack.
   - It isn't: **first run** that pack.
   - Pack in state that is no longer installed, or was not picked from its `exclusive` group: ask whether to remove its files (sources, stub copies and skill folders) or keep them.
6. **Detect agents.** Use signs in `references/targets.md`. Check both project and home folder.
   - Ignore any path in state's `copies` or `hooks`, and any `.onboarding/` folder. These are skill's own output.
   - Report what you found in one line. In project scope, mark each agent found only by home sign ("home only"): Step 4 asks before it writes a committed file for one.
   - Ask which agents to target only if none found.

## Step 2a: First run of a pack

Ask every question in that pack's `questions.md`, in order, with its default. Question has `default_from:` lines? Offer value of first one whose condition holds as default instead. Skip question whose `when:` condition is false. Pack with no questions asks nothing. Besides `<other_id> = <value>`, a `when:` can be `<agent> is targeted` (agent ids from `references/targets.md`, for example `claude-code`).

## Step 2b: Re-run of a pack

1. Build **change report** for pack from `state.packs.<pack>`. List each of these, or say "nothing changed since last run":
   - **Default changed:** default in `questions.md` differs from `defaults_snapshot`.
   - **New or removed question:** id in `questions.md` not in `answers`, or other way round.
   - **Pack updated:** version in `pack.md` differs from state's `pack_version`.
   - **Source edited by hand:** managed block in `.onboarding/<pack>.md` is not same text as `source_text`, or managed block in `.onboarding/skills/<skill>.md` is not same text as `skills.<skill>.source_text`.
   - **Moved to on-demand skills:** state has no `skills` for pack but pack now has `ondemand/`. Say rules now split into stub and skills, and old full copies get replaced.
   - **Copy drifted or missing:** copy on disk not same text as state, or gone.
   - **Answers that differ from the default:** show as short info list, not as changes.
2. Also report changes that hit every pack: agent added or removed, hook that drifted, and hook whose text in `targets.md` changed since last run (`state.hooks` text differs from block `targets.md` gives now). Last one rewrites a committed file (`AGENTS.md`), so name file.
3. For each hand-edited file, ask user to pick one:
   - **keep:** freeze file for this run.
     - Kept stub **source** becomes body for that pack's stub copies. Kept skill source becomes body for that skill's copies. Strip any frontmatter first.
     - Kept **copy** left as is.
     - Kept stub source or stub copy written before pack had `ondemand/` holds every rule, so it keeps loading them all in every session. Say so when user picks keep.
     - Record it in `frozen`, and ask again on next re-run.
   - **overwrite:** next write replaces it.
   - **show diff:** show both versions, then ask again.
4. Re-ask every question with current answer as pre-filled default. Mark ones report flagged.

## Step 2c: Health check (doctor), on every re-run

Run it with change report (Step 2b, item 1), before re-ask: check setup still works, not only that files match. It changes no tracked file. What it finds gets fixed by steps after, or by user.

1. **Core checks**, once per run:
   - `state.json` parses.
   - Each installed pack found once. Same pack in more than one skill folder, at different versions, is a warning: name folders and say which one wins.
   - Each targeted agent's copy is at path `references/targets.md` gives, and not tracked by git (`git ls-files <path>` prints nothing). Tracked copy is a failure: it would publish personal rules. Same for each skill folder's files.
   - Each skill folder has `.gitignore`, `SKILL.md` and `rules.md`, and `name` in `SKILL.md` equals folder name.
   - **Scope clash.** Project scope, and `~/.onboarding/state.json` lists a skill with same name as this run's: warn. Claude Code uses personal (global) skill over project one with same name, so this project's answers for that skill are lost there. Offer: remove global skill folders for those skills (other projects then fall back to their own project skills, or to stub only), or keep both. Record pick nowhere; ask again each re-run while clash exists.
   - `<root>/.onboarding/.gitignore` exists, and each hook from `state.hooks` (except one recorded as `declined`) still in its file.
2. **Pack checks:** pack's `setup.md` has `## doctor` section? Run its checks (project scope only). They change no tracked file either.
3. **Report** one table (check, result `ok`/`warn`/`fail`, detail), then fix for each row not `ok`, worst first. All `ok`: say so in one line.
4. Don't repeat what change report in Step 2b already lists (hand edits, drifted copies, changed defaults).

## Step 3: Render and write, for each pack

Paths and frontmatter come from `references/targets.md`.

1. **Body.** Use kept source if one exists. Else fill pack's `template.md.tmpl` with its answers:
   - Replace each `{{question_id}}` with its answer.
   - Keep text of `<!-- if <question_id> = <value> -->` ... `<!-- end if -->` block only when answer equals value. Else drop it. Block whose marker joins conditions with `and` (`<!-- if a = x and b = y -->`) kept only when every condition holds.
   - Leave out every line that holds only a `<!-- ... -->` comment, if markers too, and any blank lines left doubled. Comment inside backticks on a line of text is part of a rule (XML comment user should write, for example): keep it.
2. **Source.** Write body into managed block of `<root>/.onboarding/<pack>.md`.
   - File missing: create it.
   - Keep any user text outside block.
3. **Copies.** For each targeted agent that has a copy and is not frozen:
   - write its file = that agent's frontmatter + full `<pack>.md`
   - path comes from `targets.md` (a `personal/` folder or flat `personal-<pack>` file, by agent)
4. **On-demand skills.** For each `ondemand/<skill>.md.tmpl` in pack:
   1. **Body.** Use kept skill source if one exists. Else render file's body (part after frontmatter) as in Step 3 item 1, with same answers.
   2. **Source.** Write body into managed block of `<root>/.onboarding/skills/<skill>.md`, as in Step 3 item 2.
   3. **Skill folders.** For each folder `targets.md` "On-demand skills" gives for targeted agents (write a shared folder once), unless frozen. Files exactly as `targets.md` says:
      - `SKILL.md` = frontmatter (`name`, quoted `description`, both from template) + pointer line.
      - `rules.md` = full `<skill>.md`.
      - `.gitignore` = `*`.
      - A folder is one unit for keep and freeze: hand edit to either file freezes both.
   4. Skill in `state.packs.<pack>.skills` that pack no longer has: remove its source and skill folders, and drop it from state.
   5. Agent no longer targeted: remove its skill folders, except a shared folder another targeted agent still reads. Same for its stub copies.
5. Never change any other content in existing files.
6. **Paste-only targets.** Where `targets.md` gives no file (Cursor global), print body and say where to paste it. Skills still get written: Cursor reads `~/.cursor/skills/`. Re-run where pack moved to on-demand skills: tell user to replace text they pasted before (full rules) with new stub.

## Step 3b: Setup actions, for each pack

Do this step only if pack has a `setup.md`. It lists actions that change files outside `.onboarding/`, like add a package or a setting. Most change project and show in git. Action that writes a personal file says so.

1. Global scope: run only actions marked `scope: any`. Skip `scope: project` actions; they belong to a project.
2. Run each action in order, exactly as its `setup.md` section says. `## doctor` section is not an action; skip it here.
   - Action marked **silent** runs with no ask.
   - Action already in place counts as done. Don't change it.
   - Action may read answers of `common` and of packs its pack requires (`tool_runtime`, for example). They are asked first (see order in Step 1).
3. **On a re-run,** check each action recorded in `state.packs.<pack>.actions`:
   - Still in place: report "ok".
   - Changed by hand: list it in change report, then apply again same way. Silent action is applied again with no ask.
   - Managed text block gone from config file (`.gitignore`, `.editorconfig`) counts as changed by hand: write it again.
   - Removed by hand (tool, package or hook action added is gone): list it in change report and ask whether to put it back, even for silent action. User may have removed it on purpose. **Put back:** apply again. **Leave it out:** record `status: declined`.
   - Recorded as `skipped`: action's own text says what a skip means, and that wins. User picked **Skip** and action says don't ask again (`caveman`, `context7`, `context_mode`): leave it. Skipped because agent wasn't targeted: decide again from this run's targets. Any other skip (no SDK, Docker not running, install or pull failed): run it again from its first step, as on a first run, since what was missing may be there now. Use `reason` from state when present; older state has none, so go by action's text.
   - Recorded as `declined`: don't apply or ask again, unless action's own Re-run section says to ask. List in change report as "declined earlier". Apply only if user asks.
   - Action driven by a question's answer (`agent_teams` or `attribution`, for example) follows answer, not these rules: re-asked question already lets user change it.
4. Record each action's result in `state.packs.<pack>.actions` (see `state-schema.md`).

## Step 4: Shared files (once per run)

1. Write `<root>/.onboarding/.gitignore` = `*`.
2. Git-ignore every copy run wrote, by rules in `targets.md` (a `personal/` folder `.gitignore`, or managed block in rules folder `.gitignore`). Skill folders carry own `.gitignore` (Step 3).
3. **Hooks.** Write hook only when agent that needs one is targeted (see Hooks section in `targets.md`).
   - Project scope: `AGENTS.md` hook goes into committed file whole team sees. Ask first only when all these hold: `hooks` has no `AGENTS.md` entry, block not in file yet, and every agent that needs it was found only by home sign. Ask: "Add one onboarding line to the committed `AGENTS.md` for <agents>?" No: skip hook, and record `"AGENTS.md": "declined"` in `hooks` so re-runs don't ask again or report it missing.
   - Hook points at `.onboarding/` folder, so it covers every pack.
   - Change only managed block.
   - Markers missing: append block at end of file.
   - File missing: create it with just the block.

## Step 5: Save and report

1. Write `<root>/.onboarding/state.json` as `references/state-schema.md` says.
2. Report:
   - for each pack: files written, frozen and left alone, and its on-demand skills by name
   - any paste-it-yourself steps
   - for each pack: its setup actions and what each changed
   - in project scope, which committed files changed. Only `AGENTS.md` hook and files changed by setup actions should show in `git status`.
