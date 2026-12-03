# Filament export: version-specific safety check

A GitHub security advisory reports that optional CSV formula-injection protection in Filament could be bypassed in generated CSV or XLSX exports by Stringable values and certain CSV serialization cases. Protected failed-import CSVs were also affected. The advisory lists affected filament/actions versions as >=4.12.0 and <4.17.1, and >=5.7.0 and <5.12.1; patched versions are 4.17.1 and 5.12.1 respectively.

For a maintainer using Filament exports:

1. Check the installed filament/actions version against the advisory, not just the application version. Review the advisory and your project's upgrade guidance before changing dependencies.
2. Identify exports containing user-controlled text, including failed-import CSVs. In a safe test environment, check the actual export and spreadsheet-opening workflow using non-sensitive sample values. Include Stringable values and relevant serialization cases if your application uses them.
3. Record the dependency version, spreadsheet application, import method and observed result. A successful dependency update or one passing example alone is not proof that every export path is safe. Avoid uploading real customer data to public issues.

The advisory says execution depends on the spreadsheet client and its security settings, and may be blocked or require confirmation; the issue does not execute code on the Filament server.

Source: [GHSA-fmr3-x9wj-2j25](https://github.com/filamentphp/filament/security/advisories/GHSA-fmr3-x9wj-2j25). This note summarizes a public search excerpt; it is not an independent reproduction or a complete remediation guide. For general caveats, see [CSV export safety](csv-export-safety.md). Corrections or specific workflow feedback are welcome in a repository issue.
