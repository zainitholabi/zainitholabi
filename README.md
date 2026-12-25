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

## Portfolio overview

Every service above has a runnable public demo behind it. All demos use
synthetic data only — the professional systems they are modeled on (daily
settlement processing, merchant mapping, audit tooling) cannot be published,
so each demo is rebuilt from scratch on dummy data, with tests.

```mermaid
flowchart LR
    subgraph Services["What I build"]
        S1["Payment reconciliation"]
        S2["Excel report automation"]
        S3["API / file integrations"]
        S4["Data validation pipelines"]
        S5["Data analysis & dashboards"]
    end
    subgraph Proof["Public proof — click a box"]
        P1["payment-reconciliation-demo"]
        P2["excel-report-automation"]
        P3["api-to-spreadsheet-pipeline"]
        P4["data-quality-validator"]
        P5["Project-Analisis-Data"]
    end
    S1 --> P1
    S2 --> P2
    S3 --> P3
    S4 --> P4
    S5 --> P5
    click P1 "https://github.com/zainitholabi/payment-reconciliation-demo"
    click P2 "https://github.com/zainitholabi/excel-report-automation"
    click P3 "https://github.com/zainitholabi/api-to-spreadsheet-pipeline"
    click P4 "https://github.com/zainitholabi/data-quality-validator"
    click P5 "https://github.com/zainitholabi/Project-Analisis-Data"
```

| Project | What it proves | Stack |
|---|---|---|
| **[payment-reconciliation-demo](https://github.com/zainitholabi/payment-reconciliation-demo)** | Sales-vs-settlement matching: control-total gate, duplicate detection, late-settlement tracking, Excel exception report | Python, pandas, openpyxl |
| **[excel-report-automation](https://github.com/zainitholabi/excel-report-automation)** | Raw CSV to formatted multi-sheet Excel report with native chart, conditional formatting, and totals that must tie back to source | Python, pandas, openpyxl |
| **[api-to-spreadsheet-pipeline](https://github.com/zainitholabi/api-to-spreadsheet-pipeline)** | JSON flattening, schema validation, latest-wins deduplication, quarantine with reasons, idempotent runs with audit log | Python (stdlib-first), openpyxl |
| **[data-quality-validator](https://github.com/zainitholabi/data-quality-validator)** | Declarative JSON validation rules, Excel exception report, exit codes that gate an automation pipeline | Python, openpyxl |
| **[Project-Analisis-Data](https://github.com/zainitholabi/Project-Analisis-Data)** | Exploratory analysis of the public Brazilian Olist e-commerce dataset with a Streamlit dashboard | Python, pandas, Streamlit |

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
