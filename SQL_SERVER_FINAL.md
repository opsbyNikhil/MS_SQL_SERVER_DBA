# SQL Server Interview Questions and Answers

## Index

- [SQL Server Interview Questions and Answers](#sql-server-interview-questions-and-answers)
  - [Index](#index)
  - [1. SQL COMMANDS](#1-sql-commands)
    - [1. What is DDL (Data Definition Language)?](#1-what-is-ddl-data-definition-language)
    - [2. What is DML (Data Manipulation Language)?](#2-what-is-dml-data-manipulation-language)
    - [3. What is DQL (Data Query Language)?](#3-what-is-dql-data-query-language)
    - [4. What is DCL (Data Control Language)?](#4-what-is-dcl-data-control-language)
    - [5. What is TCL (Transaction Control Language)?](#5-what-is-tcl-transaction-control-language)
  - [2. SQL CONSTRAINTS](#2-sql-constraints)
    - [6. What is a Primary Key?](#6-what-is-a-primary-key)
    - [7. What is a Foreign Key?](#7-what-is-a-foreign-key)
    - [8. What is a Unique Key?](#8-what-is-a-unique-key)
    - [9. What is a Default Constraint?](#9-what-is-a-default-constraint)
    - [10. What is a Composite Key?](#10-what-is-a-composite-key)
  - [3. SQL CLAUSES](#3-sql-clauses)
    - [11. What is WHERE?](#11-what-is-where)
    - [12. What is ORDER BY?](#12-what-is-order-by)
    - [13. What is GROUP BY?](#13-what-is-group-by)
    - [14. What is HAVING?](#14-what-is-having)
  - [4. SQL OPERATORS AND CONDITIONS](#4-sql-operators-and-conditions)
    - [15. What is IN Operator?](#15-what-is-in-operator)
    - [16. What is AND Operator?](#16-what-is-and-operator)
    - [17. What is OR Operator?](#17-what-is-or-operator)
    - [18. What is LIKE Operator?](#18-what-is-like-operator)
    - [19. What is NULL?](#19-what-is-null)
    - [20. What is NOT NULL?](#20-what-is-not-null)
  - [5. UNION AND UNION ALL](#5-union-and-union-all)
    - [21. What is UNION?](#21-what-is-union)
    - [22. What is UNION ALL?](#22-what-is-union-all)
  - [6. SQL JOINS](#6-sql-joins)
    - [23. What is INNER JOIN?](#23-what-is-inner-join)
    - [24. What is LEFT OUTER JOIN?](#24-what-is-left-outer-join)
    - [25. What is RIGHT OUTER JOIN?](#25-what-is-right-outer-join)
    - [26. What is FULL OUTER JOIN?](#26-what-is-full-outer-join)
  - [7. SUBQUERY, PROCEDURES, FUNCTIONS, CURSORS AND TRIGGERS](#7-subquery-procedures-functions-cursors-and-triggers)
    - [27. What is a Subquery?](#27-what-is-a-subquery)
    - [28. What is a Stored Procedure?](#28-what-is-a-stored-procedure)
    - [29. What is a Function?](#29-what-is-a-function)
    - [30. What is a Cursor?](#30-what-is-a-cursor)
    - [31. What is a Trigger?](#31-what-is-a-trigger)
  - [8. INDEXES](#8-indexes)
    - [32. What is a Composite Index?](#32-what-is-a-composite-index)
    - [33. What is a Unique Index?](#33-what-is-a-unique-index)
  - [9. NORMALIZATION](#9-normalization)
    - [34. What is Normalization?](#34-what-is-normalization)
      - [1NF – First Normal Form](#1nf--first-normal-form)
      - [2NF – Second Normal Form](#2nf--second-normal-form)
      - [3NF – Third Normal Form](#3nf--third-normal-form)
      - [BCNF – Boyce-Codd Normal Form](#bcnf--boyce-codd-normal-form)
  - [10. ACID PROPERTIES](#10-acid-properties)
    - [35. What are ACID Properties?](#35-what-are-acid-properties)
      - [1. Atomicity](#1-atomicity)
      - [2. Consistency](#2-consistency)
      - [3. Isolation](#3-isolation)
      - [4. Durability](#4-durability)
  - [11. TRANSACTION ISOLATION LEVELS](#11-transaction-isolation-levels)
    - [36. What are Transaction Isolation Levels?](#36-what-are-transaction-isolation-levels)
      - [1. READ UNCOMMITTED](#1-read-uncommitted)
      - [2. READ COMMITTED](#2-read-committed)
      - [3. REPEATABLE READ](#3-repeatable-read)
      - [4. SERIALIZABLE](#4-serializable)
      - [5. SNAPSHOT](#5-snapshot)
  - [12. DIRTY READ, PHANTOM READ AND NON-REPEATABLE READ](#12-dirty-read-phantom-read-and-non-repeatable-read)
    - [37. What is a Dirty Read?](#37-what-is-a-dirty-read)
    - [38. What is a Non-Repeatable Read?](#38-what-is-a-non-repeatable-read)
    - [39. What is a Phantom Read?](#39-what-is-a-phantom-read)
  - [13. OPTIMISTIC AND PESSIMISTIC LOCKING](#13-optimistic-and-pessimistic-locking)
    - [40. What is Optimistic Locking?](#40-what-is-optimistic-locking)
    - [41. What is Pessimistic Locking?](#41-what-is-pessimistic-locking)
  - [14. INDEX SEEK, INDEX SCAN AND PARTIALLY READ](#14-index-seek-index-scan-and-partially-read)
    - [42. What is Index Seek?](#42-what-is-index-seek)
    - [43. What is Index Scan?](#43-what-is-index-scan)
    - [44. What is a Partially Read Operation?](#44-what-is-a-partially-read-operation)
  - [15. DATABASE PARTITIONING](#15-database-partitioning)
    - [45. What is Database Partitioning?](#45-what-is-database-partitioning)
  - [15. DATABASE PARTITIONING](#15-database-partitioning-1)
    - [45. What is Database Partitioning?](#45-what-is-database-partitioning-1)
  - [16. DATA MASKING IN SQL SERVER](#16-data-masking-in-sql-server)
    - [46. What is Data Masking?](#46-what-is-data-masking)
    - [47. What are the types of Data Masking?](#47-what-are-the-types-of-data-masking)
      - [1. Static Data Masking](#1-static-data-masking)
      - [2. Dynamic Data Masking](#2-dynamic-data-masking)
    - [48. How do you implement Dynamic Data Masking in SQL Server?](#48-how-do-you-implement-dynamic-data-masking-in-sql-server)
    - [49. What are the Dynamic Data Masking functions?](#49-what-are-the-dynamic-data-masking-functions)
  - [17. SQL INJECTION AND HOW TO PREVENT IT](#17-sql-injection-and-how-to-prevent-it)
    - [50. What is SQL Injection?](#50-what-is-sql-injection)
    - [51. How do you prevent or reduce SQL Injection?](#51-how-do-you-prevent-or-reduce-sql-injection)
      - [1. Use Parameterized Queries](#1-use-parameterized-queries)
      - [2. Implement Least Privilege](#2-implement-least-privilege)
      - [3. Validate User Input](#3-validate-user-input)
      - [4. Avoid Unsafe Dynamic SQL](#4-avoid-unsafe-dynamic-sql)
      - [5. Apply Security Updates](#5-apply-security-updates)
  - [18. TOO MANY CONNECTIONS IN SQL SERVER – HOW TO TROUBLESHOOT](#18-too-many-connections-in-sql-server--how-to-troubleshoot)
    - [52. What is a Too Many Connections issue?](#52-what-is-a-too-many-connections-issue)
    - [53. How do you troubleshoot too many connections?](#53-how-do-you-troubleshoot-too-many-connections)
    - [54. How do you check active connections?](#54-how-do-you-check-active-connections)
    - [55. How do you check active sessions?](#55-how-do-you-check-active-sessions)
  - [19. ENCRYPTION, ENCRYPTION AT REST AND ENCRYPTION IN TRANSIT](#19-encryption-encryption-at-rest-and-encryption-in-transit)
    - [56. What is Encryption?](#56-what-is-encryption)
    - [57. What is Encryption at Rest?](#57-what-is-encryption-at-rest)
    - [58. What is Encryption in Transit?](#58-what-is-encryption-in-transit)
    - [59. Difference between Encryption at Rest and Encryption in Transit](#59-difference-between-encryption-at-rest-and-encryption-in-transit)
  - [20. DIFFERENCE BETWEEN SSL AND TLS](#20-difference-between-ssl-and-tls)
    - [60. What is SSL?](#60-what-is-ssl)
    - [61. What is TLS?](#61-what-is-tls)
    - [62. Difference between SSL and TLS](#62-difference-between-ssl-and-tls)
  - [21. FAILOVER VS SWITCHOVER IN SQL SERVER](#21-failover-vs-switchover-in-sql-server)
    - [63. What is Failover?](#63-what-is-failover)
    - [64. What is Switchover?](#64-what-is-switchover)
    - [65. Difference between Failover and Switchover](#65-difference-between-failover-and-switchover)
  - [22. Query Performance \& Optimization](#22-query-performance--optimization)
    - [66. What is Parameter Sniffing in SQL Server?](#66-what-is-parameter-sniffing-in-sql-server)
    - [67. What is a SARGable Query in SQL Server?](#67-what-is-a-sargable-query-in-sql-server)
    - [68. What is a Non-SARGable Query in SQL Server](#68-what-is-a-non-sargable-query-in-sql-server)
    - [69. What is Query Optimization in SQL Server](#69-what-is-query-optimization-in-sql-server)
    - [70. What is an Execution Plan in SQL Server?](#70-what-is-an-execution-plan-in-sql-server)
    - [71. Difference between Estimated and Actual Execution Plans](#71-difference-between-estimated-and-actual-execution-plans)
    - [**Estimated Execution Plan**](#estimated-execution-plan)
    - [**Actual Execution Plan**](#actual-execution-plan)
    - [72. What is Query Cost in SQL Server](#72-what-is-query-cost-in-sql-server)
    - [73. What is Query Store in SQL Server?](#73-what-is-query-store-in-sql-server)
    - [74. What is Plan Cache in SQL Server](#74-what-is-plan-cache-in-sql-server)
    - [75. What is Plan Regression in SQL Server](#75-what-is-plan-regression-in-sql-server)
    - [76. What is a Missing Index in SQL Server](#76-what-is-a-missing-index-in-sql-server)
    - [77. What are Statistics in SQL Server](#77-what-are-statistics-in-sql-server)
    - [78. How do you update Statistics in SQL Server](#78-how-do-you-update-statistics-in-sql-server)
    - [**1. Update statistics for a particular table:**](#1-update-statistics-for-a-particular-table)
    - [**2. Update statistics for a particular index or statistics object:**](#2-update-statistics-for-a-particular-index-or-statistics-object)
    - [**3. Update statistics with FULLSCAN:**](#3-update-statistics-with-fullscan)
    - [**4. Update statistics for the entire database:**](#4-update-statistics-for-the-entire-database)
    - [79. What is Cardinality Estimation in SQL Server](#79-what-is-cardinality-estimation-in-sql-server)
    - [80. What is a Slow Running Query in SQL Server](#80-what-is-a-slow-running-query-in-sql-server)
    - [**Common reasons for slow-running queries include:**](#common-reasons-for-slow-running-queries-include)
  - [23. Blocking, Deadlocks \& Locks](#23-blocking-deadlocks--locks)
    - [81. What is Blocking in SQL Server](#81-what-is-blocking-in-sql-server)
    - [82. What is a Deadlock](#82-what-is-a-deadlock)
    - [84. What is the difference between Blocking and Deadlock](#84-what-is-the-difference-between-blocking-and-deadlock)
    - [85. How do you identify blocking sessions?](#85-how-do-you-identify-blocking-sessions)
    - [86. How do you troubleshoot deadlocks](#86-how-do-you-troubleshoot-deadlocks)
    - [87. What is Lock Escalation](#87-what-is-lock-escalation)
    - [88. What are the different types of locks in SQL Server](#88-what-are-the-different-types-of-locks-in-sql-server)
    - [89. What is Optimistic vs Pessimistic Locking](#89-what-is-optimistic-vs-pessimistic-locking)
    - [90. What is a Shared Lock](#90-what-is-a-shared-lock)
    - [91. What is an Exclusive Lock?](#91-what-is-an-exclusive-lock)
  - [24. SQL Server Troubleshooting](#24-sql-server-troubleshooting)
    - [92. What will you do if a SQL query is running slowly](#92-what-will-you-do-if-a-sql-query-is-running-slowly)
    - [93. How do you troubleshoot high CPU utilization](#93-how-do-you-troubleshoot-high-cpu-utilization)
    - [94. How do you troubleshoot high memory utilization](#94-how-do-you-troubleshoot-high-memory-utilization)
    - [95. How do you troubleshoot high disk I/O](#95-how-do-you-troubleshoot-high-disk-io)
    - [96. What will you do if SQL Server connections are increasing continuously](#96-what-will-you-do-if-sql-server-connections-are-increasing-continuously)
    - [97. What is SQL Server Wait Statistics](#97-what-is-sql-server-wait-statistics)
    - [98. What are DMVs?](#98-what-are-dmvs)
    - [99. How do you identify long-running queries](#99-how-do-you-identify-long-running-queries)
    - [100. How do you identify expensive queries](#100-how-do-you-identify-expensive-queries)
    - [101. How do you troubleshoot SQL Server performance issues?](#101-how-do-you-troubleshoot-sql-server-performance-issues)
  - [25. Advanced SQL Server Concepts](#25-advanced-sql-server-concepts)
    - [102. What is Parameterization](#102-what-is-parameterization)
    - [103. What is Forced Parameterization](#103-what-is-forced-parameterization)
    - [104. What is OPTION (RECOMPILE)](#104-what-is-option-recompile)
    - [105. What is OPTIMIZE FOR UNKNOWN](#105-what-is-optimize-for-unknown)
    - [106. What is TempDB and why is it important](#106-what-is-tempdb-and-why-is-it-important)
    - [107. What causes TempDB Contention](#107-what-causes-tempdb-contention)
    - [108. What is Memory Grant](#108-what-is-memory-grant)
    - [109. What is Query Parallelism](#109-what-is-query-parallelism)
    - [110. What is MAXDOP](#110-what-is-maxdop)
    - [111. What is Cost Threshold for Parallelism](#111-what-is-cost-threshold-for-parallelism)



## 1. SQL COMMANDS

### 1. What is DDL (Data Definition Language)?

**Interview Answer:**

DDL stands for Data Definition Language. It is used to define and modify the database structure, such as creating tables, altering tables, and dropping database objects.

**DDL Commands:**

| Command  | Purpose                          |
| -------- | -------------------------------- |
| CREATE   | Creates database objects         |
| ALTER    | Modifies existing objects        |
| DROP     | Deletes database objects         |
| TRUNCATE | Removes all records from a table |

**Example:**

```sql
-- Create table
CREATE TABLE Employee
(
    ID INT,
    Name VARCHAR(50),
    Salary DECIMAL(10,2)
);

-- Add a column
ALTER TABLE Employee
ADD Department VARCHAR(50);

-- Remove all records
TRUNCATE TABLE Employee;

-- Delete table
DROP TABLE Employee;
```

Remember: DDL deals with database structure.

### 2. What is DML (Data Manipulation Language)?

**Interview Answer:**

DML stands for Data Manipulation Language. It is used to insert, update, and delete records inside database tables.

**DML Commands:**

| Command | Purpose                   |
| ------- | ------------------------- |
| INSERT  | Inserts new records       |
| UPDATE  | Modifies existing records |
| DELETE  | Deletes records           |

**Example:**

```sql
INSERT INTO Employee
VALUES (1, 'Nikhil', 30000, 'IT');

UPDATE Employee
SET Salary = 40000
WHERE ID = 1;

DELETE FROM Employee
WHERE ID = 1;
```

Remember: DML deals with table records.

### 3. What is DQL (Data Query Language)?

**Interview Answer:**

DQL stands for Data Query Language. It is used to retrieve data from database tables using the SELECT statement.

**Example:**

```sql
SELECT * FROM Employee;

SELECT Name, Salary
FROM Employee
WHERE Salary > 30000;
```

Remember: DQL is used to fetch data.

### 4. What is DCL (Data Control Language)?

**Interview Answer:**

DCL stands for Data Control Language. It is used to manage database permissions and control user access to database objects.

**Commands:**

- GRANT – Gives permissions.
- REVOKE – Removes permissions.
- DENY – Explicitly denies permissions.

**Example:**

```sql
GRANT SELECT ON Employee TO User1;

REVOKE SELECT ON Employee FROM User1;

DENY DELETE ON Employee TO User1;
```

Remember: DCL deals with database security and permissions.

### 5. What is TCL (Transaction Control Language)?

**Interview Answer:**

TCL stands for Transaction Control Language. It is used to manage transactions and maintain data consistency.

**Commands:**

| Command           | Purpose                      |
| ----------------- | ---------------------------- |
| BEGIN TRANSACTION | Starts a transaction         |
| COMMIT            | Saves changes permanently    |
| ROLLBACK          | Reverses uncommitted changes |
| SAVE TRANSACTION  | Creates a savepoint          |

**Example:**

```sql
BEGIN TRANSACTION;

UPDATE Employee
SET Salary = 50000
WHERE ID = 1;

COMMIT;
```

**If something goes wrong:**

```sql
BEGIN TRANSACTION;

UPDATE Employee
SET Salary = 50000
WHERE ID = 1;

ROLLBACK;
```

Remember: TCL controls transactions.

## 2. SQL CONSTRAINTS

### 6. What is a Primary Key?

**Interview Answer:**

A Primary Key is a constraint used to uniquely identify each record in a table. It does not allow duplicate or NULL values.

**Example:**

```sql
CREATE TABLE Employee
(
    ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Salary INT
);
```

Here, ID uniquely identifies every employee.

**Important points:**

- Does not allow duplicate values.
- Does not allow NULL values.
- A table can have only one Primary Key constraint.
- A Primary Key can contain multiple columns (Composite Primary Key).

### 7. What is a Foreign Key?

**Interview Answer:**

A Foreign Key is used to establish a relationship between two tables. It references a Primary Key or a suitable Unique Key in another table and maintains referential integrity.

**Example:**

```sql
CREATE TABLE Department
(
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50)
);

CREATE TABLE Employee
(
    ID INT PRIMARY KEY,
    Name VARCHAR(50),
    DeptID INT,

    FOREIGN KEY (DeptID)
    REFERENCES Department(DeptID)
);
```

**Here:**

- Department is the parent table.
- Employee is the child table.
- DeptID connects both tables.

Real-time example: If a department does not exist in the Department table, we cannot insert an employee referencing that department.

### 8. What is a Unique Key?

**Interview Answer:**

A Unique Key is a constraint used to ensure that all values in a column or combination of columns are unique. It prevents duplicate values.

**Example:**

```sql
CREATE TABLE Employee
(
    ID INT PRIMARY KEY,
    Email VARCHAR(100) UNIQUE
);
```

Here, two employees cannot have the same email address.

**Primary Key vs Unique Key:**

| Primary Key                       | Unique Key                                                           |
| --------------------------------- | -------------------------------------------------------------------- |
| Uniquely identifies records       | Ensures uniqueness                                                   |
| Does not allow NULL               | SQL Server allows a single NULL in a single-column unique constraint |
| One PK constraint per table       | Multiple UNIQUE constraints allowed                                  |
| Creates a unique index by default | Creates a unique index by default                                    |

### 9. What is a Default Constraint?

**Interview Answer:**

A Default Constraint automatically inserts a predefined value into a column when the user does not provide a value for that column during insertion.

**Example:**

```sql
CREATE TABLE Employee
(
    ID INT PRIMARY KEY,
    Name VARCHAR(50),
    City VARCHAR(50) DEFAULT 'Hyderabad'
);
```

**Insert:**

```sql
INSERT INTO Employee (ID, Name)
VALUES (1, 'Nikhil');
```

**Result:**

| ID  | Name   | City      |
| --- | ------ | --------- |
| 1   | Nikhil | Hyderabad |

Remember: Default Constraint automatically provides a value when the column is omitted or DEFAULT is specified.

### 10. What is a Composite Key?

**Interview Answer:**

A Composite Key is a key created using two or more columns to uniquely identify a record when a single column is not sufficient.

**Example:**

```sql
CREATE TABLE StudentCourse
(
    StudentID INT,
    CourseID INT,
    Marks INT,

    PRIMARY KEY (StudentID, CourseID)
);
```

Here, StudentID and CourseID together uniquely identify each record.

Real-time example: One student can enroll in multiple courses, and one course can have multiple students.

Therefore, we use both columns together.

## 3. SQL CLAUSES

### 11. What is WHERE?

**Interview Answer:**

WHERE is used to filter records based on specified conditions. It filters individual rows before grouping and aggregation.

**Example:**

```sql
SELECT *
FROM Employee
WHERE Salary > 30000;
```

This retrieves employees whose salary is greater than 30,000.

### 12. What is ORDER BY?

**Interview Answer:**

ORDER BY is used to sort the retrieved records in ascending or descending order.

**Example:**

```sql
SELECT *
FROM Employee
ORDER BY Salary ASC;
```

- ASC – Lowest to highest.
- DESC – Highest to lowest.

### 13. What is GROUP BY?

**Interview Answer:**

GROUP BY is used to group records having the same values in one or more columns. It is commonly used with aggregate functions like COUNT, SUM, AVG, MIN, and MAX.

**Example:**

```sql
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employee
GROUP BY Department;
```

This displays the total number of employees in each department.

### 14. What is HAVING?

**Interview Answer:**

HAVING is used to filter grouped records after applying GROUP BY. It is mainly used with aggregate functions.

**Example:**

```sql
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employee
GROUP BY Department
HAVING COUNT(*) > 5;
```

This displays departments having more than five employees.

**WHERE vs HAVING:**

| WHERE                                       | HAVING                                 |
| ------------------------------------------- | -------------------------------------- |
| Filters individual rows                     | Filters groups                         |
| Applied before GROUP BY                     | Applied after GROUP BY                 |
| Generally used without aggregate conditions | Commonly used with aggregate functions |

**Easy way to remember:**

WHERE = Filter rows.

HAVING = Filter groups.

## 4. SQL OPERATORS AND CONDITIONS

### 15. What is IN Operator?

**Interview Answer:**

IN is used to check whether a column value matches any value in a specified list.

**Example:**

```sql
SELECT *
FROM Employee
WHERE City IN ('Hyderabad', 'Bangalore', 'Chennai');
```

It retrieves employees from these three cities.

### 16. What is AND Operator?

**Interview Answer:**

AND is used when multiple conditions must be satisfied. All conditions should be TRUE to return a record.

**Example:**

```sql
SELECT *
FROM Employee
WHERE City = 'Hyderabad'
AND Salary > 30000;
```

Both conditions must be satisfied.

### 17. What is OR Operator?

**Interview Answer:**

OR is used when at least one condition must be satisfied.

**Example:**

```sql
SELECT *
FROM Employee
WHERE City = 'Hyderabad'
OR City = 'Bangalore';
```

It retrieves employees from either city.

### 18. What is LIKE Operator?

**Interview Answer:**

LIKE is used to search for a specific pattern in a column. It is commonly used with wildcard characters.

**Wildcards:**

| Wildcard | Meaning                         |
| -------- | ------------------------------- |
| %        | Matches zero or more characters |
| _        | Matches exactly one character   |

**Examples:**

```sql
-- Names starting with N
SELECT * FROM Employee
WHERE Name LIKE 'N%';

-- Names ending with l
SELECT * FROM Employee
WHERE Name LIKE '%l';

-- Names containing nik
SELECT * FROM Employee
WHERE Name LIKE '%nik%';

-- Names having exactly four characters
SELECT * FROM Employee
WHERE Name LIKE '____';
```

### 19. What is NULL?

**Interview Answer:**

NULL represents a missing, unknown, or unavailable value in a database. It is not equal to zero or an empty string.

**To check NULL values:**

```sql
SELECT *
FROM Employee
WHERE Salary IS NULL;
```

### 20. What is NOT NULL?

**Interview Answer:**

NOT NULL is a constraint that ensures a column must always contain a value. It does not allow NULL values.

**Example:**

```sql
CREATE TABLE Employee
(
    ID INT,
    Name VARCHAR(50) NOT NULL
);
```

Here, Name cannot contain NULL.

Important: Use IS NULL and IS NOT NULL to check NULL values. Never use = NULL.

## 5. UNION AND UNION ALL

### 21. What is UNION?

**Interview Answer:**

UNION is used to combine the results of two or more SELECT statements into a single result set. It removes duplicate records.

**Example:**

```sql
SELECT City FROM Employee
UNION
SELECT City FROM Customer;
```

If Hyderabad appears in both tables, UNION returns it only once.

### 22. What is UNION ALL?

**Interview Answer:**

UNION ALL is also used to combine results from multiple SELECT statements, but it does not remove duplicate records.

**Example:**

```sql
SELECT City FROM Employee
UNION ALL
SELECT City FROM Customer;
```

If Hyderabad appears in both tables, it returns both occurrences.

**UNION vs UNION ALL:**

| UNION                              | UNION ALL                              |
| ---------------------------------- | -------------------------------------- |
| Removes duplicates                 | Allows duplicates                      |
| Performs duplicate elimination     | Does not perform duplicate elimination |
| Generally requires more processing | Generally faster                       |
| Returns unique records             | Returns all records                    |

**Important interview point:**

Both UNION and UNION ALL require the same number of columns in each SELECT statement, with compatible data types and corresponding column positions.

## 6. SQL JOINS

### 23. What is INNER JOIN?

**Interview Answer:**

INNER JOIN returns only the matching records from both tables based on the specified join condition.

**Example:**

```sql
SELECT E.Name, D.DeptName
FROM Employee E
INNER JOIN Department D
ON E.DeptID = D.DeptID;
```

It returns only employees who have matching department records.

### 24. What is LEFT OUTER JOIN?

**Interview Answer:**

LEFT OUTER JOIN returns all records from the left table and matching records from the right table. If there is no match, it returns NULL for the right table columns.

**Example:**

```sql
SELECT E.Name, D.DeptName
FROM Employee E
LEFT JOIN Department D
ON E.DeptID = D.DeptID;
```

It returns all employees, even if they are not assigned to any department.

### 25. What is RIGHT OUTER JOIN?

**Interview Answer:**

RIGHT OUTER JOIN returns all records from the right table and matching records from the left table. If there is no match, it returns NULL for the left table columns.

**Example:**

```sql
SELECT E.Name, D.DeptName
FROM Employee E
RIGHT JOIN Department D
ON E.DeptID = D.DeptID;
```

It returns all departments, even if no employees are assigned to them.

### 26. What is FULL OUTER JOIN?

**Interview Answer:**

FULL OUTER JOIN returns all matching and non-matching records from both tables. Wherever there is no match, SQL Server returns NULL values for the missing side.

**Example:**

```sql
SELECT E.Name, D.DeptName
FROM Employee E
FULL OUTER JOIN Department D
ON E.DeptID = D.DeptID;
```

**All Joins Comparison:**

| Join            | What it returns              |
| --------------- | ---------------------------- |
| INNER JOIN      | Only matching records        |
| LEFT JOIN       | All left + matching right    |
| RIGHT JOIN      | All right + matching left    |
| FULL OUTER JOIN | All records from both tables |

Interview tip: Remember that INNER means matching, LEFT means everything from the left, RIGHT means everything from the right, and FULL means everything from both.

## 7. SUBQUERY, PROCEDURES, FUNCTIONS, CURSORS AND TRIGGERS

### 27. What is a Subquery?

**Interview Answer:**

A Subquery is a query written inside another SQL query. It is used when the result of one query is required by another query.

**Example:**

Find employees earning more than the average salary.

```sql
SELECT *
FROM Employee
WHERE Salary >
(
    SELECT AVG(Salary)
    FROM Employee
);
```

Here, the inner query calculates the average salary, and the outer query retrieves employees earning more than that average.

**Types of Subqueries:**

1. Single-row subquery.
2. Multiple-row subquery.
3. Correlated subquery.
4. Nested subquery.

### 28. What is a Stored Procedure?

**Interview Answer:**

A Stored Procedure is a precompiled database object that contains a group of SQL statements. We use it to perform repetitive database operations, such as inserting, updating, deleting, and retrieving records.

**Example:**

```sql
CREATE PROCEDURE GetEmployees
AS
BEGIN
    SELECT * FROM Employee;
END;
```

**Execute:**

```sql
EXEC GetEmployees;
```

**Advantages:**

- Code reusability.
- Better maintainability.
- Permission management.
- Supports input and output parameters.
- Can improve performance through execution plan reuse.

### 29. What is a Function?

**Interview Answer:**

A Function is a database object that accepts parameters, performs an operation, and returns a value or a table.

Functions are mainly used to perform calculations and return results that can be used inside SQL queries.

Example: Scalar Function

```sql
CREATE FUNCTION CalculateBonus
(
    @Salary INT
)
RETURNS INT
AS
BEGIN
    RETURN @Salary * 10 / 100;
END;
```

**Execute:**

```sql
SELECT dbo.CalculateBonus(30000);
```

Result: 3000.

**Types of Functions:**

1. Scalar Function – Returns a single value.
2. Inline Table-Valued Function – Returns a table using a single SELECT statement.
3. Multi-Statement Table-Valued Function – Returns a table populated through multiple statements.

**Stored Procedure vs Function:**

| Stored Procedure                             | Function                                                             |
| -------------------------------------------- | -------------------------------------------------------------------- |
| Can return result sets and output parameters | Must return a scalar value or table                                  |
| Can perform INSERT, UPDATE and DELETE        | User-defined functions have restrictions on modifying database state |
| Can use transactions                         | Cannot manage transactions in the same way as procedures             |
| Executed using EXEC                          | Can be used in SELECT statements, depending on function type         |

Important interview point: A stored procedure can perform database operations, whereas a function is mainly designed to calculate and return a value or table.

### 30. What is a Cursor?

**Interview Answer:**

A Cursor is a database object used to process query results one row at a time.

Normally, SQL Server works with multiple rows together, but when we need row-by-row processing, we can use a cursor.

**Example:**

```sql
DECLARE @Name VARCHAR(50);

DECLARE EmpCursor CURSOR FOR
SELECT Name FROM Employee;

OPEN EmpCursor;

FETCH NEXT FROM EmpCursor INTO @Name;

WHILE @@FETCH_STATUS = 0
BEGIN
    PRINT @Name;

    FETCH NEXT FROM EmpCursor INTO @Name;
END;

CLOSE EmpCursor;

DEALLOCATE EmpCursor;
```

**Cursor Operations:**

1. DECLARE – Creates cursor.
2. OPEN – Opens cursor.
3. FETCH – Retrieves records.
4. CLOSE – Closes cursor.
5. DEALLOCATE – Releases cursor resources.

Disadvantage: Cursors can be slower because they process records individually. Whenever possible, set-based queries are preferred.

### 31. What is a Trigger?

**Interview Answer:**

A Trigger is a special type of stored database object that automatically executes when a particular event occurs on a table or database.

For example, when a user inserts, updates, or deletes a record, a trigger can execute automatically.

**Types of Triggers:**

1. DML Trigger.
2. DDL Trigger.
3. Logon Trigger.

**DML Trigger Types:**

- AFTER Trigger – Executes after the triggering DML statement completes successfully.
- INSTEAD OF Trigger – Executes instead of the triggering DML operation.

**Example:**

```sql
CREATE TRIGGER trg_Employee_Insert
ON Employee
AFTER INSERT
AS
BEGIN
    PRINT 'New Employee Inserted';
END;
```

Whenever a new employee is inserted, the trigger executes automatically.

Real-time example: We can use triggers for auditing employee salary changes and maintaining audit records.

Important: SQL Server triggers are statement-level, not row-level. The inserted and deleted logical tables can contain multiple rows.

## 8. INDEXES

### 32. What is a Composite Index?

**Interview Answer:**

A Composite Index is an index created on two or more columns of a table. It helps SQL Server retrieve records efficiently when queries frequently filter or sort using those columns.

**Example:**

```sql
CREATE NONCLUSTERED INDEX IX_Employee_Name_City
ON Employee(Name, City);
```

Here, the index is created on Name and City.

**Real-time example:**

**If an application frequently executes:**

```sql
SELECT *
FROM Employee
WHERE Name = 'Nikhil'
AND City = 'Hyderabad';
```

A composite index on Name and City can help improve query performance.

**Important interview point:**

The column order matters.

An index on (Name, City) is generally useful for queries filtering by Name alone or Name and City together. It is not generally as useful for filtering only by City.

### 33. What is a Unique Index?

**Interview Answer:**

A Unique Index ensures that duplicate key values are not allowed in the indexed column or combination of columns. It also helps SQL Server retrieve records efficiently.

**Example:**

```sql
CREATE UNIQUE INDEX IX_Employee_Email
ON Employee(Email);
```

Now SQL Server will not allow duplicate Email values.

**Difference between Unique Index and Unique Constraint:**

- A Unique Constraint enforces a data integrity rule.
- A Unique Index directly creates an index that enforces uniqueness.
- SQL Server implements a Unique Constraint using a unique index.

## 9. NORMALIZATION

### 34. What is Normalization?

**Interview Answer:**

Normalization is a database design technique used to organize data into multiple related tables to reduce data duplication and maintain data consistency.

The main purpose is to avoid insertion, update, and deletion anomalies.

There are different Normal Forms.

#### 1NF – First Normal Form

**Interview Answer:**

First Normal Form means each column should contain atomic or single values, and there should not be repeating groups.

**Example of an incorrect table:**

| StudentID | Name   | Subjects  |
| --------- | ------ | --------- |
| 1         | Nikhil | SQL, Java |

**Correct 1NF:**

| StudentID | Name   | Subject |
| --------- | ------ | ------- |
| 1         | Nikhil | SQL     |
| 1         | Nikhil | Java    |

Each cell contains a single value.

#### 2NF – Second Normal Form

**Interview Answer:**

Second Normal Form means the table must satisfy 1NF and every non-key column must depend on the entire candidate key, not just part of a composite candidate key.

**Example:**

StudentID + CourseID form a composite primary key.

If StudentName depends only on StudentID, it creates partial dependency.

We separate the data into Student and StudentCourse tables.

#### 3NF – Third Normal Form

**Interview Answer:**

Third Normal Form means the table must satisfy 2NF and should not have transitive dependency. Non-key columns should depend directly on the key.

**Example:**

| EmployeeID | EmployeeName | DeptID | DeptName |
| ---------- | ------------ | ------ | -------- |
| 1          | Nikhil       | 10     | IT       |

Here, DeptName depends on DeptID rather than directly on EmployeeID.

We separate the Employee and Department information into two tables.

#### BCNF – Boyce-Codd Normal Form

**Interview Answer:**

BCNF is a stricter version of 3NF. It requires every determinant to be a candidate key.

It handles certain dependency situations that may still exist in tables satisfying 3NF.

**Normalization Summary:**

| Normal Form | Main Rule                                 |
| ----------- | ----------------------------------------- |
| 1NF         | Atomic values                             |
| 2NF         | No partial dependency                     |
| 3NF         | No transitive dependency                  |
| BCNF        | Every determinant must be a candidate key |

**Easy way to remember:**

- 1NF – One value in one cell.
- 2NF – Depend on the complete key.
- 3NF – Depend only on the key.
- BCNF – Every determinant must be a candidate key.

## 10. ACID PROPERTIES

### 35. What are ACID Properties?

**Interview Answer:**

ACID properties are the four important properties of database transactions that help maintain data integrity and reliability.

ACID stands for Atomicity, Consistency, Isolation, and Durability.

#### 1. Atomicity

Atomicity means a transaction should be completed entirely or not executed at all.

Example: During a bank transfer, if money is deducted from one account but fails to reach another account, the transaction should be rolled back.

#### 2. Consistency

Consistency ensures that a transaction moves the database from one valid state to another while maintaining defined constraints and rules.

Example: A bank account should not violate its defined balance constraints after a transaction.

#### 3. Isolation

Isolation means multiple transactions should execute without interfering with each other's intermediate results, according to the selected isolation level.

Example: Two users updating the same account should not cause inconsistent data.

#### 4. Durability

Durability means once a transaction is committed, the changes are permanently saved and should survive a system failure, subject to the database's durability configuration.

Example: Once a bank transfer is committed, the transaction should remain saved even if the server restarts.

**Easy way to remember:**

- Atomicity – All or Nothing.
- Consistency – Valid Data.
- Isolation – No Interference.
- Durability – Permanently Saved.

## 11. TRANSACTION ISOLATION LEVELS

### 36. What are Transaction Isolation Levels?

**Interview Answer:**

Transaction Isolation Levels define how transactions interact with each other when multiple users access or modify the same database simultaneously.

SQL Server supports five isolation levels.

| Isolation Level  | Dirty Read | Non-Repeatable Read | Phantom Read |
| ---------------- | ---------- | ------------------- | ------------ |
| READ UNCOMMITTED | Possible   | Possible            | Possible     |
| READ COMMITTED   | Prevented  | Possible            | Possible     |
| REPEATABLE READ  | Prevented  | Prevented           | Possible     |
| SERIALIZABLE     | Prevented  | Prevented           | Prevented    |
| SNAPSHOT         | Prevented  | Prevented           | Prevented    |

#### 1. READ UNCOMMITTED

Allows transactions to read uncommitted changes made by other transactions.

It provides the lowest isolation level and can cause dirty reads.

#### 2. READ COMMITTED

Prevents dirty reads by allowing transactions to read only committed data.

It is the default isolation level in SQL Server.

It can still allow non-repeatable reads and phantom reads.

#### 3. REPEATABLE READ

Ensures that if a transaction reads a row, another transaction cannot modify or delete that row until the first transaction completes.

However, new rows matching the query condition can still be inserted.

#### 4. SERIALIZABLE

Provides the highest locking-based isolation level.

It prevents dirty reads, non-repeatable reads, and phantom reads by using range locks where required.

#### 5. SNAPSHOT

Uses row versioning to provide a transactionally consistent view of the data as of the beginning of the transaction.

It reduces reader-writer blocking but requires snapshot isolation to be enabled in the database.

**Example:**

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

BEGIN TRANSACTION;

SELECT *
FROM Employee
WHERE Salary > 30000;

COMMIT;
```

## 12. DIRTY READ, PHANTOM READ AND NON-REPEATABLE READ

These three questions are very important in SQL Server DBA interviews.

### 37. What is a Dirty Read?

**Interview Answer:**

A Dirty Read occurs when one transaction reads data that has been modified by another transaction but not yet committed.

If the second transaction rolls back, the first transaction has read data that was never permanently saved.

**Example:**

**Transaction 1:**

```sql
BEGIN TRANSACTION;

UPDATE Employee
SET Salary = 50000
WHERE ID = 1;

-- Not committed yet
```

**Transaction 2:**

```sql
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

SELECT Salary
FROM Employee
WHERE ID = 1;
```

Transaction 2 may read the uncommitted salary of 50,000.

If Transaction 1 rolls back, that value disappears.

Remember: Reading uncommitted data is called Dirty Read.

### 38. What is a Non-Repeatable Read?

**Interview Answer:**

A Non-Repeatable Read occurs when one transaction reads the same row twice and gets different values because another transaction updated or deleted that row and committed the changes in between.

**Example:**

**Transaction 1:**

```sql
BEGIN TRANSACTION;

SELECT Salary
FROM Employee
WHERE ID = 1;
```

**Transaction 2:**

```sql
UPDATE Employee
SET Salary = 60000
WHERE ID = 1;

COMMIT;
```

**Transaction 1 executes again:**

```sql
SELECT Salary
FROM Employee
WHERE ID = 1;
```

Now Transaction 1 may receive a different salary.

Remember: Same row, different value.

### 39. What is a Phantom Read?

**Interview Answer:**

A Phantom Read occurs when one transaction executes the same query twice and gets a different number of rows because another transaction inserted or deleted rows matching the query condition and committed the changes.

**Example:**

**Transaction 1:**

```sql
BEGIN TRANSACTION;

SELECT *
FROM Employee
WHERE Salary > 30000;
```

**Transaction 2:**

```sql
INSERT INTO Employee
VALUES (10, 'Ravi', 50000);

COMMIT;
```

Transaction 1 executes the same SELECT query again.

Now it may receive an additional row.

Remember: Same query, different number of rows.

Difference Between These Three

| Problem             | Meaning                           | Example               |
| ------------------- | --------------------------------- | --------------------- |
| Dirty Read          | Reading uncommitted data          | Reading before COMMIT |
| Non-Repeatable Read | Same row returns different values | Salary changed        |
| Phantom Read        | Same query returns different rows | New employee inserted |

**Interview memory trick:**

- Dirty = Uncommitted data.
- Non-Repeatable = Changed value.
- Phantom = Changed number of rows.

## 13. OPTIMISTIC AND PESSIMISTIC LOCKING

### 40. What is Optimistic Locking?

**Interview Answer:**

Optimistic Locking assumes that multiple users can access the same data without frequently conflicting with each other.

It allows users to work on data and checks for conflicts when they attempt to update it.

If another user has modified the record, the update can be rejected.

SQL Server commonly supports this approach using the ROWVERSION data type.

**Example:**

```sql
CREATE TABLE Employee
(
    ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Salary INT,
    RowVer ROWVERSION
);
```

When updating, the application checks the original rowversion:

```sql
UPDATE Employee
SET Salary = 50000
WHERE ID = 1
AND RowVer = @OriginalRowVer;
```

If another transaction has already changed the row, the update affects zero rows.

### 41. What is Pessimistic Locking?

**Interview Answer:**

Pessimistic Locking assumes that multiple users may try to modify the same data simultaneously.

Therefore, SQL Server uses locks to prevent conflicting modifications while a transaction is working on the data.

**Example:**

```sql
BEGIN TRANSACTION;

SELECT *
FROM Employee WITH (UPDLOCK)
WHERE ID = 1;

UPDATE Employee
SET Salary = 50000
WHERE ID = 1;

COMMIT;
```

Here, UPDLOCK requests update locks on the selected rows until the transaction completes.

Difference Between Optimistic and Pessimistic Locking

| Optimistic Locking                  | Pessimistic Locking                             |
| ----------------------------------- | ----------------------------------------------- |
| Assumes conflicts are less frequent | Assumes conflicts may occur                     |
| Checks for conflicts during update  | Uses locks to prevent conflicting modifications |
| Often uses ROWVERSION               | Uses SQL Server locks                           |
| Suitable for low-conflict scenarios | Suitable for high-conflict scenarios            |

**Real-time example:**

- Optimistic: Two users edit a profile, and the application checks whether someone else saved changes first.
- Pessimistic: A transaction locks a bank account record while processing a balance update.

## 14. INDEX SEEK, INDEX SCAN AND PARTIALLY READ

### 42. What is Index Seek?

**Interview Answer:**

Index Seek means SQL Server uses an index to directly locate the required records instead of reading the entire index.

It is generally efficient when the query retrieves a small number of records using indexed search conditions.

**Example:**

```sql
SELECT *
FROM Employee
WHERE ID = 10;
```

If ID has a suitable index, SQL Server may perform an Index Seek.

### 43. What is Index Scan?

**Interview Answer:**

Index Scan means SQL Server reads through the index to find the required records. Depending on the query, it may read a large portion or the entire index.

It can happen when the query needs many records or when the filtering conditions do not allow an efficient seek.

**Example:**

```sql
SELECT *
FROM Employee;
```

SQL Server may perform an Index Scan or a Table Scan, depending on the available indexes and execution plan.

Index Seek vs Index Scan

| Index Seek                            | Index Scan                                       |
| ------------------------------------- | ------------------------------------------------ |
| Locates specific records              | Reads through index pages                        |
| Often efficient for selective queries | Can be efficient for queries returning many rows |
| Usually reads fewer pages             | May read more pages                              |
| Uses index search conditions          | Scans index pages                                |

**Important interview point:**

An Index Scan is not always bad. If a query retrieves a large percentage of the table, scanning can be more efficient than performing many individual seeks.

### 44. What is a Partially Read Operation?

The term Partially Read is not a standard SQL Server execution-plan operator like Index Seek or Index Scan.

If the interviewer means partially reading data pages, you can explain:

**Interview Answer:**

SQL Server reads data from storage in units called pages. Depending on the query and execution plan, it may read only the required pages instead of reading the entire table or index.

For example, when a query searches for one employee using a suitable index, SQL Server may access only a limited number of index and data pages.

**To check page-level reads, we can use:**

```sql
SET STATISTICS IO ON;

SELECT *
FROM Employee
WHERE ID = 10;

SET STATISTICS IO OFF;
```

This displays logical reads and physical reads.

- Logical Reads – Pages read from the buffer pool.
- Physical Reads – Pages read from disk into memory.

Interview tip: If the interviewer uses the term Partially Read, ask whether they mean partial page reads, logical/physical reads, or partial database restoration.

## 15. DATABASE PARTITIONING

### 45. What is Database Partitioning?

**Interview Answer:**

Database Partitioning is a technique used to divide a large table or index into smaller, manageable pieces called partitions while maintaining it as a single logical table.

It helps with managing large databases, improving maintenance operations, and sometimes improving query performance.

**Real-time example:**

Imagine an EmployeeTransaction table containing 10 crore records.

Instead of managing everything as one large table, we can divide the data based on transaction dates.

- Partition 1 – January to March.
- Partition 2 – April to June.
- Partition 3 – July to September.
- Partition 4 – October to December.

This makes it easier to manage historical data and perform partition-level maintenance.

Types of Partitioning

1. Horizontal Partitioning

Horizontal partitioning divides rows into multiple partitions based on a particular column.

Example: Divide transaction records based on year.

2. Vertical Partitioning

Vertical partitioning divides columns into separate tables.

**Example:**

**Original table:**

| ID  | Name | Salary | Address |
| --- | ---- | ------ | ------- |

**Split into:**

**Employee:**

| ID  | Name |
| --- | ---- |

**EmployeeDetails:**

| ID  | Salary | Address |
| --- | ------ | ------- |

How to Implement Partitioning in SQL Server?

**SQL Server supports table partitioning using:**

1. Partition Function.
2. Partition Scheme.
3. Partitioned Table or Index.

Step 1: Create Partition Function

```sql
CREATE PARTITION FUNCTION PF_EmployeeDate (DATE)
AS RANGE RIGHT FOR VALUES
(
    '2026-04-01',
    '2026-07-01',
    '2026-10-01'
);
```

Step 2: Create Partition Scheme

```sql
CREATE PARTITION SCHEME PS_EmployeeDate
AS PARTITION PF_EmployeeDate
ALL TO ([PRIMARY]);
```

Step 3: Create Partitioned Table

```sql
CREATE TABLE EmployeeTransactions
(
    ID INT,
    EmployeeName VARCHAR(50),
    TransactionDate DATE
)
ON PS_EmployeeDate(TransactionDate);
```

## 15. DATABASE PARTITIONING
 
### 45. What is Database Partitioning?
 
**Interview Answer:**
 
Database Partitioning is a technique used to divide a large table or index into smaller, manageable pieces called partitions while maintaining it as a single logical table.
 
It helps with managing large databases, improving maintenance operations, and sometimes improving query performance.
 
**Real-time example:**
 
Imagine an EmployeeTransaction table containing 10 crore records.
 
Instead of managing everything as one large table, we can divide the data based on transaction dates.
 
- Partition 1 – January to March.
- Partition 2 – April to June.
- Partition 3 – July to September.
- Partition 4 – October to December.
 
This makes it easier to manage historical data and perform partition-level maintenance.
 
Types of Partitioning
 
1. Horizontal Partitioning
 
Horizontal partitioning divides rows into multiple partitions based on a particular column.
 
Example: Divide transaction records based on year.
 
2. Vertical Partitioning
 
Vertical partitioning divides columns into separate tables.
 
**Example:**
 
**Original table:**
 
| ID  | Name | Salary | Address |
| --- | ---- | ------ | ------- |
 
**Split into:**
 
**Employee:**
 
| ID  | Name |
| --- | ---- |
 
**EmployeeDetails:**
 
| ID  | Salary | Address |
| --- | ------ | ------- |
 
How to Implement Partitioning in SQL Server?
 
**SQL Server supports table partitioning using:**
 
1. Partition Function.
2. Partition Scheme.
3. Partitioned Table or Index.
 
Step 1: Create Partition Function
 
```sql
CREATE PARTITION FUNCTION PF_EmployeeDate (DATE)
AS RANGE RIGHT FOR VALUES
(
    '2026-04-01',
    '2026-07-01',
    '2026-10-01'
);
```
 
Step 2: Create Partition Scheme
 
```sql
CREATE PARTITION SCHEME PS_EmployeeDate
AS PARTITION PF_EmployeeDate
ALL TO ([PRIMARY]);
```
 
Step 3: Create Partitioned Table
 
```sql
CREATE TABLE EmployeeTransactions
(
    ID INT,
    EmployeeName VARCHAR(50),
    TransactionDate DATE
)
ON PS_EmployeeDate(TransactionDate);
```
 
Now SQL Server distributes rows into partitions based on TransactionDate.
 
## 16. DATA MASKING IN SQL SERVER
 
### 46. What is Data Masking?
 
**Interview Answer:**
 
Data masking is a security technique used to hide sensitive information such as mobile numbers, email addresses, credit card numbers and personal details from unauthorized users.
 
It helps protect confidential information while allowing developers and support teams to work with the database.
 
### 47. What are the types of Data Masking?
 
**Interview Answer:**
 
There are two commonly discussed approaches:
 
#### 1. Static Data Masking
 
Static data masking replaces actual sensitive information with masked or fictitious values in a separate copy of the database.
 
It is mainly used in development and testing environments.
 
**Example:**
 
- Actual mobile number: 9876543210
- Masked mobile number: XXXXXXXXXX
 
The original sensitive information is not available in the masked copy.
 
#### 2. Dynamic Data Masking
 
Dynamic Data Masking hides sensitive information when unauthorized users query the database.
 
The original data remains unchanged in the database.
 
It is useful when developers or support teams need database access without seeing confidential information.
 
### 48. How do you implement Dynamic Data Masking in SQL Server?
 
**Step 1: Create a table**
 
```sql
CREATE TABLE Employee
(
    ID INT,
    EmpName VARCHAR(50),
    MobileNumber VARCHAR(10),
    Email VARCHAR(100)
);
```
 
**Step 2: Apply masking**
 
For mobile numbers:
 
```sql
ALTER TABLE Employee
ALTER COLUMN MobileNumber
ADD MASKED WITH
(FUNCTION = 'partial(0,"XXXXXXX",3)');
```
 
For email:
 
```sql
ALTER TABLE Employee
ALTER COLUMN Email
ADD MASKED WITH
(FUNCTION = 'email()');
```
 
**Step 3: Create a user**
 
```sql
CREATE USER TestUser WITHOUT LOGIN;
```
 
**Step 4: Grant SELECT permission**
 
```sql
GRANT SELECT ON Employee TO TestUser;
```
 
When TestUser queries the table, the sensitive information will be masked.
 
An authorized user with the appropriate UNMASK permission can view the original values.
 
### 49. What are the Dynamic Data Masking functions?
 
SQL Server provides four main masking functions.
 
| Function  | Purpose                                                               |
| --------- | --------------------------------------------------------------------- |
| DEFAULT() | Hides the complete value using a default mask.                        |
| EMAIL()   | Masks an email address.                                               |
| PARTIAL() | Displays selected characters and masks the remaining characters.      |
| RANDOM()  | Displays a random value within a specified range for numeric columns. |
 
## 17. SQL INJECTION AND HOW TO PREVENT IT
 
### 50. What is SQL Injection?
 
**Interview Answer:**
 
SQL Injection is a security vulnerability in which an attacker inserts malicious SQL statements through application input fields to manipulate or access the database without proper authorization.
 
Using SQL Injection, an attacker may access sensitive information, bypass authentication, modify records or delete database information.
 
### 51. How do you prevent or reduce SQL Injection?
 
There are five important methods.
 
#### 1. Use Parameterized Queries
 
Instead of directly concatenating user input into SQL statements, use parameterized queries.
 
**Example:**
 
```sql
DECLARE @Username VARCHAR(50) = 'Nikhil';
 
EXEC sp_executesql
N'SELECT * FROM Employee
WHERE EmpName = @Name',
N'@Name VARCHAR(50)',
@Name = @Username;
```
 
This ensures that user input is treated as a parameter rather than executable SQL code.
 
#### 2. Implement Least Privilege
 
Provide users and application accounts only the permissions they require.
 
Avoid unnecessary sysadmin and db_owner permissions.
 
#### 3. Validate User Input
 
Validate input based on expected data types, formats and lengths.
 
#### 4. Avoid Unsafe Dynamic SQL
 
Avoid directly concatenating user input into dynamic SQL statements.
 
Use `sp_executesql` with parameters wherever dynamic SQL is required.
 
#### 5. Apply Security Updates
 
Regularly update SQL Server, application frameworks and database drivers with supported security patches.
 
## 18. TOO MANY CONNECTIONS IN SQL SERVER – HOW TO TROUBLESHOOT
 
### 52. What is a Too Many Connections issue?
 
**Interview Answer:**
 
A too-many-connections issue occurs when an application or multiple users create excessive connections to SQL Server.
 
This can cause resource pressure, application timeouts and connection failures.
 
Common reasons include connection leaks, improper connection pooling, high application traffic and long-running queries.
 
### 53. How do you troubleshoot too many connections?
 
**Interview Answer:**
 
First, I will check the number of active connections on the SQL Server.
 
Then, I will identify which application, login or client machine is creating the highest number of connections.
 
I will investigate whether connections are properly released or whether there is a connection leak.
 
I will also check long-running queries, blocking sessions and SQL Server resource utilization.
 
Based on the findings, I will coordinate with the application team to optimize connection pooling and ensure connections are properly closed.
 
If necessary, I will terminate confirmed unnecessary sessions after checking their impact.
 
Finally, I will monitor the server and verify that application connectivity has returned to normal.
 
### 54. How do you check active connections?
 
```sql
SELECT
    login_name,
    host_name,
    program_name,
    COUNT(*) AS ConnectionCount
FROM sys.dm_exec_sessions
WHERE is_user_process = 1
GROUP BY
    login_name,
    host_name,
    program_name
ORDER BY ConnectionCount DESC;
```
 
This helps identify which application or login is creating the highest number of sessions.
 
### 55. How do you check active sessions?
 
```sql
SELECT
    session_id,
    login_name,
    host_name,
    program_name,
    status,
    login_time
FROM sys.dm_exec_sessions
WHERE is_user_process = 1;
```
 
## 19. ENCRYPTION, ENCRYPTION AT REST AND ENCRYPTION IN TRANSIT
 
### 56. What is Encryption?
 
**Interview Answer:**
 
Encryption is a security technique used to convert readable information into an unreadable format to protect sensitive data from unauthorized access.
 
SQL Server supports encryption to protect data stored on disk and data transferred over the network.
 
There are two important concepts: Encryption at Rest and Encryption in Transit.
 
### 57. What is Encryption at Rest?
 
**Interview Answer:**
 
Encryption at Rest means protecting data stored on physical storage, database files and backup files.
 
SQL Server provides a feature called Transparent Data Encryption (TDE).
 
TDE encrypts database files and backups to protect data from unauthorized access at the storage level.
 
**Example:**
 
Suppose someone gains unauthorized access to the physical storage containing database files.
 
Because TDE is enabled, the database files remain encrypted.
 
### 58. What is Encryption in Transit?
 
**Interview Answer:**
 
Encryption in Transit means protecting data while it travels between the application and SQL Server over the network.
 
SQL Server uses TLS to establish encrypted communication between the client application and the database server.
 
For example, when an application sends customer information to SQL Server, TLS helps protect that information from being intercepted or read by unauthorized people during transmission.
 
### 59. Difference between Encryption at Rest and Encryption in Transit
 
| Encryption at Rest                   | Encryption in Transit                           |
| ------------------------------------ | ----------------------------------------------- |
| Protects stored data.                | Protects transmitted data.                      |
| Data is encrypted on disk.           | Data is encrypted over the network.             |
| TDE is commonly used.                | TLS is commonly used.                           |
| Protects database files and backups. | Protects application-to-database communication. |
 
## 20. DIFFERENCE BETWEEN SSL AND TLS
 
### 60. What is SSL?
 
SSL stands for Secure Sockets Layer.
 
It is an older cryptographic protocol used to establish secure communication between applications over a network.
 
However, SSL is now deprecated because of security vulnerabilities.
 
### 61. What is TLS?
 
TLS stands for Transport Layer Security.
 
It is the modern successor to SSL and provides secure communication through encryption, authentication and data integrity.
 
SQL Server uses TLS to protect communication between applications and the database server.
 
### 62. Difference between SSL and TLS
 
| SSL                                 | TLS                                               |
| ----------------------------------- | ------------------------------------------------- |
| Secure Sockets Layer.               | Transport Layer Security.                         |
| Older security protocol.            | Modern security protocol.                         |
| Deprecated.                         | Currently used.                                   |
| Has known security vulnerabilities. | Provides stronger security.                       |
| Older versions are insecure.        | TLS 1.2 and TLS 1.3 are modern protocol versions. |
 
## 21. FAILOVER VS SWITCHOVER IN SQL SERVER
 
### 63. What is Failover?
 
**Interview Answer:**
 
Failover is the process of switching database services from the primary server to the secondary server when the primary server fails or becomes unavailable.
 
It can happen automatically or manually, depending on the High Availability configuration.
 
The main purpose of failover is to minimize application downtime and maintain business continuity.
 
**Example:**
 
Suppose we have two SQL Servers:
 
- Server A – Primary Server.
- Server B – Secondary Server.
 
If Server A suddenly crashes due to hardware failure or an unexpected outage, the database service moves to Server B.
 
This process is called Failover.
 
### 64. What is Switchover?
 
**Interview Answer:**
 
Switchover is a planned and controlled process of moving database services from the primary server to the secondary server.
 
It is generally performed during scheduled maintenance, Windows patching, SQL Server upgrades or infrastructure activities.
 
**Example:**
 
Suppose Server A is the primary server and Server B is the secondary server.
 
If we need to perform Windows patching on Server A, we can manually move the database service to Server B.
 
After completing the maintenance, we can switch the service back to Server A.
 
This process is called Switchover.
 
### 65. Difference between Failover and Switchover
 
| Failover                                         | Switchover                                           |
| ------------------------------------------------ | ---------------------------------------------------- |
| Generally happens due to unexpected failure.     | Happens due to planned maintenance.                  |
| Can be automatic or manual.                      | Usually planned and controlled.                      |
| Primary server becomes unavailable or unhealthy. | Primary server is normally healthy.                  |
| Focuses on restoring availability.               | Focuses on planned workload movement.                |
| Data loss may occur depending on configuration.  | Normally performed after confirming synchronization. |
| Example: Hardware failure.                       | Example: Windows patching.                           |
 
---

## 22. Query Performance & Optimization

### 66. What is Parameter Sniffing in SQL Server?

- Parameter Sniffing happens when SQL Server uses the parameter values from the first execution of a stored procedure to create an execution plan.

- SQL Server saves that execution plan in the plan cache and reuses it for future executions, even when different parameter values are passed.

- Sometimes, the cached execution plan may not work efficiently for different parameter values, which can cause performance issues.

---

### 67. What is a SARGable Query in SQL Server?

- SARGable stands for Search ARGument Able. A SARGable query is a query written in such a way that SQL Server can efficiently use an available index to find the required data.

- It helps SQL Server search for specific records instead of scanning the entire table, which can improve query performance.

**Example:**

- Suppose we have an Employee table with an index on the Salary column.

**❌ Non-SARGable query:**

```sql
SELECT * FROM Employee
WHERE Salary * 2 > 50000;
```

**✅ SARGable query:**

```sql
SELECT * FROM Employee
WHERE Salary > 25000;
```

---

### 68. What is a Non-SARGable Query in SQL Server

- A Non-SARGable query is a query written in such a way that SQL Server cannot efficiently use an available index to find the required data.

- This commonly happens when we apply functions or calculations directly to an indexed column in the WHERE condition.

- As a result, SQL Server may perform an Index Scan instead of an efficient Index Seek, which can affect query performance.

---

### 69. What is Query Optimization in SQL Server

- Query Optimization is the process of improving a query so that it executes faster and uses fewer resources.

- SQL Server uses the Query Optimizer to analyze the query, check available indexes and statistics, and choose the most efficient execution plan.

**Example:**

- A query is taking 20 seconds to retrieve data.
- We check the execution plan and identify that SQL Server is scanning the entire table.
- We create an appropriate index and improve the query.
- Now, the query may execute in 3 seconds.

---

### 70. What is an Execution Plan in SQL Server?

- An Execution Plan is a graphical or textual representation of how SQL Server executes a query.

- It shows the operations performed by SQL Server to retrieve or modify data.

- As a DBA, we use execution plans to identify performance bottlenecks and understand how SQL Server accesses data.

---

### 71. Difference between Estimated and Actual Execution Plans

### **Estimated Execution Plan**

- It does not execute the query.
- It shows estimated rows and estimated operator costs.
- It is useful for checking the expected execution strategy before running a query.
- Shortcut: Ctrl + L

### **Actual Execution Plan**
- It executes the query and displays the execution plan.
- It shows actual rows processed and execution statistics.
- It is useful for identifying performance bottlenecks.
- Shortcut: Ctrl + M

---

### 72. What is Query Cost in SQL Server

- Query Cost is an estimated value calculated by the SQL Server Query Optimizer to understand how much effort or resources are required to execute a query.

**Example:**

Suppose SQL Server has two possible execution plans:

- Plan A: Estimated cost 20%.
- Plan B: Estimated cost 80%.

The Query Optimizer generally prefers Plan A because it has a lower estimated cost.

---

### 73. What is Query Store in SQL Server?

- Query Store is a feature in SQL Server that keeps track of query execution history, execution plans, and performance details over time.

- It helps DBAs identify which queries are running slowly, check changes in execution plans, and troubleshoot performance issues.

- As a DBA, I use Query Store to monitor query performance and identify queries whose performance has decreased over time.

**Example:**

- A query was running in 2 seconds yesterday.
- Today, the same query is taking 15 seconds.
- Using Query Store, we can compare the previous and current execution plans.
- This helps us identify the reason for the performance difference.

---

### 74. What is Plan Cache in SQL Server

- Plan Cache is a memory area in SQL Server where execution plans are stored after queries are compiled.

- When the same or similar query executes again and its cached plan can be reused, SQL Server may reuse that execution plan instead of compiling a new one.

**Example:**

- Suppose we execute:

```sql
SELECT *
FROM Employee
WHERE EmployeeID = 101;
```

---

### 75. What is Plan Regression in SQL Server

- Plan Regression happens when a query that was running fast earlier suddenly becomes slow because SQL Server starts using a different execution plan that takes more time to execute.

- This can happen due to changes in statistics, indexes, parameter values, or other factors that influence plan selection.

**Example:**

- Suppose a query was previously executing in 2 seconds using an Index Seek.

- After some changes, SQL Server generates a different execution plan using an Index Scan, and the query starts taking 20 seconds. This is an example of Plan Regression.

---

### 76. What is a Missing Index in SQL Server

- A Missing Index means SQL Server identifies that a query could run faster if an appropriate index were created on the required table columns.

- SQL Server provides missing index suggestions to help retrieve data faster and improve query performance.

**Example:**

- A query is taking 10 seconds to retrieve data.
- SQL Server suggests creating an index on a particular column.
- After creating the appropriate index, the query may execute faster.

---

### 77. What are Statistics in SQL Server

- Statistics in SQL Server are objects that contain information about the distribution of data in table columns and indexes.

- SQL Server uses statistics to estimate how many rows a query will return.

---

### 78. How do you update Statistics in SQL Server

- Updating Statistics means refreshing the information about data distribution in a table or index.

- When a large number of records are inserted, updated, or deleted, existing statistics may become outdated.

- Outdated statistics can lead to incorrect row estimations and inefficient execution plans.

### **1. Update statistics for a particular table:**

```sql
UPDATE STATISTICS Employee;
```

### **2. Update statistics for a particular index or statistics object:**

```sql
UPDATE STATISTICS Employee IX_Employee_Salary;
```

### **3. Update statistics with FULLSCAN:**

```sql
UPDATE STATISTICS Employee
WITH FULLSCAN;
```

- FULLSCAN reads all rows to build the statistics.

### **4. Update statistics for the entire database:**

```sql
EXEC sp_updatestats;
```

---

### 79. What is Cardinality Estimation in SQL Server

- Cardinality Estimation is the process of estimating how many rows will be returned by a query.

- SQL Server uses statistics, data distribution, and other information to estimate the number of rows.

- The Query Optimizer uses these estimated row counts to select an appropriate execution plan.

---

### 80. What is a Slow Running Query in SQL Server

- A Slow Running Query is a query that takes more time or consumes more resources than expected to complete its execution.

- As a DBA, I investigate slow-running queries to identify the root cause and improve database performance.

### **Common reasons for slow-running queries include:**

1. Missing or inappropriate indexes.
2. Non-SARGable queries.
3. Outdated statistics.
4. Parameter sniffing.
5. Blocking and deadlocks.
6. Poor execution plans.
7. Large data scans.
8. High CPU or disk I/O utilization.


## 23. Blocking, Deadlocks & Locks

### 81. What is Blocking in SQL Server

- Blocking occurs when one session holds a lock on a resource, and another session waits to access the same resource because of an incompatible lock.

- As a DBA, I identify blocking sessions using DMVs such as ```sp_who2``` and ```sys.dm_exec_requests``` and investigate the root cause.

**Example:**

- Session 1 is updating an employee record but has not committed the transaction.
- Session 2 tries to read or update the same record.
- Session 2 has to wait until Session 1 completes its transaction.

---

### 82. What is a Deadlock

- A deadlock occurs when two or more sessions block each other by holding locks on resources that the other sessions need.

- SQL Server automatically detects the deadlock and selects one session as the deadlock victim. It terminates that transaction and rolls it back so that the other session can continue.

**Example:**

- Session 1 locks Table A and requests Table B.
- Session 2 locks Table B and requests Table A.
- Both sessions wait for each other.
- SQL Server detects the deadlock and terminates one transaction.

---

### 84. What is the difference between Blocking and Deadlock

| Blocking                                                                          | Deadlock                                                          |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| One session waits for another session.                                            | Two or more sessions wait for each other.                         |
| It may be temporary or long-running.                                              | It creates a circular waiting condition.                          |
| SQL Server does not automatically terminate a session just because it is blocked. | SQL Server automatically selects a victim.                        |
| The waiting session continues after the lock is released.                         | The victim transaction is rolled back.                            |
| Can be resolved by completing the blocking transaction.                           | Can be prevented by changing transaction design and access order. |

---

### 85. How do you identify blocking sessions?

- As a DBA, I identify blocking sessions using SQL Server DMVs and system procedures.

**I mainly use the following:**

1. ```sp_who2 –``` To identify active sessions and check the BlkBy column.
2. ```sys.dm_exec_requests –``` To identify currently executing requests and blocking session IDs.
3. ```sys.dm_os_waiting_tasks –``` To check sessions waiting for resources.
4. ```sys.dm_tran_locks –``` To check the locks currently held by sessions.

---

### 86. How do you troubleshoot deadlocks

- As a DBA, when I encounter a deadlock, I first identify the deadlock details using the SQL Server ```system_health``` Extended Events session.

**I follow these steps:**

1. Identify the deadlock using the system_health Extended Events session.
2. Analyze the deadlock graph to identify the victim session and participating queries.
3. Identify which tables and resources are involved.
4. Check the execution plans and indexes.
5. Review the transaction logic and lock acquisition order.
6. Work with developers to optimize queries and reduce transaction duration.
7. Monitor the database to confirm that the deadlock issue is resolved.

```Remember: Identify → Analyze → Find Root Cause → Optimize → Monitor```

---

### 87. What is Lock Escalation

- Lock Escalation is a process in which SQL Server automatically converts multiple lower-level locks, such as row locks or page locks, into a higher-level table lock.

- SQL Server does this to reduce the memory required for managing a large number of locks.

**Example:**

- Suppose a query updates thousands of rows in a table.

- Initially, SQL Server may acquire multiple row-level locks. When lock escalation occurs, SQL Server may convert them into a table-level lock.

---

### 88. What are the different types of locks in SQL Server

- SQL Server uses different types of locks to maintain data consistency and prevent conflicts when multiple users access the database simultaneously

| Lock Type                          | Explanation                                                                   |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| Shared (S)                         | Used when reading data. Multiple sessions can acquire shared locks.           |
| Exclusive (X)                      | Used when modifying data. Prevents other incompatible locks.                  |
| Update (U)                         | Used when SQL Server prepares to update data.                                 |
| Intent (IS)                        | Indicates that shared locks exist at a lower level.                           |
| Intent Exclusive (IX)              | Indicates that exclusive locks exist at a lower level.                        |
| Shared with Intent Exclusive (SIX) | Shared lock at a higher level with exclusive locks at a lower level.          |
| Schema Stability (Sch-S)           | Protects the schema while a query is compiling or executing.                  |
| Schema Modification (Sch-M)        | Used when modifying the table structure.                                      |
| Bulk Update (BU)                   | Used during certain bulk loading operations.                                  |
| Key-Range                          | Protects ranges of keys to prevent phantom rows under SERIALIZABLE isolation. |

```Remember: S = Read, X = Modify, U = Update preparation, Intent = Lower-level locks exist```

---

### 89. What is Optimistic vs Pessimistic Locking

- Optimistic and Pessimistic Locking are two approaches used to manage concurrent data access.

**Optimistic Locking:**

- Optimistic Locking assumes that multiple users can access the same data without frequently conflicting with each other.
- It allows users to work on data and checks for conflicts when they attempt to update it.
- If another user has modified the record, the update can be rejected.
- SQL Server commonly supports this approach using the ROWVERSION data type.

**Example:**

```sql
CREATE TABLE Employee
(
    ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Salary INT,
    RowVer ROWVERSION
);
```

When updating, the application checks the original rowversion:

```sql
UPDATE Employee
SET Salary = 50000
WHERE ID = 1
AND RowVer = @OriginalRowVer;
```

If another transaction has already changed the row, the update affects zero rows.

- In SQL Server, it can be implemented using Row Versioning, such as Snapshot Isolation and Read Committed Snapshot Isolation (RCSI).

**Pessimistic Locking:**

- Pessimistic Locking assumes that multiple users may try to modify the same data simultaneously.
- Therefore, SQL Server uses locks to prevent conflicting modifications while a transaction is working on the data.

**Example:**

```sql
BEGIN TRANSACTION;

SELECT *
FROM Employee WITH (UPDLOCK)
WHERE ID = 1;

UPDATE Employee
SET Salary = 50000
WHERE ID = 1;

COMMIT;
```

---

### 90. What is a Shared Lock

- A Shared Lock is a lock acquired by SQL Server when a transaction reads data.

- Multiple users can read the same data at the same time because Shared Locks allow multiple read operations.

- However, while a Shared Lock is held, another transaction cannot modify that data until the lock is released.

**Example:**

- Suppose two users are reading the same employee record simultaneously.

- Both users can acquire shared locks and read the data without blocking each other.

```Remember: Shared Lock = Read operation = Multiple readers allowed```

---

### 91. What is an Exclusive Lock?

- An Exclusive Lock is acquired by SQL Server when a transaction modifies data, such as performing INSERT, UPDATE, or DELETE operations.

- While an Exclusive Lock is held, other transactions cannot modify or read the same data using incompatible locks.

- The lock is generally released when the transaction commits or rolls back.

**Example:**

- Suppose Session 1 updates an employee's salary.

- SQL Server acquires an exclusive lock on the affected resource. Another session cannot modify that resource until the exclusive lock is released.

```Remember: Exclusive Lock = Write operation = Prevents conflicting access```

---

## 24. SQL Server Troubleshooting

### 92. What will you do if a SQL query is running slowly

- If a SQL query is running slowly, first I will identify the problematic query using DMVs or Query Store.

- Then I will check the Actual Execution Plan to identify expensive operations such as table scans, index scans, or missing indexes.

- I will also check statistics, blocking, wait types, and query performance.

- Based on the findings, I will optimize the query, update statistics, or create or rebuild indexes if required.

**Example:**

- If a query is performing a table scan instead of an index seek, I will check whether an appropriate index is available.

---

### 93. How do you troubleshoot high CPU utilization

- If SQL Server CPU utilization is high, first I will check whether the CPU usage is coming from SQL Server or other applications.

- Then I will identify high CPU-consuming queries using DMVs or Query Store.

- I will check execution plans, missing indexes, inefficient queries, and parallelism.

- Based on the findings, I will optimize the queries, review indexes, and monitor CPU utilization.

**Example:**

- If a query is consuming high CPU because of repeated table scans, I will check the indexing strategy and optimize the query.

| DMV                       | Purpose                                                            |
| ------------------------- | ------------------------------------------------------------------ |
| `sys.dm_exec_query_stats` | Identifies queries consuming high CPU historically (while cached). |
| `sys.dm_exec_requests`    | Checks CPU consumption of currently executing queries.             |
| `sys.dm_os_schedulers`    | Helps identify CPU scheduling pressure.                            |

---

### 94. How do you troubleshoot high memory utilization

- If SQL Server memory utilization is high, first I will check the SQL Server memory configuration, especially the Max Server Memory setting.

- Then I will check memory usage using DMVs and identify whether SQL Server is experiencing memory pressure.

- I will also check buffer pool usage, memory grants, and other applications consuming system memory.

- If required, I will adjust the Max Server Memory configuration based on available system memory and workload requirements.

**Example:**

- If SQL Server is consuming almost all available system memory, I will verify the Max Server Memory setting and ensure sufficient memory is available for the operating system.

| DMV                               | Purpose                                                           |
| --------------------------------- | ----------------------------------------------------------------- |
| `sys.dm_os_process_memory`        | Checks SQL Server process memory usage.                           |
| `sys.dm_os_sys_memory`            | Checks total and available system memory.                         |
| `sys.dm_exec_query_memory_grants` | Checks query memory grants.                                       |
| `sys.dm_os_memory_clerks`         | Identifies memory consumption by different SQL Server components. |

---

### 95. How do you troubleshoot high disk I/O

- If SQL Server is experiencing high disk I/O, first I will check disk latency, read and write operations, and disk utilization.

- Then I will identify queries performing excessive physical reads and writes using DMVs.

- I will also check execution plans, missing indexes, index fragmentation, and database file performance.

- Based on the findings, I will optimize queries, review indexes, and coordinate with the storage team if there is a disk-level performance issue.

**Example:**

- If a query is performing frequent table scans and reading a large amount of data from disk, I will check whether an appropriate index can reduce physical reads.

| DMV                            | Purpose                                                  |
| ------------------------------ | -------------------------------------------------------- |
| `sys.dm_io_virtual_file_stats` | Checks database file read/write activity and latency.    |
| `sys.dm_exec_query_stats`      | Identifies queries performing high physical reads.       |
| `sys.dm_os_wait_stats`         | Identifies I/O-related wait statistics.                  |
| `sys.dm_exec_requests`         | Checks currently running queries and their I/O activity. |

---

### 96. What will you do if SQL Server connections are increasing continuously

- If SQL Server connections are increasing continuously, first I will check the number of active and sleeping sessions using DMVs.

- Then I will identify which applications or users are creating more connections.

- I will check for connection leaks, long-running transactions, blocking sessions, and connection pooling issues.

- If required, I will coordinate with the application team to identify and resolve unnecessary connections.

**Example:**

- If an application is opening connections but not closing them properly, the number of connections may increase continuously. I will coordinate with the application team to fix the connection management issue.

| DMV                       | Purpose                              |
| ------------------------- | ------------------------------------ |
| `sys.dm_exec_connections` | Checks established connections.      |
| `sys.dm_exec_sessions`    | Checks active and sleeping sessions. |
| `sys.dm_exec_requests`    | Checks currently executing requests. |
| `sys.dm_exec_query_stats` | Checks query execution statistics.   |

---

### 97. What is SQL Server Wait Statistics

- Wait Statistics provide information about what SQL Server sessions are waiting for while executing queries.

- As a DBA, I use wait statistics to identify performance bottlenecks such as CPU pressure, memory pressure, disk I/O, and blocking.

**Some common wait types are:**

- PAGEIOLATCH: Waiting for data pages to be read from disk.
- LCK_M: Waiting for a lock.
- CXPACKET: Related to parallel query execution.
- WRITELOG: Waiting for transaction log writes.
- SOS_SCHEDULER_YIELD: Indicates a worker yielding the CPU.

---

### 98. What are DMVs?

- DMVs stands for Dynamic Management Views.

- DMVs provide information about the internal health, performance, and activity of SQL Server.

- As a DBA, I use DMVs to monitor running queries, identify blocking sessions, check CPU and memory usage, and troubleshoot performance issues.

**Some commonly used DMVs are:**

- ```sys.dm_exec_requests –``` To identify currently executing requests.
- ```sys.dm_exec_sessions –``` To check active and connected sessions.
- ```sys.dm_exec_query_stats –``` To analyze query execution statistics.
- ```sys.dm_os_wait_stats –``` To analyze SQL Server wait statistics.
- ```sys.dm_db_index_usage_stats –``` To check index usage.

---

### 99. How do you identify long-running queries

- To identify long-running queries, I use DMVs such as ```sys.dm_exec_requests``` and ```sys.dm_exec_sessions```

- I check the query execution time, CPU time, logical reads, and current status.

- I also use Activity Monitor and Query Store to investigate query performance.

- If a query is taking longer than expected, I check its execution plan, blocking, and wait types to identify the root cause.

**Example:**

```sql
SELECT
    session_id,
    status,
    command,
    total_elapsed_time / 1000 AS elapsed_time_seconds,
    cpu_time,
    logical_reads
FROM sys.dm_exec_requests
WHERE session_id <> @@SPID
ORDER BY total_elapsed_time DESC;
```

---

### 100. How do you identify expensive queries

- To identify expensive queries, I use DMVs such as ```sys.dm_exec_query_stats``` and Query Store.

- I check queries based on CPU time, logical reads, physical reads, and execution count.

- I also review the execution plans to identify expensive operations such as table scans, index scans, and key lookups.

- Based on the findings, I optimize the queries and review the indexing strategy.

**Example:**

```sql
SELECT TOP 10
    total_worker_time / 1000 AS total_cpu_ms,
    execution_count,
    total_logical_reads,
    total_elapsed_time / 1000 AS total_elapsed_ms,
    SUBSTRING(
        st.text,
        (qs.statement_start_offset / 2) + 1,
        (
            (
                CASE
                    WHEN qs.statement_end_offset = -1
                    THEN DATALENGTH(st.text)
                    ELSE qs.statement_end_offset
                END - qs.statement_start_offset
            ) / 2
        ) + 1
    ) AS query_text
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
ORDER BY total_worker_time DESC;
```

---

### 101. How do you troubleshoot SQL Server performance issues?

- When troubleshooting SQL Server performance issues, I follow a systematic approach.

- First, I identify the nature of the issue, whether it is related to CPU, memory, disk I/O, blocking, or slow-running queries.

- Then I use DMVs, Activity Monitor, Query Store, and wait statistics to identify the root cause.

- I also check execution plans, indexes, statistics, database growth, and SQL Server error logs.

- After identifying the root cause, I take the necessary corrective action, monitor the server, and verify whether performance has improved.

**Example:**

- If users report that the application is responding slowly, I will check CPU utilization, memory usage, disk latency, blocking sessions, and expensive queries to identify the issue.

----

## 25. Advanced SQL Server Concepts

### 102. What is Parameterization

- Parameterization is a technique in SQL Server where we replace constant values in a SQL query with parameters.

- It allows SQL Server to reuse the same execution plan for different input values instead of generating a new execution plan for every query.

- It helps reduce compilation overhead and improves query performance.

**Example:**

**Without Parameterization:**

```sql
SELECT * FROM Employee WHERE EmployeeID = 101;

SELECT * FROM Employee WHERE EmployeeID = 102;
```

**With Parameterization:**

```sql
SELECT * FROM Employee WHERE EmployeeID = @EmployeeID;
```

---

### 103. What is Forced Parameterization

- Forced Parameterization is a database-level setting in SQL Server that automatically converts eligible constant values in SQL queries into parameters.

- It helps SQL Server reuse execution plans for similar queries and reduces unnecessary query compilations.

- As a DBA, I can enable it using the ALTER DATABASE command.

**Example:**

```sql
ALTER DATABASE EmployeeDB
SET PARAMETERIZATION FORCED;
```

**To check the setting:**

```sql
SELECT name, is_parameterization_forced
FROM sys.databases
WHERE name = 'EmployeeDB';
```

---

### 104. What is OPTION (RECOMPILE)

- OPTION (RECOMPILE) is a query hint in SQL Server that instructs SQL Server to generate a new execution plan every time the query executes.

- It is useful when parameter values change frequently and different parameter values require different execution plans.

- It helps avoid performance issues caused by parameter sniffing in certain situations.

**Example:**

```sql
SELECT *
FROM Employee
WHERE Salary > @Salary
OPTION (RECOMPILE);
```

---

### 105. What is OPTIMIZE FOR UNKNOWN

- OPTIMIZE FOR UNKNOWN is a query hint in SQL Server that instructs the Query Optimizer to generate an execution plan using average data distribution instead of using the actual parameter value.

- It is useful when different parameter values produce different execution plans and parameter sniffing causes performance issues.

**Example:**

```sql
SELECT *
FROM Employee
WHERE Salary > @Salary
OPTION (OPTIMIZE FOR UNKNOWN);
```

---

### 106. What is TempDB and why is it important

- TempDB is a system database in SQL Server that is used to store temporary objects and intermediate results during query execution.

- It is used for temporary tables, table variables, sorting operations, hash operations, row versioning, and other internal SQL Server operations.

- TempDB is important because many SQL Server operations depend on it for temporary storage and query processing.

- As a DBA, I monitor TempDB space usage, file growth, and contention to maintain database performance.

**Example:**

```sql
CREATE TABLE #TempEmployee
(
    ID INT,
    Name VARCHAR(50)
);
```

---

### 107. What causes TempDB Contention

- TempDB contention occurs when multiple SQL Server sessions compete for the same TempDB resources at the same time.

- It can happen due to heavy temporary table usage, frequent temporary object creation and deletion, and allocation page contention.

- It can affect query performance and increase query waiting time.

**As a DBA, I troubleshoot TempDB contention by:**

1. Monitoring TempDB wait statistics.
2. Checking the number and size of TempDB data files.
3. Identifying queries that heavily use TempDB.
4. Optimizing queries that create unnecessary temporary objects.
5. Configuring appropriate TempDB data files.

**Useful DMV:**

```sql
SELECT *
FROM sys.dm_os_wait_stats
WHERE wait_type LIKE 'PAGELATCH%';
```

---

### 108. What is Memory Grant

- A Memory Grant is the amount of memory allocated by SQL Server to a query during execution.

- SQL Server provides memory grants mainly for memory-intensive operations such as sorting and hash joins.

- If a query does not get enough memory, it may use TempDB to store intermediate data, which can affect query performance.

- As a DBA, I monitor memory grants to identify queries waiting for memory or using more memory than required.

**Useful DMV:**

```sql
SELECT
    session_id,
    requested_memory_kb,
    granted_memory_kb,
    used_memory_kb,
    max_used_memory_kb
FROM sys.dm_exec_query_memory_grants;
```

---

### 109. What is Query Parallelism

- Query Parallelism is a feature in SQL Server where a single query is executed using multiple CPU cores simultaneously.

- SQL Server divides the query execution work among multiple worker threads to improve query performance.

- It is generally useful for large and complex queries that require more processing.

- However, excessive parallelism can increase CPU utilization and affect overall server performance.

**Example:**

- Suppose a query needs to process 10 lakh records.

- Instead of processing everything using a single worker thread, SQL Server may divide the workload among multiple worker threads.

---

### 110. What is MAXDOP

- **MAXDOP** stands for Maximum Degree of Parallelism.

- It is a SQL Server configuration setting that controls the maximum number of processors or logical CPUs that a parallel query can use within a single NUMA node.

- As a DBA, I configure MAXDOP based on the server's CPU architecture and workload requirements.

- It helps control parallel query execution and avoid excessive CPU consumption.

**Example:**

```sql
EXEC sp_configure 'max degree of parallelism', 4;
RECONFIGURE;
```

- Here, MAXDOP is set to 4, which means a parallel query can use up to four logical processors, subject to SQL Server's other parallelism limits.

**To check the current setting:**

```sql
SELECT
    name,
    value_in_use
FROM sys.configurations
WHERE name = 'max degree of parallelism';
```

---

### 111. What is Cost Threshold for Parallelism

- Cost Threshold for Parallelism is a SQL Server configuration setting that determines when the Query Optimizer considers a parallel execution plan for a query.

- It is based on the estimated cost of executing the query, not the actual execution time.

- If the estimated cost of a query exceeds the configured threshold, SQL Server considers parallel execution.

- The default value is 5.

- As a DBA, I review and configure this setting based on the server workload to avoid unnecessary parallel execution for small queries.

**Example:**

```sql
EXEC sp_configure
    'cost threshold for parallelism', 25;
RECONFIGURE;
```

- Here, the cost threshold is changed from the default value of 5 to 25.
