# Awesome-Financial-Reporting

# Top Financial Reporting Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Management & Board Reporting Packs, P&L / Balance Sheet / Cash-Flow Statements, Multi-Entity Consolidation & Variance Analysis, BI-as-Code & Semantic Metric Layers, Self-Service Financial BI & Open-Source Accounting Suites*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Reporting**. These reporting suites, BI-as-Code frameworks, semantic metric layers, and double-entry accounting platforms connect to General Ledgers, ERPs, and payment feeds—generating audit-ready Profit & Loss, Balance Sheet, Cash Flow, budget-vs-actual variance, and multi-entity consolidated board packs.

**Examples** include Xero Reporting, Fathom, Spotlight Reporting, Syft Analytics (Xero), Datarails, Jirav, Cube Cloud, Intuit QuickBooks Online Reporting, Sage Intacct Reporting, and Microsoft Power BI (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship BI-as-Code & paginated report generators (Evidence, Carbone, JasperReports, Gotenberg, WeasyPrint), self-service BI & executive dashboard platforms (Apache Superset, Metabase, Frappe Insights, Lightdash, Redash), semantic metric & spreadsheet bridges (Cube, dbt Core, Grist, xlwings, Univer), and double-entry ERP/accounting platforms (ERPNext, Odoo Community, Akaunting, Bigcapital, LedgerSMB, hledger/Beancount) — ideal for CFOs, financial controllers, chartered accountants, FP&A leads, and BI engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Xero Reporting](https://xero.com)**  
  Cloud accounting reporting suite featuring customizable Profit & Loss, Balance Sheet, Cash Summary, budget variance tracking, and real-time advisor collaboration.

- **[Fathom](https://fathomhq.com)**  
  Financial analysis, management reporting, cash-flow forecasting, and multi-entity consolidation platform integrating natively with Xero, QuickBooks, MYOB, and Excel spreadsheets.

- **[Spotlight Reporting](https://spotlightreporting.com)**  
  Cloud financial reporting, multi-entity consolidation, and three-way forecasting suite built for CFOs and accounting firms using Xero, QuickBooks, Sage, and custom executive board packs.

- **[Syft Analytics (by Xero)](https://syftanalytics.com)**  
  Interactive financial reporting, multi-currency consolidation, and benchmarking platform transforming Xero, QuickBooks, and Sage ledger data into visual management reports.

- **[Datarails](https://datarails.com)**  
  Excel-native FP&A and financial reporting solution automating ERP/CRM data consolidation, variance analysis, and interactive web dashboards while preserving native Excel models.

- **[Jirav](https://jirav.com)**  
  All-in-one FP&A and financial reporting software uniting driver-based financial modeling, workforce planning, three-statement reporting, and executive KPI dashboards.

- **[Cube Cloud](https://cube.dev)**  
  Universal semantic layer and FP&A reporting hub featuring native Excel and Google Sheets add-ins (`Cube for Excel`) that sync governed warehouse metrics and dimensional rollups bi-directionally.

- **[Intuit QuickBooks Online Reporting](https://intuit.com)**  
  Built-in cloud financial reporting and Spreadsheet Sync engine generating P&L, Balance Sheet, Statement of Cash Flows, AR/AP aging, and live Excel-linked management reports.

- **[Sage Intacct Reporting](https://sage.com)**  
  Cloud financial management and multi-dimensional General Ledger reporting platform delivering continuous multi-entity consolidation, custom report writers, and real-time CFO dashboards.

- **[Microsoft Power BI](https://microsoft.com)**  
  Enterprise Business Intelligence platform offering DAX financial modeling, Power Query ETL, paginated financial statements, and live Analyze-in-Excel connectivity.

## Open-Source GitHub Projects

- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  
  Flagship open-source Business Intelligence-as-Code framework building interactive, audit-ready financial management packs and board reports using Markdown and SQL over DuckDB, PostgreSQL, or Snowflake.

- **[Apache Superset (`apache/superset`)](https://github.com)**  
  Enterprise-grade open-source Business Intelligence and reporting platform offering 40+ visualization types, SQL Lab, RBAC/row-level security, scheduled email/Slack reports, and high-concurrency caching.

- **[Metabase (`metabase/metabase`)](https://github.com)**  
  User-friendly open-source BI and financial reporting platform empowering finance and business teams to build drill-down financial dashboards and schedule automated `.xlsx`, CSV, and PDF report subscriptions.

- **[ERPNext (`frappe/erpnext` - Financial Statements & Multi-Company Consolidation)](https://github.com)**  
  Comprehensive 100% open-source enterprise ERP featuring built-in Trial Balance, Profit & Loss, Balance Sheet, Cash Flow, Accounts Receivable/Payable aging, multi-company consolidation, and regional tax/e-invoicing reports.

- **[Odoo Community Edition (`odoo/odoo` - Double-Entry Accounting & Spreadsheet Reports)](https://github.com)**  
  Modular open-source business suite uniting double-entry accounting, multi-currency journals, analytic cost-center reporting, and native live spreadsheet cells linked to General Ledger balances.

- **[Cube (`cube-js/cube`)](https://github.com)**  
  Leading open-source universal semantic layer and headless BI engine providing centralized financial KPI definitions, pre-aggregations, row-level security, and SQL/REST/GraphQL APIs.

- **[Lightdash (`lightdash/lightdash`)](https://github.com)**  
  Modern open-source Looker alternative built natively on `dbt`—exposing governed `dbt` semantic models, dimensions, and financial metrics as self-service BI explorations and scheduled reports.

- **[Frappe Insights (`frappe/insights`)](https://github.com)**  
  Modern open-source BI and visual query builder pairing natively with `ERPNext` and SQL databases to build drill-down P&L, cash-flow, aging receivable, and gross-margin reports.

- **[Akaunting (`akaunting/akaunting`) & Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  
  Modern, self-hosted open-source double-entry accounting platforms built with Laravel/Vue and TypeScript/React providing real-time P&L, Balance Sheet, Cash Flow, and tax summary reports.

- **[hledger (`simonmichael/hledger`) & Beancount (`beancount/beancount` with Fava)](https://github.com)**  
  Auditable, Git-versioned open-source Plain Text Accounting engines generating instant multi-period Income Statements, Balance Sheets, Cash Flow reports, and interactive `Fava` web dashboards.

- **[LedgerSMB (`ledgersmb/LedgerSMB`)](https://github.com)**  
  Mature, strictly auditable open-source double-entry accounting and ERP system backed by PostgreSQL enforcing separation of duties, immutable posted transactions, and multi-currency reporting.

- **[Grist (`gristlabs/grist-core`) & Univer (`dream-num/univer`)](https://github.com)**  
  Modern open-source relational spreadsheet-database hybrid and enterprise spreadsheet engine combining Excel-compatible and Python formulas, pivot tables, granular ACLs, and dynamic financial reporting.

- **[xlwings (`xlwings/xlwings`) & OpenPyXL (`openpyxl`)](https://github.com)**  
  Essential open-source Python libraries bridging Microsoft Excel workbooks with live ERP/SQL databases and generating formatted multi-tab `.xlsx` board packs with dynamic formulas and charts.

- **[Carbone (`carboneio/carbone`) & JasperReports (`TIBCOSoftware/jasperreports`)](https://github.com)**  
  Enterprise-grade open-source template-based document and paginated report generators converting JSON financial data into pixel-perfect PDF, DOCX, and XLSX statements and invoices.

- **[Gotenberg (`gotenberg/gotenberg`) & WeasyPrint (`Kozea/WeasyPrint`)](https://github.com)**  
  High-reliability open-source HTML/CSS-to-PDF rendering engines ideal for turning live web financial dashboards and Markdown management packs into crisp, board-ready archival PDFs.

- **[Airbyte (`airbytehq/airbyte`) & dlt (`dlt-hub/dlt`)](https://github.com)**  
  Leading open-source ELT data ingestion platforms automatically syncing Xero, QuickBooks, NetSuite, Stripe, Salesforce, and PostgreSQL ledgers into analytical reporting databases.

- **[dbt Core (`dbt-labs/dbt-core`) & DuckDB (`duckdb/duckdb`)](https://github.com)**  
  Industry-standard open-source SQL transformation and in-process analytical database engines codifying GAAP/IFRS Chart of Accounts rollups, intercompany eliminations, and SaaS KPIs in Git.

- **[Arelle (`Arelle/Arelle`)](https://github.com)**  
  Premier open-source XBRL and iXBRL validation and reporting engine written in Python used by regulators and enterprises to validate SEC, ESEF, and statutory financial disclosures.

- **[Redash (`getredash/redash`) & Wren AI (`Canner/WrenAI`)](https://github.com)**
