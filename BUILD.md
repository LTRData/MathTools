# Building and verifying MathTools

Use a .NET 11 SDK and an IDE/MSBuild that understands MathTools.slnx. netexpr, coordtool and luhn declare net35/net40 and net10.0/net11.0; base64 declares net20/net40 and net10.0/net11.0. netexpr.Review targets net10.0. Install the necessary legacy reference assemblies and matching runtime for the selected target.

```sh
dotnet build netexpr/netexpr.vbproj -c Release -f net10.0
dotnet build coordtool/coordtool.csproj -c Release -f net10.0
dotnet run --project netexpr.Review/netexpr.Review.csproj -c Release -f net10.0
```

Shared Directory.Build.props places outputs in Release/<framework>/ or Debug/<framework>/. It enables VB Option Strict, uses the latest language version and disables analyzers during ordinary builds. Check style/warnings separately where needed. netexpr consumes LTRData.MathExpression 1.1.0 and floating LTRData.Extensions; coordtool consumes floating LTRData.Geodesy and LTRData.Extensions. base64 and luhn have no package references.

For coordinated Library changes, use [docs/netexpr-migration.md](docs/netexpr-migration.md), the Library local package workflow and [.github/workflows/netexpr-review.yml](.github/workflows/netexpr-review.yml). The workflow uses a pinned producer revision and local packages and is configured to build netexpr's targets and run the review on Windows and Linux. It currently installs only a .NET 10 SDK, which cannot build the declared net11.0 target; a toolchain update is needed before it can validate all current targets. Verify actual resolved package sources and versions; do not publish packages for testing.

The review invokes the real command-line entry point with redirected streams and Swedish culture. It checks syntax, prompting, diagnostics and numeric exit codes. A nonzero netexpr result may be a valid calculation; assert printed values and expected exit status separately. For other tools, use independent coordinate/projection reference values, check-digit examples and byte-level Base64 round trips; include malformed inputs, locale differences, leading zeros and empty/binary data where applicable. A passing netexpr review does not cover the other applications or establish legacy runtime execution. Record exact commands, frameworks, packages, warnings and results.
