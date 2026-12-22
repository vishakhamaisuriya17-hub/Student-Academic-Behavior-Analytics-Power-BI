::: {align="center"}
# 🎓 Student Performance Dashboard

### An interactive academic analytics report built with Microsoft Power BI

[![Power
BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Status](https://img.shields.io/badge/Project-Completed-16834A)]()
[![Dashboard](https://img.shields.io/badge/Focus-Student%20Analytics-246BCE)]()

**Explore student performance, academic scores, attendance, and
behavioral patterns through a multi-page interactive dashboard.**
:::

------------------------------------------------------------------------

## 📌 Project Overview

The **Student Performance Dashboard** is a Power BI project designed to
present student-related academic information in a clear, interactive,
and visually consistent format. It brings together student details,
subject scores, term-wise performance, attendance records, and
behavioral observations.

The report is organized into four pages:

1.  **Student Performance Dashboard** -- an at-a-glance overview of
    student population, academic performance, and behavior.
2.  **Student-Wise Performance Details** -- a detailed table containing
    student and assessment-level records.
3.  **Individual Student Profile** -- a drillthrough page that displays
    the selected student's academic record.
4.  **Student Performance Tooltip** -- a report-page tooltip with
    contextual score and behavior information.

The design uses a navy-blue, blue, red, and white academic theme with a
consistent left navigation rail, page headers, cards, charts, and table
styling.

## 🎯 Project Objectives

-   Monitor the overall student population.
-   Compare average scores across subjects.
-   Review performance across classes and academic terms.
-   Understand the distribution of recorded behavior types.
-   Explore student-wise academic records.
-   Open a focused profile for an individual student using drillthrough.
-   Provide additional context through a report-page tooltip.
-   Make report navigation and analysis easier through slicers,
    bookmarks, and interactive visuals.

## 🧰 Tools & Technologies

  -----------------------------------------------------------------------
  Tool / Technology                   Usage
  ----------------------------------- -----------------------------------
  **Microsoft Power BI Desktop**      Data modeling, DAX measures, report
                                      pages, visuals, interactions, and
                                      formatting

  **Power Query**                     Data import and preparation
                                      workflow

  **DAX**                             Calculated measures used in report
                                      visuals

  **CSV**                             Source data format

  **GitHub**                          Project versioning and
                                      documentation
  -----------------------------------------------------------------------

## 🗂️ Data Sources

The report model uses four logical datasets:

  -----------------------------------------------------------------------
  Dataset / Table         Main fields used        Purpose
  ----------------------- ----------------------- -----------------------
  **Students**            `StudentID`, `Name`,    Student identity and
                          `Gender`, `Class`,      demographic/class
                          `Section`               details

  **Scores**              `StudentID`, `Subject`, Subject, term, and
                          `ExamType`, `Score`,    exam-level academic
                          `MaxScore`, `Term`      results

  **Attendance**          `StudentID`, `Date`,    Daily attendance
                          `Status`, `Reason`      records

  **Behavior**            `StudentID`, `Date`,    Recorded student
                          `BehaviorType`, `Notes` behavior events
  -----------------------------------------------------------------------

### Data notes

-   The supplied Attendance CSV contains **100,000 rows** and the fields
    `StudentID`, `Date`, `Status`, and `Reason`.
-   The supplied Behavior CSV contains **6,500 rows** and the fields
    `StudentID`, `Date`, `BehaviorType`, and `Notes`.
-   The report screenshot shows **1,000 students** and **5 subjects**.
-   The Students and Scores tables are part of the Power BI report
    model. Their separate CSV files were not included among the files
    supplied for this README package; add the original files to `data/`
    if you want to distribute all source files separately.
-   Attendance records are event-level records. A student can have
    multiple attendance rows because attendance is recorded across
    multiple dates. Therefore, an absent-record count is not the same as
    a distinct count of students who were ever absent.

## 🔗 Data Model & Relationships

The report is designed around `StudentID` as the common student key. The
intended relationship pattern is:

``` text
                 Students
                    |
        ┌───────────┼───────────┐
        |           |           |
      Scores    Attendance   Behavior
```

Recommended relationship configuration:

-   `Students[StudentID]` → `Scores[StudentID]`
-   `Students[StudentID]` → `Attendance[StudentID]`
-   `Students[StudentID]` → `Behavior[StudentID]`

Use \*\*one-to-many (1:\*)\*\* relationships from the Students table to
each activity/fact table, with the Students table on the `1` side.
Confirm the relationship settings in Model view when opening the PBIX.

## 📊 Dashboard Pages & Features

### 1. Student Performance Dashboard

This is the main overview page. It combines slicers, KPI cards, academic
charts, a behavior distribution chart, key insights, and bookmark-based
views.

**Slicers** - Class - Term - Section - Subject

**KPI cards** - Total Students - Total Subjects - Average Score - Male
Students - Female Students

**Charts and analysis** - **Average Score by Subject** -- compares
average score across the five subjects. - **Average Score by Class
(1--12)** -- compares the average score across classes. - **Average
Score by Term and Subject** -- line chart showing term-wise subject
performance. - **Behavior Count by Type** -- donut chart showing the
share of each recorded behavior type.

**Interactive views** - Academic View - Behavioral View - Normal View

The bookmark buttons provide alternate visual states on the overview
page. Slicers allow the report user to filter the dashboard by class,
term, section, and subject.

#### Screenshot -- Main Dashboard

![Student Performance
Dashboard](screenshots/01-student-performance-dashboard.webp)

### 2. Student-Wise Performance Details

This page provides a detailed, scrollable table for reviewing
student-level and assessment-level information.

**Table fields** - Student ID - Name - Class - Section - Subject -
Score - MaxScore - Term - ExamType - Gender

The table includes conditional formatting on the Score field to make
score ranges easier to scan. Since a student can have multiple subjects,
terms, and exam types, the same StudentID can legitimately appear on
multiple rows. Each row represents a related assessment record, not a
duplicate student profile.

#### Screenshot -- Student Academic Records

![Student Academic
Records](screenshots/02-student-academic-records.webp)

### 3. Individual Student Profile

This page uses **Drillthrough** based on `Students[StudentID]`. From the
student-wise detail page, a report user can right-click a student's
record and open the Individual Student Profile page for that student.

**Included elements** - Back button to return to the previous report
page. - Student academic profile table. - Student ID, name, class,
section, subject, term, exam type, score, and maximum score.

The drillthrough filter keeps the page focused on the selected student.
The table can show multiple assessment rows for that one student.

#### Screenshot -- Individual Student Profile

![Individual Student
Profile](screenshots/03-individual-student-profile.webp)

### 4. Student Performance Tooltip

This is a compact report-page tooltip designed to provide extra context
when hovering over a supported visual or data point.

**Included elements** - Average Score card. - Behavior Count card. -
Behavior Count by Type column chart.

The tooltip page uses a dedicated tooltip canvas size and is intended to
be assigned through the source visual's **Format visual → General →
Tooltips → Report page** settings.

#### Screenshot -- Student Performance Tooltip

![Student Performance
Tooltip](screenshots/04-student-performance-tooltip.webp)

## 🧮 DAX Measures

The report model contains measures used by the KPI cards and visuals.
The following are readable reference definitions for the key
calculations. If the PBIX contains a differently named or revised
expression, the expression saved in the PBIX model is authoritative.

### Total Students

``` dax
Total Students =
DISTINCTCOUNT(Students[StudentID])
```

Counts unique students rather than the number of rows in a related fact
table.

### Average Score

``` dax
Average Score =
AVERAGE(Scores[Score])
```

Calculates the average of the recorded score values in the current
filter context.

### Male Students

``` dax
Male Students =
CALCULATE(
    DISTINCTCOUNT(Students[StudentID]),
    Students[Gender] = "Male"
)
```

### Female Students

``` dax
Female Students =
CALCULATE(
    DISTINCTCOUNT(Students[StudentID]),
    Students[Gender] = "Female"
)
```

### Behavior Count per Type

``` dax
Behavior Count per type =
COUNTROWS(Behavior)
```

When `Behavior[BehaviorType]` is used as the chart category, the measure
returns the count for each behavior type in the current filter context.

> **Important:** The values in the report are filter-context dependent.
> Slicers, cross-filtering, drillthrough, and visual interactions can
> change the displayed results.

## 🎨 Design System

The report uses a consistent academic dashboard palette:

  Color              Hex         Intended use
  ------------------ ----------- --------------------------------------------
  Deep Navy          `#071B3A`   Main headers, table headers, primary text
  Navy Blue          `#123B70`   Secondary text and navigation
  Royal Blue         `#246BCE`   Chart series, borders, interactive accents
  Professional Red   `#D62839`   Highlights and selected emphasis
  Ice Blue           `#EAF1FA`   Alternate table rows and light panels
  White              `#FFFFFF`   Cards and visual surfaces
  Slate              `#52657D`   Supporting labels
  Light Grid         `#E2E8F0`   Table and chart gridlines

The red accent is used sparingly to preserve readability and maintain a
balanced navy-and-blue interface.

## 🧭 How to Use the Report

1.  Open `Student_Performance_Dashboard.pbix` in **Power BI Desktop**.
2.  If Power BI asks for source file locations, point it to the
    appropriate CSV files or update the source paths in Power Query.
3.  Use the Class, Term, Section, and Subject slicers to filter the main
    dashboard.
4.  Select a chart segment or bar to cross-filter related visuals.
5.  Use **Academic View**, **Behavioral View**, or **Normal View** to
    switch bookmark states.
6.  Open **Student-Wise Performance Details** to browse assessment-level
    rows.
7.  Right-click a student's row or StudentID and choose **Drill through
    → Individual Student Profile**.
8.  Use the **Back** button on the profile page to return to the
    previous page.
9.  Hover over a visual with the tooltip page assigned to view the
    contextual tooltip.

## 📁 Repository Structure

``` text
Student-Performance-Dashboard/
│
├── README.md
├── Student_Performance_Dashboard.pbix
│
├── data/
│   ├── Attendance.csv
│   └── Behavior.csv
│
└── screenshots/
    ├── 01-student-performance-dashboard.webp
    ├── 02-student-academic-records.webp
    ├── 03-individual-student-profile.webp
    └── 04-student-performance-tooltip.webp
```

Add the original `Students.csv` and `Scores.csv` files to the `data/`
folder if you plan to share the complete source dataset separately from
the PBIX.

## 🚀 Future Improvements

-   Add a dedicated attendance analysis page with present/absent trends.
-   Add class-wise and subject-wise score distribution analysis.
-   Add a date dimension for consistent time-based attendance and
    behavior analysis.
-   Add a student search experience for faster profile navigation.
-   Add additional academic indicators such as score percentage and
    performance bands, with clearly documented business rules.
-   Improve accessibility with descriptive visual titles, readable
    contrast, and alt text.

## ⚠️ Notes & Limitations

-   The project is an analytical report, not a student information
    management system.
-   The screenshots show the report state at the time they were
    captured; live values can change when filters or model data change.
-   The score thresholds used for conditional formatting should be
    treated as presentation bands unless a formal grading policy defines
    them.
-   The Behavior dataset contains behavior-event records; the event
    count should not be interpreted as a count of unique students.
-   The PBIX is the primary deliverable and contains the Power BI
    report/model. Separate source CSV availability depends on which
    original files are included in the repository.

## 👤 Author

**Your Name**\
Add your GitHub profile, email, or portfolio link here.

------------------------------------------------------------------------

::: {align="center"}
**Built with Microsoft Power BI \| Student Performance Analytics**
:::
