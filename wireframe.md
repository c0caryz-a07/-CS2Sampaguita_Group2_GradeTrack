# GRADETRACK

### Student Academic Performance Tracking System

---

# PART 1: PROGRAM FLOW

## 1. Main Menu

```text
========================================
                 GRADETRACK
       Student Academic Performance
              Tracking System
========================================

[1] Add Student Record
[2] View All Records
[3] Edit Student Record
[4] Delete Student Record
[5] View Grade Summary
[0] Exit

========================================
Enter your choice: _
```

## 2. User Flow Diagram

```text
                    START
                      |
                      v
                  MAIN MENU
                      |
                      v
                Enter Choice
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
   [1] Add        [2] View       [3] Edit
    Record         Records        Record
       |              |              |
       v              v              v
 Enter Student    Display All    Search for
  Information      Records        Record
       |                             |
       v                             v
  Save Record                   Update Details
  to grades.json                      |
       |                              v
       |                         Save Changes
       |                              |
       +--------------+---------------+
                      |
                      v
                  MAIN MENU
                      |
       +--------------+--------------+
       |                             |
       v                             v
   [4] Delete                    [5] Grade
    Record                        Summary
       |                             |
       v                             v
 Search Record                 Calculate Average,
       |                       Highest and Lowest
       v                             |
 Confirm Deletion                    v
       |                       Display Summary
       v                             |
 Remove from JSON                    |
       |                             |
       +--------------+--------------+
                      |
                      v
                  MAIN MENU
                      |
                      v
                   [0] Exit
                      |
                      v
                     END
```

---

# PART 2: EXPECTED OUTPUT

## 1. Add Student Record

```text
========================================
           ADD STUDENT RECORD
========================================

Student ID: 001
Student Name: Juan Dela Cruz
Subject: Mathematics
Quarter: Q1
Grade: 92

Record successfully saved!

========================================
```

## 2. View All Records

```text
========================================
             STUDENT RECORDS
========================================

ID    Name             Subject       Quarter   Grade
001   Juan Dela Cruz   Mathematics   Q1        92
002   Maria Santos     Science       Q1        95
003   Pedro Reyes      English       Q1        89

----------------------------------------
Total Records: 3
========================================
```

## 3. Edit Student Record

```text
========================================
           EDIT STUDENT RECORD
========================================

Enter Student ID: 001

Record Found!

Current Grade: 92
Enter Updated Grade: 94

Record successfully updated!

========================================
```

## 4. Delete Student Record

```text
========================================
          DELETE STUDENT RECORD
========================================

Enter Student ID: 003

Record Found: Pedro Reyes

Are you sure you want to delete this record?
[Y] Yes
[N] No

Record successfully deleted!

========================================
```

## 5. View Grade Summary

```text
========================================
              GRADE SUMMARY
========================================

Total Records: 3

Average Grade: 92.00
Highest Grade: 95
Lowest Grade: 89

----------------------------------------
         ACADEMIC PERFORMANCE
----------------------------------------

Mathematics: 92
Science: 95
English: 89

========================================
```

## 6. Exit Program

```text
========================================
       THANK YOU FOR USING GRADETRACK!

          Your records are saved.

========================================
                    END
```

---
