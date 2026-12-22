# University Database Management System

## Subtitle of the Project

A simple MySQL project that creates, manages, retrieves, and analyzes student, department, course, instructor, and enrollment data using SQL queries.

## About the Project

This project is a beginner-friendly MySQL project that manages university information, including student records, department details, courses, instructors, and student enrollments. The database contains five related tables.

The project allows the user to perform the following operations:

- Create a database named `university_db`.
- Create five relational tables: `student`, `department`, `course`, `instructor`, and `enrollment`.
- Insert 10 sample records into each table.
- Retrieve all records from the tables.
- Retrieve students who enrolled after 2022.
- Retrieve courses offered by the Mathematics department using INNER JOIN.
- Count the number of students enrolled in each course using GROUP BY and HAVING.
- Find students enrolled in both Introduction to SQL and Data Structures.
- Find students enrolled in either Introduction to SQL or Data Structures.
- Calculate the average credits of all courses.
- Count the number of students enrolled in each course using LEFT JOIN.
- Retrieve student IDs and their corresponding course names using INNER JOIN.
- Retrieve student IDs and their corresponding course names using LEFT JOIN.
- Find students enrolled in courses that have more than 5 students using subqueries.
- Extract the enrollment year from the enrollment date.
- Concatenate instructor first names and last names to create full names.
- Calculate the running total of student enrollments using window functions.
- Categorize students as Senior or Junior based on their enrollment dates using CASE.

The `course` table is connected to the `department` table using `dept_id`. The `enrollment` table connects students and courses using `stud_id` and `course_id`. The `instructor` table is connected to the `department` table using `dept_id`.

## Features

- Uses primary keys and foreign keys to establish relationships between tables.
- Uses `AUTO_INCREMENT` for primary key values.
- Uses `NOT NULL` and `UNIQUE` constraints.
- Uses five relational tables to manage university data.
- Inserts 10 dummy records into each table.
- Retrieves student, course, department, instructor, and enrollment information.
- Uses INNER JOIN and LEFT JOIN to retrieve related records from multiple tables.
- Uses GROUP BY and HAVING to group and filter aggregated results.
- Uses subqueries to retrieve students based on course enrollment counts.
- Uses aggregate functions to calculate average credits and student counts.
- Extracts years using date functions.
- Combines instructor names using CONCAT().
- Calculates running totals using window functions.
- Uses CASE statements to categorize students as Senior or Junior.
- Uses ORDER BY to arrange enrollment records for running total calculations.

## Concepts Used

- Relational database design.
- Primary keys and foreign keys.
- AUTO_INCREMENT, NOT NULL, and UNIQUE constraints.
- Database creation and table creation.
- Data insertion and retrieval.
- Filtering records using WHERE.
- Subqueries and nested queries.
- Logical and comparison operators.
- INNER JOIN and LEFT JOIN.
- Aggregate functions.
- GROUP BY and HAVING clauses.
- Date functions.
- String functions.
- Window functions.
- Running totals.
- Conditional statements using CASE.
- Sorting records using ORDER BY.
- Limiting records using LIMIT.

## Built-in Functions and Methods Used

- `COUNT()` - Counts the number of records.
- `AVG()` - Calculates average values.
- `YEAR()` - Extracts the year from a date.
- `CURDATE()` - Returns the current date.
- `DATE_SUB()` - Subtracts a specified time interval from a date.
- `CONCAT()` - Combines two or more strings.
- `DISTINCT` - Retrieves unique values.
- `OVER()` - Defines the window for window functions.
- `CASE` - Applies conditional logic.
- `LIMIT` - Restricts the number of records returned.

## Technology Used

- MySQL 8.0+
- SQL
- MySQL Command Line Client
- MySQL Workbench
- Visual Studio Code (VS Code)
- Git
- GitHub

## About the Database

The database `university_db` contains five relational tables.

| Table | Description |
|---|---|
| student | Stores student personal and enrollment information. |
| department | Stores department information. |
| course | Stores course details, department IDs, and credits. |
| instructor | Stores instructor information and department details. |
| enrollment | Stores student course enrollment records. |

### Student Table

- `stud_id` - Unique student ID (Primary Key, Auto Increment).
- `first_name` - Student's first name (NOT NULL).
- `last_name` - Student's last name (NOT NULL).
- `email` - Student's email address (UNIQUE).
- `birthdate` - Student's date of birth.
- `enroll_date` - Student's enrollment date.

### Department Table

- `dept_id` - Unique department ID (Primary Key, Auto Increment).
- `dept_name` - Name of the department (NOT NULL).

### Course Table

- `course_id` - Unique course ID (Primary Key, Auto Increment).
- `course_name` - Name of the course.
- `dept_id` - Department offering the course (Foreign Key).
- `credits` - Number of credits assigned to the course.

### Instructor Table

- `instructor_id` - Unique instructor ID (Primary Key, Auto Increment).
- `first_name` - Instructor's first name (NOT NULL).
- `last_name` - Instructor's last name (NOT NULL).
- `email` - Instructor's email address (UNIQUE).
- `dept_id` - Department associated with the instructor (Foreign Key).

### Enrollment Table

- `enrollment_id` - Unique enrollment ID (Primary Key, Auto Increment).
- `stud_id` - Student enrolled in the course (Foreign Key).
- `course_id` - Course selected by the student (Foreign Key).
- `enroll_date` - Date of course enrollment.

## How to Run

### Step 1: Install MySQL
```
https://dev.mysql.com/downloads/
```

### Step 2: Install MySQL Workbench
```
https://dev.mysql.com/downloads/workbench/
```

### Step 3: Open the SQL File

Open `main.sql` in MySQL Workbench or execute the queries in the MySQL Command Line Client.

### Step 4: Execute the Queries

Execute the queries from top to bottom.

**Important:** `DROP DATABASE IF EXISTS university_db;` permanently removes the existing database and its data before recreating it.

### Step 5: Check the Database
```
USE university_db;
SHOW TABLES;
```

To retrieve all table records:
```
SELECT * FROM student;
SELECT * FROM department;
SELECT * FROM course;
SELECT * FROM instructor;
SELECT * FROM enrollment;
```

## Project Structure
```
University Database Management System/
│
├── main.sql
├── main.txt
└── README.md
```

## Learning Objectives

By completing this project, you can learn:

- How to create and manage a MySQL database.
- How to create relational tables using primary keys and foreign keys.
- How to insert and retrieve records from multiple tables.
- How to use INNER JOIN and LEFT JOIN operations.
- How to write subqueries and nested queries.
- How to use aggregate functions to calculate averages and counts.
- How to group and filter records using GROUP BY and HAVING.
- How to perform date and string operations.
- How to use window functions for calculating running totals.
- How to apply conditional logic using CASE statements.
- How to retrieve related information from multiple tables.
- How to organize a SQL project using Git and GitHub.

## Author

**KETAN KUMAR**
