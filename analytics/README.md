# Clarity Analytics

**Public app:** https://rasndon.github.io/dont-fall/analytics/

Clarity Analytics is a browser-based spreadsheet analytics workspace for combining multiple Excel and CSV exports into a professional interactive dashboard.

**Build approach:** Vibe-coded / AI-assisted. The application was shaped through natural-language prompts and iterative direction; AI-assisted code generation was part of the process, followed by human review and automated bundle-integrity and JavaScript syntax checks.

## Capabilities
- Batch import up to 25 files per analysis: XLSX, XLS and CSV.
- 40 MB per file, 120 MB per batch; combined analysis capped at 250,000 rows.
- Select individual sheets or all sheets from uploaded workbooks.
- Append sheets into one dataset with automatic header normalisation and alignment.
- Preserve source file, worksheet and original row number for traceability.
- KPI cards, metric and group controls, filters, search, charts, deterministic insights and a detailed data explorer.
- Export filtered records to CSV and print a dashboard report to PDF.
- Browser-local decision notes and an aggregated JSON share pack.
- Smart row-label recovery from parent files using shared keys, same-row equivalent fields and same-sheet fill-down.
- Preview label suggestions before applying; ambiguous matches remain unresolved.
- Auditable repair columns: `Clarity Label Fill Method` and `Clarity Label Fill Source`.

## Data model
Selected worksheet rows are appended into one table. Header matching normalises case, spaces and punctuation. It retains columns found in only some files and leaves missing values blank. **This is append-and-align, not a relational join** between different tables.

## Smart row labels
1. Parent file lookup: match on a shared ID/code (e.g. Customer ID or SKU) and retrieve a label from another uploaded source.
2. Same-row equivalent: copy from an equivalent populated label field in the same row.
3. Fill down: carry a preceding label only within the same source file and worksheet, useful for merged-cell-style exports.
Suggestions can be reviewed before applying. Conflicts are not guessed. Entirely empty rows are not turned into records.

## Privacy and collaboration
- Excel/CSV content is parsed and analysed in the browser; raw data rows are not sent to an application server.
- Data stays in memory for the current browser tab and is cleared on refresh.
- Decision notes are browser-local. The share pack contains summary metrics and notes, not source rows.
- This static release does **not** provide multi-user accounts, shared permissions, live comments or cross-device synchronisation. Those require a shared backend and authentication; the share-pack export is the current collaboration hand-off.

## Sample data
See `sample-data/`:
- `Sales_Q1.xlsx` — two worksheets.
- `Sales_March.csv` and `Sales_April.csv` — recurring exports with varied header casing.
- `Parent_Customers.csv` + `Filtered_Orders.csv` — example parent-key label recovery.
- `Parent_Products.csv` + `Filtered_Product_Sales.csv` — example SKU label recovery.
- `Hierarchical_Report.csv` — example fill-down labels.

## Technology
HTML, CSS, vanilla JavaScript, SheetJS and Chart.js. SheetJS and Chart.js are loaded from public CDNs, so an internet connection is required. No server-side runtime or paid hosting service is required.

## Repository structure
- `analytics/index.html` — small loader page.
- `analytics/bundle/` — compressed app payload in text-safe chunks.
- `analytics/sample-data/` — demo workbooks and CSVs.
- `analytics/README.md` — this documentation.
