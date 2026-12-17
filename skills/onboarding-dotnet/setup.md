# .NET setup actions

Core run these in project scope only (Step 3b in core `SKILL.md`).
- `<repo root>`: nearest folder upward that hold `.git`, or current folder if none.
- **Search** below = search under `<repo root>`, skip `bin/`, `obj/`, `node_modules/` and `.git/`.

### Running `dotnet`
Every `dotnet ...` command in this file, and in setup files of packs that build on this one (`dotnet-tests`, `dotnet-efcore`, ...), runs the way `common`'s `tool_runtime` answer says. **`<dotnet>`** below means that command. CI workflow files this file writes are not affected: they run on CI runners, not on user's machine.

**`tool_runtime = native`:** `<dotnet>` is plain `dotnet` on host.

**`tool_runtime = docker`:** `<dotnet>` runs in .NET SDK container, never on host. Host SDK, installed or not, doesn't matter: don't check it, don't use it, don't install one. Missing host SDK is expected, not an error.
1. **Image tag.** `global.json` at `<repo root>` pins `sdk.version`? Tag is that version (`mcr.microsoft.com/dotnet/sdk:10.0.100`). No `global.json`: `<major>.0` of highest `TargetFramework` in project files (`net10.0` gives `10.0`). No project files: current LTS, `10.0`.
2. **Dev compose file.** Look at `<repo root>` for `compose.dev.yaml`, `compose.dev.yml`, `docker-compose.dev.yml`, `docker-compose.override.yml`, `compose.yaml` or `docker-compose.yml`, in that order. One has a service whose image is `mcr.microsoft.com/dotnet/sdk:*`? Use it: `<dotnet>` = `docker compose -f <file> run --rm <service> dotnet`. Its tag differs from step 1? Say so in report; don't change file.
3. **No such service:** `<dotnet>` = `docker run --rm -v "<repo root>://src" -w //src -v onboarding-nuget://root/.nuget/packages -v onboarding-dotnet-tools://root/.dotnet/toolResolverCache mcr.microsoft.com/dotnet/sdk:<tag> dotnet`.
   - Both named volumes are needed. Each `docker run --rm` is a fresh container: without `onboarding-dotnet-tools`, a local tool installed in one run fails in the next with "Run dotnet tool restore". Still get that message (new machine, volume removed)? Run `<dotnet> tool restore` once, then retry.
   - Double slash (`//src`, `//root`) is on purpose: Git Bash on Windows rewrites `/src` into `C:/Program Files/Git/src`, and Docker accepts `//src` from every shell.
   - Linux host: add `--user "$(id -u):$(id -g)" -e HOME=/tmp` and mount both volumes under `//tmp` instead of `//root`, so files container writes in repo stay user's.
   - Paths in tool output start with `/src/`: that is `<repo root>`.
   - In report, say SDK image is not in a dev compose file yet. `common`'s Docker rule has agent add it there when it next works on project.
4. **Check** (replaces every "`dotnet --version` fail" check below): `docker info` fails? Docker isn't running or not installed: record action `status: skipped`, report "Docker isn't running" (not "SDK not found"). Else run `<dotnet> --version`. Pull fails because tag doesn't exist (pinned SDK not published as image)? Try `<major>.<minor>` tag once and run `<dotnet> --version` again. SDK in it doesn't satisfy `global.json`'s `rollForward`? `dotnet` itself fails, so this check catches it. Still fails: record `status: skipped`, report pinned version and error. Never change `global.json` to make it pass.
5. Resolve `<dotnet>` once per run, before first action that needs it. Reuse it everywhere. Version numbers this file reads from `dotnet --version` come from `<dotnet> --version`.
6. Docker commands need user's OK unless `common`'s `docker_permission` answer is `allow`. Then run them with no ask.

### Tool manifest
Every action here that installs a local tool (`csharpier`, `slopwatch`, and `stryker` in `dotnet-tests` pack) uses one manifest, **`<manifest>`**. Resolve it once per run, before first install:
1. `<repo root>/.config/dotnet-tools.json` exists: `<manifest>` is that file. `dotnet` itself reads it first.
2. Else `<repo root>/dotnet-tools.json` exists: `<manifest>` is that file. Don't move it.
3. Neither exists: create it in `.config/` with `<dotnet> new tool-manifest -o .config`. SDK 10 and later create it at `<repo root>` when `-o` is left out, so always pass it. `<manifest>` is `.config/dotnet-tools.json`.
4. Both exist: use `.config/` one (step 1). In report, say root `dotnet-tools.json` is a second manifest and tools in it still work, but new tools go to `.config/`. Don't merge or delete it.
- Install with `<dotnet> tool install <package> --tool-manifest <manifest>` (path relative to `<repo root>`), never without `--tool-manifest`.
- Only these two paths count. Manifest deeper in repo (in a project folder) belongs to that folder: leave it alone.
- Record `<manifest>` path as `manifest` in action's state.

## editorconfig
- mode: ask. Offer only when no `.editorconfig` exist.
- scope: project
- template: `assets/editorconfig` in this pack. Named without dot so agent and git no treat it as this repo's own config.

### 1. Check
1. Look for `.editorconfig`:
   - in `<repo root>`, and search below it
   - in every parent folder above `<repo root>`, stop at file that has `root = true`
2. One found anywhere:
   - Record `status: already-present` with its path.
   - Report "ok: .editorconfig at <path>", change nothing.
   - Stop this action.

### 2. Suggest
Ask user (with question tool if agent has one):
"No .editorconfig found. Add the standard .NET one at the repo root? It sets formatting, naming and analyzer severities (Roslynator)."
- Choices: **Add it** (default) / **Show it first** / **Skip**
- **Show it first:** print file, then ask again with Add it / Skip.

### 3. Apply
- **Add it:** copy `assets/editorconfig` to `<repo root>/.editorconfig` byte for byte. Record `status: added`.
- **Skip:** change nothing. Record `status: declined`.

### Re-run
1. Run step 1 again.
2. Still missing: ask again as in step 2, declined or removed. Say last status ("you skipped this last time", or "it was removed since the last run").
3. Never update existing `.editorconfig`, even when pack's template changed. Say template differ from file only if file is one this action added. Ignore `# onboarding:*` managed blocks when compare, since other actions add those.

## gitattributes
- mode: ask. Offer only when no `.gitattributes` exist at `<repo root>`.
- scope: project
- template: `assets/gitattributes` in this pack (LF everywhere, CRLF for `.cmd` and `.bat`). Match `end_of_line = lf` in `.editorconfig` template.

### 1. Check
1. If `<repo root>/.gitattributes` exist and has any line outside `# onboarding:*` managed blocks (other actions add those, like `test_output_ignores`):
   - Record `status: already-present`.
   - Report "ok", change nothing.
   - Stop this action.
2. If `<repo root>` has no `.git` folder:
   - Record `status: skipped`.
   - Report "not a git repo".
   - Stop this action.

### 2. Suggest
Ask user (with question tool if agent has one):
"No .gitattributes found. Add one that keeps line endings LF in git and on disk (CRLF only for .cmd/.bat)?"
- Choices: **Add it** (default) / **Show it first** / **Skip**
- **Show it first:** print file, then ask again with Add it / Skip.

### 3. Apply
- **Add it:**
  1. Copy `assets/gitattributes` to `<repo root>/.gitattributes`. If file exist with only managed blocks, put template's lines above them and keep blocks.
  2. Record `status: added`.
  3. No run `git add --renormalize .`: it can touch every file in repo. In report, say old files keep current line endings until user run it:
     ```
     git add --renormalize .
     ```
- **Skip:** change nothing. Record `status: declined`.

### Re-run
1. Run step 1 again.
2. Still missing: ask again as in step 2, say last status ("you skipped this last time", or "it was removed since the last run").
3. Never update existing `.gitattributes`.

## global_json
- mode: ask. Ask only when no `global.json`, or when it lack test runner setting that is safe to add.
- scope: project

### 1. Check
1. SDK check from "Running `dotnet`" (top of this file) fails: record `status: skipped`, report its error (and pinned version, if any), go to step 5.
2. Find test projects: every `*.csproj` that ref `TUnit`, `xunit.v3*`, `xunit`, `NUnit`, `MSTest*` or `Microsoft.NET.Test.Sdk`, or set `<IsTestProject>true</IsTestProject>`.
3. Decide `runner_ok`: may `"test": { "runner": "Microsoft.Testing.Platform" }` be set? It switch every test project to Microsoft.Testing.Platform, and VSTest-only project stop running.
   - Selected SDK (`<dotnet> --version`) older than 10: `runner_ok = no`. Setting need .NET 10 SDK.
   - No test projects yet: `runner_ok = yes`. New test projects run on Microsoft.Testing.Platform (TUnit need it; `dotnet-tests` pack set up xUnit v3 and NUnit for it too).
   - Every test project ref `TUnit`, ref `xunit.v3.mtp-v1`/`xunit.v3.mtp-v2`, or set `UseMicrosoftTestingPlatformRunner`, `EnableMSTestRunner` or `EnableNUnitRunner` to `true`: `runner_ok = yes`.
   - Else `runner_ok = no`. List projects still on VSTest.

### 2. No `global.json` at `<repo root>`
Ask user (with question tool if agent has one):
"No global.json. Pin the .NET SDK so every machine and CI use the same one?" Add when `runner_ok = yes`: "It also sets the test runner to Microsoft.Testing.Platform, which TUnit needs and xUnit v3 and NUnit can use."
- Choices: **Add it** (default) / **Show it first** / **Skip**
- **Show it first:** print file, then ask again with Add it / Skip.
- **Add it:** write `<repo root>/global.json`:
  ```json
  {
    "sdk": {
      "version": "<output of <dotnet> --version>",
      "rollForward": "latestFeature"
    },
    "test": {
      "runner": "Microsoft.Testing.Platform"
    }
  }
  ```
  - Leave out `test` part when `runner_ok = no`.
  - SDK version has `-` (preview)? Ask first if pin preview SDK; if yes, add `"allowPrerelease": true`.
  - Record `status: added`.
- **Skip:** record `status: declined`.

### 3. `global.json` exists
- Never change `sdk` or any other existing key.
- Already has `test.runner`: record `status: already-present`, `test_runner: already-present`.
- No `test.runner` and `runner_ok = yes`: ask "global.json doesn't set the test runner. Add `"test": { "runner": "Microsoft.Testing.Platform" }`? TUnit needs it on the .NET 10 SDK, and xUnit v3 and NUnit can use it." Choices: **Add it** (default) / **Skip**. Add it: insert only `test` key, keep file's formatting. Record `test_runner: added` or `declined`.
- No `test.runner` and `runner_ok = no`: change nothing. Record `test_runner: left-vstest`, name VSTest projects in report.
- Record `status: already-present`.

### 4. Don't
- No install SDK. Pinned one missing on host with `tool_runtime = native`? Report it and download page. With `tool_runtime = docker`, host SDK is never needed: only a missing image matters (see "Running `dotnet`").
- No bump `sdk.version` in existing file.

### 5. Record
```json
{ "status": "added", "sdk_version": "<version>", "test_runner": "added" }
```
- `status` is `added`, `already-present`, `declined` or `skipped`.
- `test_runner` is `added`, `already-present`, `declined`, `left-vstest` or `not-applicable`.

### Re-run
1. Run step 1 again.
2. `global.json` gone after it was `added`: report it removed, then ask as in step 2. Declined last time: ask again and say so.
3. `global.json` here: run step 3 again. Test runner that was `left-vstest` get offered again once `runner_ok = yes`.

## cpm
- mode: ask. Ask only when projects set package versions themselves and nothing turn on Central Package Management.
- scope: project
- run before `roslynator`, so `roslynator` write its block into new `Directory.Packages.props`.

Central Package Management (CPM) keep every package version in one `Directory.Packages.props`; project files list packages with no versions.

### 1. Check
1. Any `Directory.Packages.props` set `<ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>`: record `status: already-present`, go to step 6.
2. Any project use `packages.config`: record `status: not-applicable`, report "CPM needs PackageReference; migrate packages.config first", go to step 6.
3. No `*.csproj` yet: go to step 3 with "no projects" question.
4. SDK check from "Running `dotnet`" fails: record `status: skipped`, go to step 6.

### 2. Audit (read only)
In every `*.csproj`, and every `.props`/`.targets` file they import, collect each `PackageReference` with version (attribute or child element). Note:
- same package at different versions (**conflicts**); mark major-version gap as high risk;
- versions that use MSBuild property (`Version="$(SerilogVersion)"`) and where property is defined;
- refs with `Condition`, and any existing `VersionOverride`.
Skip `onboarding:roslynator` blocks; that action handle them.

### 3. Suggest
Ask user (with question tool if agent has one):
- **Projects exist:** "Package versions are set in each project (<n> packages in <m> projects, <k> with different versions). Move to Central Package Management: one `Directory.Packages.props` at the repo root holds every version? It changes every project file that references a package."
- **No projects yet:** "Turn on Central Package Management now, so new projects keep package versions in one `Directory.Packages.props`?"
- Choices: **Convert** (default) / **Show the plan first** / **Skip**
- **Show the plan first:** list file to create, every package with version it get, each conflict with proposed version (highest one in use), and every file that change. Then ask again with Convert / Skip.
- **Conflicts:** before convert, ask once per high-risk conflict: "<package> is on <a> in <projects> and <b> in <projects>. Align on <b> (major upgrade), or keep <a> in those projects with `VersionOverride`?" Minor and patch conflicts take highest version, no ask; list them in report.
- **Skip:** record `status: declined`, go to step 6.

### 4. Apply
No projects yet? Skip baseline and validation, and write file below with only `PropertyGroup`.
1. **Baseline:** keep copy of every file this step will change. Run `dotnet restore` and `dotnet build` from `<repo root>` (pass solution file if more than one). Build fail: change nothing, record `status: skipped` with "baseline build fails", go to step 6. Save `dotnet package list --include-transitive --format json` (`dotnet list package --include-transitive --format json` before .NET 10 SDK) to temp file outside repo.
2. Create `<repo root>/Directory.Packages.props`:
   ```xml
   <Project>
     <PropertyGroup>
       <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
     </PropertyGroup>
     <ItemGroup>
       <PackageVersion Include="<id>" Version="<version>" />
       <!-- one line per package, sorted by id -->
     </ItemGroup>
   </Project>
   ```
   - Version from property defined in `Directory.Build.props`: keep `Version="$(Prop)"`. One defined in `.csproj`: write literal value (project properties not visible there), and remove property if nothing else use it.
   - Conditional ref that need different version: conditional `PackageVersion`, or `VersionOverride` on that ref when user chose to keep old major.
3. In each project and imported file, remove only version (`Version` attribute or child element) from managed `PackageReference` items. Keep conditions, `PrivateAssets`, `IncludeAssets` and all other metadata, and file's whitespace.
4. Remove any `onboarding:roslynator` block from `Directory.Build.props` files. It is conditioned off under CPM, and `roslynator` action write it into `Directory.Packages.props` next.
5. **Validate:** `dotnet restore` and `dotnet build` again, then list packages as in step 1. Any resolved version that changed, other than conflicts aligned in step 3, go in report. Build fail: put every changed file back from copies, record `status: skipped` with error, and report it.
6. Record `status: added`.

### 5. Don't
- No upgrade any package past highest version already in use.
- No run `--outdated` scans or change NuGet sources.
- No commit. User review diff.

### 6. Record
```json
{ "status": "added", "file": "Directory.Packages.props", "packages": 23, "aligned": ["<id>: <old> -> <new>"], "overrides": ["<project>: <id>"] }
```
- `status` is `added`, `already-present`, `declined`, `not-applicable` or `skipped`.

### Re-run
1. Run step 1 again.
2. CPM still on: report "ok". List any `PackageReference` that has version again (restore fail with it under CPM), fix it by move version into `Directory.Packages.props`. No ask.
3. CPM gone after it was `added`, or `declined` last time: ask again as in step 3, say last result.

## roslynator
- mode: silent. Never ask user anything about this action, except core's re-run question when user removed it by hand.
- scope: project
- packages: every Roslynator package that is dev-only analyzer or code fix:

| Package | What it adds |
|---|---|
| `Roslynator.Analyzers` | main C# analyzers |
| `Roslynator.Formatting.Analyzers` | formatting analyzers |
| `Roslynator.CodeAnalysis.Analyzers` | analyzers for code that use Roslyn API. Stay silent in other projects. |
| `Roslynator.CodeFixes` | code fixes for editors without the Roslynator extension (VS Code with C# Dev Kit) |

Left out on purpose, since these not global dev deps:
- client libraries (`Roslynator.Core`, `Roslynator.Workspaces.Core`, `Roslynator.CSharp`, `Roslynator.CSharp.Workspaces`). They are compile-time Roslyn libraries.
- `Roslynator.Testing.*`: test frameworks for people who write analyzers.
- `roslynator` CLI: dotnet tool, not package ref.

### 1. Get versions
- Find files of step 2 first. Package already referenced in them (in any place step 5 list) keep that version, highest one if many. No fetch it. Never upgrade or downgrade version user pinned.
- On re-run, package recorded in `packages` keep its recorded version. No fetch it.
- Each other package: fetch `https://api.nuget.org/v3-flatcontainer/<package id in lowercase>/index.json`.
- Take last entry in `versions` with no `-`. That is latest stable version.
- Fetch fail: leave that package out, say so in report.
- Every fetch fail: record `status: skipped`, report "Roslynator skipped: could not reach NuGet", stop this action.

### 2. Find files
Search for all these:
- every `Directory.Packages.props` (DPP)
- every `Directory.Build.props` (DBP)
- every `*.csproj`

### 3. Pick the target files
**For each `.csproj`,** walk up from its folder to `<repo root>`:
1. DPP found on way: nearest one is its target.
2. None: nearest DBP is its target.
3. Neither: target is `<repo root>/Directory.Build.props`, which get created.

**No `.csproj` files yet** (onboarding before project exist)? Pick one target:
1. shallowest DPP
2. none: shallowest DBP
3. neither: `<repo root>/Directory.Build.props`, created

**Trim list.** Drop target if it import parent file of same name that is also target. Imports show as `GetPathOfFileAbove('Directory.Build.props'` or `GetPathOfFileAbove('Directory.Packages.props'`. Parent already cover it.

New `Directory.Build.props` start as:
```xml
<Project>
</Project>
```

### 4. Write each target
In each target file, insert or replace managed block as last child of `<Project>`. One line per package found in step 1, in table order.

**DPP target** (Central Package Management):
```xml
  <!-- onboarding:roslynator:start -->
  <ItemGroup>
    <GlobalPackageReference Include="Roslynator.Analyzers" Version="{{version}}" />
    <!-- ...one line per package -->
  </ItemGroup>
  <!-- onboarding:roslynator:end -->
```
- `GlobalPackageReference` make each package dev-only analyzer in every project (`PrivateAssets="All"`), so leave out asset attributes.
- DPP no set `<ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>`? Write block anyway, warn in report that Central Package Management look off.

**DBP target:**
```xml
  <!-- onboarding:roslynator:start -->
  <ItemGroup Condition="'$(ManagePackageVersionsCentrally)' != 'true'">
    <PackageReference Include="Roslynator.Analyzers" Version="{{version}}" PrivateAssets="all" IncludeAssets="runtime; build; native; contentfiles; analyzers; buildtransitive" />
    <!-- ...one line per package -->
  </ItemGroup>
  <!-- onboarding:roslynator:end -->
```
- `Condition` stop errors in projects that use Central Package Management. Those projects get packages from their DPP instead.

**Edit rules:**
- Change nothing outside managed block.
- Keep file's existing indentation and line endings.

### 5. Clean up existing references
Roslynator may already be referenced outside managed blocks. Each case: remove old ref. Managed block now cover it, and duplicate break build or cause duplicate warning. Then report file and line removed.

- **`.csproj`:** remove any `<PackageReference Include="Roslynator.*" ... />` for one of four packages, also multi-line element with child `<PrivateAssets>` / `<IncludeAssets>`.
  - `<ItemGroup>` left empty? Remove it too.
- **DPP outside the block:**
  - remove any `<PackageVersion>` for one of four packages
  - remove any `<GlobalPackageReference>` for one of four packages
- **DBP outside the block:** remove any `<PackageReference>` for one of four packages.

Managed block already use existing version (step 1), so removing these change no version.

### 6. Record
- `status`: `added` (block written or changed), `already-present` (every target already had block with every package), or `skipped` (NuGet unreachable).
```json
{
  "status": "added",
  "targets": ["<file>", "..."],
  "packages": { "<package id>": "<version>" },
  "removed": ["<file>: <package id>", "..."]
}
```

### Re-run
1. Last status `declined`: write nothing, no ask. Report "declined earlier", stop this action.
2. Run step 2 and step 3 again. New projects or props files may have shown up since last run.
3. Each target that already has managed block with every package: report "ok". Newer stable version exist? Say so, but no upgrade.
4. Target in recorded `targets` whose block gone: removed by hand. Report it, ask whether to put it back (core Step 3b). **Put back:** write it as in step 4. **Leave it out:** record `status: declined`, keep other blocks as they are, stop this action.
5. New target, or block missing package: report it, then write it as in step 4, with versions from step 1 (recorded ones first). No ask.
6. Run step 5 again, then step 6.

## csharpier
- mode: silent. Never ask user anything about this action, except core's re-run question when user removed it by hand.
- scope: project
- tool: `csharpier` (dotnet tool package id), run as `dotnet csharpier`
- run after `editorconfig` action, since step 5 edit `.editorconfig`

### 1. Check
1. Look at both manifest paths in "Tool manifest" (top of this file): `<repo root>/.config/dotnet-tools.json` and `<repo root>/dotnet-tools.json`.
2. Any manifest list `csharpier` under `tools`:
   - Record `status: already-present`, with manifest path and version.
   - Change nothing in manifest, go to step 5.
3. SDK check from "Running `dotnet`" (top of this file) fails:
   - Record `status: skipped`.
   - Report "CSharpier skipped: " and the check's reason (Docker isn't running, or SDK not found).
   - Go to step 5.

### 2. Install (from `<repo root>`)
1. Resolve `<manifest>` as "Tool manifest" says. It creates `.config/dotnet-tools.json` only when neither manifest exists.
2. Run `dotnet tool install csharpier --tool-manifest <manifest>`. It install latest stable version and pin it in manifest.
3. Install fail (offline, feed error, ...):
   - Record `status: skipped`.
   - Report error, leave manifest as is.
   - Go to step 5.
4. Run `dotnet csharpier --version` to confirm, take version from its output.
5. Record `status: added`.

### 3. Don't
- No run `dotnet csharpier format`. This action only install tool; reformat old code is user's call.
- No add `CSharpier.MsBuild` or `.csharpierrc`. CSharpier read `.editorconfig` (`max_line_length`, `indent_size`, `indent_style`, `end_of_line`).

### 4. Why step 5 exists
CSharpier format code its own way. IDE's formatting rule (IDE0055) would then flag that code, so turn IDE0055 off, but only while CSharpier in project.

### 5. IDE0055 in `.editorconfig`
Use `.editorconfig` at `<repo root>`.

**No `.editorconfig` there** (user skipped it): change nothing, note it in report. Stop.

**CSharpier present** (`status` is `added` or `already-present`):
- File already set `dotnet_diagnostic.IDE0055.severity` outside managed block? Leave it alone.
- Else append this block at end of file, or replace block if already there:
  ```
  # onboarding:csharpier:start
  [*.cs]
  # CSharpier formats the code, so turn off the IDE's formatting rule
  dotnet_diagnostic.IDE0055.severity = none
  # onboarding:csharpier:end
  ```

**CSharpier not present** (`status: skipped` or `declined`): remove block if there.

Every case: change nothing outside block.

### 6. Record
```json
{ "status": "added", "manifest": ".config/dotnet-tools.json", "version": "<version>", "ide0055_block": true }
```

### Re-run
1. Run step 1 again.
2. Found: report "ok" with pinned version. No upgrade.
3. Missing:
   - Last status `added` or `already-present`: removed by hand. Report it, ask whether to put it back (core Step 3b). **Put back:** run step 2. **Leave it out:** record `status: declined`.
   - Last status `declined`: no install, no ask. Report "declined earlier".
   - Last status `skipped`: run step 2, no ask.
4. Then run step 5 again, so `.editorconfig` added or changed since last run get block, or lose it when CSharpier was declined.

## slopwatch
- mode: ask. Install and agent hooks are silent. Only step 5 (baseline) and step 6 (CI) ask, and only when they may change something.
- scope: project
- tool: `Slopwatch.Cmd` (dotnet tool package id; manifest list it in lowercase, `slopwatch.cmd`), run as `dotnet slopwatch`
- run after `csharpier` action, which may already have made tool manifest (as may `stryker` from `dotnet-tests` pack)
- Slopwatch catch shortcuts agent take to make build or test pass: skipped tests, hushed warnings, empty `catch` blocks, delays in tests, `NoWarn` in project files, Central Package Management bypass, and `dynamic`. Template tell agents to run it when they review PR. For Claude Code, hook also run it after every edit (step 4).

### 1. Check
1. Look at both manifest paths in "Tool manifest" (top of this file): `<repo root>/.config/dotnet-tools.json` and `<repo root>/dotnet-tools.json`.
2. Any manifest list `slopwatch.cmd` under `tools`:
   - Record `status: already-present`, with manifest path and version.
   - Change nothing in manifest, go to step 4.
3. SDK check from "Running `dotnet`" (top of this file) fails:
   - Record `status: skipped`.
   - Report "Slopwatch skipped: " and the check's reason (Docker isn't running, or SDK not found).
   - Go to step 4.

### 2. Install (from `<repo root>`)
1. Resolve `<manifest>` as "Tool manifest" says. It creates `.config/dotnet-tools.json` only when neither manifest exists.
2. Run `dotnet tool install Slopwatch.Cmd --tool-manifest <manifest>`. It install latest stable version and pin it in manifest.
3. Install fail (offline, feed error, ...):
   - Record `status: skipped`.
   - Report error, leave manifest as is.
   - Go to step 4.
4. Run `dotnet tool list` to confirm, take `slopwatch.cmd` version from its output.
5. Record `status: added`.

### 3. Don't
- No run `dotnet slopwatch init` outside step 5, and never with `--force`. It write `.slopwatch/baseline.json`, file meant to be committed, and it accept every issue already in code.
- No add `.slopwatch/config.json`. Suppressions are rare, need reason each, and belong to person who add them. Template tell agents how to write one.
- No put hook in shared, committed settings file (`.claude/settings.json`, tracked `.codex/hooks.json` or `.cursor/hooks.json`). Hooks go only in personal files of step 4.

### 4. Agent hooks
Hook run Slopwatch after each file write or edit, so agent see findings and fix them right away. Edit already happened; hook can't undo it. `--hook` read no input, check only git-dirty files under `-d`, and on findings exit 2 with them on stderr. Each agent want findings back its own way, so each targeted agent get own hook below. Every hook go in personal file that is never committed.

Docs: Claude Code https://code.claude.com/docs/en/hooks, Codex https://learn.chatgpt.com/docs/hooks, Copilot https://docs.github.com/en/copilot/reference/hooks-reference, Cursor https://docs.grok.com/build/agents-window/hooks.

1. `status` is `skipped` (tool not installed): record `hook: skipped` for every agent, go to step 5. Hook without tool would fail on every edit.
2. `status` is `declined` (user removed Slopwatch and left it out): remove every Slopwatch hook entry from files below if there, record `hook: skipped` for every agent, go to step 5.
3. Go through targeted agents in table. Agent not in table: record `skipped` for it.
   - Last run recorded `declined` for it (user removed hook and left it out): keep that value, add nothing.
   - File tracked by git (`git ls-files --error-unmatch <file>` succeed): no edit committed file. Record `skipped`, say in report agent get no Slopwatch hook because `<file>` is committed.
   - Any entry for agent's event in that file has command that contain `slopwatch`: record `already-present`, change nothing.
   - Else add entry. Make file (and its folders) if missing, and objects and arrays on way. Keep every other key and every other hook as is. Keep JSON valid. Record `added`.

   | Agent | File | Where the entry goes | Findings reach the agent by |
   |---|---|---|---|
   | `claude-code` | `<repo root>/.claude/settings.local.json` | `hooks.PostToolUse` array | exit 2 + stderr (as is) |
   | `codex` | `<repo root>/.codex/hooks.json` | `hooks.PostToolUse` array | exit 2 + stderr (as is) |
   | `copilot` | `<repo root>/.github/copilot/settings.local.json` | `hooks.postToolUse` array | `additionalContext` on stdout (wrapper) |
   | `cursor` | `<repo root>/.cursor/hooks.json` | `hooks.postToolUse` array; set `"version": 1` at top if file is new | `additional_context` on stdout (wrapper) |

   Antigravity not in table. Its `PostToolUse` hook can only reach agent by replace whole tool result, and reported bug say it no fire on Windows. Record `skipped` for it.

   **Claude Code:**
   ```json
   { "matcher": "Write|Edit|MultiEdit", "hooks": [ { "type": "command", "command": "dotnet slopwatch analyze -d \"${CLAUDE_PROJECT_DIR}\" --hook", "timeout": 60 } ] }
   ```
   **Codex** (`apply_patch`, `Edit` and `Write` all name its file-edit tool; command work in bash and PowerShell):
   ```json
   { "matcher": "apply_patch|Edit|Write", "hooks": [ { "type": "command", "command": "dotnet slopwatch analyze -d \"$(git rev-parse --show-toplevel)\" --hook", "timeout": 60 } ] }
   ```
   **Copilot** (CLI and VS Code; `create` and `edit` are its file tools):
   ```json
   { "type": "command", "matcher": "create|edit", "bash": "sh \"<home>/.onboarding/slopwatch-hook.sh\" additionalContext", "powershell": "powershell -NoProfile -File \"<home>/.onboarding/slopwatch-hook.ps1\" additionalContext", "timeoutSec": 60 }
   ```
   **Cursor** (`Write` cover its file edits). Cursor run hooks through PowerShell on Windows, so write command for this machine's OS:
   ```json
   { "matcher": "Write", "command": "powershell -NoProfile -File \"<home>/.onboarding/slopwatch-hook.ps1\" additional_context" }
   ```
   On macOS and Linux command is `sh "<home>/.onboarding/slopwatch-hook.sh" additional_context`.

   `<home>` is user's home folder, written out full with forward slashes. `timeout` and `timeoutSec` are in seconds.

   **`tool_runtime = docker`:** host has no SDK, so hook must run Slopwatch in container. In every hook command above and in both wrapper scripts below, replace `dotnet slopwatch analyze -d <root> --hook` with:
   ```
   docker run --rm -i -v "<root>://src" -w //src -v onboarding-nuget://root/.nuget/packages -v onboarding-dotnet-tools://root/.dotnet/toolResolverCache mcr.microsoft.com/dotnet/sdk:<tag> sh -c "dotnet tool restore >/dev/null && dotnet slopwatch analyze -d //src --hook"
   ```
   - `<root>` is what that command passed to `-d` before. Keep the double slashes: Claude Code runs hooks through Git Bash on Windows, which rewrites `/src`. `-i` passes hook's stdin to Slopwatch. `<tag>` and Linux `--user` flags as in "Running `dotnet`".
   - Dev compose file has SDK service? Use `docker compose -f <file> run --rm -T <service> sh -c "..."` instead.
   - `docker run` passes Slopwatch's exit code and stderr through, so exit 2 still reaches agent. Findings name files as `/src/...`.
   - Container start adds a second or two per edit; raise `timeout`/`timeoutSec` to 120.
4. **Wrapper scripts** (when `copilot` or `cursor` hook is `added` or `already-present`): Copilot and Cursor show hook's exit 2 to user, not to model. Only JSON field on stdout reach model, so these hooks run wrapper. Write both files in `<home>/.onboarding/`, outside every repo; replace them if text differ:

   `slopwatch-hook.ps1`
   ```powershell
   param([string]$Key = 'additionalContext')
   $root = git rev-parse --show-toplevel
   if ($LASTEXITCODE -ne 0) { exit 0 }
   $out = dotnet slopwatch analyze -d $root --hook 2>&1 | ForEach-Object { "$_" } | Out-String
   if ($LASTEXITCODE -ne 2) { exit 0 }
   @{ $Key = $out } | ConvertTo-Json -Compress
   ```
   `slopwatch-hook.sh`
   ```sh
   #!/bin/sh
   key="${1:-additionalContext}"
   root=$(git rev-parse --show-toplevel) || exit 0
   out=$(dotnet slopwatch analyze -d "$root" --hook 2>&1 >/dev/null)
   [ $? -eq 2 ] || exit 0
   esc=$(printf '%s' "$out" | sed -e 's/\\/\\\\/g' -e 's/"/\\"/g' -e 's/\t/\\t/g' -e 's/\r//g' | awk 'NR>1{printf "\\n"} {printf "%s",$0}')
   printf '{"%s":"%s"}\n' "$key" "$esc"
   ```
   Both print nothing and exit 0 when Slopwatch find nothing, so agent go on as usual.
5. Keep every file this step wrote out of git: for each, run `git check-ignore -q <file>` from `<repo root>`. Not ignored: add file on own line to `<repo root>/.git/info/exclude`. No touch repo's `.gitignore`. Skip this when `<repo root>` has no `.git` folder.
6. Tell user what each agent need before its hook run:
   - Codex: new hooks must be trusted once in `/hooks`, and project hooks run only in trusted project.
   - Copilot in VS Code: hooks are preview feature behind `chat.useHooks` setting (on by default), and need trusted workspace.
   - Cursor: project hooks need trusted workspace.
   - Both `claude-code` and `cursor` targeted: Cursor also run Claude Code hook (its "Third-Party Imports" setting, on by default), so Slopwatch run twice per edit. Turn that setting off to stop it.
   - Both `claude-code` and `copilot` targeted: Copilot also read `.claude/settings.local.json`. Claude Code hook it run only show findings to user, so Copilot hook above still needed.
7. Go to step 5.

No baseline? Hook report every issue in file agent edit, old ones too. Say so in report when `baseline` end up anything but `present` or `created`.

### 5. Baseline
Baseline must come from default branch. Made on feature branch, it would accept that branch's slop, and later reviews miss it. Go through these checks in order. First one that match decide outcome.

1. `<repo root>/.slopwatch/baseline.json` exist: record `baseline: present`, change nothing, go to step 6.
2. `status` is `skipped` (tool not installed): record `baseline: not-offered`, go to step 6.
3. `<repo root>` has no `.git` folder: record `baseline: not-offered`, report "no Slopwatch baseline: not a git repo", go to step 6.
4. Current branch not default branch: record `baseline: not-offered`, go to "Not offered" below.
   - Current branch: `git branch --show-current`.
   - Default branch: `git symbolic-ref --short refs/remotes/origin/HEAD`, minus `origin/` prefix. That fail? Use `main` if it exist local, else `master`. Neither exist: treat check as failed.
5. Files Slopwatch read have uncommitted changes: record `baseline: not-offered`, go to "Not offered" below.
   - Run `git status --porcelain -- "*.cs" "*.csproj" "*.props" "*.targets"`.
   - Ignore files setup actions changed in this run (`roslynator` managed blocks). Any other line count.
6. Else ask user (with question tool if agent has one):
   "No Slopwatch baseline yet. Create one from the current code on `<default branch>`? Every issue already in the code becomes accepted, and PR reviews then report only new ones."
   - Choices: **Create it** (default) / **Skip**
   - **Create it:** run `dotnet slopwatch init` from `<repo root>`. Success: record `baseline: created`. In report, tell user to review `.slopwatch/baseline.json` and commit it alone, before any PR work. Fail: record `baseline: not-offered`, report error.
   - **Skip:** change nothing. Record `baseline: declined`, go to "Not offered" below.

**Not offered:** say in report PR reviews will run with no baseline (they keep only findings in files PR changed). Show command to run later, on default branch with no uncommitted changes:
```
dotnet slopwatch init
```

### 6. CI
CI job run Slopwatch on every push and PR, and fail build on new slop. Go through these checks in order. First one that match decide outcome.

1. `status` is `skipped`: record `ci: not-offered`, go to step 7.
2. `baseline` not `present` or `created`: record `ci: not-offered`, go to step 7. No baseline? Job would fail on every issue already in code. Say in report CI can be added on later run, once baseline committed.
3. Any file in `<repo root>/.github/workflows/` contain `slopwatch analyze`: record `ci: already-present`, change nothing, go to step 7.
4. `<repo root>/.github/workflows/` exist (repo use GitHub Actions): ask user (with question tool if agent has one):
   "Add a GitHub Actions workflow that runs Slopwatch on every push and PR? It fails the build on new slop."
   - Choices: **Add it** (default) / **Show it first** / **Skip**
   - **Show it first:** print file, then ask again with Add it / Skip.
   - **Add it:** write `<repo root>/.github/workflows/slopwatch.yml` as below. Record `ci: added`. In report, tell user to commit it after baseline.
   - **Skip:** change nothing. Record `ci: declined`.
   - Then go to step 7.
5. `<repo root>/azure-pipelines.yml` exist: no edit it. Show Azure snippet below in report, record `ci: snippet-shown`. Go to step 7.
6. Else: record `ci: not-offered`. No CI found.

GitHub Actions workflow (`<default branch>` from step 5):
```yaml
name: Slopwatch

on:
  push:
    branches: [<default branch>]
  pull_request:

jobs:
  slopwatch:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-dotnet@v6
        with:
          dotnet-version: '<major>.0.x'
      - run: dotnet tool restore
      - run: dotnet slopwatch analyze -d . --fail-on warning
```
- `global.json` at `<repo root>`? Drop `with:` block. `setup-dotnet` read `global.json` on its own.
- None: `<major>` is major version from `<dotnet> --version`.
- `--fail-on warning` fail on warnings as well as errors (strict mode).

Azure Pipelines snippet (for report only):
```yaml
- script: dotnet tool restore
  displayName: 'Restore .NET tools'

- script: dotnet slopwatch analyze -d . --fail-on warning
  displayName: 'Slopwatch'
```

### 7. Record
```json
{ "status": "added", "manifest": ".config/dotnet-tools.json", "version": "<version>", "hook": { "claude-code": "added", "codex": "added", "copilot": "added", "cursor": "added", "antigravity": "skipped" }, "wrappers": ["~/.onboarding/slopwatch-hook.ps1", "~/.onboarding/slopwatch-hook.sh"], "baseline": "created", "ci": "added" }
```
- `hook` hold one value per targeted agent: `added`, `already-present`, `skipped` or `declined` (removed by hand and left out; no add it again). `hook` that is single string come from older version: treat it as that value for `claude-code`.
- `wrappers` list wrapper scripts step 4 wrote, or is empty.
- `baseline` is `present`, `created`, `declined` or `not-offered`.
- `ci` is `added`, `already-present`, `declined`, `snippet-shown` or `not-offered`.

### Re-run
1. Run step 1 again.
2. Found: report "ok" with pinned version. No upgrade.
3. Missing:
   - Last status `added` or `already-present`: removed by hand. Report it, ask whether to put it back (core Step 3b). **Put back:** run step 2. **Leave it out:** record `status: declined`. Step 4 then remove hooks, and steps 5 and 6 get skipped.
   - Last status `declined`: no install, no ask. Report "declined earlier". Skip steps 5 and 6.
   - Last status `skipped`: run step 2, no ask.
4. Run step 4 again. Each agent whose hook was `added` last time and gone now: removed by hand. Report it, ask whether to put it back. **Leave it out:** record `declined` for that agent. Wrapper script gone while Copilot or Cursor hook still need it: write it again, no ask.
5. Then run step 5 again. Baseline still missing and step 5 reach question? Say last result ("you skipped this last time", or "it was removed since the last run").
6. Then run step 6 again. Step 6 reach question? Say last result same way.

## ci_quality_gate
- mode: ask. Ask only when repo has GitHub Actions and no workflow build and test code on pull requests.
- scope: project
- run after `global_json`, `csharpier` and `slopwatch`, and read their results

Quality gate run on every PR and block merge when restore (with NuGet audit), build, formatting or tests fail. It run same commands as rules in .NET instructions.

### 1. Check
Go through these in order. First one that match decide outcome.
1. No `<repo root>/.github/workflows/` and no `<repo root>/azure-pipelines.yml`: record `status: not-offered` (no CI found), go to step 5.
2. Workflow in `.github/workflows/` run on `pull_request` and has both `dotnet build` and `dotnet test`: record `status: already-present`. No edit it. Compare with workflow below, list in report what it lack (warnings as errors, formatting check, coverage). Go to step 5.
3. `.github/workflows/` exist: go to step 2.
4. Only `azure-pipelines.yml`: no edit it. Show steps of workflow below as Azure snippet in report, record `status: snippet-shown`, go to step 5.

### 2. Suggest
Ask user (with question tool if agent has one):
"No CI job builds and tests this repo on pull requests. Add a GitHub Actions quality gate? It restores with NuGet audit, builds with warnings as errors, checks formatting and runs the tests with coverage."
- Choices: **Add it** (default) / **Show it first** / **Skip**
- **Show it first:** print file, then ask again with Add it / Skip.
- **Add it:** write `<repo root>/.github/workflows/quality.yml` as in step 3. Record `status: added`.
- **Skip:** record `status: declined`.

### 3. Workflow
`<default branch>` found as in `slopwatch` action.
```yaml
name: Quality

on:
  push:
    branches: [<default branch>]
  pull_request:

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-dotnet@v6
        with:
          dotnet-version: '<major>.0.x'
      - run: dotnet tool restore
      - run: dotnet restore
      - run: dotnet build --no-restore -warnaserror
      - run: dotnet format --verify-no-changes --no-restore
      - run: dotnet test --no-build --coverage --coverage-output-format cobertura
```
Change before write:
- `global.json` at `<repo root>`? Drop `with:` block of `setup-dotnet`; it read `global.json`. None: `<major>` is major version from `<dotnet> --version`.
- No tool manifest (neither `.config/dotnet-tools.json` nor `dotnet-tools.json` at `<repo root>`): drop `dotnet tool restore`.
- CSharpier in tool manifest: replace `dotnet format` step with `dotnet format style --verify-no-changes --no-restore`, `dotnet format analyzers --verify-no-changes --no-restore` and `dotnet csharpier check .`.
- Tests on VSTest (no `test.runner` in `global.json`): replace test step with `dotnet test --no-build --collect:"XPlat Code Coverage"`.
- More than one solution at root: pass solution file to `restore`, `build`, `format` and `test`.
- No test projects yet: keep test step; it start work when first test project land.
- Slopwatch job stay in own workflow.
- Restore fail on high and critical vulnerable packages through `NU1903;NU1904` in `WarningsAsErrors` (see NuGet rules). `Directory.Build.props` no set it? Say so in report; no add it here.

### 4. Don't
- No edit existing workflow or pipeline.
- No add `continue-on-error`, path filters that skip code changes, or lower bar to make first run pass. Current code fail gate? Say so in report: first PR fix it.

### 5. Record
```json
{ "status": "added", "workflow": ".github/workflows/quality.yml" }
```
- `status` is `added`, `already-present`, `declined`, `snippet-shown` or `not-offered`.

### Re-run
1. Run step 1 again.
2. `added` last time and file gone: report it removed, then ask as in step 2.
3. `declined` last time: ask again, say so.
4. Present: report "ok". No update file, even if workflow above changed; say the difference.

## doctor
Not an action: Step 3b skip it. Health checks core run on every re-run (core `SKILL.md`, Step 2c). They change no tracked file and fix nothing (restore tools and build only fill caches and `bin/`/`obj/`). Report each row as `ok`, `warn` or `fail`, with fix for ones not `ok`.

| Check | How | Not ok when |
|---|---|---|
| .NET SDK | `<dotnet> --version` (see "Running `dotnet`"); native also `dotnet --list-sdks` | native: no SDK, or `global.json` pin SDK not installed (fail). Docker: Docker not running, or no image for pinned SDK (fail). Never report missing host SDK as fail in docker mode |
| SDK is current | selected SDK's major version | older than newest supported LTS (warn) |
| Local tools restore | `dotnet tool restore` | it fail: manifest name tool or version that can't be fetched (fail) |
| Pinned tools present | tool manifest has `csharpier`, `slopwatch.cmd` where those actions recorded `added` or `already-present` | one gone (warn; action re-add it this run) |
| Test runner matches | `global.json` `test.runner` vs. test projects (as in `global_json` step 1) | MTP runner set but project is VSTest-only, or TUnit used without MTP runner on SDK 10+ (fail) |
| CPM consistent | with CPM on, any `PackageReference` with a `Version` | found (fail; restore breaks) |
| Vulnerable packages | `dotnet package list --vulnerable --include-transitive` (`dotnet list package ...` before SDK 10) | high or critical (fail), low or moderate (warn) |
| Build | `dotnet build` from `<repo root>` | it fail (warn; say if it is this setup or the code) |
