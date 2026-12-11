# GRADETRACK
### A Student Performance Tracking System

**Project Milestone 1**

**Subject:** Computer Science 2: Coding in a Connected World

---

## 1. Project Title

**Project Name:** GradeTrack: A Student Performance Tracking System

## 2. Brief Description

GradeTrack is a simple application that aims to help students record, organize, and track their academic grades. Users can add student grade records, view saved information, edit or delete records, and see a summary of their academic performance.

We developed this application to make grade tracking more organized and help users understand their performance across different subjects and quarters.

## 3. Problem Statement

**Problem Identified:**

Students may find it difficult to keep track of grades from different subjects and quarters when information is recorded in separate places. This can make it harder to review their academic progress, calculate averages, and identify subjects that they need to work on more.

GradeTrack aims to provide one organized place to store and analyze academic records.

**Target Users / Beneficiaries:**
- Junior and senior high school students who want to organize and track their grades.
- Teachers who want a simple way to organize their students' academic records.

## 4. Outline of Features

| Feature | Description | Persistent Data Used |
|---|---|---|
| Add Records | Allows users to enter a student's name, subject, quarter, and grade. | Student ID, name, subject, quarter, and grades |
| View Records | Displays previously saved academic records. | All saved student records |
| Edit Records | Allows users to correct or update an existing record. | Record ID and updated grade |
| Delete Records | Removes a selected record when it is no longer needed. | Record ID |
| Grade Analysis | Calculates averages and identifies the highest and lowest grades. | Saved grade values and subject names |
| Performance Summary | Shows a summary or chart comparing grades across subjects. | Subject and grade analysis |

## 5. Description of Data to Be Collected and Stored as Persistent Data

The application will store the following information in a JSON file so that records can be accessed again after the program is closed.

| Data Field | Description | Purpose / Use |
|---|---|---|
| Student ID | A unique code assigned to a student. | Helps identify and manage student records. |
| Student Name | The name of the student. | Shows whose academic record is being displayed. |
| Subject | The subject associated with the grade. | Groups grades by subject. |
| Quarter | The grading period, such as Q1 or Q2. | Tracks performance across quarters. |
| Grade | The recorded numerical grade. | Used to calculate averages and summaries. |

### Example JSON Record

The following is an example of how student academic records will be stored in a JSON file.

```json
[
    {
        "student_id": "2026-001",
        "student_name": "Juan Dela Cruz",
        "subject": "Mathematics",
        "quarter": "Q1",
        "grade": 92
    },
    {
        "student_id": "2026-001",
        "student_name": "Juan Dela Cruz",
        "subject": "Science",
        "quarter": "Q1",
        "grade": 95
    },
    {
        "student_id": "2026-001",
        "student_name": "Juan Dela Cruz",
        "subject": "English",
        "quarter": "Q1",
        "grade": 89
    }
]
```

## 6. Sample Wireframe of the Application

The wireframe is a simple illustration of how users might move through the program. It is a planning sketch, not a finished application.

### Scene 1: Main Menu

```text
========================================
              GRADETRACK
       Student Academic Performance Tracker
========================================

1. Add Student Record
2. View All Records
3. Edit Student Record
4. Delete Student Record
5. View Grade Analysis
0. Exit

Enter your choice: ______________
========================================
```

### Scene 2: Add Student Record

```text
========================================
              ADD NEW RECORD
========================================

Student Name: ______________________
Subject: ___________________________
Quarter: ___________________________
Grade: _____________________________

        [SAVE RECORD] [CANCEL]
========================================
```

### Scene 3: Grade Analysis

```text
========================================
       ACADEMIC PERFORMANCE SUMMARY
========================================

Student Average: 91.5

Highest Grade: 98
Lowest Grade: 82

Average Grade By Subject:

Mathematics: 90
Science: 93
English: 89
Filipino: 91

========================================
```

### Screen Descriptions

- **Screen 1 – Main Menu:** Users can choose options such as adding, viewing, editing, and deleting student records, viewing grade analysis, or exiting the application.
- **Screen 2 – Add Student Record:** Users can enter the requested information and save the record. They also have the option to cancel.
- **Screen 3 – Grade Analysis:** The application displays the overall summary and grade analysis of the user.

## 7. Task Schedule and Assigned Team Members

| Task | Member | Target Date | Status |
|---|---|---|---|
| Project Planning | MORLA | Day 1 | Completed |
| Data Design | MORLA | Day 1 | Completed |
| Wireframe Creation | VILLANUEVA | Day 2 | Completed |
| Documentation | ALL MEMBERS | Day 2 | Completed |
| README | SY & SALVADOR | Day 1 | Completed |
| Feature Development | MORLA | Day 2 | Completed |
| JSON | MORLA | Day 2 | Completed |
| Finalization and Submission | ALL MEMBERS | Last Day | Completed |

## 8. Additional Notes / Considerations

- The application will be developed using Python.
- Student records will be stored in a JSON file.
- The system will support adding, viewing, editing, and deleting records.
- Grades will be analyzed to show averages, highest grades, and lowest grades.
- The program will be tested to ensure that all features work properly.
- All members will contribute to the development and documentation of the project.
