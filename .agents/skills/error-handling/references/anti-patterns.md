# Anti-Patterns

Each entry is **mistake -> why it is wrong -> fix**.

## Common Mistakes

- **Calling `Result.orFail` (or pattern-matching to `failwith`) in production code.**
  Why: `orFail` throws on `Error`, discarding the typed error and defeating the purpose of `Result`. It exists for tests/scripts only.
  Fix: keep the failure in the type — return the `Result`/`AsyncResult` and let the caller handle it, or translate with `mapError`.

- **Running `Async.RunSynchronously` in the middle of a pipeline to "get the value out".**
  Why: it blocks a thread and breaks composition, and inside a CE it is never needed.
  Fix: stay in `asyncResult` and use `let!`/`do!`; only call `Async.RunSynchronously` once at the outermost boundary (e.g. a test or app entry point).

- **Binding a throwing `Async`/`Task` without catching.**
  Why: `AsyncResult.ofTask` / `ofAsync` (and the bare `let! x = someTask` overload, which uses error type `exn`) let exceptions escape as real exceptions instead of `Error`.
  Fix: use the `*Catch` variant (`ofTaskCatch`, `ofAsyncCatch`, `ofEmptyTaskCatch`) with an `exn -> 'Error` mapper, or wrap an existing `AsyncResult` with `AsyncResult.catch`.

- **Using `Validation`/applicative when steps depend on each other.**
  Why: applicative (`Validation.apply`, `sequenceA`, `applyA`) evaluates all inputs to accumulate errors; it cannot use an earlier success to compute a later step.
  Fix: use monadic style (`bind`, the `result`/`asyncResult` CE) for dependent steps; reserve `Validation` for independent field validation.

- **Mixing single-error `Result` and `Validation` (`Result<_, _ list>`) without converting.**
  Why: their error types differ (`'Error` vs `'Error list`), so they will not compose and the types will not unify.
  Fix: lift with `Validation.ofResult` / `Validation.ofResults` before combining applicatively, or collapse a `Validation` back with `Result.mapError`.

- **Reaching into `AsyncResult` by hand (`async { let! r = ar; match r with ...}`).**
  Why: it re-implements `bind`/`map` verbosely and is error-prone.
  Fix: use `AsyncResult.bind`/`map`/`mapError` or the `asyncResult` CE.

- **Looping with `List.map` + `Async.RunSynchronously` to run many async operations.**
  Why: it runs serially on blocked threads and loses error aggregation.
  Fix: use `AsyncResult.ofParallelAsyncResults` / `ofMaxParallelAsyncResults` / `ofSequentialAsyncResults` (or the `*Asyncs` variants) which aggregate all errors into an `'Error list`.

- **Hand-rolling retry loops for flaky async calls.**
  Why: duplicates logic the library already provides, usually without backoff.
  Fix: wrap the `AsyncResult` with `AsyncResult.retry`, `retryWith`, or `retryWithExponential`.

## Do Not Use / Avoid

- Avoid `orFail` outside tests and throwaway scripts (see above).
- Avoid `Option.get` / `.Value` on options; use `Option.orDefault`, `Result.ofOption`, or the `maybe` CE.
- Avoid throwing exceptions for expected failures inside a `Result`/`AsyncResult` flow; map them into the error type at the boundary instead.

## Wrong Abstractions

- Do not encode non-failure branching (ordinary either/this-or-that choices unrelated to success/failure) as `Result` just to reuse the operators — use a domain union or `Choice` instead.
- Do not nest `Result<Result<_,_>,_>` manually; use `Result.concat` (equivalent to `Result.bind id`).

## Legacy Usage

- Do not open the whole namespace expecting infix operators to be in scope. The `Operators` are in nested modules; you must `open Feather.ErrorHandling.<Type>.Operators` explicitly. The CEs (`result`, `maybe`, `asyncResult`), however, are `AutoOpen` and need no qualification.
