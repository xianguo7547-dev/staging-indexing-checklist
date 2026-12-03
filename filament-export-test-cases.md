# Filament export: small manual test set

Use only synthetic records in an isolated test environment. This is a proposed test plan, not a record of tests performed. See the [Filament advisory](https://github.com/filamentphp/filament/security/advisories/GHSA-fmr3-x9wj-2j25) and the [version-specific checklist](filament-csv-advisory-check.md).

## Cases

| Case | Synthetic value | What to inspect |
|---|---|---|
| Baseline | `ordinary text` | Confirm the exported value remains ordinary text. |
| Formula-like | `=1+1` | Inspect both the generated file and how the intended spreadsheet client opens it. This harmless expression is a diagnostic, not a security guarantee. |
| Stringable | An application value implementing PHP `Stringable` whose string representation is `=1+1` | Compare with the plain string case; record whether your real export path accepts and transforms this type. |
| Serialization boundary | `ordinary,"=1+1` | Check that separators and quotes do not create an unintended new cell; use the actual delimiter and import settings of your workflow. |
| Failed import | A synthetic rejected row containing `=1+1` | If your application generates failed-import CSVs, inspect that separate output too. |

For each applicable case record: installed `filament/actions` version, export path and protection configuration, raw output or a safely redacted excerpt, spreadsheet product/version and import settings, and observed cell type/display. If the app does not expose a particular path, record it as not applicable rather than passed. Do not paste real customer data into public issues.

Run both before and after upgrading only if safe and appropriate for the project; do not deliberately deploy an affected version to production. A few passing examples do not prove all serialization paths or spreadsheet applications safe. Spreadsheet warnings and import settings can affect behavior.

This sample is derived from the public advisory and [OWASP CSV Injection guidance](https://owasp.org/www-community/attacks/CSV_Injection); it has not been independently executed or verified against a Filament installation. Corrections or specific workflow feedback are welcome via a repository issue.
