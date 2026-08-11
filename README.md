# Student Grade Management System

A console-based Java application to input and manage student grades. The program uses `ArrayList` to store student information and scores, calculates average, highest, and lowest scores, and displays a summary report.

## Features

* Add multiple students
* Store student scores using `ArrayList`
* Calculate average score
* Calculate highest score
* Calculate lowest score
* Automatically determine the grade
* Search for a student by ID
* Display a summary report of all students
* Display overall class statistics
* Console-based interface

## Algorithm

1. Start the program.

2. Create an `ArrayList` to store student records.

3. Display the main menu:

   * Add Student
   * Display Summary Report
   * Search Student
   * Exit

4. If the user selects **Add Student**:

   * Input the student's ID.
   * Input the student's name.
   * Input the number of subjects.
   * Input the marks for each subject.
   * Validate that every mark is between 0 and 100.
   * Store the student's information and marks in an `ArrayList`.

5. Calculate the student's total marks by adding all subject scores.

6. Calculate the average using:

   `Average = Total Marks / Number of Subjects`

7. Find the highest score by comparing all subject scores.

8. Find the lowest score by comparing all subject scores.

9. Determine the grade based on the average:

   * 90–100 → A
   * 80–89 → B
   * 70–79 → C
   * 60–69 → D
   * Below 60 → F

10. If the user selects **Display Summary Report**:

    * Display the ID, name, average, highest score, lowest score, and grade of every student.
    * Calculate and display the overall class average.
    * Display the highest score among all students.
    * Display the lowest score among all students.

11. If the user selects **Search Student**:

    * Input the student's ID.
    * Search the `ArrayList`.
    * Display the student's details if the ID is found.

12. Repeat the menu until the user selects **Exit**.

13. Stop the program.

## Sample Output

```text
====================================
     STUDENT GRADE MANAGEMENT
====================================
1. Add Student
2. Display Summary Report
3. Search Student
4. Exit
====================================

Enter your choice: 1

===== ADD STUDENT =====
Enter student ID: 101
Enter student name: Rahul
Enter number of subjects: 3
Enter score for subject 1 (0-100): 85
Enter score for subject 2 (0-100): 92
Enter score for subject 3 (0-100): 78

Student added successfully!
```

### Adding Another Student

```text
====================================
     STUDENT GRADE MANAGEMENT
====================================
1. Add Student
2. Display Summary Report
3. Search Student
4. Exit
====================================

Enter your choice: 1

===== ADD STUDENT =====
Enter student ID: 102
Enter student name: Priya
Enter number of subjects: 3
Enter score for subject 1 (0-100): 95
Enter score for subject 2 (0-100): 88
Enter score for subject 3 (0-100): 91

Student added successfully!
```

### Summary Report

```text
====================================
     STUDENT GRADE MANAGEMENT
====================================
1. Add Student
2. Display Summary Report
3. Search Student
4. Exit
====================================

Enter your choice: 2

========== SUMMARY REPORT ==========

ID       Name                 Average      Highest      Lowest       Grade
---------------------------------------------------------------------
101      Rahul                85.00        92.00        78.00        B
102      Priya                91.33        95.00        88.00        A
---------------------------------------------------------------------

===== OVERALL STATISTICS =====
Number of Students : 2
Class Average      : 88.17
Highest Score      : 95.00
Lowest Score       : 78.00
```

### Search Student

```text
====================================
     STUDENT GRADE MANAGEMENT
====================================
1. Add Student
2. Display Summary Report
3. Search Student
4. Exit
====================================

Enter your choice: 3

===== SEARCH STUDENT =====
Enter student ID: 101

Student Found!
ID      : 101
Name    : Rahul
Scores  : [85.0, 92.0, 78.0]
Average : 85.00
Highest : 92.00
Lowest  : 78.00
Grade   : B
```

### Exit

```text
====================================
     STUDENT GRADE MANAGEMENT
====================================
1. Add Student
2. Display Summary Report
3. Search Student
4. Exit
====================================

Enter your choice: 4

Thank you for using the system!
```

## Technologies Used

* Java
* Object-Oriented Programming
* ArrayList
* Classes and Objects
* Methods
* Loops
* Conditional Statements
* Scanner
* Console Input/Output

## Project Structure

```text
student-grade-management-java/
│
├── StudentGradeManagement.java
└── README.md
```

## How to Run

### Compile

```bash
javac StudentGradeManagement.java
```

### Run

```bash
java StudentGradeManagement
```

## Future Improvements

* Add update student functionality
* Add delete student functionality
* Save student records to a file
* Add subject names
* Add GPA calculation
* Add sorting by marks
* Create a GUI using Java Swing or JavaFX
* Connect the application to a database

## Author

K.Anu Ananda
