# Result63 Pattern Reference

This document explains the `Result63` / `Result63<T>` types found in `SixtyThreeBits.Core.Libraries.Common`, what problem they solve, and how to use them correctly in application code.

## Table of Contents

- [Purpose](#purpose)
- [Result63 (Non-Generic)](#result63-non-generic)
- [Result63\<T\> (Generic)](#result63t-generic)
- [Usage Examples](#usage-examples)
- [Important Notes](#important-notes)

---

## Purpose

`Result63` implements the **Result pattern** (sometimes called an "Outcome" or "Either" pattern). Instead of a method signaling failure by throwing an exception, it returns an object that explicitly states whether the operation succeeded or failed, along with an optional error message and the underlying exception (if any).

This directly supports the [Try/Catch Restrictions](C#_Application_Development_Rules.md#trycatch-restrictions) rule: application code should validate and predict failure conditions rather than relying on exceptions for control flow. `Result63` gives methods a structured way to communicate a failure outcome without throwing.

<br>

## Result63 (Non-Generic)

Used when a method needs to report success/failure but does not need to return a value (e.g. a `void`-style operation like `Delete` or `Update`).

### Properties

| Property | Type | Description |
|---|---|---|
| `IsError` | `bool` | `true` if the operation failed, `false` if it succeeded. |
| `ErrorMessage` | `string` | Human-readable description of the failure. `null` on success. |
| `Exception` | `Exception` | The underlying exception that caused the failure, if one was involved. `null` on success or when the failure did not originate from a caught exception. |

<br>

## Result63\<T\> (Generic)

Used when a method needs to report success/failure **and** return a value on success (e.g. a `GetSingle` repository method).

`Result63<T>` inherits from `Result63`, so it carries `IsError`, `ErrorMessage`, and `Exception` in addition to its own `Value` property.

### Properties

| Property | Type | Description |
|---|---|---|
| `Value` | `T` | The successful result's payload. Default (`null`/`0`/etc.) when `IsError` is `true` — do not rely on `Value` unless `IsError` is `false`. |

<br>

## Usage Examples

**Returning a Result63\<T\> from a division method:**

```csharp
public Result63<decimal> Divide(decimal dividend, decimal divisor)
{
    var result = default(Result63<decimal>);
    var isDivisorZero = divisor == 0;
    if (isDivisorZero)
    {
        return Result63<decimal>.Failure(errorMessage: "Cannot divide by zero.");
    }
    try
    {
        var quotient = dividend / divisor;
        result = Result63<decimal>.Success(quotient);
    }
    catch (Exception ex)
    {
        result = Result63<decimal>.Failure(ex.Message);
    }
    return result;
}
```

**Consuming a Result63\<T\> at the call site:**

```csharp
var divisionResult = Divide(dividend: 10, divisor: 0);

if (divisionResult.IsError)
{
    // handle failure using divisionResult.ErrorMessage
    Console.WriteLine(divisionResult.ErrorMessage); // "Cannot divide by zero."
    return;
}

var quotient = divisionResult.Value;
```

**Divide-by-zero call flow:**

Calling `Divide(dividend: 10, divisor: 0)` never throws a `DivideByZeroException`. The zero-divisor case is checked with a pre-evaluated boolean before any division happens, and the method returns:

```csharp
Result63<decimal>.Failure(errorMessage: "Cannot divide by zero.")
```

so `divisionResult.IsError` is `true`, `divisionResult.ErrorMessage` is `"Cannot divide by zero."`, and `divisionResult.Value` is `0` (the default for `decimal`) and must not be used.

**Returning a non-generic Result63 from an operation with no return value:**

```csharp
public Result63 PrintQuotient(decimal dividend, decimal divisor)
{
    var divisionResult = Divide(dividend: dividend, divisor: divisor);
    if (divisionResult.IsError)
    {
        return Result63.Failure(errorMessage: divisionResult.ErrorMessage);
    }

    Console.WriteLine(divisionResult.Value);
    return Result63.Success();
}
```

<br>

## Important Notes

- **Never access `.Value` without checking `IsError` first.** On failure, `Value` is the type's default and does not represent meaningful data.
- **Instances cannot be constructed with `new`.** Both types restrict their constructors (`protected` / `private`) specifically to force creation through the `Success` / `Failure` factory methods, keeping the object always in a valid, consistent state.
- **Naming convention:** the `63` suffix follows the same internal-infrastructure naming convention used elsewhere in `SixtyThreeBits.Core` (e.g. `TryCatchWrapper63`).
- **Implementation location:** the `Result63` implementation can be found in `SixtyThreeBits.Core` → `Libraries` → `Common` → `Result63.cs`.
