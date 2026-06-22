[Home](Home) › [API Reference](Documentation) › AslHelp

# AslHelp namespace

## Classes

| Name | Summary |
| --- | --- |
| [ArgumentExceptionExtensions](ArgumentExceptionExtensions) | Provides extension members for ArgumentException. |
| [ArgumentNullExceptionExtensions](ArgumentNullExceptionExtensions) | Provides extension members for ArgumentNullException. |
| [ArgumentOutOfRangeExceptionExtensions](ArgumentOutOfRangeExceptionExtensions) | Provides extension members for ArgumentOutOfRangeException. |
| [ArrayPoolExtensions](ArrayPoolExtensions) | Provides extension members for ArrayPool&lt;T&gt;. |
| [DllNotFoundExceptionExtensions](DllNotFoundExceptionExtensions) | Provides extension members for DllNotFoundException. |
| [EndOfStreamExceptionExtensions](EndOfStreamExceptionExtensions) | Provides extension members for EndOfStreamException. |
| [ExceptionError](ExceptionError) | A [ResultError](ResultError) that wraps a caught Exception. |
| [FormatExceptionExtensions](FormatExceptionExtensions) | Provides extension members for FormatException. |
| [InvalidOperationExceptionExtensions](InvalidOperationExceptionExtensions) | Provides extension members for InvalidOperationException. |
| [KeyNotFoundExceptionExtensions](KeyNotFoundExceptionExtensions) | Provides extension members for KeyNotFoundException. |
| [MissingFieldExceptionExtensions](MissingFieldExceptionExtensions) | Provides extension members for MissingFieldException. |
| [NotImplementedExceptionExtensions](NotImplementedExceptionExtensions) | Provides extension members for NotImplementedException. |
| [ObjectDisposedExceptionExtensions](ObjectDisposedExceptionExtensions) | Provides extension members for ObjectDisposedException. |
| [ResultError](ResultError) | A failure described by a [Message](ResultError.Message). |
| [ResultExtensions](ResultExtensions) | Railway-oriented combinators and extractors for [Result](Result) and [Result&lt;TValue&gt;](Result-1). |
| [Win32ExceptionExtensions](Win32ExceptionExtensions) | Provides extension members for Win32Exception. |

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

