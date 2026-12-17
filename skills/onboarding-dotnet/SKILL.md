---
name: onboarding-dotnet
description: ".NET base onboarding pack. Write user's personal .NET rules for SDK and repo (.slnx, NuGet packages, formatting, CI quality gate, Slopwatch) for every coding agent, and set up .NET tooling. Other onboarding-dotnet-* packs build on it. Need core `onboarding` skill; install it if missing. Also hold .NET 11 facts: runtime, library, SDK, ASP.NET, EF Core and compiler changes, each tagged .NET 10 or 11-only. Use when the user says onboard .NET, set up .NET, or re-run .NET onboarding, and when code targets net11.0, when upgrading from net10.0, or when the user asks what .NET 11 adds."
---

# Onboarding pack: .NET

Pack hold template (`template.md.tmpl`, `ondemand/`) and project setup actions (`setup.md`: offer `.editorconfig` and `.gitattributes` if missing, offer `global.json` and Central Package Management, add Roslynator analyzer packages, install CSharpier and Slopwatch as local tools, add Slopwatch hook for Claude Code, Codex, Copilot and Cursor, offer Slopwatch CI job and CI quality gate, and list .NET health checks for re-runs). It ask no questions. Core `onboarding` skill run the flow.

Other .NET rules live in own packs, each built on this one: `onboarding-dotnet-csharp`, `-extensions`, `-refit`, `-efcore`, `-messaging`, `-aspnetcore`, one endpoint pack (`-fastendpoints`, `-minimalapi` or `-controllers`), `-hosting`, `-docker` and `-tests`.

Write or upgrade .NET code (not onboarding)? Read "## .NET 11 facts" at end of this file. Skip Steps 1 and 2. Coding rules (C# style, records, patterns and so on) live in templates of packs above; onboarding write them into user's instructions.

## Step 1: Make sure the core is installed

Core is folder named `onboarding` that hold `SKILL.md`. Look for it in this order:
1. next to this pack: `../onboarding/SKILL.md`
2. project: `.agents/skills/onboarding/`, `.claude/skills/onboarding/`, `.cursor/skills/onboarding/`, `.github/skills/onboarding/`
3. global: `onboarding/` in `~/.agents/skills/`, `~/.claude/skills/`, `~/.copilot/skills/`, `~/.cursor/skills/`, `~/.gemini/config/skills/`, `~/.gemini/skills/`

Found: go to Step 2.

Missing: install it, same scope as this pack. Pack under home folder is global.
```
npx skills add dominik246/onboarding-skill --skill onboarding -a <your agent> -y
```
- Add `-g` if this pack is global.
- `<your agent>` is your own id in `skills` CLI: `claude-code`, `codex`, `github-copilot`, `cursor`, `antigravity` or `antigravity-cli`.
- No know that name, or command fail? Show command to user, ask them to run it, and stop.

After install, look again. Still missing? Stop and say so.

## Step 2: Hand over to the core

Read core's `SKILL.md` and follow it **for pack `dotnet` and every installed pack that requires it**, direct or through another (all `onboarding-dotnet-*` packs). Core add its built-in `common` pack. This pack's folder is pack folder core read (`pack.md`, `questions.md`, `template.md.tmpl`, `setup.md`, `moved.md`).

## .NET 11 facts

Facts with no choice in them: what .NET 11 and C# 15 change. Rules on how to write code live in pack templates.

**Tag on each point:**
- **[11]** = .NET 11 only.
- **[10]** = works on .NET 10 too.
- **[10 pkg]** = .NET 10 too, but only with the newer NuGet package.
- **[10 preview]** = .NET 10 had it as preview only.
- **[?]** = not checked against source. Verify first.

Check `TargetFramework` first. `net10.0` project? Use only [10] and [10 pkg] points.

### JSON + unions [11]

C# 15 union goes through System.Text.Json. No setup.

```csharp
public union Reading(int, string);

JsonSerializer.Serialize<Reading>(new("hello")); // "hello"
JsonSerializer.Serialize<Reading>(42);           // 42
JsonSerializer.Serialize(default(Reading));      // null
```

- Write: active case goes out raw. No wrapper. No `$type`.
- `default` union (no case) writes `null`.
- Read: picks case by JSON token kind. Number → `int`. String → `string`.
- **Trap:** two object cases (`union Pet(Dog, Cat)`) look same. Reader can't pick. Need classifier:

```csharp
[JsonUnion(TypeClassifier = typeof(JsonUnionTypeStructuralClassifier))]
public union Pet(Dog, Cat);
```

- Structural classifier looks at root property **names** and `required` props. Not values.
- Zero match or many match → `JsonException`.
- Structural classifier can't do: nested unions, polymorphic cases, `ReferenceHandler.Preserve`, two non-object cases of same token kind.
- Own logic? Derive `JsonTypeClassifierFactory`. Register on `JsonUnionAttribute.TypeClassifier` (one union), `JsonSerializerOptions.TypeClassifiers` (all), or `JsonSourceGenerationOptionsAttribute.TypeClassifiers` (source gen).
- Cases `T` and `T?` both? `null` picks `T?`. Non-null is ambiguous. Write classifier.
- `[JsonNumberHandling]` works on unions.
- Source gen no longer warns SYSLIB1227 on union with custom converter.

### JSON + closed hierarchy [11]

No more `[JsonDerivedType]` list for every subclass. Compiler knows the set.

```csharp
[JsonPolymorphic(InferClosedTypePolymorphism = true)]
public closed record Shape;
public record Circle(double Radius) : Shape;
public record Square(double Length) : Shape;
```

- Global switch: `JsonSerializerOptions.InferClosedTypePolymorphism = true`. Source gen: same name on `JsonSourceGenerationOptionsAttribute`.
- Per type `false` opts out of global `true`.
- Works through nested closed levels.
- **Trap:** add one `[JsonDerivedType]` → it **replaces** the inferred list. Not adds. Pick one way.
- Opt-in on non-closed type → `InvalidOperationException` (reflection) or source-gen error.
- Opt-in + explicit list → source-gen warning.
- Runtime switch only, source-gen metadata missing subtypes → fails fast.

Also new in JSON [11]:
- Open generic derived types: `[JsonDerivedType(typeof(Derived<>), "derived")]` on `Base<T>`. Bad map → SYSLIB1229.
- Open generic converter: `[JsonConverter(typeof(OptionConverter<>))]`. Arity must match.

### Union runtime types [11]

- `UnionAttribute` and `IUnion` ship in .NET 11 (`System.Runtime.CompilerServices`).
- Docs: "not directly user-facing yet". Compiler and source gen make them.
- So: prefer `union` keyword (C# pack template: "Unions and closed hierarchies"). Hand-write `[Union]` type only for real need (no boxing, interop).
- `net10.0` + unions → must define these types yourself. Unsupported setup. Move to `net11.0`.

### ASP.NET Core + unions [11]

ASP.NET Core 10 has none of this. All .NET 11 only.

- **[11]** Union works anywhere STJ runs: JSON body in/out, SignalR JSON protocol, Blazor JS interop, component state.
- **[11]** **Body only.** No route, query, header, form binding for unions.
- **[11]** OpenAPI: union → `anyOf` of case schemas. No `$type` discriminator.
- **[11]** Same-shape cases → add `[JsonUnion]` classifier (see "JSON + unions").
- **[11]** SignalR: JSON protocol only. MessagePack and Newtonsoft can't do unions.
- No closed-hierarchy notes in ASP.NET docs. Treat as normal STJ polymorphism.
- [?] One docs line calls unions "preview C# 14 feature" in SSE section. Stale. Ignore.

### EF Core

**Version lock.** EF Core 11 needs the .NET 11 SDK and runtime. No .NET 10, no .NET Framework. EF Core 10 targets `net10.0`. Bump EF with the TFM.

**Unions, `closed`, extension members: not in EF docs.** EF 10 and EF 11 pages (what's new + breaking changes) say nothing.
- Don't put union props on entities. No mapping exists.
- `closed` base class means nothing to EF. Map hierarchy as before (TPH/TPT/TPC). Exhaustive switch in C# still works on loaded entities.
- Extension members (indexers too) don't go in `IQueryable` lambdas. Expression trees can't hold them.

**LINQ:**

| Operator | Ver |
| --- | --- |
| `LeftJoin`, `RightJoin` → `LEFT/RIGHT JOIN` | [10] |
| `FullJoin` → `FULL JOIN` | **[11]** |
| `MaxByAsync`, `MinByAsync` | **[11]** |
| `EF.Functions.JsonPathExists` (SQL Server 2022+) | **[11]** |
| `EF.Functions.JsonContains` (experimental, EF9106) | **[11]** |

**Complex types / JSON columns:**
- [10] `ComplexProperty(x => x.Addr, c => c.ToJson())`. Collections inside OK. Structs OK, but no struct collections.
- [10] Optional complex type needs at least one required prop.
- [10] `ExecuteUpdateAsync` on JSON complex props. Not on owned entities.
- [10] SQL Server 2025 / compat 170: JSON column uses `json` type.
- **[11]** Complex types + JSON on TPT/TPC hierarchies. **Trap:** TPC query fails if JSON complex prop sits on abstract base.
- **[11]** Chain config: `.Property(e => e.Details.Description).HasMaxLength(500)`. Old way: `.ComplexProperty(...).Property(...)`.
- **[11]** Keys and indexes on complex scalars: `HasIndex(c => c.Address.PostalCode)`.
- **[11]** Index into JSON collections: `HasIndex("Items[].Sku")`. SQL Server makes `CREATE JSON INDEX`.
- **[11]** Cosmos: complex types as embedded JSON.
- **Prefer complex types over owned types.** EF 11 pushes this way (see breaks below).

**EF 11 breaks [11]:**
- Owned JSON collection with no key → obsolete (`OwnedEntityMappedToJsonCollectionWarning`). Use `ComplexCollection(b => b.Posts, b => b.ToJson())`.
- `Property(...)` no longer sets up primitive collections. Use `PrimitiveCollection(...)`.
- Same owned instance on two navigations → throws. Assign a copy to each, or map as complex type.
- Split query + concurrent change → `DbQueryConcurrencyException`. Was silent empty collections. Fix: retry, serializable/snapshot transaction, or `AsSingleQuery()`.
- No migrations found → `Migrate()` throws. Don't call it with no migrations, or `ConfigureWarnings(w => w.Ignore(RelationalEventId.MigrationsNotFound))`.
- New migration class names include the ID: `_20261118152232_AddBlog`. Old ones unchanged. Underscore trips CA1707. The `migrations_ca1707` setup action finds the migration folders and turns CA1707 off for them in `.editorconfig` `dotnet_diagnostic.CA1707.severity = none`.
- SQL Server compat level default 160 (was 150). SQL uses `LEAST`/`GREATEST`. SQL Server 2019 or older → `UseSqlServer(cs, o => o.UseCompatibilityLevel(150))`.
- Microsoft.Data.SqlClient 7.0. Entra ID auth (`ActiveDirectoryDefault`, `...Interactive`, `...ManagedIdentity`, `...ServicePrincipal`) needs package `Microsoft.Data.SqlClient.Extensions.Azure`. `ActiveDirectoryPassword` obsolete.
- `SqlVector` props not loaded by default (`null` on entities). Still usable in `Where` / `OrderBy`. Need it → project it, or `.Metadata.IsAutoLoaded = true`.
- `EFOptimizeContext` MSBuild prop gone. Use `EFScaffoldModelStage` and `EFPrecompileQueriesStage` (`build` or `publish`). `PublishAot=true` turns both on at publish.
- `Microsoft.EntityFrameworkCore.Tools` / `.Tasks` no longer pull `Microsoft.EntityFrameworkCore.Design`. Relied on it? Add `Design` yourself with `PrivateAssets="all"`.
- Cosmos (big one):
  - Unmapped JSON props dropped on read, lost on save. `__jObject` shadow prop gone. Map every prop, or use `CosmosClient` (`Database.GetCosmosClient()`) for those documents.
  - Sync I/O throws. No opt-in. Async only.
  - `undefined` projection throws. Use `EF.Functions.IsDefined` / `CoalesceUndefined`.
  - `id` chars (`/ \ ? #`) no longer escaped. Old escaped documents not found. Switch back: `AppContext.SetSwitch("Microsoft.EntityFrameworkCore.EscapeIllegalCosmosIdCharacters", true)` (keeps the old collision bug).
  - Discriminator named `Discriminator` in model (JSON still `$type`). `EF.Property<string>(e, "$type")` → `"Discriminator"`.
  - Float → int/decimal now truncates (0.75 → 0). Was rounding. Need rounding → `Math.Round` in the query.
  - Empty owned collection = empty, not null.
- Microsoft.Data.Sqlite 11: targets `net10.0` only. No .NET Framework (stay on 10.0.x there). No UWP, no classic Xamarin.
- SQLitePCLRaw 3.x: `bundle_e_sqlcipher`, `bundle_sqlite3`, `bundle_winsqlite3`, `bundle_green`, `bundle_e_sqlite3mc` unmaintained and don't work. Encryption → `SQLite3MC.PCLRaw.bundle`. System SQLite → `SQLitePCLRaw.provider.sqlite3` / `.winsqlite3` + `SQLitePCL.raw.SetProvider(...)`.

### Runtime async

`async` done by runtime, not compiler state machine.

```xml
<Features>runtime-async=on</Features>         <!-- turn on, net11.0 -->
<UseRuntimeAsync>false</UseRuntimeAsync>      <!-- turn off -->
```

- **[11]**: no `EnablePreviewFeatures` needed on `net11.0`. .NET runtime libs built with it on.
- **[10 preview]**: older target needed `EnablePreviewFeatures`. Docs imply this. Don't ship it on 10.
- Env vars `DOTNET_RuntimeAsync`, `UNSUPPORTED_RuntimeAsync` gone. Remove from scripts.
- Live stack trace: no state-machine frames. Shorter. Exception trace looks same.
- Debugger steps over `await`. Breakpoints bind in async methods.
- Covariant override: `Task<T>` override of `Task` base method now works.
- `AsyncLocal` and `ConfigureAwait`: no behavior change. Just less overhead.
- Works with NativeAOT and ReadyToRun.

### Behavior changes. Old code can break. [11]

- **Decimal rounding.** `double`/`float` ↔ `decimal` and `BigInteger` now round right. `(decimal)1.23` (from double) ≠ `1.23m` now. Use `m` literal. No compat switch.
- Decimal math functions: last digits can change. Stored compare may fail.
- `DeflateStream` / `GZipStream`: write header and footer even with zero bytes. Was empty before.
- ZIP read checks CRC32. Bad or cut archive → `InvalidDataException`.
- Zstandard types moved into `System.IO.Compression`.
- Minimal API endpoint filters run even when binding fails. Filter must handle bad args.
- `AnalysisLevel=latest` now = .NET 11 rules. SDK 10 wrongly used .NET 9 rules. New warnings show up.
- CA1515 / CA1034 false positives on extension members fixed. Remove old suppressions.
- STJ extension data: incoming value replaces same key. `[JsonIgnore(Condition = Always)]` at type level = error (SYSLIB1226).
- iOS / tvOS: `FileStream` no file locks by default. `FileShare` not enforced there.
- MemoryCache metric tag renamed: `dotnet.cache.request.result` (was `.type`).
- HttpClient: NTLM/Negotiate over HTTP/2 auto drops to HTTP/1.1.
- **CPU floor.** x64 needs x86-64-v2 (SSE4.2, POPCNT). .NET 10 was v1. Old CPU → "missing one or more of the baseline instruction sets". Check old build agents.

### SDK and file-based apps

| Thing | Ver |
| --- | --- |
| `dotnet run app.cs`, `#:package`, `#:sdk`, `#:property`, `#:project` | [10] |
| `#:include helpers.cs` | [10] from SDK **10.0.300**, and [11] |
| `#:include lib.dll` (compiled DLL) | **[11]** |
| `#:ref` | **[11]** |
| Quoted value: `#:property Company="Contoso Tools"` | **[11]** |
| Trailing metadata: `#:package Pkg@1.0 Aliases=X` (also `#:project`, `#:ref`) | **[11]** |
| `dotnet format app.cs` | **[11]** |
| `dotnet run -e KEY=VAL` | **[11]** |
| `dotnet test` on Microsoft.Testing.Platform (via `global.json`) | [10] |
| `dotnet new xunit --xunit-version v3` → MTP default (`--test-runner VSTest` to opt out) | **[11]** |
| `dotnet test --timeout 90s` (exit 3), `--maximum-failed-tests 5` (exit 13) | **[11]** |
| `dotnet sln x.slnf add` (solution filters) | **[11]** |

- `#:property` name can't have `:`.
- `Aliases=X` → use `extern alias X;` in code.
- Same `#:sdk` / `#:property` / `#:package` in many included files OK if values match.
- `dotnet format --folder` finds `.editorconfig` only up from included files now. Global rules → `.globalconfig`.
- MSBuild server on by default. Off: `DOTNET_CLI_USE_MSBUILD_SERVER=false`.
- `Configuration` env var sets default `-c`.
- Native AOT optimized publish: opt-in. `<PublishAot>true</PublishAot>` + `<UseOptimizedPublish>true</UseOptimizedPublish>`.

### C# 15: facts the C# pack doesn't cover [11]

Usage rules for unions, `closed`, `with(...)`, extension indexers and labeled `break`/`continue` live in C# pack template ("C# language: modern features"). Extra facts:

- Each union case type convert to union implicit. `switch` over union must cover every case; compiler check.
- `closed` class = abstract auto. Can't add `sealed`, `static` or `abstract`. Subclasses only in same assembly.
- `with(...)` must be first element of collection expression. Its args go to collection's constructor or factory.
- Labeled jumps: label sit right on loop or `switch` it name. Plain `break`/`continue` work as before.
- **Static interface members on older runtimes.** Non-virtual `static` method with body can sit in interface even when target runtime has no default interface methods (helpers like `IMeasurement.ToMeters(250)` in libraries that multi-target). Still need runtime support: instance default implementations, `static abstract`, `static virtual`, `protected` members.
- **Memory safety: preview, skip.** New `unsafe`/`safe` rules and pointer relaxations need `<LangVersion>preview</LangVersion>` plus feature flag. Compiler breaking-changes page tie them to C# 16. No use in production code.

### C# details behind the C# pack rules [10]

Facts that back C# pack's rules. Not decisions.

- **`required`:** missing member → CS9035. `set`/`init` must be at least as visible as type. Explicit interface implementations can't be `required`. Constructors chaining (`this()`/`base()`) to `[SetsRequiredMembers]` constructor need attribute too. Record copy constructors get it auto when any member is required. Subclass can't drop `required` from overridden member. [?] STJ treat `required` as JSON-required (missing property → throw on read); believed .NET 7+, not checked.
- **Records:** compiler write `Equals`, `GetHashCode`, `==`, `!=`, `ToString`, `Deconstruct` (positional only) and `with` support. You can't write `Equals(object)` or `==`/`!=` yourself; you can write `Equals(R? other)`, and then also `GetHashCode`. No member named `Clone`. Record inherit only from record (or `object`). Derived positional record redeclare and pass base params: `record Teacher(string First, string Last, int Grade) : Person(First, Last);`. Change generated property's access by declare it yourself: `internal string Id { get; init; } = Id;`. Sealed `ToString` in base stop derived records getting one. `with` on base-typed variable set only base properties but keep run-time type. Base-typed variable deconstruct only base positional values.
- **`readonly record struct`:** assign copies. `with` give new value. Value equality free.
- **Primary constructors:** struct with primary constructor still has parameterless (all-zero) constructor. Param used only in initializers not stored.
- **`is` declaration pattern:** match only non-null values of that run-time type. No user-defined conversions. Variable exist only where match is certain.
- **Collection expressions:** [?] `var x = [1, 2];` no compile (no natural type). True through C# 14, not checked for C# 15.
- **`field`:** property initializer set backing field: `public string FirstName { get; set { ... } } = "Jane";`.
- **Extension blocks:** compile to same IL as `this` extension methods; binary and source compatible. Static extension members use unnamed receiver: `extension<T>(IEnumerable<T>)`. [?] Extension properties can't hold state (no backing field, no `field`); not checked against docs.
- **`[LoggerMessage]`:** method and param names can't start with `_`. Placeholder order no matter. First `ILogger`, `LogLevel` and `Exception` params are special; later ones normal. No `params`, `scoped`, `out` or `ref struct` params. Generic methods OK, but no `allows ref struct` constraint (SYSLIB1011). `EventName = "..."` set structured event name; `Message` support format specifiers (`{Value:E}`). Duplicate `EventId` in class → warning. [?] Generic `[LoggerMessage]` methods new in .NET 11 per libraries page. CA1873 (expensive log args) quieter in .NET 11 SDK. [?] CA1848 flag plain `Log*` calls; not checked.

### API notes not yet verified [?]

Use only after check API docs.

- `ChangeToken.OnChange(..., Func<Task>)` not `async void` callback. **[11]**
- `Process.StartAndForget`, `Process.Signal(PosixSignal)`. **[11]**
- `Decimal32`, `Decimal64`, `Decimal128` (IEEE decimal). **[11]**
- `Base64.EncodeToString` / `DecodeFromChars` instead of `Convert.ToBase64String`. **[11]**
- `HybridCache.GetOrCreateAsync` with mutable factory context (set expiry inside factory). **[11]**
- JSON Lines output always LF, ignore `WriteIndented`.
- ASP.NET `AddValidation()` for minimal APIs is [10]; async validation attributes on top are [11].

### C# compiler breaking changes [11]

From .NET 10 GA (SDK 10.0.100) to .NET 11 GA (SDK 11.0.100). Old code can stop compile or change meaning.

| Break | Fix |
| --- | --- |
| Span-typed collection expression (`Span<int> s = [..]`) live only in its declaring block. Assign it to outer span → error. | Use array (`int[] a = [..]`, convert to span), or declare span outside loop and fill it. |
| `ref readonly` returning lambdas / method groups as delegates, and `ref readonly` local functions, need `System.Runtime.InteropServices.InAttribute`. Missing → CS0518. | Ref assembly that define it. |
| Interface-typed left side of `&&` / `||` with `dynamic` right side → CS7083 at compile time. Used to fail at runtime. | Cast left side to concrete class or to `dynamic`. |
| `nameof(this.X)` / `nameof(base.X)` inside attribute → error. Also SDK 10.0.200. **[10]** | `nameof(X)`. |
| Switch arm `(X.Y) when ...` used to parse as a cast. Now constant pattern + `when` clause. | Check switch arms that relied on old parse. |
| `with(...)` inside `[...]` = collection arguments, not method call. | `@with(...)` to call method named `with`. |
| `closed` is a keyword in type declarations. Type named `closed` → CS9380; field of that type → CS1519. | `@closed` in declaration and every use. |
| `union` is a keyword in type declarations. Field of type `union` → CS9370. | `@union` everywhere. |

Also on page, tied to C# 16 / preview memory-safety rules: pointer types allowed in safe code (can make lambda overloads ambiguous, CS0121; fix with typed lambda params), `safe` become keyword (`@safe`), more pointer members need `unsafe` (CS9363). Only bites with `LangVersion preview`.

Source: https://learn.microsoft.com/dotnet/csharp/whats-new/breaking-changes/compiler%20breaking%20changes%20-%20dotnet%2011

### Upgrade checklist: net10.0 → net11.0

- [ ] Check CI agents meet x86-64-v2.
- [ ] Search `(decimal)` casts from `double`. Fix tests with exact decimal compare.
- [ ] Search `UseRuntimeAsync`, `DOTNET_RuntimeAsync`. Clean up.
- [ ] Run build with `AnalysisLevel=latest`. Fix or suppress new warnings.
- [ ] Drop CA1515/CA1034 suppressions on extension members.
- [ ] Minimal API filters: handle failed binding.
- [ ] Empty gzip/deflate output and ZIP CRC: check tests.
- [ ] `IStartupValidator` → `IAsyncStartupValidator`.
- [ ] `[JsonDerivedType]` lists on now-`closed` bases → `InferClosedTypePolymorphism`.
- [ ] Unions in API: body only. Same-shape cases need classifier.
- [ ] EF: bump to EF Core 11 with the TFM. Move keyless owned JSON collections to `ComplexCollection`. `Property` on primitive collections → `PrimitiveCollection`. Cosmos users: read the breaks list.
- [ ] EF: SQL Server older than 2022 → `UseCompatibilityLevel(150)`. Entra ID auth → add `Microsoft.Data.SqlClient.Extensions.Azure`. `EFOptimizeContext` → stage props. Migrations folder → CA1707 off.
- [ ] Compiler breaks (see above): search for types or members named `union`, `closed`; methods named `with` inside `[...]`; `nameof(this.` in attributes.
- [ ] Turn on IDE0410. Replace loop flags and `goto` with labeled `break` / `continue`.
- [ ] `[JsonDerivedType]` / base-class "one of" types → consider `union` or `closed` (C# pack rules).

### Sources

- Overview: https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/overview
- Runtime: https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/runtime
- Libraries: https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/libraries
- SDK: https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/sdk
- ASP.NET Core 11: https://learn.microsoft.com/aspnet/core/release-notes/aspnetcore-11
- EF Core 11: https://learn.microsoft.com/ef/core/what-is-new/ef-core-11.0/whatsnew
- EF Core 11 breaking changes: https://learn.microsoft.com/ef/core/what-is-new/ef-core-11.0/breaking-changes
- C# 15: https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15
- C# compiler breaking changes (.NET 11): https://learn.microsoft.com/dotnet/csharp/whats-new/breaking-changes/compiler%20breaking%20changes%20-%20dotnet%2011
- EF Core 10: https://learn.microsoft.com/ef/core/what-is-new/ef-core-10.0/whatsnew
- File-based apps: https://learn.microsoft.com/dotnet/core/sdk/file-based-apps
- C# language (C# pack rules): https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15 , https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union , https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/closed , https://learn.microsoft.com/dotnet/csharp/language-reference/statements/jump-statements , https://learn.microsoft.com/dotnet/fundamentals/code-analysis/style-rules/ide0410 , https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/required , https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record , https://learn.microsoft.com/dotnet/csharp/whats-new/tutorials/primary-constructors , https://learn.microsoft.com/dotnet/csharp/language-reference/operators/collection-expressions , https://learn.microsoft.com/dotnet/csharp/language-reference/operators/patterns , https://learn.microsoft.com/dotnet/csharp/language-reference/tokens/raw-string , https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/field , https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/extension , https://learn.microsoft.com/dotnet/core/extensions/logging/source-generation , https://learn.microsoft.com/dotnet/standard/memory-and-spans/ , https://learn.microsoft.com/dotnet/standard/design-guidelines/choosing-between-class-and-struct
