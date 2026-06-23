# Preferred Patterns

## Core Principles

- Model failure in the type, not with exceptions. Prefer `Result`/`AsyncResult` over throwing inside business logic.
- Reach for a computation expression first. `result`, `maybe`, and `asyncResult` read top-to-bottom and remove most explicit `bind`/`map` plumbing.
- Keep one error type per pipeline. When combining steps that fail with different error types, normalize them at the call site with `mapError` (or the `<@>` operator) into the pipeline's common error union.
- Choose monadic vs applicative deliberately: monadic (`bind`, `result`, `asyncResult`) stops at the first error; applicative (`Validation`) accumulates all errors.
- Treat `Async` and `Task` as effectful boundaries: lift them in with the `of*` helpers and always pick a `*Catch` variant when the effect can throw.

## Recommended API Usage

- Sequential fallible steps: use the `result` CE for synchronous code and the `asyncResult` CE for async code. Inside `asyncResult`, `let!`/`do!`/`return!` accept `Async`, `Task`, `Result`, and `AsyncResult` directly — no manual lifting needed for the happy path. See `examples.md` -> Realistic Workflow.
- Side effects without breaking the chain: `tee` (on success) and `teeError` (on failure) run a function and pass the value through unchanged — ideal for logging. See `examples.md` -> Basic Result and Option.
- Optional values: convert with `Result.ofOption` / `AsyncResult.ofOption` (supply the error for the `None` case) or use the `maybe` CE for option-only pipelines.
- Aggregating a list of results: `Result.sequence` (monadic, first error) and `Validation.sequence` / `Validation.ofResults` (applicative, all errors). For async, `AsyncResult.sequenceM` (first error) and `AsyncResult.sequenceA` (all errors). See `examples.md` -> Applicative Validation.

## Error Handling

- Wrap throwing async/task work with `AsyncResult.catch`, `AsyncResult.ofAsyncCatch`, `AsyncResult.ofTaskCatch`, or `AsyncResult.ofEmptyTaskCatch`, passing a function `exn -> 'Error` that maps the exception into your error type.
- `AsyncResult.ofAsyncOption onMissing` lifts an `Async<'a option>` and converts both exceptions and `None` into the supplied error.
- `AsyncResult.ofBool onFalse` turns a `bool` guard into `AsyncResult<unit, 'Error>` — use it for `do!` precondition checks.
- Recover from or transform errors with `bindError` (try an alternative that may itself fail) and `mapError` (translate the error value). The `>>-` operator is `bindError`.

## Composition

- Point-free composition: the `Operators` modules provide Kleisli composition `>=>` (compose two functions returning `Result`/`AsyncResult`) and `>->` (compose on the error track), plus `>!>`/`>@>` to map success/error between two functions.
- Pipeline operators: `>>=` (bind), `>>-` (bindError), `<!>` (map), `<@>` (mapError), `>>*` (tee), `>>@` (teeError). Open the specific `Operators` module (e.g. `open Feather.ErrorHandling.AsyncResult.Operators`) to use them.
- Parallelism with error aggregation: `AsyncResult.ofParallelAsyncResults`, `AsyncResult.ofMaxParallelAsyncResults` (bounded), and `AsyncResult.ofSequentialAsyncResults` run many `AsyncResult`s and collect every error into an `'Error list`. The `*Asyncs` variants do the same for plain `Async` work. See `examples.md` -> Parallel Async with Aggregation.
- Resilience: `AsyncResult.retry`, `AsyncResult.retryWith` (with a logger), and `AsyncResult.retryWithExponential` re-run a failed `AsyncResult` with constant or linear backoff.

## Integration with Other Libraries

- Task interop: `AsyncResult.ofTask` / `ofTaskCatch` (for `Task<'T>`) and `ofEmptyTask` / `ofEmptyTaskCatch` (for non-generic `Task`) bridge .NET async APIs.
- The `asyncResult` builder has overloads so `let! x = someTask` and `let! y = someAsync` work directly; when bound this way the error type is `exn`.
- Interop conversions: `Result.toOption`/`ofOption`, `Result.toChoice`/`ofChoice`, `Option.ofNullable`/`toNullable`, `Option.ofChoice`/`toChoice` bridge to BCL and `Choice` types.
- Fable: the library ships its sources for Fable, so the same API is usable in Fable front-end projects.

## Naming Conventions

- `of*` lifts an external value/effect into the type (`ofResult`, `ofTask`, `ofOption`).
- `to*` converts the type into another representation (`toOption`, `toChoice`, `toResult`).
- `retn` lifts a plain success value; `map`/`bind` transform success; `mapError`/`bindError` transform failure.
- `tee*` runs a side effect and returns the value unchanged.
- Computation-expression values are lowercase (`result`, `maybe`, `asyncResult`).

## Testing Recommendations

- Tests use Expecto (`testList`, `testCase`, `Expect.equal`). Run an `AsyncResult` under test with `Async.RunSynchronously` only at the assertion boundary, never inside the pipeline.
- For builder/overload coverage, a test that merely compiles (asserting `true`) is an accepted pattern to lock in that all `let!` overloads resolve. See `examples.md` -> Expecto Test.
