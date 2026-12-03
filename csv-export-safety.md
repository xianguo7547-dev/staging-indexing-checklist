# CSV export safety: a small check

If a form or customer note is exported to CSV, spreadsheet software may interpret some cell values as formulas. Values beginning with `=`, `+`, `-` or `@` are examples; control characters and some full-width characters also deserve attention. Separators and quotation marks can change cell boundaries, so checking only the first character of the original input is not enough.

## Try a limited check

1. In an isolated test copy, use a record with no sensitive data, such as `=1+1`, and export it through the actual workflow. Do not use real customer data.
2. Open the CSV using the spreadsheet software and import method actually used. Check whether the formula bar shows a formula or the cell displays a calculated result rather than the literal text. Record the software version, opening method and locale.
3. If protection relies on quoting or escaping, save as CSV, close and reopen it, then check the same cell again. Excel may remove some quotes or escapes on save and reopen.
4. Check other prefixes and separator cases appropriate to the workflow. A single passing example does not prove safety across all inputs or software. There is no universal sanitization strategy safe for every spreadsheet and downstream use.

Sources: [OWASP CSV Injection testing guide](https://wstg.owasp.org/latest/11-Injection/20-CSV_Injection/) and [OWASP CSV Injection](https://community.owasp.org/attacks/CSV_Injection). This sample is based on public source excerpts; it has not been tested in spreadsheet software and is not a guarantee of protection.

Feedback on a specific export workflow or a correction is welcome as an issue in this repository. Please do not post customer data or credentials.
