# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **single static, client-side web app**: everything lives in `index.html`
(inline HTML, CSS, and vanilla JS). There is no backend, build step, package manager, or
test suite. The "Activity Data Processor" lets a user pick a data type (Employee QRES,
Vendor QRES, Form 6765), upload an Excel/CSV file, process it in-browser, and export the
cleaned result to xlsx/csv/pdf.

### Running it
- Serve the file with any static server, e.g. `python3 -m http.server 8000` from the repo
  root, then open `http://localhost:8000/index.html`. Opening via `file://` also works.
- There are no dependencies to install; the update script is a no-op (`true`).

### Non-obvious caveats
- **Internet access is required at runtime.** The app loads SheetJS (`xlsx`), `jsPDF`, and
  `jspdf-autotable` from `cdnjs.cloudflare.com`. Without CDN access the upload/export
  features fail and the page shows an alert ("Excel library failed to load"). Google Fonts
  are cosmetic only and degrade gracefully.
- **Input file schema matters** (the parser is strict):
  - Employee QRES / Form 6765 data must be on a sheet named `Staff_Wages`; Vendor QRES on a
    sheet named `Vendor Verification`. CSV (single unnamed sheet) therefore does NOT work for
    Employee/Vendor flows — use a real `.xlsx`.
  - The header row is auto-located by a marker cell (`FirstName` for employee, `Vendor Name`
    for vendor). Required employee columns: `FirstName`, `LastName`, `Role`, `AnnualWages`,
    `Sum of percentages`, followed by repeating activity groups laid out as
    `[ActivityName, "Amount", <blank>]` (the parser advances 3 columns per group).
  - Rows where both percentage and amount are zero/empty are skipped.
- `index.html` references `company.png` (logo + favicon) which is not in the repo; this only
  causes harmless 404s and does not affect functionality.
- There is no lint/test/build tooling in this repo.
