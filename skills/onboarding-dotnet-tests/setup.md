# .NET tests setup actions

Core run these in project scope only (Step 3b in core `SKILL.md`).
- `<repo root>`: nearest folder up that hold `.git`, or current folder if none.
- **Search** below mean search under `<repo root>`, skip `bin/`, `obj/`, `node_modules/` and `.git/`.
- Run every `dotnet ...` command below as "Running `dotnet`" in `dotnet` pack's setup.md says: on host, or in SDK container when `common`'s `tool_runtime` is `docker`.

## stryker
- mode: silent. Never ask user anything about this action, except core's re-run question when user removed it by hand.
- scope: project
- tool: `dotnet-stryker` (dotnet tool package id), run as `dotnet stryker`
- run after `csharpier` action of `dotnet` pack (that one run first). It may already have made tool manifest.

### 1. Check
1. Look at both manifest paths in "Tool manifest" (top of `dotnet` pack's setup.md): `<repo root>/.config/dotnet-tools.json` and `<repo root>/dotnet-tools.json`.
2. If any manifest list `dotnet-stryker` under `tools`:
   - Record `status: already-present`, with manifest path and version.
   - Change nothing in manifest, go to step 4.
3. SDK check from "Running `dotnet`" (top of `dotnet` pack's setup.md) fails:
   - Record `status: skipped`.
   - Report "Stryker skipped: " and the check's reason (Docker isn't running, or SDK not found).
   - Go to step 4.

### 2. Install (from `<repo root>`)
1. Resolve `<manifest>` as "Tool manifest" in `dotnet` pack's setup.md says. It creates `.config/dotnet-tools.json` only when neither manifest exists.
2. Run `dotnet tool install dotnet-stryker --tool-manifest <manifest>`. This install latest stable version and pin it in manifest.
3. If install fail (offline, feed error, ...):
   - Record `status: skipped`.
   - Report error, leave manifest as is.
   - Go to step 4.
4. Run `dotnet tool list` to confirm, take `dotnet-stryker` version from its output. Don't use `dotnet stryker --version`: in Stryker that flag set report version and start mutation run.
5. Record `status: added`.

### 3. Don't
- Don't run `dotnet stryker`. This action only install tool. Mutation runs happen when tests change, scoped to changed lines.
- Don't add `stryker-config.json`. User or agent add one later if test project need it.

### 4. StrykerOutput in `.gitignore`
Stryker write reports to `StrykerOutput/` in folder it run from. Keep them out of git.

**Stryker present** (`status` is `added` or `already-present`):
- If `<repo root>/.gitignore` already ignore `StrykerOutput/` outside managed block, leave it alone.
- Else append this block at end of `<repo root>/.gitignore` (make file if not exist), or replace block if already there:
  ```
  # onboarding:stryker:start
  # Stryker.NET mutation reports
  StrykerOutput/
  # onboarding:stryker:end
  ```

**Stryker not present** (`status: skipped` or `declined`): remove block if there.

In every case, change nothing outside block.

### 5. Record
```json
{ "status": "added", "manifest": ".config/dotnet-tools.json", "version": "<version>", "gitignore_block": true }
```

### Re-run
1. Run step 1 again.
2. Found: report "ok" with pinned version. Don't upgrade.
3. Missing:
   - Last status `added` or `already-present`: removed by hand. Report it and ask if put it back (core Step 3b). **Put back:** run step 2. **Leave it out:** record `status: declined`.
   - Last status `declined`: don't install, don't ask. Report "declined earlier".
   - Last status `skipped`: run step 2 without asking.
4. Then run step 4 again, so `.gitignore` block is in place, or removed when Stryker was declined.

## test_output_ignores
- mode: silent. Never ask user anything about this action.
- scope: project
- depend on this run's answers to `snapshot_tests` and `coverage_report`

Test runs leave files that must stay out of git. Keep them in one managed block.

### 1. Build the lines
Always:
```
# Test results and coverage
TestResults/
```
`coverage_report = yes` add:
```
# ReportGenerator output
coverage-report/
```
`snapshot_tests = yes` add:
```
# Verify: received snapshots are never committed
*.received.*
*.received/
```

### 2. Write `.gitignore`
- Leave out any line `<repo root>/.gitignore` already has outside managed block.
- Append this block at end of `<repo root>/.gitignore` (make file if not exist), or replace it if already there:
  ```
  # onboarding:test-output:start
  <lines from step 1>
  # onboarding:test-output:end
  ```
- No lines left: remove block if there.

### 3. Write `.gitattributes` (only when `snapshot_tests = yes`)
Verify's snapshots must keep LF and UTF-8 on every machine. Append, or replace, this block at end of `<repo root>/.gitattributes` (make file if not exist):
```
# onboarding:verify:start
*.verified.txt text eol=lf working-tree-encoding=UTF-8
*.verified.xml text eol=lf working-tree-encoding=UTF-8
*.verified.json text eol=lf working-tree-encoding=UTF-8
*.verified.bin binary
# onboarding:verify:end
```
With `snapshot_tests = no`, remove block if there.
In every case, change nothing outside blocks.

### 4. Record
```json
{ "status": "added", "gitignore_lines": ["TestResults/", "coverage-report/", "*.received.*", "*.received/"], "gitattributes_block": true }
```

### Re-run
Run steps 1 to 4 again with current answers. Block that went missing get written again without asking.

## doctor
Not an action: Step 3b skip it. Health checks core run on every re-run (core `SKILL.md`, Step 2c). They change no tracked file and fix nothing (restoring tools and building only fill caches and `bin/`/`obj/`). Report each row as `ok`, `warn` or `fail`, with fix for ones not `ok`.

| Check | How | Not ok when |
|---|---|---|
| Stryker tool present | tool manifest has `dotnet-stryker` where `stryker` action recorded `added` or `already-present` | it is gone (warn; action re-add it this run) |
