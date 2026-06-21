[Home](Home) › [API Reference](Documentation) › AslHelp

# AslHelp namespace

## Classes

| Name | Summary |
| --- | --- |
| [ArgumentExceptionExtensions](ArgumentExceptionExtensions) | Polyfills the ArgumentException throw helper for netstandard2.0. |
| [ArgumentNullExceptionExtensions](ArgumentNullExceptionExtensions) | Polyfills the ArgumentNullException throw and null-check helpers for netstandard2.0. |
| [ArgumentOutOfRangeExceptionExtensions](ArgumentOutOfRangeExceptionExtensions) | Polyfills the ArgumentOutOfRangeException throw and range-check helpers for netstandard2.0. |
| [DllNotFoundExceptionExtensions](DllNotFoundExceptionExtensions) | Polyfills the DllNotFoundException throw helper for netstandard2.0. |
| [EndOfStreamExceptionExtensions](EndOfStreamExceptionExtensions) | Polyfills the EndOfStreamException throw helper for netstandard2.0. |
| [ExceptionError](ExceptionError) | A [ResultError](ResultError) that wraps a caught Exception. |
| [FormatExceptionExtensions](FormatExceptionExtensions) | Polyfills the FormatException throw helper for netstandard2.0. |
| [InvalidOperationExceptionExtensions](InvalidOperationExceptionExtensions) | Polyfills the InvalidOperationException throw helpers for netstandard2.0. |
| [KeyNotFoundExceptionExtensions](KeyNotFoundExceptionExtensions) | Polyfills the KeyNotFoundException throw helper for netstandard2.0. |
| [MissingFieldExceptionExtensions](MissingFieldExceptionExtensions) | Polyfills the MissingFieldException throw helper for netstandard2.0. |
| [NotImplementedExceptionExtensions](NotImplementedExceptionExtensions) | Polyfills the NotImplementedException throw helpers for netstandard2.0. |
| [ObjectDisposedExceptionExtensions](ObjectDisposedExceptionExtensions) | Polyfills the ObjectDisposedException throw and disposed-check helpers for netstandard2.0. |
| [ResultError](ResultError) | A failure described by a [Message](ResultError.Message). |
| [ResultExtensions](ResultExtensions) | Railway-oriented combinators and extractors for [Result](Result) and [Result&lt;TValue&gt;](Result-1). |
| [Win32ExceptionExtensions](Win32ExceptionExtensions) | Polyfills the Win32Exception throw helpers for netstandard2.0. |

## Structs

| Name | Summary |
| --- | --- |
| [Result](Result) | Represents the outcome of an operation that yields no value: either success ([IsOk](Result.IsOk)) or failure carrying an [Error](Result.Error). |
| [Result&lt;TValue&gt;](Result-1) | Represents the outcome of an operation that yields a *TValue* on success ([IsOk](Result-1.IsOk)) or carries an [Error](IResult.Error) on failure. |

## Interfaces

| Name | Summary |
| --- | --- |
| [IResult](IResult) | The outcome of an operation that yields no value. |
| [IResult&lt;TValue&gt;](IResult-1) | The outcome of an operation that yields a *TValue* on success. |
| [IResultError](IResultError) | The failure carried by a failed [IResult](IResult). |

