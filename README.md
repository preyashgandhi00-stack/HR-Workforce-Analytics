# 👥 HR Workforce Analytics --- Power BI

> **Practical Report 4 (PR 4) \| Power BI \| Red & White Skill
> Education**\
> An end-to-end HR analytics solution for workforce composition,
> attrition, compensation, performance, hiring trends, and training
> investment.

![Power
BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-25%2B%20Measures-C0272D?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

------------------------------------------------------------------------

## 📌 Project Overview

**HR Workforce Analytics** is a three-page Power BI report that
transforms a multi-table HR dataset into decision-ready insights. It
combines employee master data with training, engagement, performance,
recruitment, and a custom date dimension.

### What this project demonstrates

-   Multi-table Power BI data modeling
-   Power Query cleaning and transformation
-   Row context vs filter context
-   Explicit DAX measures in a dedicated `_Measures` table
-   `CALCULATE`, `ALL`, `ALLEXCEPT`, `FILTER`, `DIVIDE`
-   `SWITCH`, `FORMAT`, `DATEDIFF`
-   `AVERAGEX` and `SUMX`
-   Department ranking with `RANKX`
-   `TOTALYTD`, `SAMEPERIODLASTYEAR`, `DATEADD`
-   Inactive date relationship activation with `USERELATIONSHIP`
-   Interactive KPIs, charts, tables, donuts and slicers
-   A consistent red/charcoal/white executive theme across all pages

------------------------------------------------------------------------

## 🎯 Business Questions

1.  How large is the workforce and how many employees are active?
2.  Which departments have the highest active headcount?
3.  What is the overall and YTD attrition rate?
4.  How is hiring changing compared with last year?
5.  How is the active workforce distributed by career level?
6.  Which departments have the highest average salaries?
7.  Which employees are above or below the company-wide average salary?
8.  Which departments receive the greatest training investment?
9.  What percentage of active employees are high performers?
10. How do slicers change HR KPIs through filter context?

------------------------------------------------------------------------

## 🗂️ Dataset

**Dataset:** *Employee / HR Dataset All in One --- Project Dataset*\
**Publisher:** Ravindra Singh Rana\
**Platform:** Kaggle\
**Volume:** 50,000+ rows across 5 CSV files\
**Employee joining/termination period:** 2018--2023\
**License:** Open Data Commons



  ---------------------------------------------------------------------------------------
  Source File                             Power BI Table          Purpose
  --------------------------------------- ----------------------- -----------------------
  `employee_data.csv`                     `EmployeeMaster`        Employee demographics,
                                                                  employment, salary and
                                                                  ratings

  `training_and_development_data.csv`     `Training`              Training programs,
                                                                  duration, outcomes and
                                                                  cost

  `employee_engagement_survey_data.csv`   `EngagementSurvey`      Engagement,
                                                                  satisfaction and
                                                                  work-life balance

  `performance_data.csv`                  `Performance`           Employee performance by
                                                                  year/quarter

  `recruitment_data.csv`                  `Recruitment`           Applicant/recruitment
                                                                  pipeline
  ---------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 🧹 Power Query Preparation

-   Renamed all five imported tables.
-   `DateOfJoining` → **Date**
-   `DateOfTermination` → **Date**
-   `Salary` → **Decimal Number**
-   `Current Employee Rating` → **Whole Number**
-   Trimmed `DepartmentType` to remove trailing spaces.
-   Created `DimDate`.
-   Created dedicated `_Measures` table.

### DimDate

The date table spans **01-Jan-2018 to 31-Dec-2024** with:

`Date` · `Year` · `Quarter` · `Month_Num` · `Month_Name` · `Weekday` ·
`Year_Quarter`

`Month_Name` is sorted by `Month_Num`.

------------------------------------------------------------------------

## 🔗 Data Model

``` mermaid
flowchart LR
    D[DimDate] -->|Active: Date to DateOfJoining| E[EmployeeMaster]
    D -.->|Inactive: Date to DateOfTermination| E
    E -->|1 : Many - Employee ID| T[Training]
    E -->|1 : Many - Employee ID| G[EngagementSurvey]
    E -->|1 : Many - Employee ID| P[Performance]
    R[Recruitment - Standalone]
    M[_Measures]
```

  ---------------------------------------------------------------------------------------------------------
  From                            To                                    Cardinality       Status
  ------------------------------- ------------------------------------- ----------------- -----------------
  `DimDate[Date]`                 `EmployeeMaster[DateOfJoining]`       1 : Many          **Active**

  `DimDate[Date]`                 `EmployeeMaster[DateOfTermination]`   1 : Many          **Inactive**

  `EmployeeMaster[Employee ID]`   `Training[Employee ID]`               1 : Many          Active

  `EmployeeMaster[Employee ID]`   `EngagementSurvey[Employee ID]`       1 : Many          Active

  `EmployeeMaster[Employee ID]`   `Performance[Employee ID]`            1 : Many          Active
  ---------------------------------------------------------------------------------------------------------

> `Recruitment` is intentionally standalone because applicants do not
> have an Employee ID.



------------------------------------------------------------------------

# 🧮 DAX Documentation

## Calculated Columns

### `Tenure_Years`

**Use:** Employee tenure. Active employees use today; others use
termination date.

``` dax
Tenure_Years =
VAR EndDate =
    IF(EmployeeMaster[EmployeeStatus] = "Active",
       TODAY(),
       EmployeeMaster[DateOfTermination])
RETURN
IF(ISBLANK(EndDate), BLANK(),
   DATEDIFF(EmployeeMaster[DateOfJoining], EndDate, YEAR))
```

### `Career_Level_Band`

``` dax
Career_Level_Band =
SWITCH(
    TRUE(),
    EmployeeMaster[Tenure_Years] < 2, "Entry Level",
    EmployeeMaster[Tenure_Years] < 5, "Mid Level",
    EmployeeMaster[Tenure_Years] < 8, "Senior Level",
    "Veteran"
)
```

> PR 4 requires tenure-based `SWITCH(TRUE())` classification but does
> not prescribe exact cut-offs; these are the practical ranges
> implemented in this report.

### `Full_Name`

``` dax
Full_Name =
EmployeeMaster[FirstName] & " " & EmployeeMaster[LastName]
```

### `Salary_Band`

``` dax
Salary_Band =
SWITCH(
    TRUE(),
    EmployeeMaster[Salary] >= 100000, "A",
    EmployeeMaster[Salary] >= 75000, "B",
    EmployeeMaster[Salary] >= 50000, "C",
    "D"
)
```

> The brief requires four bands with **A = highest**, but does not
> prescribe exact thresholds; these are the thresholds implemented in
> this report.

### `Is_Active`

``` dax
Is_Active =
IF(EmployeeMaster[EmployeeStatus] = "Active", 1, 0)
```

### `Performance_Label`

``` dax
Performance_Label =
SWITCH(
    EmployeeMaster[Current Employee Rating],
    1, "Poor",
    2, "Needs Improvement",
    3, "Meets Expectations",
    4, "Exceeds Expectations",
    5, "Outstanding",
    "Not Rated"
)
```

### `Salary_Formatted`

``` dax
Salary_Formatted =
FORMAT(EmployeeMaster[Salary], "$#,##0")
```

### `Days_Since_Hire`

``` dax
Days_Since_Hire =
DATEDIFF(EmployeeMaster[DateOfJoining], TODAY(), DAY)
```

### `Hire_Year_Month`

``` dax
Hire_Year_Month =
FORMAT(EmployeeMaster[DateOfJoining], "yyyy-MM")
```

### `Above_Avg_Salary_Flag`

``` dax
Above_Avg_Salary_Flag =
IF(
    EmployeeMaster[Salary] >
        CALCULATE([Avg_Salary], ALL(EmployeeMaster)),
    1,
    0
)
```

### `Salary_Avg_Status` --- Dashboard Helper

``` dax
Salary_Avg_Status =
IF(EmployeeMaster[Above_Avg_Salary_Flag] = 1,
   "Above Average",
   "Below Average")
```

------------------------------------------------------------------------

## Basic Measures

All explicit measures are stored in `_Measures`.

### `Total_Headcount`

``` dax
Total_Headcount = COUNTROWS(EmployeeMaster)
```

Baseline workforce count.

### `Active_Headcount`

``` dax
Active_Headcount =
CALCULATE(COUNTROWS(EmployeeMaster), EmployeeMaster[Is_Active] = 1)
```

### `Terminated_Count`

``` dax
Terminated_Count =
CALCULATE(COUNTROWS(EmployeeMaster), EmployeeMaster[Is_Active] = 0)
```

**Validation:** `Active_Headcount + Terminated_Count = Total_Headcount`.

### `Avg_Salary`

``` dax
Avg_Salary = AVERAGE(EmployeeMaster[Salary])
```

### `Total_Salary_Cost`

``` dax
Total_Salary_Cost = SUM(EmployeeMaster[Salary])
```

Format: Currency `$`, 0 decimals.

### `Avg_Tenure`

``` dax
Avg_Tenure = AVERAGE(EmployeeMaster[Tenure_Years])
```

### `Distinct_Departments`

``` dax
Distinct_Departments = DISTINCTCOUNT(EmployeeMaster[DepartmentType])
```

### `Avg_Performance_Rating`

``` dax
Avg_Performance_Rating =
AVERAGE(EmployeeMaster[Current Employee Rating])
```

------------------------------------------------------------------------

## HR KPI & Iterator Measures

### `Attrition_Rate_%`

``` dax
Attrition_Rate_% =
DIVIDE([Terminated_Count], [Total_Headcount], 0)
```

### `Gender_Diversity_Ratio`

``` dax
Gender_Diversity_Ratio =
DIVIDE(
    CALCULATE([Active_Headcount],
              EmployeeMaster[GenderCode] = "Female"),
    [Active_Headcount],
    0
)
```

### `Bench_Utilisation_%`

``` dax
Bench_Utilisation_% =
DIVIDE(
    CALCULATE(
        [Active_Headcount],
        EmployeeMaster[EmployeeStatus] = "Active",
        EmployeeMaster[Performance Score] = "Needs Improvement"
    ),
    [Active_Headcount],
    0
)
```

### `Avg_Training_Cost`

``` dax
Avg_Training_Cost =
AVERAGEX(Training, Training[Training Cost])
```

### `Total_Training_Cost`

``` dax
Total_Training_Cost =
SUMX(Training, Training[Training Cost])
```

------------------------------------------------------------------------

## CALCULATE, ALL & ALLEXCEPT

### `Total_HC_All_Depts`

``` dax
Total_HC_All_Depts =
CALCULATE(
    [Total_Headcount],
    ALL(EmployeeMaster[DepartmentType])
)
```

### `Headcount_%_of_Total`

``` dax
Headcount_%_of_Total =
DIVIDE([Total_Headcount], [Total_HC_All_Depts], 0)
```

### `Dept_Avg_Salary_AEXCEPT`

``` dax
Dept_Avg_Salary_AEXCEPT =
CALCULATE(
    [Avg_Salary],
    ALLEXCEPT(EmployeeMaster, EmployeeMaster[DepartmentType])
)
```

### `High_Performers_Count`

``` dax
High_Performers_Count =
CALCULATE(
    [Active_Headcount],
    EmployeeMaster[Current Employee Rating] >= 4
)
```

### `High_Performer_%`

``` dax
High_Performer_% =
DIVIDE([High_Performers_Count], [Active_Headcount], 0)
```

------------------------------------------------------------------------

## FILTER, RANKX & Time Intelligence

### `Senior_Headcount`

``` dax
Senior_Headcount =
CALCULATE(
    [Total_Headcount],
    FILTER(EmployeeMaster, EmployeeMaster[Tenure_Years] >= 8)
)
```

### `Salary_Rank_Dept`

``` dax
Salary_Rank_Dept =
RANKX(
    ALL(EmployeeMaster[DepartmentType]),
    CALCULATE([Avg_Salary]),
    ,
    DESC,
    DENSE
)
```

### `Training_Cost_Rank`

``` dax
Training_Cost_Rank =
RANKX(
    ALL(EmployeeMaster[DepartmentType]),
    CALCULATE([Total_Training_Cost]),
    ,
    DESC,
    DENSE
)
```

### `YTD_New_Hires`

``` dax
YTD_New_Hires =
TOTALYTD([Total_Headcount], DimDate[Date])
```

### `New_Hires_SPLY`

``` dax
New_Hires_SPLY =
CALCULATE(
    [Total_Headcount],
    SAMEPERIODLASTYEAR(DimDate[Date])
)
```

### `New_Hires_YoY_%`

``` dax
New_Hires_YoY_% =
DIVIDE(
    [Total_Headcount] - [New_Hires_SPLY],
    [New_Hires_SPLY],
    0
)
```

### `Hires_Prior_3M`

``` dax
Hires_Prior_3M =
CALCULATE(
    [Total_Headcount],
    DATEADD(DimDate[Date], -3, MONTH)
)
```

### `Attrition_Rate_YTD`

``` dax
Attrition_Rate_YTD =
VAR YTD_Terminations =
    CALCULATE(
        [Terminated_Count],
        DATESYTD(DimDate[Date]),
        USERELATIONSHIP(
            DimDate[Date],
            EmployeeMaster[DateOfTermination]
        ),
        CROSSFILTER(
            DimDate[Date],
            EmployeeMaster[DateOfJoining],
            NONE
        )
    )
RETURN
DIVIDE(YTD_Terminations, [Total_Headcount], 0)
```

**Use:** YTD attrition based on termination date rather than joining
date.

> Employee joining/termination data spans 2018--2023 while `DimDate`
> extends through 2024. A YTD attrition card can therefore be blank for
> a year with no termination records. Selecting a valid employee-data
> year such as 2023 returns the corresponding result.

------------------------------------------------------------------------

# 🖥️ Dashboard Pages

The report uses the same **red + charcoal + white executive HR theme**
across all three 16:9 canvases.

## 1️⃣ Workforce Overview

**Purpose:** Executive workforce snapshot.

### 8 KPI Cards

-   Total Employees → `Total_Headcount`
-   Active Employees → `Active_Headcount`
-   Attrition Rate → `Attrition_Rate_%`
-   Average Salary → `Avg_Salary`
-   High Performers % → `High_Performer_%`
-   Avg Tenure (Yrs) → `Avg_Tenure`
-   Training Investment → `Total_Training_Cost`
-   Female % → `Gender_Diversity_Ratio`

### Visuals

-   **Clustered Bar:** Active Headcount by Department
-   **Donut:** Workforce by Career Level Band

### Slicers

-   Year
-   DepartmentType
-   Career Level Band



------------------------------------------------------------------------

## 2️⃣ Attrition Analysis

**Purpose:** Employee exits and hiring trends.

### KPI Cards

-   `Attrition_Rate_%`
-   `Terminated_Count`
-   `Attrition_Rate_YTD`
-   `New_Hires_YoY_%`

### Visuals

1.  **Clustered Column:** Annual Hiring vs Same Period Last Year\
    X-axis: `DimDate[Year]`\
    Values: `Total_Headcount` + `New_Hires_SPLY`

2.  **Line:** Year-to-Date New Hires by Month\
    X-axis: `DimDate[Month_Name]`\
    Value: `YTD_New_Hires`

3.  **Clustered Bar:** Attrition Rate by Department\
    DepartmentType vs `Attrition_Rate_%`

### Slicers

-   Year
-   DepartmentType


------------------------------------------------------------------------

## 3️⃣ Compensation

**Purpose:** Departmental compensation, salary positioning and training
investment.

### Visuals

1.  **Bar:** Average Salary by Department
2.  **Table:** Department Salary Ranking
3.  **Donut:** Above/Below Average Salary
4.  **Bar:** Training Cost by Department

### Slicers

-   Career Level Band
-   Salary Band


------------------------------------------------------------------------

# 🎨 Design System

  Element             Setting
  ------------------- -------------------------------
  Primary Accent      Red `#C0272D`
  Main Text           Charcoal `#4A4A4A`
  Secondary Text      Grey `#6B7280`
  Canvas              Soft white/light grey
  Layout              16:9
  Primary Bars        Red `#C0272D`
  Percentage Format   1 decimal
  Salary Format       Currency `$`, 0 decimals
  Style               Executive HR dashboard
  Consistency         Same theme across all 3 pages

------------------------------------------------------------------------

# 🧠 DAX Concepts Demonstrated

### Row Context vs Filter Context

Calculated columns are evaluated per row at refresh time; measures are
recalculated at query time according to the active visual/slicer
context.

### `CALCULATE`

Evaluates an expression under a modified filter context.

### `ALL`

Removes selected filters; used to preserve an organization-wide
denominator.

### `ALLEXCEPT`

Removes filters except the specified grouping field.

### `RANKX`

Ranks departments against the complete department list. Highest average
salary = Rank 1.

### Time Intelligence

-   `TOTALYTD` → cumulative YTD hiring
-   `SAMEPERIODLASTYEAR` → prior-year comparison
-   `DATEADD` → lag analysis
-   `USERELATIONSHIP` → activates termination-date relationship for
    attrition

------------------------------------------------------------------------

# ✅ Validation Checklist

-   [x] 5 CSV files loaded and renamed
-   [x] Date columns converted correctly
-   [x] DepartmentType trimmed
-   [x] DimDate created and marked as Date Table
-   [x] Joining-date relationship active
-   [x] Termination-date relationship inactive
-   [x] Training, EngagementSurvey and Performance linked by Employee ID
-   [x] Recruitment standalone
-   [x] `_Measures` table created
-   [x] Required calculated columns created
-   [x] 25+ measures created/documented
-   [x] % measures formatted to 1 decimal
-   [x] Salary/cost measures formatted as currency
-   [x] `Active + Terminated = Total`
-   [x] Salary Rank 1 = highest average salary
-   [x] YTD hiring trend validates for a selected year
-   [x] SPLY returns prior-year values
-   [x] 3 report pages completed
-   [x] Consistent theme and alignment applied
-   [x] Slicer interactions tested

------------------------------------------------------------------------

# 🛠️ Tools & Technologies

-   Microsoft Power BI Desktop
-   Power Query / M
-   DAX
-   Power BI Data Modeling
-   Kaggle
-   Git & GitHub
-   Google Drive  for video submission

------------------------------------------------------------------------

# 📁 Recommended Repository Structure

``` text
HR-Workforce-Analytics/
│
├── HR_Workforce_Analytics.pbix
├── README.md
│
├── data/
│   ├── employee_data.csv
│   ├── training_and_development_data.csv
│   ├── employee_engagement_survey_data.csv
│   ├── performance_data.csv
│   └── recruitment_data.csv
│
├── screenshots/
│   ├── model-view.png
│   ├── measures-table.png
│   ├── workforce-overview.png
│   ├── attrition-analysis.png
│   └── compensation.png
│
└── docs/
    └── project-requirements.pdf
```

------------------------------------------------------------------------

# 🎥 Video Demonstration

The PR 4 brief requires a **10--13 minute face + screen** explanation.

> 🎬 **Video Link:** `[https://drive.google.com/file/d/1VHdluGimvkfbTZlitW4r4jhnKlCqh6yG/view?usp=drive_link]`

### Suggested Demo Flow

1.  Introduce project and dataset.
2.  Show all source tables.
3.  Explain Model View and active/inactive relationships.
4.  Show `_Measures`.
5.  Explain row context vs filter context.
6.  Explain `CALCULATE` and `ALL`.
7.  Explain `RANKX`.
8.  Explain `TOTALYTD` and `SAMEPERIODLASTYEAR`.
9.  Explain `USERELATIONSHIP` for attrition.
10. Demonstrate Department slicer live.
11. Walk through Workforce Overview.
12. Walk through Attrition Analysis.
13. Walk through Compensation.


------------------------------------------------------------------------

# 📸 Screenshots for GitHub

Add these to `/screenshots`:

-   Model View
-   Workforce Overview
-   Attrition Analysis
-   Compensation

------------------------------------------------------------------------

# 🧾 Suggested Git Commit History

``` text
Initial commit: add HR dataset and Power BI project structure
Clean HR source tables and create DimDate model
Add calculated columns for tenure career and salary bands
Add core HR KPI and attrition DAX measures
Add CALCULATE ALL and ALLEXCEPT benchmark measures
Build Time Intelligence with TOTALYTD SPLY and DATEADD
Add workforce overview dashboard
Add attrition analysis dashboard
Add compensation and training analysis dashboard
Add screenshots DAX documentation and project video link
```

The project rubric expects **3+ meaningful commits**, not a single bulk
upload.

------------------------------------------------------------------------

# 🌟 Project Highlights

-   Multi-table HR model
-   Active + inactive date relationships
-   25+ DAX measures
-   Advanced filter-context manipulation
-   Department salary ranking
-   YTD and YoY hiring intelligence
-   Three executive dashboard pages
-   Consistent custom canvas design
-   GitHub-ready DAX documentation

------------------------------------------------------------------------

# 📚 Project Basis

Completed for **Power BI Practical Report 4 (PR 4)** at **Red & White
Skill Education** using the *Employee / HR Dataset All in One ---
Project Dataset* published on Kaggle by Ravindra Singh Rana.

The project brief requires the multi-table model, calculated columns,
25+ measures, three report pages, validation, video demonstration,
GitHub repository, screenshots, and README documentation.

------------------------------------------------------------------------

# 🚀 How to Use

1.  Clone/download the repository.
2.  Open `HR_Workforce_Analytics.pbix` in Power BI Desktop.
3.  If prompted, update source paths to the local CSV files.
4.  Refresh the model.
5.  Use slicers to explore workforce, attrition and compensation
    insights.

------------------------------------------------------------------------

# 👤 Author

**Name:** `[PREYASH GANDHI]`\
**Course:** Power BI\
**Institute:** Red & White Skill Education\
**Project:** Practical Report 4 --- HR Workforce Analytics\
**GitHub:** `[https://github.com/preyashgandhi00-stack]`

------------------------------------------------------------------------

::: {align="center"}
## ⭐ HR Workforce Analytics

**Turning People Data into Strategic Decisions**

Built with Power BI • Power Query • DAX
:::
