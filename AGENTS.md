# MathTools agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Independent console tools for numerical expressions, coordinate conversions, check digits and Base64, plus a focused netexpr review executable.

- Keep the per-tool command syntax, input interpretation, output encoding, culture and exit-code contracts. netexpr returns a rounded numeric result, not a conventional zero-on-success code; its review executable has its own success convention.
- Expression parsing, binding, interpretation and geodesy belong in LTRData/Library packages, not duplicate implementations in these applications. Follow the expression language specification and migration notes; coordinate upstream corrections through package builds and consumer validation.
- Preserve right-associative power, unary-sign precedence, invariant numeric syntax, case-insensitive variable names and first-use variable prompting in netexpr. Do not silently restore removed shift/bitwise syntax or accidentally change the expression language.
- Verify coordinate order, units, projections, rounding, numeric edge cases and independently derived expected results. Keep Luhn digit and PlusGirot counted OCR behavior distinct; preserve byte-exact Base64 decoding and text/newline behavior.
- Preserve all declared runtime targets and conditional code. Respect VB Option Strict and existing code style, nullable and documentation requirements; do not introduce new warnings or add dependencies for convenience.
- Use the existing netexpr.Review checks and package-review workflow when changing expression behavior. Verify other tools separately; report commands, resolved packages, results and unavailable configurations. Do not change versions, publishing, signing or merge PRs without authorization.
