# Shared setup actions

## agent_teams
- mode: silent. `agent_teams` question already asked user.
- scope: any
- Only when `claude-code` is targeted. Else record `status: skipped` and stop.
- Docs: https://code.claude.com/docs/en/agent-teams.md

### 1. Pick the file
- Project scope: `<repo root>/.claude/settings.local.json`. Personal, never committed.
- Global scope: `~/.claude/settings.json`.

### 2. Apply
- Answer `yes`: in that file's `env` object, set `"CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"`.
  - File missing: create it as `{}`. `env` object missing: create it too.
- Answer `no`: remove `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` from `env` if there. Else leave file as is.
- Change no other key. Keep JSON valid.

### 3. Keep it out of git (project scope only)
- Run `git check-ignore -q .claude/settings.local.json` from `<repo root>`.
- Not ignored: add `.claude/settings.local.json` on own line to `<repo root>/.git/info/exclude`. Don't touch repo's `.gitignore`.

### 4. Check (re-run)
- In place when key matches answer: `"1"` for `yes`, absent for `no`.

### 5. Record
- `status`: `added` (key set or removed), `already-present` (already matched), or `skipped` (Claude Code not targeted).
- `targets`: settings file path.

## attribution
- mode: silent. `agent_credit` question already asked user.
- scope: any
- Only when `claude-code` is targeted. Else record `status: skipped` and stop.
- Why: template rule alone is prose. Claude Code harness still tell model to add `Co-Authored-By` trailer and "Generated with Claude Code" PR line. This setting change Claude Code's own default text. Template rule stay as backstop.
- Docs: https://code.claude.com/docs/en/settings-reference (`attribution`)

### 1. Pick the file
Same file as `agent_teams`:
- Project scope: `<repo root>/.claude/settings.local.json`. Personal, never committed.
- Global scope: `~/.claude/settings.json`.

### 2. Apply
Use object form, not `"attribution": false`. Older Claude Code versions read only object form.
Keys this action owns, by answer:

| `agent_credit` | `commit` | `pr` | `sessionUrl` |
|---|---|---|---|
| no | `""` | `""` | `false` |
| yes | not set by us | not set by us | not set by us |

- "Not set by us": if key holds value this action would write (`""`, or `false` for `sessionUrl`) and state says this action wrote it (`owned` list), remove it. Else leave it. Text or value user wrote stays.
- Remove `attribution` object if it ends up empty.
- File missing: create it as `{}`. `attribution` object missing: create it too.
- `attribution` is already `false` (user set it by hand): answer `no` means in place, change nothing. Answer `yes`: leave it, and say in report that `attribution: false` still hides the credit.
- Leave deprecated `includeCoAuthoredBy` alone. Claude Code ignore it once `commit` or `pr` is set.
- Change no other key. Keep JSON valid.

### 3. Keep it out of git (project scope only)
Same as `agent_teams` step 3.

### 4. Check (re-run)
- In place when every key the table sets has that value, and no key in `owned` is left over from an old answer. Keys the table doesn't set are not checked. `attribution: false` counts as in place for `no`.

### 5. Record
- `status`: `added` (key set or removed), `already-present` (already matched), or `skipped` (Claude Code not targeted).
- `targets`: settings file path.
- `owned`: keys this action wrote, for example `["commit", "pr", "sessionUrl"]`. Key that already held same value before first run is not owned.

## docker_permission
- mode: silent. `docker_permission` question already asked user.
- scope: any
- Only when `claude-code` is targeted. Else record `status: skipped` and stop. Other agents get only template rule.
- Why: template rule alone is prose. Claude Code still shows its own permission prompt for each `docker` command. Allow rules stop that prompt.
- Docs: https://code.claude.com/docs/en/permissions

### 1. Pick the file
Same file as `agent_teams`.

### 2. Apply
Rules this action owns:
- `permissions.allow`: `Bash(docker *)`, `PowerShell(docker *)`
- `permissions.ask`: for each of `Bash` and `PowerShell`: `<Tool>(docker rm *)`, `<Tool>(docker rmi *)`, `<Tool>(docker volume rm *)`, `<Tool>(docker container rm *)`, `<Tool>(docker image rm *)`, `<Tool>(docker *prune*)`, `<Tool>(docker compose *down*-v*)`, `<Tool>(docker push *)`, `<Tool>(docker login *)`, `<Tool>(docker logout *)`

Claude Code checks `ask` before `allow`, so deletes, pushes and logins still prompt. `*down*-v*` also catches `--volumes`.

- Answer `allow` (and `tool_runtime = docker`): add each rule missing from its array. Rule already there before this action: leave it, don't record it as owned.
- Answer `ask`, or `tool_runtime = native` (question not asked): remove only rules in `owned`. Remove `allow`/`ask` array if it ends up empty, and `permissions` object if empty.
- File missing: create it as `{}`. `permissions` or its arrays missing: create them.
- Change no other rule or key. Keep JSON valid.
- With `allow`, run `docker` commands in later steps of this run without asking too.

### 3. Keep it out of git (project scope only)
Same as `agent_teams` step 3.

### 4. Check (re-run)
- `allow`: in place when every rule above is in its array. `ask`: in place when no rule in `owned` is left.

### 5. Record
- `status`: `added` (rules added or removed), `already-present`, or `skipped` (Claude Code not targeted).
- `targets`: settings file path.
- `owned`: rules this action added.

## caveman
- mode: ask. Offer it only when caveman is missing for a targeted agent.
- scope: any
- Source: https://github.com/JuliusBrussee/caveman (skill that makes agents answer in short, plain words).

### 1. Check
For each targeted agent, caveman counts as installed when either is true:
- a `caveman/SKILL.md` folder sits in one of skill folders listed in `references/packs.md` (project or global)
- Claude Code only: `claude plugin list` shows `caveman`

Installed for every targeted agent: record `status: already-present`, report "ok: caveman", and stop.

### 2. Suggest
Ask user (with question tool if agent has one):
"The caveman skill isn't installed for <agents>. Install it? It makes agents answer in short, plain words."
- Choices: **Install** (default) / **Skip**
- **Skip:** record `status: skipped` and stop. On re-run, don't ask again; list it in change report as "caveman: skipped earlier".

### 3. Install
For each targeted agent that lacks it, use same scope as this run (add `-g` in global scope):
- Claude Code: `claude plugin marketplace add JuliusBrussee/caveman`, then `claude plugin install caveman@caveman`. Plugins always global.
- Every other agent: `npx skills add JuliusBrussee/caveman -a <agent> -y`, with agent ids from `references/packs.md` (`codex`, `github-copilot`, `cursor`, `antigravity`).

Command fails: show it to user, ask them to run it, go on.

### 4. Record
- `status`: `added`, `already-present` or `skipped`.
- `targets`: agents it was installed for.

## context_mode
- mode: ask. Offer it only when context-mode is missing for a targeted agent.
- scope: any
- Source: https://github.com/mksglu/context-mode (local plugin and MCP server that keeps big tool output out of agent's context). Not the paid "Context Mode Gateway" (`@context-mode/cli`).
- Needs Node 24.15.0 or later, and Git for Windows on Windows.

### 1. Check
For each targeted agent, context-mode counts as installed when its list shows `context-mode`:
- Claude Code: `claude plugin list`
- Codex: `codex mcp list`
- Copilot: `copilot mcp list` (Copilot CLI)
- Cursor, Antigravity: README gives no install or check for them. Treat as not covered; leave them out of this action.

Installed for every covered agent: record `status: already-present`, report "ok: context-mode", and stop.

### 2. Suggest
Ask user (with question tool if agent has one):
"context-mode isn't installed for <agents>. Install it? It keeps large tool output out of the agent's context and saves tokens. It installs globally."
- Choices: **Install** (default) / **Skip**
- **Skip:** record `status: skipped` and stop. On re-run, don't ask again; list it in change report as "context-mode: skipped earlier".

### 3. Install
Every install is global, in either scope. For each covered agent that lacks it:
- Claude Code: `claude plugin marketplace add mksglu/context-mode`, then `claude plugin install context-mode@context-mode`.
- Codex: `codex plugin marketplace add mksglu/context-mode`, `codex plugin add context-mode@context-mode`, `npm i -g context-mode`, then `context-mode setup --agents codex`.
- Copilot: `npm i -g context-mode`, then `context-mode setup --agents copilot-cli`.

Run `npm i -g context-mode` at most once per run. Command fails, or Node too old: show command to user, ask them to run it, go on.

### 4. Record
- `status`: `added`, `already-present` or `skipped`.
- `targets`: agents it was installed for.

## context7
- mode: ask. Offer it only when Context7 is missing for a targeted agent.
- scope: any
- Source: https://github.com/upstash/context7 (MCP server, named `context7`, that serves current library docs).
- Needs free API key from https://context7.com/dashboard?tab=settings. Runs without one, but with lower rate limits.

### 1. Check
For each targeted agent, Context7 counts as installed when an MCP server named `context7` shows up:
- Claude Code: `claude mcp list`, or `claude plugin list`
- Codex: `codex mcp list`
- Cursor: `~/.cursor/mcp.json` or `<repo root>/.cursor/mcp.json`
- Copilot: `copilot mcp list` (Copilot CLI), or `<repo root>/.vscode/mcp.json`
- Antigravity: docs give no config path to check. Leave it out of this action.

Installed for every covered agent: record `status: already-present`, report "ok: context7", and stop.

### 2. Suggest
Ask user (with question tool if agent has one):
"Context7 isn't set up for <agents>. Set it up? It gives agents current library docs. It needs a free API key from https://context7.com/dashboard?tab=settings."
- Choices: **Set it up** (default) / **Skip**
- **Skip:** record `status: skipped` and stop. On re-run, don't ask again; list it in change report as "context7: skipped earlier".

### 3. Install
API key is a secret. Never ask user to paste it in chat. Never write it into a file or command yourself.
For each covered agent that lacks it, print command or config below with `YOUR_API_KEY` left as is. Ask user to put in their key and run it or save it. Wait until they say done.
- Claude Code (global): `claude mcp add --scope user --header "Authorization: Bearer YOUR_API_KEY" --transport http context7 https://mcp.context7.com/mcp`
- Codex: `codex mcp add context7 -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY`
- Cursor: in `~/.cursor/mcp.json` (global) or `<repo root>/.cursor/mcp.json` (project):
  ```json
  { "mcpServers": { "context7": { "url": "https://mcp.context7.com/mcp", "headers": { "Authorization": "Bearer YOUR_API_KEY" } } } }
  ```
- Copilot (VS Code), project only: in `<repo root>/.vscode/mcp.json`:
  ```json
  { "servers": { "context7": { "type": "http", "url": "https://mcp.context7.com/mcp", "headers": { "Authorization": "Bearer YOUR_API_KEY" } } } }
  ```

Project `.cursor/mcp.json` or `.vscode/mcp.json` that holds a key must stay out of git. For each one, if `git check-ignore -q <file>` fails, add file to `<repo root>/.git/info/exclude`.

Then run check again and report what it found.

### 4. Record
- `status`: `added`, `already-present` or `skipped`.
- `targets`: agents it was set up for. Never record the key.
