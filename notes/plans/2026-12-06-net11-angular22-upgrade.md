# .NET 11 and Angular 22 Upgrade Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move TeensyROM-Suite's backend from `net9.0` (out of support since 2026-11-10) to `net11.0`, and its frontend from Angular 19.2 to Angular 22.3, as two upstream PRs to `MetalHexx/TeensyROM-Suite`.

**Architecture:** There are two independent branches, each cut from `origin/main` (upstream) and pushed to the `fork` remote (`lelandg/TeensyROM-Suite`). PR A retargets the .NET projects and keeps the OpenAPI document byte-compatible for the frontend client generator. PR B steps the Nx workspace through `nx migrate` one Angular major at a time, then moves the repo to pnpm 12. Dropping ZoneJS is a later PR C, after B merges.

**Tech Stack:** .NET 11 / ASP.NET Core 11, RadEndpoints, MediatR 12, SignalR, Microsoft.AspNetCore.OpenApi, Scalar; Angular 22, Nx 24, NgRx Signal Store, Angular Material, Vitest, Storybook, pnpm.

**Spec:** maintainer's request in `notes/notes.md`, in the working tree of `D:\Documents\Code\GitHub\3rdParty\TeensyROM-Suite`. It covers taking .NET to 11, keeping the OpenAPI spec, Scalar, frontend client generation and SignalR working, taking Angular to 22, and dropping ZoneJS eventually, with care. Earlier research: `.scan-reports/scan-2026-11-30_071405-report.md` ("Upgrade prep (2026-12-02)"), in the same working tree.

## Global Constraints

- 7-day age rule: no package version published after 2026-11-29 unless approved. **Approved exception:** RadEndpoints and RadEndpoints.Testing `1.0.0-alpha.22` (2026-12-04), the maintainer's release for this upgrade (Leland, 2026-12-06).
- .NET: SDK `11.0.100` (`global.json` `rollForward: latestFeature`, `allowPrerelease: false`); every project targets `net11.0`; `Microsoft.AspNetCore.*` / `Microsoft.Extensions.*` at `11.0.0`.
- Stay on the current major: **MediatR 12.2.0** and **FluentAssertions 6.12.0**. Later majors are commercially licensed.
- Scalar.AspNetCore `3.3.0` (2026-11-26).
- Frontend versions: `@angular/*` and `@angular/material`/`cdk` `22.3.0`; `nx` and `@nx/*` `24.1.0`; `@ngrx/signals` `22.0.1`; `@angular-architects/ngrx-toolkit` `22.0.0`; `angular-eslint` `22.8.0`; `vitest`/`@vitest/*` `5.1.2`; `@analogjs/*` `3.0.0`; `storybook`/`@storybook/*` `10.6.9`; `zone.js` `0.16.3` (it stays until PR C).
- pnpm `12.23.0`, set through `packageManager` in `src/package.json`. CI's `pnpm/action-setup` follows it.
- Commits use Conventional Commits, with **no** `Co-Authored-By` or other harness trailer (the repo's `AGENTS.md`).
- The `@sidablist/*` packages are linked from `../../SIDablist`, and the frontend build must still resolve them.
- Hardware-only tests (`Category=Hardware`, and API integration tests that CI filters out) are not a gate. The maintainer tests with a cartridge.

## Review Focus

1. **Generated API client drift.** Microsoft.OpenApi 2.x (ASP.NET 10+) emits OpenAPI 3.1 by default. Regenerating the client must yield the same TypeScript, apart from the version stamp. Pinned in Task A2.
2. **`TransferJobDto.RecentCompletions` item type.** The schema transformer that fixes its dangling self-reference must still produce `items: { $ref: '#/components/schemas/TransferFileCompleted' }`. If .NET 11 fixed the exporter, the transformer must be removed rather than left as dead code. Pinned in Task A2.
3. **The CLI finding a source-built engine.** `EngineLauncher.BuildTarget` is `"net9.0"`, so after the retarget, `trom api start` from a source build looks in a folder that no longer exists. Pinned in Task A1.
4. **SignalR enum and JSON contract.** `AddJsonProtocol` options and the `@microsoft/signalr` 8 client must still agree on enum-as-string payloads for the log, audio and transfer hubs. Pinned in Task A3.
5. **Packaged builds that don't start.** Self-contained `dotnet publish` must bundle the 11 runtime, and the packages must still pass `package-test.yml`. Pinned in Task A4 (CI on the fork).

---

## PR A: backend to .NET 11

Branch: `feat/net11` from `origin/main`. **Prerequisite:** SDK 11.0.100 installed machine-wide (`dotnet --list-sdks` lists `11.0.1xx`). That's a runbook item for Leland.

### Task A1: Retarget every project and package

**Files:**
- Modify: `global.json` (`"version": "11.0.100"`)
- Modify: all 23 `*.csproj` under `src/apps` and `src/libs` (`<TargetFramework>net11.0</TargetFramework>`; package versions per Global Constraints; RadEndpoints and RadEndpoints.Testing `1.0.0-alpha.22`; the three different `Microsoft.Extensions.DependencyInjection` versions all become `11.0.0`; `Microsoft.AspNetCore.TestHost` `11.0.0`; MySqlConnector moves to the lowest version that clears its advisory)
- Modify: `src/apps/cli/src/TeensyRom.Cli/Engine/EngineLauncher.cs:33` (`BuildTarget = "net11.0"`)
- Modify: `src/apps/cli/src/TeensyRom.Cli.Tests/EngineLauncherTests.cs:129`, `EngineLocatorTests.cs:64` (`net11.0`)

- [ ] **Step 1:** Change the two test paths to `net11.0`, then run `dotnet test src/apps/cli/src/TeensyRom.Cli.Tests --filter "FullyQualifiedName~EngineLauncherTests|FullyQualifiedName~EngineLocatorTests"`. Expected: FAIL, because `BuildTarget` is still `net9.0`.
- [ ] **Step 2:** Make the `global.json`, csproj and `EngineLauncher` changes.
- [ ] **Step 3:** `dotnet build src/apps/api/TeensyRom.Ui.sln -c Release` and `dotnet build src/apps/cli/TeensyRom.Cli.sln -c Release`. Expected: 0 errors. New warnings are listed in the PR body, not fixed in bulk.
- [ ] **Step 4:** Run the unit tests of both solutions. Expected: all pass (baseline on 2026-12-02: Api 1316, CLI ≥2059, Core 256, Serial 439, Storage 219). The Step 1 tests pass.
- [ ] **Step 5:** Commit `build(dotnet): target net11.0 and move packages to 11.0.0`.

### Task A2: OpenAPI document and Scalar on Microsoft.OpenApi 2

**Files:**
- Modify: `src/apps/api/src/TeensyRom.Api/Startup/ApiDocStartupExtensions.cs`
- Modify: `src/apps/api/src/TeensyRom.Api/TeensyRom.Api.csproj` (Scalar `3.3.0`)
- Test: `src/apps/api/src/TeensyRom.Api.Tests.Unit/ApiDocs/OpenApiDocumentTests.cs` (new)
- Regenerate: `src/apps/api/src/TeensyRom.Api/api-spec/TeensyRom.Api.json`, `src/libs/data-access/api-client/src/**`

**Interfaces:**
- Produces: `AddApiDocs(IServiceCollection)` and `MapApiDocs(WebApplication)` keep their signatures; `Program.cs` doesn't change.

- [ ] **Step 1:** Write the tests, using `WebApplicationFactory<Program>` and `GET /openapi/v1.json`:
  - `Document_IsOpenApi30`: `openapi` starts with `"3.0"`.
  - `TransferJobDto_RecentCompletions_ReferencesTransferFileCompleted`: `components.schemas.TransferJobDto.properties.recentCompletions.items.$ref == "#/components/schemas/TransferFileCompleted"`, and the same for `failures`.
  - `ScalarReference_IsServed`: `GET /scalar/v1` returns 200 with `text/html`.
- [ ] **Step 2:** Run them. Expected: they fail to compile, or fail, against the 9.x-era code.
- [ ] **Step 3:** Port the code to Microsoft.OpenApi 2: set `options.OpenApiVersion = OpenApiSpecVersion.OpenApi3_0`; rewrite `FixDanglingTransferFileCompletedRef` with the v2 reference API (`OpenApiSchemaReference`), **or delete it** if `RecentCompletions_References…` passes without it; port `MapScalarApiReference` options to Scalar 3 (keep the title and the Laserwave theme).
- [ ] **Step 4:** Run the Step 1 tests. Expected: PASS.
- [ ] **Step 5:** Rebuild the API, then `pnpm run generate:api-client` from `src/`. Expected: `git diff --stat src/libs/data-access/api-client` shows no changes apart from version stamps. Explain any other change in the PR body.
- [ ] **Step 6:** Commit `fix(api): keep the OpenAPI 3.0 document and Scalar working on Microsoft.OpenApi 2`.

### Task A3: SignalR contract check

**Files:**
- Test: `src/apps/api/src/TeensyRom.Api.Tests.Unit/` (an existing hub test file if there is one, else `Hubs/HubJsonProtocolTests.cs`)

- [ ] **Step 1:** Test `HubProtocol_SerializesEnumsAsStrings`: resolve `IHubProtocol` named `json` from the API's service provider, serialize an invocation carrying a `TransferFileCompleted` (or another hub DTO with an enum), and assert that the enum value appears as its name.
- [ ] **Step 2:** Run it. Expected: PASS on net11, since this pins behavior and doesn't change it. If it fails, fix `Program.cs:64` `AddJsonProtocol`.
- [ ] **Step 3:** Run the app: `dotnet run --project src/apps/api/src/TeensyRom.Api -c Release`, then `pnpm start` from `src/`. In the browser, the log panel receives log hub messages and `/scalar/v1` renders. Screenshot both for the PR.
- [ ] **Step 4:** Commit `test(api): pin the SignalR JSON protocol's enum format`.

### Task A4: CI, packaging and docs

**Files:**
- Modify: `.github/workflows/pr-backend-checks.yml`, `pr-cli-checks.yml` (`DOTNET_SDK_VERSION: '11.0.x'`; drop `DOTNET_RUNTIME_VERSION` and its install, because the SDK carries the 11 runtime; update the comments)
- Modify: `.github/workflows/build-packages.yml` (`DOTNET_SDK_VERSION: '11.0.x'`; the comment says the packages bundle the .NET 11 runtime)
- Modify: `AGENTS.md`, `src/AGENTS.md`, `docs/contributing.md`, `.github/agents/backend-wizard.md`, `src/.claude/skills/**`, `src/.github/**` lines that say ".NET 9" or "net9.0" (from `git grep -n -E "\.NET 9|net9\.0|ASP.NET Core (Runtime )?9"`). Measured benchmark docs under `src/apps/api/docs/storage/` keep ".NET 9.0.19", because those were the measured conditions.

- [ ] **Step 1:** Make the edits. `git grep -n -E "net9\.0|9\.0\.x"` should leave only the benchmark docs.
- [ ] **Step 2:** Push the branch to the fork and open a fork-internal PR to `lelandg/TeensyROM-Suite:main`. Expected: backend checks, CLI checks, Package Test (all five packages and installs) and CodeQL all pass.
- [ ] **Step 3:** Commit `ci: build with the .NET 11 SDK and bundle the .NET 11 runtime` plus `docs: .NET 11`. Run the council review, then open the upstream PR. The body links the fork PR and lists what was checked by hand (Scalar, the log hub, client regeneration) and what's left to the maintainer (cartridge tests).

---

## PR B: frontend to Angular 22

Branch: `feat/angular22` from `origin/main`. All commands run from `src/`. Until Task B4, install with `npx -y pnpm@9.15.9 install`.

### Task B1: Angular 20 (Nx 22.2.7)

- [ ] **Step 1:** `npx -y pnpm@9.15.9 nx migrate 22.2.7`, then `nx migrate --run-migrations`, then install.
- [ ] **Step 2:** `pnpm nx run-many -t lint,test,build --exclude=*-e2e` (the .NET targets run too). Expected: all pass, apart from the known-broken `TeensyRom.Core.Audio.Tests.Unit` (pre-existing: `ChannelConfig.Name`), which gets excluded and named in the PR body.
- [ ] **Step 3:** Commit `chore(deps): Angular 20 via nx migrate 22.2.7`. Keep `migrations.json` out of the commit.

### Task B2: Angular 21 (Nx 22.7.12)

- [ ] Same three steps with `nx migrate 22.7.12`. Commit `chore(deps): Angular 21 via nx migrate 22.7.12`.

### Task B3: Angular 22 (Nx 24.1.0)

- [ ] **Step 1:** `nx migrate 24.1.0 --to @angular/core@22.3.0,@angular/cli@22.3.0`, run the migrations, then pin the Global Constraints versions for Material/CDK, ngrx, ngrx-toolkit, angular-eslint, Vitest, analogjs and Storybook, and install.
- [ ] **Step 2:** The same gate as B1 Step 2, plus `pnpm nx build teensyrom-ui --configuration=production` and `pnpm nx run-many -t build-storybook` (or whatever the workspace's Storybook target is called). The bundle-size warning (2.52 MB against a 2 MB budget) may stay; any new error may not.
- [ ] **Step 3:** Smoke-test with `pnpm start` against a running API: the player, file browser and DJ mixer routes load with no console errors. Take screenshots at desktop, tablet and phone widths.
- [ ] **Step 4:** Commit `chore(deps): Angular 22.3, Nx 24.1, Vitest 5, Storybook 10`.

### Task B4: pnpm 12

**Files:**
- Modify: `src/package.json` (`"packageManager": "pnpm@12.23.0"`)
- Modify: `src/pnpm-workspace.yaml` (replace `onlyBuiltDependencies`/`ignoredBuiltDependencies` with pnpm 12's `allowBuilds`: `cypress: true`, and every package now in `ignoredBuiltDependencies` set to `false`)
- Modify: `.github/workflows/pr-frontend-checks.yml`, `pr-backend-checks.yml`, `build-packages.yml` (`pnpm/action-setup` reads `packageManager`, with no `version:` input)
- Regenerate: `src/pnpm-lock.yaml`

- [ ] **Step 1:** `pnpm install --frozen-lockfile` with pnpm 12. Expected: it fails, with pnpm saying the build-script settings are unknown. That's the current state.
- [ ] **Step 2:** Make the edits, then `pnpm install`. Expected: no prompt or error about unlisted build scripts.
- [ ] **Step 3:** Rerun the B3 Step 2 gate. Push to the fork and open a fork-internal PR. Expected: frontend checks, backend checks and Package Test all pass.
- [ ] **Step 4:** Commit `build: pnpm 12 with allowBuilds`. Run the council review, then open the upstream PR. The body says it was tested against the sibling SIDablist checkout at its current commit.

---

## PR C: zoneless (after B merges; to plan separately)

Out of scope here. Follow-up: `provideZonelessChangeDetection()`, remove `zone.js` from polyfills and test setup, and an audit of `setTimeout`/RxJS paths that relied on Zone for change detection. The maintainer flagged it as the bigger risk.
