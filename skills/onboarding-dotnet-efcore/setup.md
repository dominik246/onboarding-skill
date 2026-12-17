# EF Core setup actions

Core run these in project scope only (Step 3b in core `SKILL.md`).
- `<repo root>`: nearest folder up that hold `.git`, or current folder if none.
- **Search** below mean search under `<repo root>`, skip `bin/`, `obj/`, `node_modules/` and `.git/`.
- Run every `dotnet ...` command below as "Running `dotnet`" in `dotnet` pack's setup.md says: on host, or in SDK container when `common`'s `tool_runtime` is `docker`.

## migrations_ca1707
- mode: silent. Never ask user anything about this action.
- scope: project
- run after `editorconfig` action of `dotnet` pack (that one run first), because it edit `.editorconfig`

### 1. Why
EF Core 11 name new migration classes after their ID (`_20261118152232_AddBlog`). Leading underscore trip CA1707. That fail build when warnings are errors. Turn CA1707 off for folders that really hold migrations, nowhere else.

### 2. Find the migration folders
Search for EF Core migration files:
- every `*ModelSnapshot.cs` file
- every `.cs` file that hold `[Migration("`

Each folder that hold one of them is migration folder. Keep folder out of list if its parent already in list. Write each one as path relative to `<repo root>`, with forward slashes (like `src/Orders.Infrastructure/Migrations`, or `Migrations` when it sit at root).

None found: record `status: not-applicable`, remove block in step 3 if there, and stop.

### 3. CA1707 in `.editorconfig`
Use `.editorconfig` at `<repo root>`.

**No `.editorconfig` there** (user skipped it): change nothing, note it in report. Stop.

**Folders found:**
- Leave out folder whose path file already cover with CA1707 setting outside managed block.
- Append this block at end of file, or replace block if already there. Write one section per folder left, in path order:
  ```
  # onboarding:migrations-ca1707:start
  # EF Core 11 migration class names start with an underscore, which trips CA1707
  [src/Orders.Infrastructure/Migrations/**.cs]
  dotnet_diagnostic.CA1707.severity = none
  # onboarding:migrations-ca1707:end
  ```
- Path with `/` in `.editorconfig` section is relative to file's folder. So section match only that folder and folders inside it.
- Every folder already covered: remove block if there.

**No folders found:** remove block if there.

In every case, change nothing outside block.

### 4. Record
```json
{ "status": "added", "folders": ["src/Orders.Infrastructure/Migrations"] }
```
`status` is `added`, `already-present` (every folder already covered outside block), `not-applicable` or `skipped` (no `.editorconfig`).

### Re-run
Run steps 2 and 3 again. Migration folders can show up, move or go away between runs, so block always match folders found now. Report folders added to or removed from block.

## migration_service
- mode: ask. Only step 3 ask, and only when repo has EF Core migrations and no migration runner.
- scope: project

### 1. Check: does the repo use EF Core migrations?
Search for `*ModelSnapshot.cs` file (EF Core write one next to migrations).
- None found: record `status: not-applicable` and stop this action silent.
- Found: note project that hold it (migrations project) and `DbContext` it name.

### 2. Check: is there already a migration runner?
Count as present if any of these true:
- Project named `*MigrationService*`, `*Migrator*` or `*Migrations.Runner*` exist.
- Worker or console project (not web API) call `MigrateAsync`/`Migrate` on `DbContext`.
- CI or deploy files apply migrations from outside app: `dotnet ef migrations script --idempotent`, `dotnet ef migrations bundle` or `efbundle`, or `dotnet ef database update`.

Found: record `status: already-present` with what was found, report "ok: migrations run by <what>", and stop.

Also look for `Database.Migrate()` or `Database.MigrateAsync()` called at startup in web project. Note each place for step 3 and report.

### 3. Suggest
Ask user (with question tool if agent has one):
"This repo has EF Core migrations but nothing that applies them outside the app. Add a dedicated migration service? It's a small worker project that applies pending migrations and exits, so the API never migrates at startup and runs only after the database is ready."
- If step 2 found startup migrations, add: "The API currently migrates at startup in <file>. That call would be removed once the service is in place."
- Choices: **Add it** (default) / **Show the plan first** / **Skip**
- **Show the plan first:** list files and changes of step 4, then ask again with Add it / Skip.

### 4. Apply
**Add it:**
1. Make worker project next to other projects: `dotnet new worker -n <Solution>.MigrationService -o <src folder>/<Solution>.MigrationService`. Add it to solution (`dotnet sln add`) and reference migrations project.
2. Register same `DbContext` and provider as API, read same connection string name from config. Remove template's sample `Worker`.
3. Add worker below, and register it with `builder.Services.AddHostedService<MigrationWorker>();`:
   ```csharp
   internal sealed partial class MigrationWorker(
       IServiceScopeFactory scopeFactory,
       IHostApplicationLifetime lifetime,
       ILogger<MigrationWorker> logger) : BackgroundService
   {
       protected override async Task ExecuteAsync(CancellationToken stoppingToken)
       {
           try
           {
               await using var scope = scopeFactory.CreateAsyncScope();
               var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
               var strategy = db.Database.CreateExecutionStrategy();
               await strategy.ExecuteAsync(() => db.Database.MigrateAsync(stoppingToken));
               LogMigrated(logger);
           }
           catch (Exception ex)
           {
               LogFailed(logger, ex);
               Environment.ExitCode = 1;   // the deploy sees the failure
           }
           finally
           {
               lifetime.StopApplication();
           }
       }

       [LoggerMessage(Level = LogLevel.Information, Message = "Database migrations applied")]
       static partial void LogMigrated(ILogger logger);

       [LoggerMessage(Level = LogLevel.Critical, Message = "Database migration failed")]
       static partial void LogFailed(ILogger logger, Exception exception);
   }
   ```
4. If Aspire AppHost exist, wire it so API wait for service to finish:
   ```csharp
   var migrations = builder.AddProject<Projects.MyApp_MigrationService>("migrations")
       .WithReference(db)
       .WaitFor(db);

   builder.AddProject<Projects.MyApp_Api>("api")
       .WithReference(db)
       .WaitForCompletion(migrations);
   ```
   No Aspire: dev compose file get `migrations` service, and API get `depends_on: migrations: condition: service_completed_successfully`.
5. Startup migrations found in step 2: remove those calls from web project.
6. Build solution. Record `status: added` with project path.

**Skip:** change nothing. Record `status: declined`.

### 5. Don't
- Don't apply migrations to any database during onboarding. Service only run when app run.
- Don't make or edit migration files. EF Core migrations rules apply.

### 6. Record
```json
{ "status": "added", "project": "src/MyApp.MigrationService", "aspire": true, "startup_migrate_removed": ["src/MyApp.Api/Program.cs"] }
```
- `status` is `added`, `already-present`, `declined` or `not-applicable`.

### Re-run
1. Run steps 1 and 2 again.
2. Present: report "ok". Never change existing runner.
3. Still missing: ask again as in step 3, and say last status ("you skipped this last time", or "it was removed since the last run").
