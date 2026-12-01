# Automated Portfolio Status and Forecasting Pack

A sample portfolio reporting solution for a Mumbai-based analytics firm managing six concurrent data science projects.

## Project purpose
The pack standardises weekly project reporting and provides objective visibility of schedule, effort, cost, milestone and issue risks. It uses eight weeks of **synthetic demonstration data** and should not be interpreted as actual company performance.

## Repository contents
- `Project-Report/Internship_Project_Report.docx` — full internship project report.
- `Excel-Tracker/Portfolio_Tracker.xlsx` — project register, milestones, weekly history, issue log and quality checks.
- `Dashboard/Portfolio_Dashboard.xlsx` — dashboard workbook with portfolio KPIs, project RAG summary and charts.
- `Sample-Reports/Weekly_Status_Report.pdf` — example weekly report for the sample portfolio.
- `Documentation/Reporting_Rules.docx` — weekly reporting process and data rules.
- `Documentation/RAG_Definitions.docx` — measurable Green/Amber/Red thresholds.
- `Documentation/Training_Guide.docx` — quick instructions for project managers.
- `Screenshots/Dashboard.png` — static preview of the sample dashboard.

## Projects represented
The workbook includes six illustrative projects: Customer Churn Prediction, Retail Demand Forecasting, Fraud Detection, Customer Segmentation, Sales Forecasting, and NLP Feedback Analysis.

## Key capabilities
1. Structured tables for projects, milestones, weekly updates and issues.
2. Eight weeks of synthetic history with late and missing updates.
3. RAG rules based on schedule variance, effort burn, critical issues, milestone slippage and update freshness.
4. Data-quality checks for missing/stale updates, missing owners, invalid or duplicate entries.
5. Earned Value Management indicators: SV, CV, SPI, CPI and an indicative Estimate at Completion.
6. Portfolio dashboard and weekly reporting example.

## How to use
1. Open `Excel-Tracker/Portfolio_Tracker.xlsx` and review the `Read Me` and input sheets.
2. Update the project register, milestones, weekly status and issue log using the same project IDs.
3. Review the `Quality Checks` sheet before reporting.
4. Open `Dashboard/Portfolio_Dashboard.xlsx` and refresh/recalculate formulas in Excel.
5. Compare the dashboard with the sample weekly report and use the documentation to apply the same rules each week.

## RAG principle
The most severe triggered rule determines the project RAG. A critical issue, overdue milestone or stale/missing update must remain visible even if another metric is favourable. The thresholds are illustrative and should be approved by an organisation before operational use.

## Important notes
- All names, budgets, dates, owners and project progress are fictional synthetic examples.
- Forecasts are indicative and depend on baseline quality and the assumption that recent performance continues.
- The two-minute refresh and 100% overdue-update detection are acceptance targets to be tested in the intended Excel environment, not measured claims in this sample package.
- VBA macros are not embedded. An approved macro or Office Script can be added later for dated snapshots and PDF export.

## Suggested technologies
Microsoft Excel, Excel Tables, formulas, charts, data validation, Power Query (optional), VBA or Office Scripts (optional).

## Author
Sanjay Kumar V
