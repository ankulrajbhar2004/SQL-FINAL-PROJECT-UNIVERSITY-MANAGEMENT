# University Management System – SQL Project

## 📌 Project Overview

The **University Management System** is a SQL-based database project designed to manage university-related information, including students, courses, instructors, departments, and student enrollments.

This project demonstrates practical SQL skills such as database creation, table management, CRUD operations, filtering, aggregate functions, joins, subqueries, conditional statements, and window functions.

The main objective of this project is to understand how relational databases work and how SQL queries can be used to retrieve, update, manage, and analyze university data efficiently.

## 🛠️ Technologies Used

- **Database:** MySQL
- **Language:** SQL
- **Concepts:** Relational Database Management System (RDBMS)

## 🗄️ Database Structure

Database Name: `UNIVERSITY_MANAGEMENT`

The database consists of the following five tables:

### 1. STUDENTS
Stores student information.

| Column | Description |
|---|---|
| STUDENTID | Unique student ID (Primary Key) |
| FIRSTNAME | Student's first name |
| LASTNAME | Student's last name |
| EMAIL | Student's email address (Unique) |
| BIRTHDATE | Student's date of birth |
| ENROLLMENTDATE | Student's enrollment date |

### 2. COURSES
Stores information about university courses.

| Column | Description |
|---|---|
| COURSEID | Unique course ID (Primary Key) |
| COURSENAME | Name of the course |
| DEPARTMENTID | Department ID |
| CREDITS | Course credit hours |

### 3. INSTRUCTORS
Stores instructor details.

| Column | Description |
|---|---|
| INSTRUCTORID | Unique instructor ID (Primary Key) |
| FIRSTNAME | Instructor's first name |
| LASTNAME | Instructor's last name |
| EMAIL | Instructor's email |
| DEPARTMENTID | Department ID |

### 4. ENROLLMENT
Stores student course enrollment records.

| Column | Description |
|---|---|
| ENROLLMENTID | Unique enrollment ID (Primary Key) |
| STUDENTID | Student ID |
| COURSEID | Course ID |
| ENROLLMENTDATE | Enrollment date |

### 5. DEPARTMENTS
Stores university department information.

| Column | Description |
|---|---|
| DEPARTMENTID | Unique department ID (Primary Key) |
| DEPARTMENTNAME | Department name |

## 🚀 Project Features & SQL Operations

### 1. Database and Table Management
- Created the UNIVERSITY_MANAGEMENT database.
- Created five relational tables.
- Defined primary keys and unique constraints.
- Inserted sample records into all tables.

### 2. CRUD Operations
Implemented the four basic database operations:

- **CREATE:** Creating databases and tables.
- **READ:** Retrieving records using SELECT.
- **UPDATE:** Modifying existing student information.
- **DELETE:** Removing student records.

### 3. Filtering and Sorting
- Retrieved students based on enrollment dates.
- Filtered courses by department.
- Used WHERE conditions.
- Applied LIMIT to restrict query results.
- Sorted instructor records using ORDER BY.

### 4. Aggregate Functions
Used SQL aggregate functions to analyze data:

- COUNT()
- AVG()
- MAX()
- MIN()
- SUM()

Examples:
- Calculating the average course credits.
- Counting students enrolled in each course.
- Counting students in each department.
- Finding maximum instructor salary (planned query).

### 5. SQL Joins
Implemented different JOIN operations:

- INNER JOIN
- LEFT JOIN

Used joins to retrieve:
- Students and their corresponding courses.
- Students with or without course enrollment.
- Total students enrolled in each department.

### 6. Conditional Statements and Functions
- CASE WHEN – Categorizing students as Senior or Junior.
- CONCAT() – Combining instructor first and last names.
- YEAR() – Extracting the enrollment year.
- DISTINCT – Retrieving unique records.

### 7. Subqueries
Used nested queries to:
- Find students enrolled in courses with more than 10 students.
- Retrieve students based on course enrollment conditions.

### 8. Advanced SQL Concepts
- GROUP BY
- HAVING
- Window Functions
- Running Total using SUM() OVER()
- Multiple table joins
- COUNT(DISTINCT)

### 9. Student Enrollment Analysis
Created queries to identify:
- Students enrolled in both Database Systems and Data Structures.
- Students enrolled in either Database Systems or Data Structures.
- Number of students enrolled in each course.
- Department-wise student enrollment.

## 📊 Sample Analysis Questions

This project includes SQL queries to solve the following questions:

1. Perform CRUD operations on student records.
2. Retrieve students based on enrollment dates.
3. Retrieve courses offered by a particular department.
4. Calculate the number of students enrolled in each course.
5. Calculate the average credits of all courses.
6. Retrieve instructor information based on department.
7. Concatenate instructor first and last names.
8. Extract the enrollment year of students.
9. Categorize students based on enrollment dates.
10. Retrieve student and course details using INNER JOIN.
11. Retrieve all students using LEFT JOIN.
12. Count students enrolled in each department.
13. Calculate the running total of student IDs.
14. Find students enrolled in courses having more than 10 students.
15. Find students enrolled in both Database Systems and Data Structures.
16. Find students enrolled in either Database Systems or Data Structures.

## 📂 Project Files

```text
UNIVERSITY-MANAGEMENT-SYSTEM/
│
├── university_management.sql
│
└── README.md
```

## ⚙️ How to Run the Project

1. Install MySQL Server and MySQL Workbench.
2. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

3. Open MySQL Workbench.
4. Open the `university_management.sql` file.
5. Execute the SQL script.
6. Select the UNIVERSITY_MANAGEMENT database:

   ```sql
   USE UNIVERSITY_MANAGEMENT;
   ```

7. Run SELECT queries to explore the database.

## 🎯 Learning Outcomes

Through this project, I practiced and improved my understanding of:

- Relational database design.
- SQL database and table creation.
- Data insertion and manipulation.
- CRUD operations.
- Aggregate functions.
- Different types of joins.
- Subqueries and nested queries.
- Conditional statements.
- Window functions.
- Real-world database querying and analysis.

## 👨‍💻 Author

**Ankul Rajbhar**

Aspiring Data Analyst | SQL Learner

---

⭐ If you find this project useful, feel free to explore the SQL queries and provide feedback.

**Thank you for visiting my project!**
