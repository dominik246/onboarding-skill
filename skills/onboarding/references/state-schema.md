# state.json

Location: `<root>/.onboarding/state.json`. Git-ignored by `<root>/.onboarding/.gitignore`.

```json
{
  "core_version": "0.1.0",
  "scope": "project",
  "updated": "2026-12-03",
  "agents_detected": ["claude-code", "copilot", "codex", "cursor", "antigravity"],
  "hooks": {
    "AGENTS.md": "text written between the onboarding markers"
  },
  "exclusive": { "endpoints": "dotnet-fastendpoints" },
  "packs": {
    "dotnet": {
      "pack_version": "0.1.0",
      "answers": { "question_id": "value" },
      "defaults_snapshot": { "question_id": "default at time of writing" },
      "source_text": "stub body written into the managed block of .onboarding/dotnet.md",
      "skills": {
        "personal-dotnet": { "source_text": "skill body written into the managed block of .onboarding/skills/personal-dotnet.md" }
      },
      "copies": {
        ".claude/rules/personal/dotnet.md": "full text written, frontmatter included",
        ".claude/skills/personal-dotnet/SKILL.md": "full text written, frontmatter included",
        ".claude/skills/personal-dotnet/rules.md": "full text written",
        ".agents/skills/personal-dotnet/SKILL.md": "full text written, frontmatter included",
        ".agents/skills/personal-dotnet/rules.md": "full text written"
      },
      "frozen": [],
      "actions": {
        "roslynator": { "status": "added", "targets": ["Directory.Packages.props"], "packages": { "Roslynator.Analyzers": "x.y.z" }, "removed": [] }
      }
    }
  }
}
```

| Field | Used for |
|---|---|
| `core_version` | Spot runs from older core version. |
| `scope` | `project` or `global`. Sets `<root>`. |
| `agents_detected` | Spot agents added or removed. |
| `exclusive` | Pack user picked for each `exclusive` group (core `SKILL.md`, Step 1). Offered first next time. |
| `hooks` | Spot hook that drifted or went missing. Value `declined` means user said no to hook: don't write it, ask about it or report it. |
| `packs.<pack>.pack_version` | Spot pack updated since last run. |
| `packs.<pack>.answers` | Pre-fill questions on re-run. |
| `packs.<pack>.defaults_snapshot` | Spot changed defaults in pack's `questions.md`. |
| `packs.<pack>.source_text` | Spot hand edits to `.onboarding/<pack>.md` (stub). |
| `packs.<pack>.skills.<skill>.source_text` | Spot hand edits to `.onboarding/skills/<skill>.md`. One entry per on-demand skill pack wrote. Skill in state but no longer in pack's `ondemand/`: its files are removed on next write (core `SKILL.md`, Step 3). |
| `packs.<pack>.copies` | Spot copies that drifted or went missing: stub copies and every skill file written (`SKILL.md`, `rules.md`). Agent detect also ignores these paths. |
| `packs.<pack>.actions` | Result of each setup action from pack's `setup.md`. Re-runs use it to check action still in place. `status` is `added`, `already-present`, `declined`, `not-applicable`, `not-offered`, `snippet-shown` or `skipped`, as each action's own Record step lists. With `skipped`, also record `reason`: `user-skipped`, `not-targeted` or `missing-prerequisite` (plus the error in `detail`). Re-run (core `SKILL.md`, Step 3b) uses it to decide whether to retry. |
| `packs.<pack>.frozen` | Files user chose to keep after hand edit: stub or skill sources and copies. Skipped on write, asked about again on next re-run. |

- Store text itself, not hashes. Agent compares text better than it computes hashes.
- Run for one pack changes only `packs.<that pack>`, `packs.common`, packs it pulled in (required packs with no state yet) and shared fields.
- State with no `packs.common` (from older core) treats `common` as first run.
