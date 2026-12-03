# Filament export checks: two different test layers

Filament's [5.x export testing documentation](https://filamentphp.com/docs/5.x/testing/testing-exports) describes an exporter test helper that returns row values and an action fake that checks dispatch and configuration. Those are useful for application logic, but a row-value assertion or a dispatch assertion alone is not evidence of what a spreadsheet will interpret from a generated CSV or XLSX file.

For the separate CSV formula-injection issue, consult [GHSA-fmr3-x9wj-2j25](https://github.com/filamentphp/filament/security/advisories/GHSA-fmr3-x9wj-2j25), check your installed `filament/actions` version and protection configuration, and consider the [synthetic manual test plan](filament-export-test-cases.md) for the actual export and intended spreadsheet workflow. Use an isolated environment and no real customer records. Spreadsheet product, import settings and warnings matter; do not infer universal safety from a small set of examples.

The documentation describes the 5.x helpers; verify applicability to your installed version. This note is based on public source excerpts. The proposed tests have not been run against an installation, and this is not a complete remediation guide.
