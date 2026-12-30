---
name: build-spreadsheet
description: Build an Excel file of Indonesian listed companies' financial data through your own platform-managed DataFinansial account connection. Use when the user wants a spreadsheet, Excel, a dataset, a balanced panel, or data for a financial model, SPSS, Stata, R or Python, for one company, a list, a sector or every covered company. Questions answered by a few figures belong to the other skills.
---

# Build a spreadsheet

Hand over a file the user can open, with an honest account of what it holds. Read [financial semantics](references/financial-semantics.md) before describing its columns, and [access and recovery](references/access-and-recovery.md) if a call fails.

1. Settle what decides the file: which companies, which fiscal years, and which columns must be filled. Take them from the request. Ask only when a missing choice would change the file, such as the years of a panel. Resolve company names to tickers with `search_companies`.
2. Choose the workbook. `companies` has one row per company and year and suits comparison, screening in Excel and statistics. `company` has one company's annual, quarterly and latest statement rows and suits a model of that company.
3. Call `export_spreadsheet`. Use `sector` or `subsector` with the Indonesian label; an unknown label returns the available ones, so pick the matching one and call again. For a balanced panel, set `from_year`, `to_year` and `complete_columns` with only the columns the analysis needs, because each extra column removes companies. A ratio such as `roa` stands for the amounts it is calculated from.
4. Read `selection` before answering. When far fewer companies stay than matched, find the cause: call again without `complete_columns` and compare each column's `filled` with `company_years`. Offer the shorter span or the column to drop. Never fill blanks, estimate them, or describe them as zero.

Banks and insurers print no single revenue row, so requiring `revenue`, `gross_profit`, `current_assets`, `current_liabilities` or `inventories` removes most of the financial sector.

## Answer

Lead with the link as Markdown, using the file name, and say when it expires. Then state in one short table: companies matched, companies included, years, rows, and the filled share of each column the user asked for. For a sample chosen by criteria, list the criteria and how many companies each version kept, since a paper or memo has to report that. Name tickers in `not_found`.

Mention what the user must know to use it: amounts are in the statement's own currency, brown headers are calculated by formulas in the file, share prices are year-end prices from annual reports and not adjusted for splits, and each row links to its report. State a figure from the file in chat only after checking it with the tools for that figure.

If the account lacks access, state the limit once and answer the supported part of the request. Do not rebuild the file from many smaller calls.

Examples:

- "Buatkan data panel sektor Energi 2021-2025 untuk ROA, DER, dan ukuran perusahaan." → `companies`, `sector` Energi, 2021 to 2025, `complete_columns` roa, liabilities_to_equity.
- "Give me an Excel model of TLKM." → `company`, `tickers` TLKM.
