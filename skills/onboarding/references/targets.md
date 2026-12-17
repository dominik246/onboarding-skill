# Targets

- `<root>` is repo root (project scope) or `~` (global scope).
- `<pack>` is pack id, for example `dotnet`.
- `<skill>` is name of on-demand skill from pack's `ondemand/<skill>.md.tmpl`, for example `personal-dotnet-tests`.
- Each pack writes two kinds of output:
  - **stub**: short always-on rules. Every copy holds pack's source file, `<root>/.onboarding/<pack>.md`, with agent's frontmatter on top.
  - **on-demand skills**: longer rules the agent loads only when task matches skill's `description`. See "On-demand skills" below.

## Source of truth

| File | Content |
|---|---|
| `<root>/.onboarding/<pack>.md` | one per pack: stub body in managed block, plus any user text |
| `<root>/.onboarding/skills/<skill>.md` | one per on-demand skill: skill body in managed block, plus any user text. No frontmatter. |
| `<root>/.onboarding/state.json` | see `state-schema.md` |
| `<root>/.onboarding/.gitignore` | `*` |

## Detect agents

- Agent counts as present if any of its listed paths exists.
- This only picks agents. Packs never chosen by detection.

| Agent | Project signs | Home signs |
|---|---|---|
| Claude Code | `.claude/`, `CLAUDE.md` | `~/.claude/` |
| Copilot | `.github/copilot-instructions.md`, `.github/instructions/` | `~/.copilot/` |
| Codex | `AGENTS.md`, `.codex/` | `~/.codex/` |
| Cursor | `.cursor/` | `~/.cursor/` |
| Antigravity | `.agents/rules/`, `GEMINI.md` | `~/.gemini/` |

## Copies (one per pack per agent)

Git-ignore rules:
- **`personal/` folder** (Claude Code, Copilot): folder gets own `.gitignore` with `*`.
- **flat file** (Cursor, Antigravity): these can't use subfolder, see below. Put managed block in rules folder's `.gitignore` (`# onboarding:start` … `# onboarding:end`) with `personal-*`.
  - Skill created that `.gitignore`? Block also lists `.gitignore`.
  - Never touch other lines in it.

### Claude Code
- Project: `.claude/rules/personal/<pack>.md`
- Global: `~/.claude/rules/personal/<pack>.md`
- Frontmatter: none. Rule without `paths:` loads at session start.
- Verified: Claude Code memory docs. Rules found recursively; user rules supported.

### GitHub Copilot
- Project: `.github/instructions/personal/<pack>.instructions.md`
- Global: `~/.copilot/instructions/personal/<pack>.instructions.md` (Copilot CLI)
- Frontmatter:
  ```
  ---
  applyTo: "**"
  ---
  ```
- Verified: GitHub docs. Subfolders allowed; name must end in `.instructions.md`. Support varies by Copilot surface.

### Cursor
- Project: `.cursor/rules/personal-<pack>.mdc` (flat). Extension must be `.mdc`, since Cursor ignores plain `.md` rules.
- Global: no file. User Rules live in Cursor settings, so print body and tell user to paste it there.
- Frontmatter:
  ```
  ---
  description: Personal <pack title> instructions
  alwaysApply: true
  ---
  ```
- Verified: `.mdc` format and `alwaysApply` are in Cursor docs.
- Why flat: subfolders of `.cursor/rules/` most times load, but forum reports show them fail in multi-root workspaces, miss from @ menu and Settings, and sometimes not trigger at all. Flat files have none of these problems.

### Antigravity
- Project: `.agents/rules/personal-<pack>.md` (flat). Only files right inside `.agents/rules/` get read; subfolders ignored unless registered in `.agents/rules.json`.
- Global: covered by `~/.gemini/GEMINI.md` hook. `~/.gemini/config/rules/` is reported but not confirmed; skip it.
- Frontmatter, exactly as shown. Missing or misspelled `trigger` (`alwaysOn`, for example) makes Antigravity drop rule with no error.
  ```
  ---
  trigger: always_on
  ---
  ```
- Verified: **partly**.
  - Official docs confirm `AGENTS.md`, `GEMINI.md` and `~/.gemini/GEMINI.md`.
  - `.agents/rules/` path, `trigger` values and flat-only scan come from guides and a GitHub issue. Older official docs mirror says `.agent/rules/`; guides call that legacy path.
  - Project hook in `AGENTS.md` covers Antigravity if rules file is skipped.
- Backup: Antigravity reads `AGENTS.md`, so project hook below covers it too.

## On-demand skills (one per skill, shared by agents where they read same folder)

Each pack's `ondemand/<skill>.md.tmpl` becomes a personal agent skill. Agent sees only skill's `name` and `description` until task matches, then loads body. So long rules cost nothing in sessions that don't need them.

| Agent | Project | Global |
|---|---|---|
| Claude Code | `.claude/skills/<skill>/` | `~/.claude/skills/<skill>/` |
| Codex | `.agents/skills/<skill>/` | `~/.agents/skills/<skill>/` |
| Copilot | `.agents/skills/<skill>/` | `~/.copilot/skills/<skill>/` |
| Cursor | `.agents/skills/<skill>/` | `~/.cursor/skills/<skill>/` |
| Antigravity | `.agents/skills/<skill>/` | `~/.gemini/config/skills/<skill>/` |

- Same folder for several agents (project `.agents/skills/`): write it once.
- Paths are same ones `skills` CLI uses (see "Skill install paths" below). Verified for Claude Code, Codex and Antigravity. Copilot and Cursor paths come from a mirror of `skills` CLI table and guides, not their own docs. Common stub's fallback line covers an agent that misses folder.
- Folder holds:
  - `SKILL.md`: frontmatter, then one pointer line.
    ```
    ---
    name: <skill>
    description: "<description from template>"
    ---
    Read rules.md in this folder and follow every rule in it.
    ```
    - `name` equals folder name. Lowercase, digits and `-`, at most 64 chars, starts with `personal-`.
    - Always quote `description` (it often holds colons). At most 1,024 chars: Codex cuts longer ones.
  - `rules.md` = rendered body. Always a separate file: Codex injects at most 8,000 bytes of `SKILL.md`, and several bodies are bigger. Fixed layout means no byte counting.
  - `.gitignore` = `*`. Git-ignores whole folder, `.gitignore` included.
- Verified: Codex limits (name 64, description 1,024, `SKILL.md` 8,000 bytes) from Codex source via Context7.
- Same skill name in project and global scope: Claude Code uses global (personal) one. Doctor warns (core `SKILL.md`, Step 2c).
- Skill folders have no `pack.md`, so pack search (`packs.md`) never mistakes one for a pack.

## Hooks (one marked block that covers all packs)

Write hook only when one of its agents is targeted.

| Scope | File | Written when targeted | Verified |
|---|---|---|---|
| project | `<repo root>/AGENTS.md` | Codex or Antigravity | yes (both read AGENTS.md) |
| global | `~/.codex/AGENTS.md` | Codex | yes |
| global | `~/.gemini/GEMINI.md` | Antigravity | yes (Antigravity CLI docs) |

Block. In global scope, folder inside it is `~/.onboarding/`:
```
<!-- onboarding:start -->
If the `.onboarding/` folder exists, read every `.md` file directly in it (not its subfolders) and follow them as personal instructions.
<!-- onboarding:end -->
```

- Never change anything outside markers.
- In project scope, `AGENTS.md` is most times committed. This block is only thing skill adds to a committed file.
- Hook is a request, not an import. Agent reads files when it follows the line.

## Skill install paths

`skills` CLI picks these. Listed here so core can find packs.

| Agent | `skills` CLI id (`-a`) | Project | Global | Verified |
|---|---|---|---|---|
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` | yes |
| Codex | `codex` | `.agents/skills/` | `~/.agents/skills/` | yes (Codex + skills CLI source) |
| Copilot | `github-copilot` | `.agents/skills/` | `~/.copilot/skills/` | id and paths from mirror of skills CLI agent table |
| Cursor | `cursor` | `.agents/skills/` or `.cursor/skills/` | `~/.cursor/skills/` | id from README list; paths from guides |
| Antigravity | `antigravity` (IDE) / `antigravity-cli` | `.agents/skills/` | `~/.gemini/config/skills/` | yes (skills CLI source). Antigravity's CLI docs also list `~/.gemini/skills/` |
