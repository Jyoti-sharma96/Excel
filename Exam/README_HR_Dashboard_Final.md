# HR Analytics Dashboard - Final Workbook

**File:** `HR_Dashboard_Final.xlsx`  |  **Source data:** `HRDataset_v14.csv`  |  **Currency:** Indian Rupees (₹)  |  **Built for:** Excel desktop (2013 or later)

An interactive HR analytics workbook. It starts from a raw 311-employee dataset and ends with a cleaned data table, formula-based analysis, native PivotTables with slicers and a timeline, and a filter-driven dashboard.

---

## 1. Contents

1. [At a glance](#2-at-a-glance)
2. [Sheet guide](#3-sheet-guide)
3. [How the data flows](#4-how-the-data-flows)

4. [Dashboard](#5-dashboard)
5. [Native pivots, slicers and timeline (`pivot tables` sheet)](#6-native-pivots-slicers-and-timeline-pivot-tables-sheet)
6. [Formula-based pivot summaries (`Pivot_Analysis`)](#7-formula-based-pivot-summaries-pivot_analysis)
7. [Formula_Lab](#8-formula_lab)
8. [Data preparation](#9-data-preparation)
9. [Clean_Data columns](#10-clean_data-columns)
10. [Lookups and assumptions](#11-lookups-and-assumptions)
11. [Named ranges](#12-named-ranges)
12. [How to use it](#13-how-to-use-it)
13. [Key results](#14-key-results)
14. [Known issues and suggested fixes](#15-known-issues-and-suggested-fixes)
15. [Limitations](#16-limitations)

---

## 2. At a glance

| Item | Count |
|---|---|
| Sheets | 8 |
| Employees (rows) | 311 |
| Raw columns / cleaned columns | 36 / 40 (28 kept + 12 calculated) |
| Native PivotTables | 4 |
| Slicers | 4 (EmpID, EmploymentStatus, PerformanceScore, Sex) |
| Timelines | 1 (DateofHire) |
| Dashboard charts | 8 |
| Dashboard KPI cards | 8 |
| Dashboard dropdown filters | 6 |
| Formula-based summary tables | 7 |
| Formula errors | 0 |

**Two separate filter systems**

- **Yellow dropdowns on `Dashboard`** drive the KPI cards and the 8 charts through formulas.
- **Slicers and the timeline on `pivot tables`** drive the 4 native PivotTables only.

---

## 3. Sheet guide

| # | Sheet | What it holds |
|---|---|---|
| 1 | `Dashboard` | 6 dropdown filters, 8 KPI cards, 8 charts |
| 2 | `Pivot_Analysis` | 7 formula-driven summary tables using the full dataset |
| 3 | `pivot tables` | 4 native PivotTables, 4 slicers, 1 timeline |
| 4 | `Formula_Lab` | Employee lookup card, two-way lookup, raise simulator, risk summary |
| 5 | `Clean_Data` | Cleaned Excel Table `tblHR` (311 rows x 40 columns) |
| 6 | `Raw_Data` | The original CSV, unchanged (311 rows x 36 columns) |
| 7 | `Lookups` | Assumptions, salary bands, dropdown lists |
| 8 | `Dash_Calc` | Calculation engine behind the dashboard charts. Do not edit |

---

## 4. How the data flows

```
Raw_Data  ->  (cleaning)  ->  Clean_Data  (table tblHR)
                                   |
        +--------------------------+---------------------------+
        |                          |                           |
  Pivot_Analysis            Dash_Calc (reads           Data Model (Power Pivot)
  Formula_Lab               In_Filter = 1)                     |
  (formulas)                       |                    pivot tables sheet
                              Dashboard                (4 pivots + slicers + timeline)
```

- `Clean_Data` is the single source of truth for everything.
- The native pivots read `tblHR` through the workbook's **Data Model**, not through a normal pivot cache. This is why one slicer can control all four pivots.

---

## 5. Dashboard

### Filters (yellow cells, row 5)

| Filter | Cell | Options |
|---|---|---|
| Department | B5 | All, Production, IT/IS, Sales, Software Engineering, Admin Offices, Executive Office |
| Gender | D5 | All, Female, Male |
| Employment Status | F5 | All, Active, Voluntarily Terminated, Terminated for Cause |
| Performance | H5 | All, Exceeds, Fully Meets, Needs Improvement, PIP |
| Hired From (Year) | J5 | 2006 to 2018 |
| Hired To (Year) | L5 | 2006 to 2018 |

Filters combine with AND logic. The year pair works as a timeline over hire date. Defaults are All / All / All / All / 2006 / 2018.

### KPI cards (row 8)

Headcount, Active, Attrition, Average Salary, Active Payroll, Engagement, Satisfaction, Average Tenure. With no filters applied they show 311, 207, 33.4%, ₹69,021, ₹14,633,665, 4.11, 3.89 and 4.8 years.

Conditional colours: attrition turns red at 40% or more and green under 25%; engagement turns red under 3.5.

### Charts

| # | Chart | Type |
|---|---|---|
| 1 | Headcount by Department | Bar |
| 2 | Performance Score Mix | Doughnut |
| 3 | Timeline: Hires vs Exits by Year | Line |
| 4 | Average Salary by Department | Column |
| 5 | Engagement vs Satisfaction by Department | Clustered column (1-5) |
| 6 | Employees by Recruitment Source | Bar |
| 7 | Top Exit Reasons | Bar |
| 8 | Employees by Salary Band | Column |

### How the filters work

1. `Clean_Data!In_Filter` returns 1 when a row passes every dropdown, otherwise 0.
2. `Dash_Calc` aggregates only the rows where `In_Filter = 1`.
3. The KPI cards and charts read from `Dash_Calc`, so they update as soon as a dropdown changes.

---

## 6. Native pivots, slicers and timeline (`pivot tables` sheet)

### PivotTables

All four are built from the Data Model table `tblHR`.

| Section title on sheet | Internal pivot name | Location | Rows | Columns | Values |
|---|---|---|---|---|---|
| 1. Pvt_Dept_Performance | PivotTable1 | A3:K12 | Department | PerformanceScore | Count of EmpID; Average of Salary |
| 2. pvt_Source_Attrition | PivotTable5 | A18:E29 | RecruitmentSource | EmploymentStatus | Count of EmpID shown as % of Row Total |
| 3. Pvt_Manager_team | PivotTable6 | A35:D57 | ManagerName | none | Count of EmpID; Average of EngagementSurvey; Average of Perf_Score_Num |
| 4. pvt_HireYear_Trend | PivotTable7 | F35:H49 | Hire_Year | none | Count of EmpID; Average of Salary |

### Slicers

| Slicer | Field | Connected to |
|---|---|---|
| EmpID | tblHR[EmpID] | All 4 pivots |
| EmploymentStatus | tblHR[EmploymentStatus] | All 4 pivots |
| PerformanceScore | tblHR[PerformanceScore] | All 4 pivots |
| Sex | tblHR[Sex] | All 4 pivots |

### Timeline

| Timeline | Field | Level | Connected to |
|---|---|---|---|
| DateofHire | tblHR[DateofHire] | Years | All 4 pivots |

### Using them

- Click a slicer button to filter all four pivots. Hold Ctrl to select several buttons.
- Click the funnel-with-X icon in a slicer's corner to clear it.
- Drag across the timeline to restrict hires to a date range. The drop-down at its top right switches between Years, Quarters and Months.
- After the data changes, use Data > Refresh All.

---

## 7. Formula-based pivot summaries (`Pivot_Analysis`)

Seven tables built with `COUNTIFS`, `SUMIFS` and `AVERAGEIFS`. They recalculate automatically, use the full dataset, and do not respond to the dashboard filters or the slicers. They are not PivotTable objects.

| # | Table | Shows |
|---|---|---|
| 1 | Department summary | Headcount, active, exited, attrition %, average salary, active payroll, engagement, absences |
| 2 | Department x Performance | Cross-tab of headcount by performance score, plus % Exceeds |
| 3 | Recruitment source effectiveness | Hires, exits, attrition %, salary, engagement, performance |
| 4 | Manager scorecard | Team size, attrition, salary, engagement, performance |
| 5 | Hiring trend by year | Hires, still active, retention %, average salary |
| 6 | Pay equity | Average salary by department and gender, with gap % |
| 7 | Diversity snapshot | Headcount, share of workforce, salary, attrition by race |

Conditional formatting used: data bars, colour scales and icon sets.

---

## 8. Formula_Lab

| Section | Content |
|---|---|
| A. Employee lookup card | Choose an EmpID (cell C4, dropdown). Shows name, department, position, manager, hire date, tenure, salary, department average, compa-ratio, salary rank within department, performance, planned raise %, proposed salary, engagement/satisfaction, risk flag and a recommended action |
| B. Two-way lookup | Choose a department and a performance score. `INDEX`-`MATCH`-`MATCH` reads the count and share from the Department x Performance table on `Pivot_Analysis` |
| C. Raise budget simulator | Active headcount, payroll, raise % and cost by performance group, checked against a budget cap |
| D. Retention-risk summary | Counts of High, Medium and Low risk among active employees |
| E. Formula reference | Where each technique is used |

> Section B reads from `Pivot_Analysis`. Do not delete or move that sheet's Department x Performance table.

### Techniques used

`VLOOKUP`, `VLOOKUP` + `MATCH`, `INDEX`-`MATCH`, two-way `INDEX`-`MATCH`-`MATCH`, nested `IF`, `IF` with `AND` / `OR`, `COUNTIFS`, `SUMIFS`, `AVERAGEIFS`, `IFERROR`, `TEXT`, and named ranges.

### Risk flag logic (active employees only)

| Flag | Rule |
|---|---|
| High | Compa-ratio < 0.90 **and** satisfaction < 3 |
| Medium | Any one of: compa-ratio < 0.90, satisfaction < 3, engagement < 3 |
| Low | None of the above |
| Left | Employment status is not Active |

Compa-ratio = employee salary divided by the average salary of their department.

---

## 9. Data preparation

| Issue | Column(s) | Records | Action |
|---|---|---|---|
| Exact duplicate rows | All | 0 | None found |
| Duplicate EmpID | EmpID | 0 | None found |
| Leading/trailing spaces | Employee_Name | 70 | Trimmed |
| Leading/trailing spaces | Department | 209 | Trimmed |
| Leading/trailing spaces | Sex | 135 | Trimmed; M/F recoded to Male/Female |
| Leading/trailing spaces | Position | 1 | Trimmed |
| Missing ManagerID | ManagerID | 8 | Filled from ManagerName (all Webster Butler, ID 39) |
| Blank DateofTermination | DateofTermination | 207 | Left blank on purpose: employees are Active |
| Dates stored as text | DOB, DateofHire, DateofTermination, LastPerformanceReview_Date | 1,037 | Converted to real dates |
| Two-digit birth years read as 20xx | DOB | 42 | Shifted back 100 years |
| Zip codes lost leading zero | Zip | 287 | Padded to 5 characters, stored as text |
| Lower-case first letter | TermReason | 82 | First letter capitalised |
| Redundant ID-coded columns | MarriedID, MaritalStatusID, GenderID, EmpStatusID, DeptID, PerfScoreID, PositionID, Termd | 8 columns | Dropped |
| Salary outlier (₹250,000) | Salary | 1 | Kept: valid executive salary |
| One manager name, two ManagerIDs | ManagerName | 2 | Kept; analysis groups by name |

> This version of the workbook does not include the separate `README` and `Cleaning_Log` sheets that came with the earlier file. This table is the record of the cleaning.

---

## 10. Clean_Data columns

### Calculated columns (green headers)

| Column | Definition |
|---|---|
| `Age` | Whole years from DOB to the as-of date |
| `Tenure_Yrs` | Years from hire to exit (or to the as-of date if active) |
| `Hire_Year` | Year of hire |
| `Term_Year` | Year of exit; blank if active |
| `Is_Active` | 1 if Active, else 0 |
| `Perf_Score_Num` | VLOOKUP: Exceeds 4, Fully Meets 3, Needs Improvement 2, PIP 1 |
| `Salary_Band` | INDEX-MATCH on the salary bands in `Lookups` |
| `Tenure_Band` | Nested IF: under 2, 2-5, 5-10, 10+ years |
| `Dept_Avg_Salary` | Average salary of the employee's department |
| `Compa_Ratio` | Salary divided by `Dept_Avg_Salary` |
| `Risk_Flag` | High / Medium / Low / Left |
| `In_Filter` | 1 if the row passes every dashboard dropdown |

### Source columns kept (28)

`EmpID`, `Employee_Name`, `Sex`, `DOB`, `MaritalDesc`, `CitizenDesc`, `RaceDesc`, `HispanicLatino`, `State`, `Zip`, `Department`, `Position`, `ManagerName`, `ManagerID`, `RecruitmentSource`, `DateofHire`, `DateofTermination`, `TermReason`, `EmploymentStatus`, `PerformanceScore`, `EngagementSurvey`, `EmpSatisfaction`, `SpecialProjectsCount`, `LastPerformanceReview_Date`, `DaysLateLast30`, `Absences`, `Salary`, `FromDiversityJobFair`.

---

## 11. Lookups and assumptions

Blue font marks an editable input. Changing these updates `Clean_Data`, `Formula_Lab` and the dashboard.

| Assumption | Value |
|---|---|
| As-of date | Latest date in the data: 28 Feb 2019 (formula) |
| Raise %: Exceeds / Fully Meets / Needs Improvement / PIP | 5% / 3% / 1% / 0% |
| Salary band cut-offs | ₹0, 50K, 60K, 70K, 90K, 120K |
| Tenure cut-offs | 2, 5, 10 years |
| Compa-ratio risk threshold | 0.90 |
| Satisfaction risk threshold | 3 |
| Engagement risk threshold | 3 |
| Raise budget cap | 2.5% of active payroll |

---

## 12. Named ranges

| Pattern | Meaning | Examples |
|---|---|---|
| `rng_*` | A `Clean_Data` column | `rng_Salary`, `rng_Dept`, `rng_Filter` |
| `f*` | A dashboard filter cell | `fDept`, `fGender`, `fStatus`, `fPerf`, `fFrom`, `fTo` |
| `thr*`, `tenCut*`, `raiseCap` | An assumption | `thrCompa`, `thrSat`, `thrEng`, `tenCut1` |
| `lst*` | A dropdown list | `lstDept`, `lstYear` |
| `PerfTable`, `BandMin`, `BandLabel` | Lookup tables | |
| `AsOfDate` | As-of date | |
| `rng_Table`, `rng_Header` | The full table body and its header row | |

Excel also created `Slicer_*` and `Timeline_DateofHire` names for the slicer caches.

---

## 13. How to use it

1. **Explore the dashboard.** Open `Dashboard`, change the yellow dropdowns and watch the KPI cards and charts update. To reset, set the four text filters to All and the years to 2006 and 2018.
2. **Explore the native pivots.** Open `pivot tables` and click the slicers or drag across the timeline.
3. **Look up one employee.** On `Formula_Lab`, choose an EmpID in C4.
4. **Test a raise plan.** Change the raise % or budget cap in `Lookups` and read the result in `Formula_Lab` section C.
5. **Refresh after editing data.** Edit `Clean_Data`, then use Data > Refresh All so the native pivots update. The formula-based sheets update on their own.

---

## 14. Key results

*Figures in ₹, as of 28 Feb 2019.*

**Workforce**

- 311 employees: 207 active, 104 exited (33.4% attrition).
- Average salary ₹69,021; active payroll ₹14,633,665.
- Engagement 4.11 and satisfaction 3.89 out of 5; average tenure 4.8 years.
- Performance: 243 Fully Meets, 37 Exceeds, 18 Needs Improvement, 13 PIP.

**Departments**

- Production is 209 of 311 employees (67%), with 39.7% attrition.
- IT/IS has the highest average salary among multi-person departments (₹97,065) with 20.0% attrition.
- Sales has the lowest attrition (16.1%) and the lowest engagement (3.82).
- Software Engineering (11 people) and Executive Office (1 person) are too small for stable percentages.

**Recruitment sources** (from the `pvt_Source_Attrition` pivot, share of each source's hires who left)

- Google Search: 61.2% left. Diversity Job Fair: 55.2%. CareerBuilder: 47.8%.
- Indeed 24.1% and LinkedIn 23.7%, the two largest sources.
- Employee Referral 16.1%; Website 7.7% on only 13 hires.

**Pay**

- Women's average salary is 4.0% below men's overall. By department: IT/IS -4.5%, Admin Offices -3.5%, Production -1.4%, Sales +8.6%, Software Engineering +4.5%.

**Retention risk and raises**

- Of 207 active employees: 4 High risk, 68 Medium, 135 Low.
- The planned raises cost ₹460,134 (3.14% of active payroll), which is ₹94,292 over the default 2.5% cap.

---

## 15. Known issues and suggested fixes

These were found while reviewing the file. None stop it from working.

| Where | Issue | Fix |
|---|---|---|
| `pivot tables`, row headers of pivots 2, 3, 4 | The corner cell reads "Departments" but the rows are recruitment sources, managers and hire years | Click the cell and type the right label (Recruitment Source, Manager, Hire Year) |
| `pivot tables`, section titles | Inconsistent casing and a stray tab character ("Pvt_Dept_Performance", "pvt_Source_Attrition\t", "Pvt_Manager_team") | Retype the titles consistently in lower-case `pvt_` form |
| PivotTable names | The objects are still called PivotTable1, 5, 6, 7 | PivotTable Analyze > PivotTable Name |
| Slicer on EmpID | EmpID is a unique key, so the slicer has 311 buttons and filters to a single person | Delete it, or replace it with Department. Department is not currently a slicer |
| Sheet name `pivot tables` | Has a space, unlike the other sheets (`Pivot_Analysis`, `Formula_Lab`) | Rename to `Pivot_Native` |
| Pivot formatting | All four use the plain style PivotStyleLight16, and salary values are unformatted | Apply Pivot Style Medium 2 and Currency format with the ₹ symbol |
| Dashboard subtitle | The "Showing X of 311 employees" line (B3) and the tip line at the bottom are not in this version | Optional: restore them |
| Missing sheets | `README` and `Cleaning_Log` are not in this file | Optional: copy them in from the earlier HR_Dashboard_v1811.xlsx |

---

## 16. Limitations

| Topic | Note |
|---|---|
| Currency | Indian Rupees (₹), as specified. The values are those in the source file, not converted from another currency |
| As-of date | Age and tenure of active staff are measured to 28 Feb 2019, the latest date in the data, not today |
| Attrition | The share of employees whose status is not Active (voluntary plus for cause) |
| Timeline (dashboard) | Filters on hire year, so the Hires vs Exits chart shows only exits of people hired in the selected range |
| Two filter systems | The dashboard dropdowns do not drive the native pivots, and the slicers do not drive the dashboard charts |
| Data Model | The pivots depend on the workbook's Data Model, which needs Excel desktop on Windows (2013 or later). Excel for Mac, Excel for the web and Google Sheets may not display or refresh them |
| Google Sheets | Slicers, timelines, native pivots, data bars and icon sets do not carry over |
| Small groups | Percentages for Executive Office, Software Engineering and small recruitment sources are unstable |
| Number format | Standard comma grouping (14,633,665), not lakh/crore grouping |

---

*Describes `HR_Dashboard_Final.xlsx`. Data source: `HRDataset_v14.csv`.*
