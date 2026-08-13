# HR Employee Analytics Dashboard

An interactive Excel dashboard analyzing headcount, compensation, and tenure across a 1,000-employee dataset. Built to demonstrate a full analyst workflow: auditing and cleaning messy source data, structuring it for reliable analysis, and layering in lookup-driven tools that let a user explore the data directly rather than just read static charts.

![Dashboard](images/dashboard.png)

## Overview

The source data arrived with real quality issues — missing values, inconsistent formatting, dates stored as text, and no unique identifier — all documented and resolved before any analysis began. The cleaned dataset then feeds a five-tab workbook:

- **Read Me** – documentation of the cleaning rules applied, so the process is fully auditable
- **Data** – the full 1,000-row employee table, structured as an Excel Table with calculated fields (bonus amount, total compensation, years of service, salary band)
- **Lookup** – reference tables for salary bands and team lists, plus three interactive panels: an employee finder, team quick-stats, and a top-10 earners list
- **Pivots** – four formula-driven summary tables (headcount and pay by team, team × gender breakdown, salary band distribution, senior management split)
- **Dashboard** – six KPI cards and five charts summarizing the organization at a glance

## Key Findings

- 1,000 employees across 11 teams, with total payroll of $90.66M and total compensation (including bonuses) of $99.85M.
- Average salary of $90,662 and average bonus of 10.2%, with average tenure of 27.7 years.
- 468 employees (46.8%) hold senior management status.
- Gender split: 431 female, 424 male, 145 not specified in the source data.
- Client Services is the largest team by headcount; 43 employees had no team recorded in the raw data and were explicitly labeled "Unassigned" rather than dropped, so every row remains visible and accounted for.

## Interactive Features

Beyond the static dashboard, the workbook includes three lookup-driven panels for exploring individual records:

- **Employee Finder** – select any Employee ID from a dropdown to instantly pull that employee's full profile, salary rank, and how their pay compares to the company average
- **Team Quick Stats** – select a team to see its headcount, total and average salary, salary range, and share of total payroll
- **Top 10 Earners** – a ranked list of the highest-paid employees, built dynamically off the live data

## Tools Used

Excel — Excel Tables with structured references, VLOOKUP/XLOOKUP/INDEX-MATCH, SUMIFS/COUNTIFS/AVERAGEIFS, data validation dropdowns, conditional formatting, and native charts.

## Files

- `employees.csv` – raw dataset
- `HR_Employee_Dashboard.xlsx` – the full dashboard workbook

## Notes

All summary totals were reconciled back to the full 1,000-row count (by team, gender, salary band, and management status) to confirm the underlying formulas were correct before publishing the dashboard.
