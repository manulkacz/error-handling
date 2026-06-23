# Examples

All example code for this skill lives here. Examples are ordered from simplest to most complex and each is self-contained.

## Basic Result and Option

Synchronous fallible logic with the `result` and `maybe` computation expressions, plus a `tee` for logging.

```fsharp
open Feather.ErrorHandling

type ParseError =
    | Empty
    | NotANumber of string

let parsePositive (raw: string) : Result<int, ParseError> =
    result {
        do! (if raw = "" then Error Empty else Ok ())
        let! n =
            match System.Int32.TryParse raw with
            | true, v -> Ok v
            | _ -> Error (NotANumber raw)
        return n
    }

// Side effect without breaking the chain
let logged =
    parsePositive "42"
    |> Result.tee (fun n -> printfn "parsed %d" n)
    |> Result.teeError (fun e -> eprintfn "failed: %A" e)

// Option pipeline with the `maybe` CE and a default
let firstEven (xs: int list) : int =
    maybe {
        let! x = xs |> List.tryFind (fun n -> n % 2 = 0)
        return x
    }
    |> Option.orDefault (fun () -> -1)
```

## Applicative Validation

Accumulating every error instead of stopping at the first, using `Validation`.

```fsharp
open Feather.ErrorHandling

type FieldError =
    | TooShort of field: string
    | OutOfRange of field: string

type Form = { Name: string; Age: int }

let validateName (name: string) : Validation<string, FieldError> =
    if name.Length >= 2 then Ok name else Error [ TooShort "name" ]

let validateAge (age: int) : Validation<int, FieldError> =
    if age >= 0 && age <= 130 then Ok age else Error [ OutOfRange "age" ]

// Applicative apply collects errors from both fields
let validateForm (name: string) (age: int) : Validation<Form, FieldError> =
    let build n a = { Name = n; Age = a }
    Ok build
    |> Validation.apply (validateName name)
    |> Validation.apply (validateAge age)

// validateForm "" 999 -> Error [ TooShort "name"; OutOfRange "age" ]

// Combine a list of independent results, accumulating all errors
let allNames (raw: string list) : Validation<string list, FieldError> =
    raw |> List.map validateName |> Validation.sequence
```

## Realistic Workflow

An `asyncResult` pipeline that mixes `Async`, `Task`, `Option`, `Result`, and a `bool` guard, normalizing each step's error into one union. Uses neutral placeholder services.

```fsharp
open System.Threading.Tasks
open Feather.ErrorHandling
open Feather.ErrorHandling.AsyncResult.Operators

type Record = { Id: int; Payload: string }
type StoreError = StoreError of string
type ProcessError = ProcessError of string

type WorkflowError =
    | NotFound
    | NotReady
    | Store of StoreError
    | Process of ProcessError

let runWorkflow
    (fetchRecord: int -> Async<Record option>)   // ServiceA: may be missing
    (isReady: Record -> bool)                     // precondition guard
    (persist: Record -> AsyncResult<unit, StoreError>)
    (transform: Record -> Task<string>)           // WebApi: may throw
    (id: int) : AsyncResult<string, WorkflowError> =

    asyncResult {
        let! record =
            id
            |> fetchRecord
            |> AsyncResult.ofAsyncOption NotFound

        do! record |> isReady |> AsyncResult.ofBool NotReady

        do! record |> persist <@> Store

        let! result =
            record
            |> transform
            |> AsyncResult.ofTaskCatch (fun ex -> Process (ProcessError ex.Message))

        return result
    }
```

## Parallel Async with Aggregation and Retry

Running many `AsyncResult`s with bounded parallelism, aggregating all errors, and retrying a flaky call with exponential backoff.

```fsharp
open Feather.ErrorHandling

type FetchError = FetchError of id: int

// Each unit of work may fail independently
let fetchOne (client: int -> Async<string>) (id: int) : AsyncResult<string, FetchError> =
    id
    |> client
    |> AsyncResult.ofAsyncCatch (fun _ -> FetchError id)

// Bounded parallelism; every error is collected into a FetchError list
let fetchMany (client: int -> Async<string>) (ids: int list) : AsyncResult<string list, FetchError list> =
    ids
    |> List.map (fetchOne client)
    |> AsyncResult.ofMaxParallelAsyncResults 4 (fun _ -> FetchError -1)

// Retry a single flaky operation: linear backoff, 5 attempts
let fetchWithRetry (client: int -> Async<string>) (id: int) : AsyncResult<string, FetchError> =
    fetchOne client id
    |> AsyncResult.retryWithExponential (printfn "%s") 200 5
```

## Expecto Test

A test that drives an `AsyncResult` to its assertion boundary, plus a compile-only test that locks in the builder overloads.

```fsharp
open Expecto
open Feather.ErrorHandling

[<Tests>]
let tests =
    testList "workflow" [
        testCase "returns Ok for a valid input" <| fun _ ->
            let pipeline : AsyncResult<int, string> =
                asyncResult {
                    let! a = Ok 1                    // Result<int, string>
                    let! b = AsyncResult.ofSuccess 2 // AsyncResult<int, string>
                    return a + b
                }

            let actual = pipeline |> Async.RunSynchronously
            Expect.equal actual (Ok 3) "should sum both values"

        testCase "all let! overloads compile" <| fun _ ->
            let _ : AsyncResult<string, exn> =
                asyncResult {
                    let! fromTask = task { return "t" }
                    let! fromAsync = async { return "a" }
                    return fromTask + fromAsync
                }

            Expect.isTrue true "only required to compile"
    ]
```
