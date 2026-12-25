# Ahmad Zaini Tholabi

**Python Automation & Data Reconciliation Engineer**

I build automation for messy operational and payment data — reconciling bank, e-wallet, and settlement records against sales data, validating totals before anything is posted, and producing reports that show exactly what matched, what did not, and why.

My day-to-day work is in operations analysis and data reconciliation, where a wrong mapping or a duplicated row is not a cosmetic bug. It is money in the wrong place. That is the standard I build to.

## What I build

- **Payment reconciliation automation** — matching settlement and bank mutation files against transaction and sales records, with discrepancy and duplicate reports
- **Excel and Google Sheets automation** — cleaning, mapping, and validating operational data with Python instead of manual copy-paste
- **Report generators** — turning raw exports into structured, print-ready Excel reports with consistent formulas and totals
- **Data validation pipelines** — schema checks, control totals, and audit logs so bad input fails loudly instead of silently corrupting a report
- **API and file integrations** — pulling data from APIs and structured files into spreadsheets and internal workflows

## How I work

- **Validation before output.** Control totals and gate checks run first; if the numbers do not reconcile, the process stops and says so.
- **Duplicates are treated as defects.** Idempotency checks and run ledgers prevent the same record from being processed twice.
- **Every run leaves a trail.** Audit logs record what was processed, what was skipped, and what needs manual review.
- **Confidential data stays confidential.** Professional reconciliation work is private by necessity. Public demos in this account use synthetic data only.

## Public work

- **[payment-reconciliation-demo](https://github.com/zainitholabi/payment-reconciliation-demo)** — sales-vs-settlement reconciliation engine on synthetic data: control-total gate, duplicate detection, late-settlement tracking, and a formatted Excel exception report, with tests.
- **[Project-Analisis-Data](https://github.com/zainitholabi/Project-Analisis-Data)** — exploratory analysis of a public e-commerce dataset with a Streamlit dashboard: data cleaning, aggregation, and visualization in Python.

The professional systems behind the demo — daily settlement processing, merchant mapping, and audit tooling — cannot be published, so the demo is rebuilt from scratch on dummy data.

## Tech stack

- **Core:** Python, pandas, openpyxl, SQL
- **Spreadsheets:** Microsoft Excel, Google Sheets (gspread)
- **Automation:** REST APIs, Playwright, scheduled jobs
- **Analysis & dashboards:** Jupyter, Streamlit
- **Also working with:** TypeScript, Git, VS Code

## Background

- Operations Analyst — data reconciliation for payment and settlement operations
- S.Kom, Informatics (Data Science), Universitas Kristen Satya Wacana, 2025
- Previously: data analyst intern and AI research assistant intern

## Contact

Open to small, well-scoped automation and reconciliation projects.

- LinkedIn: [linkedin.com/in/zainitholabi](https://linkedin.com/in/zainitholabi)
