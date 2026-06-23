# AGENTS.md — Feather.ErrorHandling

This repo ships Agent Skill for the `Feather.ErrorHandling` library. Compatible agents discover it automatically; see `.agents/skills/error-handling/SKILL.md`.

## Project Purpose

`Feather.ErrorHandling` is a small F# library for explicit, composable error handling built on `Option`, `Result`, `Validation`, `Async`, and `AsyncResult`. Each type ships helper functions, infix operators, and a computation expression (`result`, `maybe`, `asyncResult`) to support railway-oriented programming, applicative validation that accumulates errors, and bridging `Async`/`Task`/`Option` into a single typed error pipeline. The package is also distributed as source for use in Fable projects.

## Tech Stack

- **Language**: F# (`net10.0`)
- **Package manager**: Paket
- **Build system**: FAKE (`build/build.fsproj`), driven by `build.sh`
- **Test framework**: Expecto (with `YoloDev.Expecto.TestSdk`)
- **NuGet package id**: `Feather.ErrorHandling`
- **Repository URL**: https://github.com/FeatherTools/error-handling

## Key Dependencies

- `FSharp.Core ~> 10.0` — core F# library providing `Option`, `Result`, and `Async`, on which all helpers are built.
- `Expecto` — test framework used by the test project.
- `YoloDev.Expecto.TestSdk` — adapter that runs Expecto tests through `dotnet test`/the .NET test SDK.
- `Fake.*` (Build group: `Fake.DotNet.Cli`, `Fake.IO.FileSystem`, `Fake.IO.Zip`, `Fake.Core.Target`, `Fake.Core.UserInput`, `Fake.DotNet.AssemblyInfoFile`, `Fake.Core.ReleaseNotes`, `Fake.Tools.Git`) — build automation targets used only by `build/build.fsproj`.

Local CLI tools are pinned in `.config/dotnet-tools.json`: `fake-cli` 6.1.4, `paket` 10.0.0-alpha011, `dotnet-fsharplint` 0.23.6. The SDK is pinned in `global.json` to `10.0.0` with `rollForward: latestMinor`.

## Commands

```bash
# Restore local tools (fake, paket, fsharplint) and dependencies
dotnet tool restore
dotnet tool run paket restore

# Build the library (runs through FAKE)
./build.sh build

# Run the test suite
./build.sh -t tests

# Lint (FAKE Lint target runs fsharplint over the source and build projects)
./build.sh -t lint
```

`build.sh` runs `dotnet tool restore`, `dotnet tool run paket restore`, then invokes the FAKE build via `dotnet run --project ./build/build.fsproj -- $@`.

## Project Structure

```
.
├── build.sh                              # Entry point: tool restore + paket restore + FAKE
├── global.json                           # Pins .NET SDK 10.0.0
├── paket.dependencies                    # Dependency manifest (main + Build group)
├── paket.lock                            # Resolved dependency lockfile
├── CHANGELOG.md                          # Release notes (Unreleased section on top)
├── .config/
│   └── dotnet-tools.json                 # Pinned local tools: fake, paket, fsharplint
├── .github/
│   └── workflows/                        # CI/CD: tests, pr-check, publish
├── .agents/
│   └── skills/error-handling/SKILL.md    # Agent Skill for consumers of the library
├── build/
│   ├── Build.fs                          # FAKE program entry
│   ├── Targets.fs                        # FAKE target definitions (Build, Lint, Tests, Release, Publish)
│   ├── SafeBuildHelpers.fs               # SAFE-stack helpers (unused by this library)
│   ├── Utils.fs                          # Build helper functions
│   └── build.fsproj                      # Build project
├── src/
│   └── Feather.ErrorHandling/
│       ├── ErrorHandling.fsproj          # Package definition (id, version, compile order, fable packaging)
│       ├── Result.fs                     # Result helpers + `result` CE
│       ├── Validation.fs                 # Validation type + applicative helpers
│       ├── Async.fs                      # Async helpers
│       ├── AsyncResult.fs                # AsyncResult type + `asyncResult` CE
│       └── Option.fs                     # Option helpers + `maybe` CE
└── tests/
    ├── tests.fsproj                      # Test project (references the library)
    ├── AsyncResult.fs                    # AsyncResult tests
    └── Tests.fs                          # Test entry / suites
```

## Architecture

The library is a single module namespace, `Feather.ErrorHandling`, with one `[<RequireQualifiedAccess>]` module per error-handling primitive. Modules are compiled in dependency order (declared in `ErrorHandling.fsproj`): `Result` → `Validation` → `Async` → `AsyncResult` → `Option`. Core components:

1. **`Result`** (`Result.fs`) — functor/monad helpers (`tee`, `bindError`, `apply`, `sequence`, `ofOption`, `toChoice`, …) plus the `result` computation expression.
2. **`Validation`** (`Validation.fs`) — type alias `Validation<'Success,'Failure> = Result<'Success,'Failure list>`; applicative `apply`/`sequence` that **accumulate** errors, and conversions to/from `Result`.
3. **`Async`** (`Async.fs`) — `map`, `retn`, `apply`, `bind`, `tee`, `withTimeout` lifting plain `Async` values.
4. **`AsyncResult`** (`AsyncResult.fs`) — type alias `AsyncResult<'Success,'Error> = Async<Result<'Success,'Error>>`; monadic and applicative combinators (`bind`, `applyM`, `applyA`), exception interop (`catch`), and the `asyncResult` computation expression.
5. **`Option`** (`Option.fs`) — `bindNone`, `mapNone`, `ofNullable`/`toNullable`, `ofChoice`, `tee`, and the `maybe` computation expression.

### Pattern: Computation expressions + infix operators

Each primitive exposes three composition styles over the same operations: named helper functions, a nested `Operators` submodule of infix operators (e.g. `>>=`, `>>-`, `<!>`), and a builder type (`ResultBuilder`/`MaybeBuilder`/`AsyncResultBuilder`) bound to a lowercase value (`result`, `maybe`, `asyncResult`). The `AsyncResultBuilder` is extended via `type AsyncResultBuilder with` member overloads so the `asyncResult` CE can bind plain `Async`, `Result`, and `AsyncResult` sources uniformly.

## Conventions

- All public code lives under `namespace Feather.ErrorHandling`; there are no nested namespaces.
- Every primitive module is annotated `[<RequireQualifiedAccess>]`, so call sites use `Result.map`, `Option.tee`, etc.
- Infix operators are grouped in a nested `module Operators` per file rather than opened globally.
- Functions carry explicit type annotations on parameters and return types (e.g. `Result<'Success,'Error> -> ...`).
- `AssemblyInfo.fs` is **generated** by the FAKE `AssemblyInfo` target from `CHANGELOG.md` release notes and Git metadata; it sets `InternalsVisibleTo "tests"`, so test code can reach internal members.
- `ErrorHandling.fsproj` lists `<Compile>` items in strict dependency order and includes `<Content Include="*.fsproj; *.fs;" PackagePath="fable\" />` so the source ships for Fable consumers.
- No `fsharplint.json` is present; linting uses fsharplint's default ruleset via the FAKE `Lint` target.

## CI/CD

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `tests.yaml` | `pull_request` and a nightly schedule (`cron: 0 3 * * *`) | Sets up .NET 10, then runs `./build.sh -t tests no-lint` on `ubuntu-latest`. |
| `pr-check.yaml` | `pull_request` | Blocks `fixup!` commits from merging and runs ShellCheck over shell scripts. |
| `publish.yaml` | `push` of a tag matching `[0-9]+\.[0-9]+\.[0-9]+` | Sets up .NET 10 and runs `./build.sh -t publish no-lint`, pushing the package to NuGet.org using the `NUGET_API_KEY` secret. |

## Release Process

1. Increment `<Version>` in `src/Feather.ErrorHandling/ErrorHandling.fsproj`.
2. Update `CHANGELOG.md`: move the relevant notes out of the top `## Unreleased` section into a new `## X.Y.Z - YYYY-MM-DD` heading.
3. Commit the version and changelog changes.
4. Tag the commit with the version in `X.Y.Z` form (matching `[0-9]+.[0-9]+.[0-9]+`); pushing the tag triggers the `publish.yaml` workflow, which packs and pushes to NuGet.org.

## Pitfalls

- **Compile order is significant.** F# requires definitions before use, and `ErrorHandling.fsproj` orders files `Result.fs` → `Validation.fs` → `Async.fs` → `AsyncResult.fs` → `Option.fs`. Reordering them (e.g. `Validation` depends on `Result`, `AsyncResult` depends on both `Async` and `Validation`) will break the build.
- **Don't remove the fable `Content Include`.** The `<Content Include="*.fsproj; *.fs;" PackagePath="fable\" />` item ships source into the NuGet package for Fable consumers; dropping it silently breaks Fable usage without failing the .NET build.
- **`AssemblyInfo.fs` is generated.** Hand-edits are overwritten by the FAKE `AssemblyInfo` target, which derives version/Git metadata from `CHANGELOG.md`. Adjust the changelog and version property instead.
- **Tag format gates publishing.** Only tags matching `[0-9]+\.[0-9]+\.[0-9]+` trigger `publish.yaml`; a prefixed (e.g. `v1.0.0`) or non-numeric tag will not publish.
- **CI currently passes `no-lint`.** `tests.yaml` and `publish.yaml` invoke the build with `no-lint`, so fsharplint is not enforced in CI; run `./build.sh -t lint` locally to catch lint issues before they merge.
- **Validation accumulates, Result short-circuits.** `Validation.apply` concatenates error lists while `Result.apply` keeps the first error. Swapping one for the other changes error-reporting behavior even though the types look compatible.
