# 🎓 Student Academic & Behavior Analytics

<p align="left">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI Dashboard">
  <img src="https://img.shields.io/badge/DAX-Measures-246BCE?style=for-the-badge" alt="DAX Measures">
  <img src="https://img.shields.io/badge/Data-CSV-2E8B57?style=for-the-badge&logo=files&logoColor=white" alt="CSV Data">
  <img src="https://img.shields.io/badge/Project-Analytics-123B70?style=for-the-badge" alt="Analytics Project">
</p>

📊 A multi-page **Microsoft Power BI** project for exploring student academic performance, attendance records, and behavior patterns.


**Repository:** [Student Academic & Behavior Analytics – Power BI](https://github.com/vishakhamaisuriya17-hub/Student-Academic-Behavior-Analytics-Power-BI.git)

---

## Project at a Glance

| Item | Details |
|---|---|
| Project type | Interactive Business Intelligence dashboard |
| Tool | Microsoft Power BI Desktop |
| Main focus | Academic performance and behavior insights |
| Report pages | 4 |
| Students shown in report | 1,000 |
| Subjects shown in report | 5 |
| Attendance records | 100,000 |
| Behavior records | 6,500 |

## 1. About the Project

**Student Academic & Behavior Analytics** brings student information, assessment results, attendance records, and behavior events into one interactive Power BI report.

The report is designed to help a viewer move from a school-level overview to more detailed student information. It combines KPI cards, slicers, charts, a detailed academic table, bookmark navigation, drillthrough, and a report-page tooltip.

The dashboard focuses on two connected areas:

- **Academic insights:** average scores by subject, class, and term.
- **Behavior insights:** the count and distribution of recorded behavior types.

## 2. Project Objectives

- Present the overall student population and subject count.
- Compare average scores across subjects.
- Explore average scores across Classes 1–12.
- Review term-wise performance for each subject.
- Understand the distribution of behavior records.
- Browse student-wise assessment records.
- Open an individual student's academic profile through drillthrough.
- Display contextual information through a report-page tooltip.
- Provide interactive exploration through slicers and bookmarks.

## 3. Tools and Technologies

| Technology | How it is used |
|---|---|
| **Microsoft Power BI Desktop** | Report creation, data modeling, visuals, filters, and interactions |
| **Power Query** | Data import and preparation |
| **DAX** | Measures for KPI cards and charts |
| **CSV** | Source data files |
| **GitHub** | Project version control and documentation |

## 4. Data Sources

The report model uses four datasets.

| Table | Main columns | Purpose |
|---|---|---|
| **Students** | `StudentID`, `Name`, `Gender`, `Class`, `Section` | Student details |
| **Scores** | `StudentID`, `Subject`, `ExamType`, `Score`, `MaxScore`, `Term` | Academic assessment results |
| **Attendance** | `StudentID`, `Date`, `Status`, `Reason` | Daily attendance records |
| **Behavior** | `StudentID`, `Date`, `BehaviorType`, `Notes` | Recorded behavior events |

### Dataset facts verified from the supplied CSV files

- **Attendance:** 100,000 rows and 4 columns.
  - Present: 90,048 records
  - Absent: 9,952 records
- **Behavior:** 6,500 rows and 4 columns.
  - Disruptive: 1,333
  - Late: 1,302
  - Helpful: 1,299
  - Participative: 1,294
  - Absent without notice: 1,272

The report screenshot shows **1,000 students** and **5 subjects**.

> **Data availability:** The project package includes the supplied Attendance and Behavior CSV files. The separate Students and Scores CSV files were not included in the uploads used to prepare this repository package. Their fields are present in the Power BI report model. Add the original Students and Scores CSV files to the `data/` folder if you want to share all source datasets separately.

### Important data interpretation

Attendance and behavior are recorded as multiple events/rows over time. For example, the 9,952 Absent attendance records are absence events, not 9,952 different students. Similarly, Behavior Count represents behavior records, not a distinct student count.

## 5. Data Model

`StudentID` is the common key used to connect student details with the related records.

```text
                         Students
                       [StudentID]
                            |
             ┌──────────────┼──────────────┐
             |              |              |
           Scores        Attendance      Behavior
        [StudentID]      [StudentID]    [StudentID]
```

The intended one-to-many relationship structure is:

- `Students[StudentID]` → `Scores[StudentID]`
- `Students[StudentID]` → `Attendance[StudentID]`
- `Students[StudentID]` → `Behavior[StudentID]`

The Students table is expected to be on the **one** side, with the related records on the **many** side. Check Model view in Power BI Desktop to confirm the relationship configuration in your copy of the report.

## 6. Dashboard Pages

### Page 1 — Student Performance Dashboard

The main page provides a consolidated view of student population, academic performance, and behavior patterns.

**Slicers**
- Class
- Term
- Section
- Subject

**KPI cards — 5 overview indicators**

The dashboard contains exactly these five KPI cards at the top of the main page:

| Icon | KPI Card | Value shown in the dashboard | What it represents |
|---|---|---:|---|
| 👨‍🎓 | **Total Students** | 1,000 | Unique students in the student dataset |
| 📅 | **Average Attendance** | 90.05% | Overall student attendance percentage calculated from total present and absent records |
| 📊 | **Average Score** | 49.87 | Overall average assessment score |
| 👨 | **Male Students** | 525 | Unique male students |
| 👩 | **Female Students** | 475 | Unique female students |

These cards provide a quick snapshot of the student population and academic results. Their values respond to the report's applicable filters and slicers.

**Academic visuals**
1. **Average Score by Subject** — compares average scores for English, Geography, History, Math, and Science.
2. **Average Score by Class (1–12)** — compares average scores across the twelve classes.
3. **Average Score by Term and Subject** — a line chart showing term-wise performance by subject.

**Behavior visual**
- **Behavior Count by Type** — a donut chart showing the number and share of behavior records for each behavior type.

**Bookmark buttons**
- Academic View
- Behavioral View
- Normal View

The slicers and visuals support interactive filtering. Bookmark buttons switch between saved visual views on the main dashboard.

![Student Performance Dashboard](Screenshots/student-performance-dashboard.png)

### Page 2 — Student Academic Records

This page provides a detailed table for reviewing student and assessment-level information.

**Table columns**
- StudentID
- Name
- Class
- Section
- Subject
- Score
- MaxScore
- Term
- ExamType
- Gender

The Score column uses conditional formatting to make score ranges easier to distinguish.

**Why StudentID repeats:** A student can have multiple subjects, terms, and exam types. Each row represents an assessment record, so the same StudentID can correctly appear on multiple rows. This is expected in a student-wise academic detail table.

![Student Academic Records](Screenshots/student-academic-records.png)

### Page 3 — Individual Student Profile

This page uses **Drillthrough** with `Students[StudentID]` as the drillthrough field.

From the Student Academic Records page, right-click a student's record and select **Drill through → Individual Student Profile**.

The page displays:
- StudentID and student name
- Class and section
- Subject
- Term and exam type
- Score and maximum score
- Back button to return to the previous report page

The drillthrough filter focuses the page on the selected student. Multiple rows may appear because that student can have multiple assessment records.

![Individual Student Profile](Screenshots/individual-student-profile.png)

### Page 4 — Student Performance Tooltip

This compact report page is configured as a **report-page tooltip**. It provides extra context when the user hovers over a visual that has this tooltip page assigned.

**Tooltip elements**
- Average Score card
- Behavior Count card
- Behavior Count by Type column chart

To assign it to a visual in Power BI Desktop, select the source visual and open **Format visual → General → Tooltips**. Set the tooltip type to **Report page** and select **Student Performance Tooltip**.

![Student Performance Tooltip](Screenshots/student-tooltip.png)

**Table Tooltip Preview**

The report-page tooltip was tested by hovering over a table visual to display additional student performance details.

![View Tooltip on Table](Screenshots/Tooltip-on-table.png)


## 7. Key DAX Measures

The following measures document the main calculations used in the report. If a measure in the PBIX file has a different final expression or name, the expression saved in the PBIX model is authoritative.

### Total Students

```dax
Total students =
DISTINCTCOUNT(Students[StudentID])
```

Counts unique student IDs.

### Average Score

```dax
Average Score =
AVERAGE(Scores[Score])
```

Returns the average score in the current filter context.

### Male Students

```dax
Male Students =
CALCULATE(
    DISTINCTCOUNT(Students[StudentID]),
    Students[Gender] = "Male"
)
```

### Female Students

```dax
Female Students =
CALCULATE(
    DISTINCTCOUNT(Students[StudentID]),
    Students[Gender] = "Female"
)
```

### Behavior Count per Type

```dax
Behavior Count per type =
COUNTROWS(Behavior)
```

Counts behavior records. When `Behavior[BehaviorType]` is used as the chart category, the measure returns the count for that type in the current filter context.

### Average Attendance

```dax
Average Attendance % =
DIVIDE(
    CALCULATE(
        COUNTROWS(Attendance),
        Attendance[Status] = "Present"
    ),
    COUNTROWS(Attendance),
    0
)
```

## 8. Design and Formatting

The report uses a consistent academic theme built around navy blue, royal blue, red, and white.

| Color | Hex code | Use |
|---|---|---|
| Deep Navy | `#071B3A` | Main titles, table headers, primary text |
| Navy Blue | `#123B70` | Navigation and secondary text |
| Royal Blue | `#246BCE` | Charts, borders, and visual accents |
| Professional Red | `#D62839` | Highlights and emphasis |
| Ice Blue | `#EAF1FA` | Light panels and alternate table rows |
| White | `#FFFFFF` | Cards and visual backgrounds |
| Slate | `#52657D` | Supporting labels |
| Light Grid | `#E2E8F0` | Gridlines and separators |

The report uses red selectively as an accent, while navy and blue provide the main visual identity. The same theme is carried across the page headers, navigation buttons, KPI cards, charts, and tables.

## 9. How to Use the Report

1. Download or clone this repository.
2. Open `Student_Performance_Dashboard.pbix` in **Microsoft Power BI Desktop**.
3. If Power BI requests source file locations, update the CSV paths in Power Query.
4. On the main dashboard, use the Class, Term, Section, and Subject slicers.
5. Select chart elements to cross-filter related visuals.
6. Use Academic View, Behavioral View, and Normal View to switch bookmark states.
7. Open Student Academic Records to browse detailed assessment rows.
8. Right-click a student's record and choose **Drill through → Individual Student Profile**.
9. Use the Back button on the profile page to return to the previous page.
10. Hover over a visual configured with the report-page tooltip to view additional context.

## 10. Repository Structure

```text
Student-Academic-Behavior-Analytics-Power-BI/
│
├── README.md
├── Student_Performance_Dashboard.pbix
│
├── data/
│   ├── Attendance.csv
│   └── Behavior.csv
    └── Scores.csv
    └── Students.csv
│
└── Screenshots/
    ├── student-performance-dashboard.png
    ├── student-academic-records.png
    ├── individual-student-profile.png
    └── student-performance-tooltip.png
```

If the original Students and Scores CSV files are available, place them in `data/` and update this documentation to show that all four source datasets are included.

## 11. Future Enhancements

- Add a dedicated attendance analysis page with present/absent trends.
- Add further class-wise and subject-wise score comparisons.
- Add a date dimension for consistent date-based attendance and behavior analysis.
- Add a student search experience for faster profile navigation.
- Add clearly defined score percentages and performance categories.
- Improve accessibility with descriptive visual titles, readable contrast, and alt text.

## 12. Important Notes

- This project is a Power BI analytics report, not a student information management system.
- Dashboard values can change when slicers, filters, or visual interactions are applied.
- Attendance and behavior counts represent records/events, not necessarily unique students.
- Repeated StudentIDs in the academic table are expected when a student has multiple assessment records.
- Conditional-formatting score bands are visual indicators and should not be interpreted as an official grading policy unless formal thresholds are defined.
- The PBIX file is the main report deliverable. Separate Students and Scores CSV files were not included in the files supplied for this package.

---

## Author

**Vishakha Maisuriya**

- GitHub Profile: [vishakhamaisuriya17-hub](https://github.com/vishakhamaisuriya17-hub)
- Project Repository: [Student Academic & Behavior Analytics – Power BI](https://github.com/vishakhamaisuriya17-hub/Student-Academic-Behavior-Analytics-Power-BI.git)

**Built with Microsoft Power BI — Academic Insights & Behavior Insights**
