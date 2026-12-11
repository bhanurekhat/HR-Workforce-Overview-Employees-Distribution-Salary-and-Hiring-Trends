# HR Workforce Analysis Dashboard

## Overview
An interactive workforce analysis project built with Power BI and Excel. The report explores employee distribution, hiring trends, salary patterns, experience and department performance.

## Tools
- Microsoft Power BI
- DAX measures
- Excel formulas and PivotTables

## Power BI report pages
1. **HR Workforce Overview** — employee count, average and median salary, average experience, department and city distribution, hires by year.
2. **Salary & Experience** — average salary, median salary, average salary excluding outlier, salary by experience band and salary-versus-experience scatter plot.
3. **Department & Performance** — department-level salary and rating comparisons with a summary table.

## Data model
The screenshots show two tables: `employees_clean` and `calendar`, with a one-to-many relationship. The exact relationship columns and filter direction should be documented after checking the relationship properties in Power BI.

## Excel analysis
The workbook includes an employee summary, department and rating PivotTable-style summaries, a join-date count summary, department share summary and a rating-to-bonus lookup table. Visible formula-driven fields include hire year, bonus percentage, salary variance, experience variance, bonus amount, first name and last name.

## Measures visible in Power BI
- Average Age
- Average Experience
- Average Rating
- Average Salary
- Average Salary Exc Outlier
- Employees with Salary
- Hires

The model pane indicates 9 measures total; only the names legible in the supplied screenshots are listed above.

## Validation required before publishing
The Power BI overview displays 200 employees. The Excel source sheet contains 201 non-empty employee IDs. The Excel department summary shows Sales = 65, while the Power BI chart appears to show Sales = 64. The Excel salary field has 199 non-empty values and includes a maximum of 5,200,000. Reconcile the cleaned Power BI data with the Excel source before publishing final totals.

## Repository contents to add
- `HR_Workforce_Analysis.pbix`
- `employees.xlsx` (sanitized and approved for public sharing)
- Dashboard screenshots
- `HR_Workforce_Analysis_Technical_Documentation.pdf`
- `HR_Workforce_Analysis_Executive_Summary.pdf`

> Privacy: Do not publish employee names or identifiable row-level data. Use aggregated screenshots and a sanitized sample dataset.
