---
name: error-handling
description: Use whenever generating or reviewing F# code that handles errors, optional values, or async failures with Option, Result, Validation, Async, or AsyncResult. Trigger on the `result`, `maybe`, and `asyncResult` computation expressions; on functions like AsyncResult.ofTaskCatch, AsyncResult.ofAsyncOption, AsyncResult.catch, AsyncResult.ofParallelAsyncResults, AsyncResult.retry, Result.bindError, Result.sequence, Validation.apply, Option.ofNullable; and on railway-oriented programming, applicative validation, accumulating errors, Task/Async-to-Result interop, parallel async with error aggregation, retry/backoff, and the operators >>=, >>-, <!>, <@>, >=>. Applies to Fable projects too.
---

# Error-Handling

Library: [FeatherTools/error-handling](https://github.com/FeatherTools/error-handling)
NuGet: `Feather.ErrorHandling`

## Purpose

A small F# library for explicit, composable error handling built on `Option`, `Result`, `Validation`, `Async`, and `AsyncResult`, each with helper functions, infix operators, and a computation expression. It enables railway-oriented programming: chaining operations that may fail, accumulating validation errors, and bridging `Async`/`Task`/`Option` into a single typed error pipeline. It is Fable-compatible.

## When to Use

- Composing operations that can fail with a typed error instead of throwing.
- Mixing `Async`/`Task` work with `Result`-style failures in one pipeline.
- Accumulating multiple independent errors (applicative validation).
- Running async work in parallel or sequentially while aggregating errors.
- Retrying failed async operations with backoff.

## When NOT to Use

- Pure synchronous code with no failure path (use plain values).
- When a single throwing call at a boundary is clearer and the exception is genuinely exceptional.
- For control flow that is not about success/failure (do not encode unrelated branching as `Result`).

## Main Concepts

- `Result<'Success, 'Error>` — built-in success/failure type; this library adds functor/monad helpers and operators.
- `Validation<'Success, 'Failure>` — alias for `Result<'Success, 'Failure list>`; applicative type that accumulates errors.
- `Async<'a>` — standard F# async; the `Async` module adds `map`, `bind`, `apply`, `tee`, `withTimeout`.
- `AsyncResult<'Success, 'Error>` — alias for `Async<Result<'Success, 'Error>>`; the primary type for async pipelines with typed errors.
- `result` — computation expression for `Result` (AutoOpen, no qualification needed).
- `maybe` — computation expression for `Option` (AutoOpen).
- `asyncResult` — computation expression for `AsyncResult` (AutoOpen); `let!`/`do!`/`return!` accept `Async`, `Task`, and `Result` directly.
- Operators submodules — each type exposes an `Operators` module (e.g. `Result.Operators`) you `open` to use infix forms like `>>=`, `<!>`, `<@>`, `>=>`.

## Related Libraries

- `FsToolkit.ErrorHandling` and `Cvdm.ErrorHandling` — comparable computation-expression libraries that inspired the `asyncResult` builder.
- `Chessie` — older F# railway-oriented error-handling library.

## Keywords for Search

error handling, railway-oriented, Result, Option, Validation, AsyncResult, Async, computation expression, result CE, maybe CE, asyncResult CE, bind, bindError, map, mapError, tee, teeError, apply, applicative, monad, sequence, traverse, catch, ofTask, ofTaskCatch, ofAsync, ofAsyncCatch, ofAsyncOption, ofOption, ofBool, ofResult, parallel async, ofParallelAsyncResults, ofSequentialAsyncs, retry, backoff, Kleisli, operators, F#, Fable, FeatherTools, Feather.ErrorHandling

## Reference Files

- For composition principles and recommended API usage, read `references/preferred-patterns.md`.
- For known pitfalls and incorrect assumptions, read `references/anti-patterns.md`.
- For worked code examples, read `references/examples.md`.
