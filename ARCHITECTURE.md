# MathTools architecture

Independent console tools for numerical expressions, coordinate conversions, check digits and Base64, plus a focused netexpr review executable.

| Project | Responsibility |
| --- | --- |
| netexpr | VB command-line expression input, variable prompts, evaluation and result/exit formatting |
| coordtool | Position parsing and display, conversion, distance/bearing presentation |
| luhn | Luhn digit and PlusGirot counted OCR generation |
| base64 | Independent byte/text encoding and decoding |
| netexpr.Review | Focused developer checks of the netexpr entry point |

netexpr joins command arguments into an expression, parses and binds using LTRData.MathExpression, collects variables in first-use order, interprets the bound expression and prints an invariant result. Its historical numeric exit code uses VB CInt rounding (ties to even), with -1 for error/non-finite/overflow cases; shell exit truncation can lose information. The language is owned by Library, not the application. See [migration notes](docs/netexpr-migration.md) and the [expression specification](https://github.com/LTRData/Library/blob/master/docs/math-expression-redesign/language-specification.md).

coordtool delegates geodesy to Library packages; preserve input coordinate conventions and documented default projections. luhn and base64 are small independent tools, not reasons to introduce a shared application framework. Base64 distinguishes literal command-line data from standard input and writes decoded bytes without an added newline. Luhn appends digits rather than validating a complete identifier.

The applications share build settings, not a runtime dependency on each other. GraphViewer lives in WindowsTools and consumes the same expression library. Keep reusable parsing, evaluation and coordinate algorithms upstream and application-specific presentation here.
