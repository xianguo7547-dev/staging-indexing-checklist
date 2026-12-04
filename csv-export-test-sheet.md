# CSV export: manual test sheet

Use this worksheet to examine a form or notes export in the spreadsheet and import workflow actually used. It is not a security certification or a guarantee. This worksheet has not been tested in spreadsheet software.

## Preparation

Use an isolated test environment and fictional data only. Obtain any required authorization. Do not use customer information. Keep an unopened copy of the exported CSV. Record the export version, spreadsheet application and version, operating system, locale, and opening or import method. Do not use formulas that access external resources.

## Test inputs

Enter each value separately in the original input field, assign a unique record ID, and export through the actual application. The descriptions in parentheses mean actual control characters, not the words in parentheses.

| ID | Input | What to check |
| --- | --- | --- |
| T01 | `ordinary note` | Control: is the text preserved? |
| T02 | `=1+1` | Is the value treated as a formula or displayed as a calculated value? |
| T03 | `+1+1` | Does the plus prefix change interpretation? |
| T04 | `-1+1` | Does the minus prefix change interpretation? |
| T05 | `@SUM(1,1)` | Is it treated as a formula? Function syntax may vary by locale. |
| T06 | (tab) followed by `=1+1` | Does the leading control character change interpretation? |
| T07 | (newline) followed by `=1+1` | How are a multiline field and its cell boundaries handled? |
| T08 | `ordinary note,=1+1` | Does a separator alter the intended cell boundary? |
| T09 | `ordinary note",=1+1` | Do quotation marks and separators alter the intended cell boundary? |

## Record results for each ID

- Export version; spreadsheet/version; operating system; locale; opening or import method: ___
- Representation of the field in the original CSV, including quotes and escaping: ___
- Is it in the intended cell? Yes / No / Unknown
- Cell display: ___; formula bar: ___; interpreted as a formula? Yes / No / Unknown
- If applicable, save a test copy as CSV, close it, reopen it, and record the same observations: ___

Saving and reopening can change quoting or escaping. Only do this to a test copy. A result applies only to the specific inputs and workflow tested; other versions, import paths, locales, full-width characters and downstream tools need separate assessment. If a formula or unexpected cell boundary appears, stop using that workflow for untrusted data until the responsible person assesses it and repeats appropriate tests. CSV quoting alone is not a universal formula-injection defense.

References: [OWASP CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection) and [OWASP testing guide](https://wstg.owasp.org/latest/11-Injection/20-CSV_Injection/). This worksheet was prepared from public excerpts, not from an actual spreadsheet test. The [short overview](csv-export-safety.md) provides context. Corrections or details of a non-sensitive workflow are welcome in a repository issue; please do not post customer data or credentials.
