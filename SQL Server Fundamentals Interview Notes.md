# SQL Server Fundamentals – Interview-Ready Notes
 
**Preparation level:** SQL Server / DBA interview
 
**Answer style:** Professional, concise, and easy to explain verbally.
 
---
 
## 1. What is SQL?
 
**Interview Answer:**
 
SQL (Structured Query Language) is a standard language used to communicate with relational database management systems. It allows us to create database objects, insert and modify data, retrieve records, and manage database permissions and transactions.
 
**Example:**
```sql
SELECT *
FROM Employee;
```
 
This query retrieves all records from the Employee table.
 
---
 
## 2. What is a Database?
 
**Interview Answer:**
 
A database is an organized collection of related data that is stored electronically. It allows users and applications to store, retrieve, insert, update, and delete data efficiently.
 
**Example:**
 
An EmployeeDB database may contain employee details such as Employee ID, Employee Name, Address, and Salary.
 
| EmployeeID | EmployeeName | Address | Salary |
|---|---|---|---|
| 1 | Nikhil | Hyderabad | 30000 |
| 2 | Rahul | Madhapur | 40000 |
| 3 | Ravi | Kukatpally | 35000 |
 
---
 
## 3. What is an RDBMS?
 
**Interview Answer:**
 
RDBMS stands for Relational Database Management System. It stores data in tables consisting of rows and columns and establishes relationships between tables using keys such as Primary Keys and Foreign Keys. It helps maintain data integrity and supports efficient data retrieval.
 
**Examples:**
- Microsoft SQL Server
- Oracle Database
- MySQL
- PostgreSQL
 
**Example:**
 
An Employee table can reference a Department table through DeptID.
 
**Employee**
 
| EmpID (PK) | EmpName | DeptID (FK) |
|---|---|---|
| 1 | Nikhil | 101 |
| 2 | Rahul | 102 |
| 3 | Ravi | 101 |
 
**Department**
 
| DeptID (PK) | DeptName |
|---|---|
| 101 | IT |
| 102 | HR |
 
Here, EmpID uniquely identifies an employee, and DeptID connects the Employee table to the Department table.
 
---
 
## 4. What is Microsoft SQL Server?
 
**Interview Answer:**
 
Microsoft SQL Server is a relational database management system developed by Microsoft. It stores and manages data in relational tables and provides features for transaction processing, security, reporting, integration, analytics, backup, and recovery.
 
SQL Server is commonly used in enterprise applications to manage structured data and support business operations.
 
**Major SQL Server components and services:**
- **Database Engine:** Stores, processes, secures, and retrieves data.
- **SQL Server Integration Services (SSIS):** Used for data integration and ETL operations such as extracting, transforming, and loading data.
- **SQL Server Reporting Services (SSRS):** Used to create, manage, and deliver reports.
- **SQL Server Analysis Services (SSAS):** Used for analytical processing and data analysis.
 
---
 
## 5. What is Data?
 
**Interview Answer:**
 
Data is a collection of raw facts and figures, such as numbers, words, measurements, or observations. By itself, data may not provide meaningful information until it is processed and organized.
 
**Example:**
 
10000, 20000, 30000, 40000 are raw salary values. Without employee names or other context, their meaning is limited.
 
---
 
## 6. What is Information?
 
**Interview Answer:**
 
Information is data that has been processed, organized, and interpreted to provide meaningful insights. It helps users understand facts and make informed decisions.
 
**Example:**
 
| Employee | Salary |
|---|---|
| Rahul | 10000 |
| Ravi | 20000 |
| Nikhil | 30000 |
| Ram | 40000 |
 
After organizing the salary data, we can identify that Ram receives the highest salary. This meaningful result is information.
 
---
 
## 7. What is a Database Base / What does "Base" mean?
 
**Interview Answer:**
 
The term "base" refers to a foundation or central place on which something is established. In database terminology, a database acts as a central repository where related data is stored, managed, and accessed.
 
---
 
## 8. What is Database Virtualization?
 
**Interview Answer:**
 
Database virtualization creates an abstraction layer between the physical database infrastructure and the applications or users accessing the data. It allows database resources to be accessed and managed without requiring users or applications to know the underlying physical infrastructure.
 
**In simple terms:** Virtualization can allow multiple database server environments or instances to run on shared physical infrastructure using virtual machines.
 
---
 
## 9. How is Data Stored in an RDBMS?
 
**Interview Answer:**
 
In an RDBMS, data is stored in a structured format using tables. Each table consists of rows and columns. Rows represent individual records, while columns represent the attributes of those records. SQL is used to create, manage, manipulate, and retrieve this data.
 
**Example:**
 
| EmpID | EmpName | Address | Salary |
|---|---|---|---|
| 1 | Nikhil | Hyderabad | 30000 |
| 2 | Rahul | Madhapur | 40000 |
| 3 | Ravi | Kukatpally | 35000 |
 
---
 
## 10. How is Data Organized in a Database?
 
**Interview Answer:**
 
Data in a relational database is organized into a hierarchy of databases, tables, rows, and columns.
 
**Hierarchy:**
 
Database → Tables → Rows → Columns
 
**Example:**
- **Database:** EmployeeDB
- **Table:** Employee
- **Rows:** Individual employee records
- **Columns:** EmpID, EmpName, Address, and Salary
 
---
 
## 11. What is a Table?
 
**Interview Answer:**
 
A table is a database object used to store and organize related data in a structured format consisting of rows and columns. A database can contain multiple tables, with each table storing a specific category of information.
 
**Example:**
 
An EmployeeDB database may contain:
1. Employee
2. Department
3. Salary
4. Projects
 
Each table stores information related to its purpose.
 
---
 
## 12. What is a Column?
 
**Interview Answer:**
 
A column is a vertical structure in a database table that represents a specific attribute or property of the stored data. Each column has a name and a data type that determines the kind of values it can store.
 
**Example:**
 
In an Employee table, EmpID, EmpName, Address, and Salary are columns.
 
---
 
## 13. What is a Row?
 
**Interview Answer:**
 
A row is a horizontal structure in a database table that represents one complete record. It contains values for the different columns in that table. A row is also known as a record or tuple.
 
**Example:**
 
In the Employee table, the following is one row:
 
```
1, Nikhil, Hyderabad, 30000
```
 
It represents one employee's complete record.
 
---
 
## 14. What is a Key in a Database?
 
**Interview Answer:**
 
A key is a column or combination of columns used to identify records in a table and establish relationships between tables. Keys help enforce uniqueness and maintain data integrity in a relational database.
 
**Examples:**
- **Primary Key:** Uniquely identifies each record in a table.
- **Foreign Key:** Establishes a relationship between tables by referencing a key in another table.
 
---
 
## 15. Database vs Spreadsheet
 
**Interview Answer:**
 
A database is designed to store, manage, and retrieve structured data, support relationships between tables, handle concurrent users, and enforce data integrity. A spreadsheet is generally used for calculations, reporting, and organizing smaller datasets. Databases provide stronger relational integrity and data-management capabilities for enterprise applications.
 
| Database | Spreadsheet |
|---|---|
| Stores and manages structured data. | Organizes data in worksheets. |
| Designed to handle large datasets and application workloads. | Commonly used for calculations, reports, and smaller datasets. |
| Supports relationships between tables. | Does not natively enforce relational table relationships. |
| Supports Primary Key and Foreign Key constraints. | Uses features such as data validation rather than relational constraints. |
| Supports SQL queries. | Uses formulas and spreadsheet functions. |
| Provides database security and permission management. | Commonly uses file and worksheet protection. |
| Examples: SQL Server, Oracle, MySQL. | Examples: Microsoft Excel, Google Sheets. |


---

# 1. CONSTRAINTS

**What are Constraints in SQL Server?**

Constraints are rules applied to table columns to maintain data accuracy, integrity, and consistency. They prevent invalid data from being inserted or updated in a table.

## 1.1 Primary Key Constraint

**Interview Answer:**

A Primary Key uniquely identifies each record in a table. It does not allow duplicate or NULL values. A table can have only one Primary Key, but it can contain multiple columns (Composite Primary Key).

**Syntax:**
```sql
CREATE TABLE Employee
(
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(50),
    Salary DECIMAL(10,2)
);
```

**Example:**
```sql
INSERT INTO Employee
VALUES (1, 'Nikhil', 25000);
```

**Important Points:**
- Does not allow duplicate values.
- Does not allow NULL values.
- Only one Primary Key per table.
- Can consist of multiple columns.

## 1.2 Foreign Key Constraint

**Interview Answer:**

A Foreign Key establishes a relationship between two tables. It references the Primary Key or a UNIQUE key in another table and maintains referential integrity between the tables.

**Syntax:**
```sql
CREATE TABLE Department
(
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50)
);

CREATE TABLE Employee
(
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(50),
    DeptID INT,
    FOREIGN KEY (DeptID)
    REFERENCES Department(DeptID)
);
```

**Example:**
```sql
INSERT INTO Department
VALUES (101, 'IT');

INSERT INTO Employee
VALUES (1, 'Nikhil', 101);
```

**Important Points:**
- A Foreign Key can contain duplicate values.
- A Foreign Key can contain NULL values unless NOT NULL is specified.
- A table can have multiple Foreign Keys.
- It maintains referential integrity.

## 1.3 Unique Key Constraint

**Interview Answer:**

A UNIQUE constraint ensures that all values in a column or combination of columns are unique. It prevents duplicate values and allows NULL values, subject to SQL Server's UNIQUE constraint rules.

**Syntax:**
```sql
CREATE TABLE Employee
(
    EmpID INT PRIMARY KEY,
    Email VARCHAR(100) UNIQUE
);
```

**Example:**
```sql
INSERT INTO Employee
VALUES (1, 'nikhil@gmail.com');
```

**Important Points:**
- Prevents duplicate values.
- A table can have multiple UNIQUE constraints.
- Unlike a Primary Key, a UNIQUE constraint does not inherently mean NOT NULL.
- SQL Server allows only one NULL in a single-column UNIQUE constraint.

## 1.4 NOT NULL Constraint

**Interview Answer:**

The NOT NULL constraint ensures that a column must always contain a value. It prevents users from inserting or updating a record with a NULL value in that column.

**Syntax:**
```sql
CREATE TABLE Employee
(
    EmpID INT,
    EmpName VARCHAR(50) NOT NULL
);
```

**Example:**
```sql
INSERT INTO Employee
VALUES (1, 'Nikhil');
```

Invalid example:
```sql
INSERT INTO Employee
VALUES (2, NULL);
```

## 1.5 NULL

**Interview Answer:**

NULL represents a missing, unknown, or unavailable value in a database. It is not equal to zero or an empty string.

**Syntax:**
```sql
CREATE TABLE Employee
(
    EmpID INT,
    EmpName VARCHAR(50) NULL
);
```

**Example:**
```sql
INSERT INTO Employee
VALUES (1, NULL);
```

To retrieve NULL values:
```sql
SELECT *
FROM Employee
WHERE EmpName IS NULL;
```

## 1.6 DEFAULT Constraint

**Interview Answer:**

A DEFAULT constraint automatically inserts a predefined value into a column when the user does not provide a value during an INSERT operation.

**Syntax:**
```sql
CREATE TABLE Employee
(
    EmpID INT,
    EmpName VARCHAR(50),
    Country VARCHAR(50) DEFAULT 'India'
);
```

**Example:**
```sql
INSERT INTO Employee (EmpID, EmpName)
VALUES (1, 'Nikhil');
```

Result: Country will automatically contain 'India'.

## 1.7 Candidate Key

**Interview Answer:**

A Candidate Key is a minimal set of one or more columns that can uniquely identify each record in a table. A table can have multiple Candidate Keys, and one of them is selected as the Primary Key.

**Example:**

Consider an Employee table:

| EmpID | Email | EmpName |
|---|---|---|
| 1 | nikhil@gmail.com | Nikhil |
| 2 | rahul@gmail.com | Rahul |

Here:
- EmpID can uniquely identify an employee.
- Email can also uniquely identify an employee.

Both are Candidate Keys.

We select EmpID as the Primary Key and Email as an Alternate Key.

**Important:** Candidate Key is a database design concept, not a separate SQL Server constraint.

## 1.8 Super Key

**Interview Answer:**

A Super Key is any combination of one or more columns that can uniquely identify a record in a table. It may contain additional columns that are not required for uniqueness.

**Example:**

Consider an Employee table:

- EmpID
- Email
- EmpName

If EmpID uniquely identifies an employee:

- EmpID is a Super Key.
- EmpID + EmpName is also a Super Key.
- EmpID + Email is also a Super Key.

**Important Difference:**

A Candidate Key is a minimal Super Key, whereas a Super Key may contain additional unnecessary columns.

---

# 2. DATA TYPES

**What are Data Types in SQL Server?**

Data Types define the type of data that can be stored in a table column. They determine how SQL Server stores and processes the data.

## 2.1 CHAR

**Interview Answer:**

CHAR is a fixed-length character data type. It always reserves the specified length, even if the actual value is shorter.

**Syntax:**
```sql
CREATE TABLE Employee
(
    EmpName CHAR(20)
);
```

Example:
```sql
INSERT INTO Employee
VALUES ('Nikhil');
```

## 2.2 VARCHAR

**Interview Answer:**

VARCHAR is a variable-length character data type. It stores only the required character data rather than reserving the entire declared length.

**Syntax:**
```sql
CREATE TABLE Employee
(
    EmpName VARCHAR(50)
);
```

Example:
```sql
INSERT INTO Employee
VALUES ('Nikhil');
```

## 2.3 INT

**Interview Answer:**

INT is a numeric data type used to store whole numbers without decimal values. It supports values ranging from -2,147,483,648 to 2,147,483,647.

**Syntax:**
```sql
CREATE TABLE Employee
(
    EmpID INT
);
```

## 2.4 ID / IDENTITY

**Important:** SQL Server does not have a data type called ID.

You may be referring to IDENTITY.

**Interview Answer:**

IDENTITY is a property used to automatically generate sequential numeric values for a column. It is commonly used for Primary Key columns.

**Syntax:**
```sql
CREATE TABLE Employee
(
    EmpID INT IDENTITY(1,1) PRIMARY KEY,
    EmpName VARCHAR(50)
);
```

Here:
- First value (1) represents the starting value.
- Second value (1) represents the increment value.

Example:
```sql
INSERT INTO Employee (EmpName)
VALUES ('Nikhil');

INSERT INTO Employee (EmpName)
VALUES ('Rahul');
```

Generated IDs: 1, 2.

## 2.5 DECIMAL

**Interview Answer:**

DECIMAL is an exact numeric data type used to store numbers with fixed precision and scale. It is commonly used for salary, financial, and monetary calculations.

**Syntax:**
```sql
CREATE TABLE Employee
(
    Salary DECIMAL(10,2)
);
```

Here:
- 10 represents total digits (Precision).
- 2 represents digits after the decimal point (Scale).

Example:
```sql
INSERT INTO Employee
VALUES (25000.50);
```

## 2.6 DATE

**Interview Answer:**

DATE is used to store date values without time information. It stores the year, month, and day.

**Syntax:**
```sql
CREATE TABLE Employee
(
    JoiningDate DATE
);
```

Example:
```sql
INSERT INTO Employee
VALUES ('2026-12-11');
```

## 2.7 TIME

**Interview Answer:**

TIME is used to store time values without date information. It stores hours, minutes, seconds, and fractional seconds.

**Syntax:**
```sql
CREATE TABLE Employee
(
    LoginTime TIME
);
```

Example:
```sql
INSERT INTO Employee
VALUES ('10:30:00');
```

---

# 3. SQL COMMANDS

**What are SQL Commands?**

SQL Commands are instructions used to create database objects, manipulate data, retrieve records, manage permissions, and control transactions.

SQL commands are commonly classified into five categories.

## 3.1 DDL – Data Definition Language

**Interview Answer:**

DDL commands are used to define, create, and modify database objects such as tables, views, and databases.

### CREATE

Used to create new database objects.

Syntax:
```sql
CREATE TABLE Employee
(
    EmpID INT,
    EmpName VARCHAR(50),
    Salary DECIMAL(10,2)
);
```

### ALTER

**Interview Answer:**

ALTER is a DDL command used to modify the structure of an existing database object, such as adding new columns, modifying existing column definitions, renaming columns, and dropping columns.

SQL Server supports the following operations using ALTER TABLE:

#### 1. ADD

**Interview Answer:**

ADD is used to add a new column to an existing table without affecting the existing records. The new column can also have a specified data type and constraints.

**Syntax:**
```sql
ALTER TABLE Employee
ADD Address VARCHAR(100);
```

**Example:**

```sql
ALTER TABLE Employee
ADD Email VARCHAR(100);
```

To add multiple columns:

```sql
ALTER TABLE Employee
ADD Address VARCHAR(100),
    JoiningDate DATE;
```

#### 2. MODIFY (ALTER COLUMN)

**Interview Answer:**

MODIFY is used to change the definition of an existing column, such as its data type or size. In SQL Server, we use ALTER COLUMN instead of MODIFY.

**Syntax:**
```sql
ALTER TABLE Employee
ALTER COLUMN EmpName VARCHAR(100);
```

**Example:**

Initially:
```sql
EmpName VARCHAR(50)
```

Modify the column size:

```sql
ALTER TABLE Employee
ALTER COLUMN EmpName VARCHAR(100);
```

To change a column's NULL property:

```sql
ALTER TABLE Employee
ALTER COLUMN EmpName VARCHAR(100) NOT NULL;
```

**Important:** Existing data must be compatible with the new data type, size, or NULL requirement.

#### 3. RENAME

**Interview Answer:**

RENAME is used to change the name of an existing table or column without changing its data. In SQL Server, we use the system stored procedure SP_RENAME.

**A. Rename a Table**

Syntax:
```sql
EXEC sp_rename
'Employee',
'EmployeeDetails';
```

Example:
```sql
EXEC sp_rename
'Employee',
'Employee_Info';
```

**B. Rename a Column**

Syntax:
```sql
EXEC sp_rename
'Employee.EmpName',
'EmployeeFullName',
'COLUMN';
```

Example:
```sql
EXEC sp_rename
'Employee.Salary',
'EmpSalary',
'COLUMN';
```

#### 4. DROP

**Interview Answer:**

DROP is used to remove an existing column from a table permanently. It removes the column definition along with the data stored in that column.

**Syntax:**
```sql
ALTER TABLE Employee
DROP COLUMN Address;
```

**Example:**
```sql
ALTER TABLE Employee
DROP COLUMN Email;
```

To drop multiple columns:

```sql
ALTER TABLE Employee
DROP COLUMN Address, Email;
```

**Important:** A column cannot be dropped if dependencies such as constraints or indexes prevent the operation. Those dependencies may need to be removed first.

#### Quick Interview Revision

| Operation | Purpose | SQL Server Syntax |
|---|---|---|
| ADD | Add a new column | `ALTER TABLE ... ADD` |
| MODIFY | Modify an existing column | `ALTER TABLE ... ALTER COLUMN` |
| RENAME | Rename a table or column | `EXEC sp_rename` |
| DROP | Remove an existing column | `ALTER TABLE ... DROP COLUMN` |

### RENAME

Used to rename an existing database object.

In SQL Server, we use the system stored procedure SP_RENAME.

Syntax:
```sql
EXEC sp_rename
'Employee',
'EmployeeDetails';
```

### TRUNCATE

Used to remove all records from a table while retaining its structure.

Syntax:
```sql
TRUNCATE TABLE Employee;
```

Important Points:
- Removes all rows.
- Cannot use WHERE condition.
- Resets IDENTITY to its seed value.
- Cannot truncate a table referenced by a Foreign Key.
- Can be rolled back when executed inside a transaction.

### DROP

Used to completely remove a database object, including its structure and data.

Syntax:
```sql
DROP TABLE Employee;
```

## 3.2 DCL – Data Control Language

**Interview Answer:**

DCL commands are used to control database access and manage permissions for users and roles.

### GRANT

Used to provide permissions to users.

Syntax:
```sql
GRANT SELECT, INSERT
ON Employee
TO Nikhil;
```

### REVOKE

Used to remove previously granted or denied permissions.

Syntax:
```sql
REVOKE SELECT
ON Employee
FROM Nikhil;
```

### DENY

Used to explicitly deny permissions to a user or role.

Syntax:
```sql
DENY DELETE
ON Employee
TO Nikhil;
```

Important Interview Point:

DENY explicitly blocks a permission, whereas REVOKE removes an existing permission assignment. DENY generally takes precedence over GRANT.

## 3.3 DQL – Data Query Language

**Interview Answer:**

DQL is used to retrieve data from database tables without modifying the existing records.

### SELECT

Syntax:
```sql
SELECT *
FROM Employee;
```

To retrieve specific columns:
```sql
SELECT EmpID, EmpName, Salary
FROM Employee;
```

## 3.4 DML – Data Manipulation Language

**Interview Answer:**

DML commands are used to insert, update, and delete records in database tables.

### INSERT

Used to insert new records.

Syntax:
```sql
INSERT INTO Employee
(EmpID, EmpName, Salary)
VALUES
(1, 'Nikhil', 25000);
```

### UPDATE

Used to modify existing records.

Syntax:
```sql
UPDATE Employee
SET Salary = 30000
WHERE EmpID = 1;
```

### DELETE

Used to remove specific records or all records from a table.

Syntax:
```sql
DELETE FROM Employee
WHERE EmpID = 1;
```

## 3.5 TCL – Transaction Control Language

**Interview Answer:**

TCL commands are used to manage database transactions and control whether changes made by DML operations should be permanently saved or rolled back.

### BEGIN TRANSACTION

Used to start a transaction in SQL Server.

Syntax:
```sql
BEGIN TRANSACTION;
```

### COMMIT

Used to permanently save the changes made within a transaction.

Syntax:
```sql
BEGIN TRANSACTION;

UPDATE Employee
SET Salary = 35000
WHERE EmpID = 1;

COMMIT TRANSACTION;
```

### ROLLBACK

Used to undo changes made within an uncommitted transaction.

Syntax:
```sql
BEGIN TRANSACTION;

UPDATE Employee
SET Salary = 50000
WHERE EmpID = 1;

ROLLBACK TRANSACTION;
```

**Important SQL Server Interview Point:**

SQL Server uses BEGIN TRANSACTION rather than START TRANSACTION. COMMIT and ROLLBACK are used to complete or undo the transaction.

---

# 4. SQL CLAUSES

**What are Clauses in SQL Server?**

Clauses are components of a SQL statement used to filter, sort, group, and retrieve records based on specific conditions.

## 4.1 WHERE

**Interview Answer:**

WHERE is used to filter records based on specified conditions. It filters individual rows before grouping and aggregation.

Syntax:
```sql
SELECT *
FROM Employee
WHERE Salary > 30000;
```

## 4.2 ORDER BY

**Interview Answer:**

ORDER BY is used to sort the result set in ascending or descending order based on one or more columns.

Syntax:
```sql
SELECT *
FROM Employee
ORDER BY Salary ASC;
```

Descending:
```sql
SELECT *
FROM Employee
ORDER BY Salary DESC;
```

Using an aggregate function:
```sql
SELECT DeptID, MAX(Salary) AS MaxSalary
FROM Employee
GROUP BY DeptID
ORDER BY MaxSalary DESC;
```

**Important:** Aggregate functions are used in SELECT, HAVING, and other appropriate expressions. ORDER BY sorts the resulting records.

## 4.3 GROUP BY

**Interview Answer:**

GROUP BY is used to group records that have the same values in specified columns. It is commonly used with aggregate functions such as COUNT, SUM, AVG, MIN, and MAX.

Syntax:
```sql
SELECT DeptID, COUNT(*) AS TotalEmployees
FROM Employee
GROUP BY DeptID;
```

## 4.4 HAVING

**Interview Answer:**

HAVING is used to filter grouped records based on aggregate conditions. It is generally used along with GROUP BY.

Syntax:
```sql
SELECT DeptID, COUNT(*) AS TotalEmployees
FROM Employee
GROUP BY DeptID
HAVING COUNT(*) > 2;
```

## 4.5 DISTINCT

**Interview Answer:**

DISTINCT is used to eliminate duplicate records from the result set and return only unique values.

Syntax:
```sql
SELECT DISTINCT DeptID
FROM Employee;
```

## 4.6 BETWEEN

**Interview Answer:**

BETWEEN is used to retrieve records within a specified range of values. It includes both the starting and ending values.

Syntax:
```sql
SELECT *
FROM Employee
WHERE Salary BETWEEN 20000 AND 50000;
```

**Important:** BETWEEN is inclusive of both boundaries.

---

# 5. AGGREGATE FUNCTIONS

**What are Aggregate Functions?**

Aggregate functions perform calculations on a group of rows and return a single result.

### MAX()

Returns the highest value.

```sql
SELECT MAX(Salary)
FROM Employee;
```

### MIN()

Returns the lowest value.

```sql
SELECT MIN(Salary)
FROM Employee;
```

### AVG()

Returns the average value.

```sql
SELECT AVG(Salary)
FROM Employee;
```

### COUNT()

Returns the number of records.

```sql
SELECT COUNT(*)
FROM Employee;
```

### SUM()

Returns the total of numeric values.

```sql
SELECT SUM(Salary)
FROM Employee;
```

**Important Interview Points:**

- COUNT(*) counts all rows.
- COUNT(ColumnName) counts non-NULL values.
- SUM(), AVG(), MIN(), and MAX() ignore NULL values.
- Aggregate functions are commonly used with GROUP BY and HAVING.

---

# 6. SQL OPERATORS

**What are Operators in SQL Server?**

Operators are symbols or keywords used to perform calculations, comparisons, and logical operations in SQL statements.

## 6.1 Arithmetic Operators

Used to perform mathematical calculations.

| Operator | Description |
|---|---|
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |

Example:
```sql
SELECT
    100 + 50 AS Addition,
    100 - 50 AS Subtraction,
    100 * 50 AS Multiplication,
    100 / 50 AS Division;
```

## 6.2 Relational Operators

Used to compare two values.

| Operator | Description |
|---|---|
| > | Greater than |
| >= | Greater than or equal to |
| < | Less than |
| <= | Less than or equal to |
| = | Equal to |
| != | Not equal to |

Example:
```sql
SELECT *
FROM Employee
WHERE Salary >= 30000;
```

Note: SQL Server also supports <> as the standard not-equal operator.

## 6.3 Logical Operators

Used to combine multiple conditions.

### AND

Returns records when all specified conditions are TRUE.

```sql
SELECT *
FROM Employee
WHERE Salary > 20000
AND DeptID = 101;
```

### OR

Returns records when at least one condition is TRUE.

```sql
SELECT *
FROM Employee
WHERE DeptID = 101
OR DeptID = 102;
```

### NOT

Reverses the result of a condition.

```sql
SELECT *
FROM Employee
WHERE NOT Salary > 30000;
```

## 6.4 NULL Operator – IS NULL

Used to retrieve records where a column contains NULL values.

Syntax:
```sql
SELECT *
FROM Employee
WHERE Address IS NULL;
```

## 6.5 NOT NULL Operator – IS NOT NULL

Used to retrieve records where a column does not contain NULL values.

Syntax:
```sql
SELECT *
FROM Employee
WHERE Address IS NOT NULL;
```

**Important:** NULL cannot be compared using = or !=. Always use IS NULL or IS NOT NULL.

## 6.6 IN Operator

Used to retrieve records matching any value in a specified list.

Syntax:
```sql
SELECT *
FROM Employee
WHERE DeptID IN (101, 102, 103);
```

## 6.7 NOT IN Operator

Used to retrieve records that do not match any value in a specified list.

Syntax:
```sql
SELECT *
FROM Employee
WHERE DeptID NOT IN (101, 102);
```

**Important:** If the NOT IN list contains NULL, the comparison can produce UNKNOWN and return no matching rows. Handle NULL values carefully.

---

# 7. JOINS

**What are Joins in SQL Server?**

Joins are used to retrieve related data from two or more tables based on a common column or matching condition.

Consider these two tables:

### Department

| DeptID | DeptName |
|---|---|
| 101 | IT |
| 102 | HR |
| 103 | Finance |

### Employee

| EmpID | EmpName | DeptID |
|---|---|---|
| 1 | Nikhil | 101 |
| 2 | Rahul | 102 |
| 3 | Ravi | 101 |
| 4 | Ram | NULL |

## 7.1 INNER JOIN

**Interview Answer:**

INNER JOIN returns only the matching records between two tables based on the specified join condition. Records without matching values in either table are excluded.

Syntax:
```sql
SELECT E.EmpName, D.DeptName
FROM Employee E
INNER JOIN Department D
ON E.DeptID = D.DeptID;
```

Result:

| EmpName | DeptName |
|---|---|
| Nikhil | IT |
| Rahul | HR |
| Ravi | IT |

## 7.2 LEFT JOIN

**Interview Answer:**

LEFT JOIN returns all records from the left-side table and matching records from the right-side table. If there is no match, NULL values are returned for the right-side columns.

Syntax:
```sql
SELECT E.EmpName, D.DeptName
FROM Employee E
LEFT JOIN Department D
ON E.DeptID = D.DeptID;
```

Result:

| EmpName | DeptName |
|---|---|
| Nikhil | IT |
| Rahul | HR |
| Ravi | IT |
| Ram | NULL |

## 7.3 RIGHT JOIN

**Interview Answer:**

RIGHT JOIN returns all records from the right-side table and matching records from the left-side table. If there is no match, NULL values are returned for the left-side columns.

Syntax:
```sql
SELECT E.EmpName, D.DeptName
FROM Employee E
RIGHT JOIN Department D
ON E.DeptID = D.DeptID;
```

Result:

| EmpName | DeptName |
|---|---|
| Nikhil | IT |
| Ravi | IT |
| Rahul | HR |
| NULL | Finance |

## 7.4 FULL OUTER JOIN

**Interview Answer:**

FULL OUTER JOIN returns all matching and non-matching records from both tables. If a record does not have a matching record in the other table, SQL Server returns NULL values for the missing columns.

Syntax:
```sql
SELECT E.EmpName, D.DeptName
FROM Employee E
FULL OUTER JOIN Department D
ON E.DeptID = D.DeptID;
```

Result:

| EmpName | DeptName |
|---|---|
| Nikhil | IT |
| Rahul | HR |
| Ravi | IT |
| Ram | NULL |
| NULL | Finance |

---

# 8. SUBQUERY

**What is a Subquery in SQL Server?**

A Subquery is a query written inside another SQL query. It is used to retrieve data that is required by the outer query.

The inner query executes to provide results to the outer query, depending on the type of subquery and execution plan.

## Example 1: Find employees earning more than the average salary.

Syntax:
```sql
SELECT *
FROM Employee
WHERE Salary >
(
    SELECT AVG(Salary)
    FROM Employee
);
```

Explanation:

1. The inner query calculates the average salary.
2. The outer query retrieves employees whose salary is greater than that average.

## Example 2: Find employees working in the IT department.

```sql
SELECT *
FROM Employee
WHERE DeptID =
(
    SELECT DeptID
    FROM Department
    WHERE DeptName = 'IT'
);
```

## Types of Subqueries

**1. Single-row Subquery:**

Returns a single value or one row.

**2. Multiple-row Subquery:**

Returns multiple rows and is commonly used with IN, ANY, and ALL.

**3. Correlated Subquery:**

A subquery that references columns from the outer query. It is logically evaluated for each outer row, although SQL Server may optimize its execution.

Example:
```sql
SELECT *
FROM Employee E
WHERE Salary >
(
    SELECT AVG(Salary)
    FROM Employee
    WHERE DeptID = E.DeptID
);
```

This retrieves employees earning more than their respective department's average salary.

---

# 9. NORMALIZATION

**What is Normalization in SQL Server?**

Normalization is a database design technique used to organize data into multiple related tables to reduce data redundancy and prevent insertion, update, and deletion anomalies.

The main objective is to maintain data consistency and improve database structure.

## 9.1 First Normal Form (1NF)

**Interview Answer:**

A table is in First Normal Form when each column contains atomic values, meaning each cell should contain only one value. There should be no repeating groups or multiple values in a single column.

**Example – Before 1NF:**

| EmpID | EmpName | Skills |
|---|---|---|
| 1 | Nikhil | SQL, Python |
| 2 | Rahul | Java, AWS |

Here, the Skills column contains multiple values.

**After 1NF:**

| EmpID | EmpName | Skill |
|---|---|---|
| 1 | Nikhil | SQL |
| 1 | Nikhil | Python |
| 2 | Rahul | Java |
| 2 | Rahul | AWS |

Now every cell contains a single value.

## 9.2 Second Normal Form (2NF)

**Interview Answer:**

A table is in Second Normal Form when it is already in 1NF and every non-key attribute is fully dependent on the entire Candidate Key. It eliminates partial dependencies.

**Example – Before 2NF:**

Consider an EmployeeProject table:

| EmpID | ProjectID | EmpName | ProjectName |
|---|---|---|---|
| 1 | 101 | Nikhil | Banking |
| 2 | 102 | Rahul | E-commerce |

Assume the Primary Key is (EmpID, ProjectID).

Here:
- EmpName depends only on EmpID.
- ProjectName depends only on ProjectID.

These are partial dependencies.

**After 2NF:**

Employee Table:

| EmpID | EmpName |
|---|---|
| 1 | Nikhil |
| 2 | Rahul |

Project Table:

| ProjectID | ProjectName |
|---|---|
| 101 | Banking |
| 102 | E-commerce |

EmployeeProject Table:

| EmpID | ProjectID |
|---|---|
| 1 | 101 |
| 2 | 102 |

Now the partial dependencies are eliminated.

## 9.3 Third Normal Form (3NF)

**Interview Answer:**

A table is in Third Normal Form when it is already in 2NF and has no transitive dependencies. Every non-key attribute must depend directly on the Candidate Key, not on another non-key attribute.

**Example – Before 3NF:**

| EmpID | EmpName | DeptID | DeptName |
|---|---|---|---|
| 1 | Nikhil | 101 | IT |
| 2 | Rahul | 102 | HR |

Here:
- EmpID determines EmpName and DeptID.
- DeptID determines DeptName.

Therefore, DeptName is transitively dependent on EmpID.

**After 3NF:**

Employee Table:

| EmpID | EmpName | DeptID |
|---|---|---|
| 1 | Nikhil | 101 |
| 2 | Rahul | 102 |

Department Table:

| DeptID | DeptName |
|---|---|
| 101 | IT |
| 102 | HR |

Now the transitive dependency is eliminated.

---

# 10. IMPORTANT INTERVIEW REVISION POINTS

| Topic | Important Point |
|---|---|
| Primary Key | Unique + NOT NULL |
| Foreign Key | Maintains referential integrity |
| Unique Key | Prevents duplicate values |
| Candidate Key | Minimal Super Key |
| Super Key | Uniquely identifies a record |
| CHAR | Fixed-length character |
| VARCHAR | Variable-length character |
| INT | Whole numbers |
| IDENTITY | Automatically generates numeric values |
| DECIMAL | Exact numeric values |
| DATE | Stores date only |
| TIME | Stores time only |
| DDL | Defines database objects |
| DML | Manipulates table records |
| DCL | Manages permissions |
| DQL | Retrieves data |
| TCL | Controls transactions |
| WHERE | Filters individual rows |
| GROUP BY | Groups records |
| HAVING | Filters grouped records |
| ORDER BY | Sorts records |
| DISTINCT | Removes duplicate results |
| INNER JOIN | Returns matching records |
| LEFT JOIN | All left + matching right |
| RIGHT JOIN | All right + matching left |
| FULL OUTER JOIN | All matching and non-matching records |
| Subquery | Query inside another query |
| 1NF | Atomic values |
| 2NF | No partial dependency |
| 3NF | No transitive dependency |

# 11. IMPORTANT SQL SERVER PRACTICAL NOTES

Remember these SQL Server-specific corrections:

1. **RENAME:** SQL Server uses `sp_rename`; RENAME is not a standalone DDL statement.
2. **START TRANSACTION:** SQL Server uses `BEGIN TRANSACTION`.
3. **ID:** There is no ID data type. IDENTITY is a column property.
4. **NULL:** Use `IS NULL`, not `= NULL`.
5. **NOT NULL:** It is a column constraint, not a separate SQL operator.
6. **Candidate Key and Super Key:** These are relational database concepts, not separate SQL Server constraints.
7. **TRUNCATE:** It removes all records but retains the table structure.
8. **DECIMAL(10,2):** 10 is precision and 2 is scale.
9. **BETWEEN:** Includes both starting and ending values.
10. **HAVING:** Filters groups, whereas WHERE filters individual rows.

**End of SQL Server Fundamentals Interview Notes.**