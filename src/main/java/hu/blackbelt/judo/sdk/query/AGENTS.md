# AGENTS.md — `src/main/java/hu/blackbelt/judo/sdk/query`

Typed filter and operation values for JUDO query expressions. Each `Filter` renders its value through an `Operation` pattern in `toString(String expression)`.

| File | Purpose |
| --- | --- |
| `BooleanFilter.java` | Boolean filter with factories `isTrue()` and `isFalse()` wrapping `BooleanOperation`. `getValueAsString` returns `operation.toString()`; its comment says `not used by pattern`. |
| `BooleanOperation.java` | Enum `BooleanOperation` with `TRUE` (pattern `{0}`) and `FALSE` (pattern `(not {0})`). Takes no value operand. |
| `DateFilter.java` | Date filter over `LocalDate` with six factories (`lessThan`, `lessOrEqualThan`, `greaterOrEqualThan`, `greaterThan`, `equalTo`, `notEqualTo`) mapped to `NumericOperation`. `getValueAsString` writes the value in backticks, formatted with `ISO_DATE`. |
| `EnumerationFilter.java` | Filter over `Enumeration` with `equalTo` and `notEqualTo`. `getValueAsString` returns `value.getFqName()` unquoted. A null value fails there. |
| `EnumerationOperation.java` | Enum with `EQUAL_TO` (`==`) and `NOT_EQUAL_TO` (`!=`). `getPattern` returns `({0} op {1})` from the private `operator` set by the constructor. |
| `Filter.java` | Interface with `THIS_NAME` = `this`, `getOperation`, `getValueAsString`, and default `toString(String expression)`, which fills the operation pattern with `MessageFormat`. |
| `NumberFilter.java` | Numeric filter over `Number` with six factories mapped to `NumericOperation`. `getValueAsString` returns `value.toString()`, unquoted and unformatted. |
| `NumericOperation.java` | Enum with six comparison operators: `<`, `<=`, `>`, `>=`, `==`, `!=`. `getPattern` returns `({0} op {1})`. |
| `Operation.java` | Interface with `getPattern()` only. Implemented by every operation enum in this package. |
| `StringFilter.java` | String filter with comparison, `matches`, `like` and `ilike` factories. `getValueAsString` escapes backslashes first, then `"`, so every value is compared as it is. See change: JNG-6594. A null value fails with NPE. |
| `StringOperation.java` | Enum with comparison operators and the function operators `matches`, `like` and `ilike`. `getPattern` renders function operators as ({0})!op({1}) and the others infix. |
| `TimeFilter.java` | Time filter over `LocalTime` with six factories mapped to `NumericOperation`. `getValueAsString` formats with `ISO_LOCAL_TIME` in backticks. Imports `OffsetDateTime` without using it. |
| `TimestampFilter.java` | Timestamp filter over `LocalDateTime`, with `OffsetDateTime` overloads that convert to a UTC `LocalDateTime` first. `getValueAsString` formats with `ISO_LOCAL_DATE_TIME` in backticks. |
