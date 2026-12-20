# Table Contents

- [Full Database Backup](#Full-Database-Backup)
- [Differential Database Backup](#Differential-Database-Backup)
- [Transaction Log Backup](#Transaction-Log-Backup)
- [Tail-Log Backup](#Tail-Log-Backup)
- [Difference Between All Four Backup Types](#Difference-Between-All-Four-Backup-Types) 
- [Recovery Model](#Recovery-Model)
- [Simple Recovery Model](#Simple-Recovery-Model)
- [Full Recovery Model](#Full-Recovery-Model)
- [Bulk-Logged Recovery Model](#Bulk-Logged-Recovery-Model)
- [Full Database Restore](#Full-Database-Restore)
- [Differential Database Restore](#Differential-Database-Restore)
- [Transaction Log Restore](#Transaction-Log-Restore)
- [Tail-Log Restore](#Tail-Log-Restore)
- [WITH NORECOVERY](#WITH-NORECOVERY)
- [WITH RECOVERY](#WITH-RECOVERY)
- [INDEXES](#INDEXES)
- [PAGE-RESTORE](#PAGE-RESTORE)
- [FILE-FILEGROUP RESTORE](#FILE-FILEGROUP-RESTORE)
- [Point-in-Time Recovery in SQL Server?](#Point-in-Time-Recovery-in-SQL-Server)
- [STOPAT in SQL Server](#STOPAT-in-SQL-Server)
- [Fixed Database Roles in SQL Server](#Fixed-Database-Roles-in-SQL-Server)
- [User-Defined Database Roles in SQL Server](#User-Defined-Database-Roles-in-SQL-Server)

# 1. Full Database Backup

## Interview question: What is a Full Database Backup?

### Interview-ready answer:

- A Full Database Backup is a complete backup of the database, including all the data and sufficient transaction log information required to recover the database to a consistent state.

- It serves as the baseline for other backup types, such as differential and transaction log backups.

- In production environments, we generally schedule full database backups during off-peak hours, depending on database size and business requirements.

> Example command:

```sql BACKUP DATABASE EmployeeDB
TO DISK = 'D:\SQLBackups\EmployeeDB_Full.bak'
WITH
    INIT,
    COMPRESSION,
    STATS = 10;
```

---

# Differential Database Backup

## Interview question: What is a Differential Backup?

### Interview-ready answer:

- A Differential Backup captures all the data extents that have changed since the last full database backup.

- It does not back up only the changes since the previous differential backup. Every differential backup is based on the last full backup.

- As time passes, differential backup sizes may increase because they include cumulative changes since the last full backup.

> Example command:

```sql
BACKUP DATABASE EmployeeDB
TO DISK = 'D:\SQLBackups\EmployeeDB_Diff.bak'
WITH
    DIFFERENTIAL,
    INIT,
    COMPRESSION,
    STATS = 10;
```

---

# Transaction Log Backup

## Interview question: What is a Transaction Log Backup?

### Interview-ready answer:

- A Transaction Log Backup captures the transaction log records generated since the previous transaction log backup.

- It helps us restore a database to a specific point in time, which is very useful in production environments when accidental data deletion or unwanted transactions occur.

- Transaction log backups are supported when the database is using the Full or Bulk-Logged recovery model.

- We generally schedule transaction log backups at regular intervals, such as every 5, 10, or 15 minutes, depending on the business RPO requirements.

> Example command:

```sql
BACKUP LOG EmployeeDB
TO DISK = 'D:\SQLBackups\EmployeeDB_Log.trn'
WITH
    INIT,
    COMPRESSION,
    STATS = 10;
```

---

# Tail-Log Backup

## Interview question: What is a Tail-Log Backup?

### Interview-ready answer:

- A Tail-Log Backup is the backup of the transaction log records that have not yet been backed up, usually taken just before restoring a database.

- It is primarily used during disaster recovery when a database fails or becomes damaged, and we want to preserve the latest possible transactions before starting the restore operation.

- This helps minimize data loss, provided the transaction log is accessible and the backup can be completed.

> Example command:

```sql
BACKUP LOG EmployeeDB
TO DISK = 'D:\SQLBackups\EmployeeDB_TailLog.trn'
WITH
    NO_TRUNCATE,
    NORECOVERY,
    COMPRESSION,
    STATS = 10;
```

---

### Difference Between All Four Backup Types

| Backup type     | What does it capture?                 | Main purpose                       |
| --------------- | ------------------------------------- | ---------------------------------- |
| Full            | Complete database                     | Baseline backup                    |
| Differential    | Changes since last full backup        | Faster restoration                 |
| Transaction Log | Log records since previous log backup | Point-in-time recovery             |
| Tail-Log        | Remaining unbacked-up log records     | Minimize data loss during recovery |

---

# Recovery Model?

## Interview question: What is a Recovery Model in SQL Server?

### Interview-ready answer:

- A Recovery Model in SQL Server defines how SQL Server manages transaction log records and what backup and restore operations are available to recover a database after a failure.

- SQL Server provides three recovery models: Simple, Full, and Bulk-Logged.

---

# Simple Recovery Model

## Interview question: What is the Simple Recovery Model?

### Interview-ready answer:

- The Simple Recovery Model automatically reclaims inactive transaction log space during checkpoint operations, so regular transaction log backups are not required.

- In this model, we can perform full and differential backups, but transaction log backups are not supported.

- If a database failure occurs, we can restore the database using full and differential backups, but point-in-time recovery is not available.

> Example command:

```sql
ALTER DATABASE EmployeeDB
SET RECOVERY SIMPLE;
```

---

# Full Recovery Model

## Interview question: What is the Full Recovery Model?

### Interview-ready answer:

- The Full Recovery Model maintains transaction log records until they are backed up or otherwise become eligible for truncation.

- In this model, we can perform full, differential, and transaction log backups.

- It supports point-in-time recovery, which means we can restore a database to a specific time before an accidental deletion or unwanted transaction.

- In production environments, we generally use the Full Recovery Model when business applications require minimum data loss and better recovery options.

> Example command:

```sql
ALTER DATABASE EmployeeDB
SET RECOVERY FULL;
```

---

# Bulk-Logged Recovery Model

## Interview question: What is the Bulk-Logged Recovery Model?

### Interview-ready answer:

- The Bulk-Logged Recovery Model is similar to the Full Recovery Model, but it is designed to reduce transaction log usage for certain bulk operations.

- Operations such as bulk imports, SELECT INTO, and index rebuilds can use minimal logging under qualifying conditions.

- It supports full, differential, and transaction log backups. However, if a log backup contains minimally logged operations, point-in-time recovery to a time within that backup is not possible.

- We generally use this model temporarily during large bulk data-loading operations, depending on business requirements.

> Example command:

```sql
ALTER DATABASE EmployeeDB
SET RECOVERY BULK_LOGGED;
```

---

# Full Database Restore

## Interview question: What is a Full Database Restore?

### Interview-ready answer:

- A Full Database Restore is the process of restoring a database from a previously taken full database backup.

- It restores the complete database, including database objects and data, to the state captured by that backup.

- In production environments, we generally perform a full restore as the first step of database recovery. If additional differential or transaction log backups are available, we restore them afterward to bring the database closer to the required recovery point.

> Example command:

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Full.bak'
WITH
    NORECOVERY,
    REPLACE,
    STATS = 10;
```

---

# Differential Database Restore

## Interview question: What is a Differential Restore?

### Interview-ready answer:

- A Differential Restore is the process of restoring a differential backup after restoring its corresponding full database backup.

- A differential backup contains all changed data extents since the last full backup. Therefore, during restoration, we restore the full backup first and then the latest differential backup.

- This helps reduce restoration time because we do not need to restore multiple differential backups.

> Example command:

> Step 1: Restore Full Backup

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Full.bak'
WITH NORECOVERY;
```

> Step 2: Restore Differential Backup

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Diff.bak'
WITH NORECOVERY;
```

---

# Transaction Log Restore

## Interview question: What is a Transaction Log Restore?

### Interview-ready answer:

- A Transaction Log Restore is the process of restoring transaction log backups after restoring the full backup and, if available, the differential backup.

- It allows us to recover a database to a specific point in time by applying transaction log backups in the correct sequence.

- In production environments, we use transaction log restores when we need to minimize data loss, especially in cases such as accidental data deletion or unwanted transactions.

> Example command:

> Step 1: Restore Full Backup

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Full.bak'
WITH NORECOVERY;
```

> Step 2: Restore Differential Backup (if available)

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Diff.bak'
WITH NORECOVERY;
```

> Step 3: Restore Transaction Log Backup 1

```sql
RESTORE LOG EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Log1.trn'
WITH NORECOVERY;
```

> Step 4: Restore Transaction Log Backup 2

```sql
RESTORE LOG EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Log2.trn'
WITH NORECOVERY;
```

> Step 5: Bring Database Online

```sql
RESTORE DATABASE EmployeeDB
WITH RECOVERY;
```

---

# Tail-Log Restore

## Interview question: What is a Tail-Log Restore?

### Interview-ready answer:

- A Tail-Log Restore is the process of applying a tail-log backup as the final transaction log backup during database recovery.

- Before starting the restore operation, we try to take a tail-log backup to capture transaction log records that have not yet been backed up.

- This is especially useful during production disaster recovery because it helps minimize data loss by preserving the latest available transactions.

> Step 1: Take a Tail-Log Backup

```sql
BACKUP LOG EmployeeDB
TO DISK = 'D:\SQLBackups\EmployeeDB_TailLog.trn'
WITH
    NORECOVERY,
    COMPRESSION,
    STATS = 10;
```

> Step 2: Restore Full Backup

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Full.bak'
WITH NORECOVERY;
```

> Step 3: Restore Differential Backup (if available)

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Diff.bak'
WITH NORECOVERY;
```

> Step 4: Restore Transaction Log Backups

```sql
RESTORE LOG EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Log.trn'
WITH NORECOVERY;
```

> Step 5: Restore Tail-Log Backup

```sql
RESTORE LOG EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_TailLog.trn'
WITH RECOVERY;
```

---

# WITH NORECOVERY

## Interview question: What is WITH NORECOVERY in SQL Server?

### Interview-ready answer:

- WITH NORECOVERY is an option used during database restoration that keeps the database in a restoring state without bringing it online.

- We use it when additional differential or transaction log backups need to be restored.

- It allows us to continue applying multiple backups until the complete restore sequence is finished.

> Example command:

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Full.bak'
WITH NORECOVERY;
```

---

# WITH RECOVERY

## Interview question: What is WITH RECOVERY in SQL Server?

### Interview-ready answer:

- WITH RECOVERY is an option used during database restoration to complete the restore process and bring the database online.

- When we use this option, SQL Server performs the required recovery operations, rolls back uncommitted transactions, and makes the database available for users.

- We use it after restoring the final required backup.


> Example command:

```sql
RESTORE DATABASE EmployeeDB
WITH RECOVERY;
```

---

# INDEXES

## Index in SQL Server

### Interview-ready answer:

- An Index in SQL Server is a database object that helps improve query performance by allowing SQL Server to find data more efficiently without scanning the entire table.

- Indexes work similarly to an index in a book, where we can quickly locate the required information instead of reading every page.

- As a DBA, I create and maintain indexes based on query execution plans, workload analysis, and performance requirements.

> Example:

```sql
CREATE INDEX IX_Employee_EmpName
ON Employee(EmpName);
```

### Clustered Index Interview-ready answer:

- A Clustered Index determines the logical order of data rows in a table based on the index key. The actual table data is stored at the leaf level of the clustered index.

> Example:

```sql
CREATE CLUSTERED INDEX IX_Employee_ID
ON Employee(ID);
```

### Nonclustered Index Interview-ready answer:

- A Nonclustered Index is a separate structure that stores the indexed column values along with pointers to the actual data rows.

- It helps SQL Server retrieve specific records efficiently without scanning the entire table.

> Example:

```sql
CREATE NONCLUSTERED INDEX IX_Employee_EmpName
ON Employee(EmpName);
```

### Unique Index Interview-ready answer:

- A Unique Index ensures that duplicate key values are not allowed in the indexed column or combination of columns.

- It helps maintain data integrity and also improves data retrieval performance.

> Example:

```sql
CREATE UNIQUE INDEX IX_Employee_Email
ON Employee(Email);
```

### Composite Index Interview-ready answer:

- A Composite Index is an index created on two or more columns.

- We use it when queries frequently filter or search using multiple columns together.

> Example:

```sql
CREATE INDEX IX_Employee_Name_City
ON Employee(EmpName, City);
```

### Index Fragmentation Interview-ready answer:

- Index Fragmentation occurs when the logical order of index pages does not match their physical page arrangement efficiently, or when pages have excessive unused space.

- As a DBA, I monitor index fragmentation and decide whether to reorganize or rebuild indexes based on fragmentation levels, page counts, and workload.

---

# PAGE RESTORE

## Page Restore in SQL Server 

### Interview-ready answer:

- Page Restore is a recovery operation in SQL Server used to restore one or more damaged database pages instead of restoring the entire database.

- As a DBA, I first identify the damaged pages using DBCC CHECKDB or SQL Server error logs, then restore the affected pages from a valid backup and apply the required transaction log backups to bring those pages up to date.

---

# FILE FILEGROUP RESTORE

## File Restore in SQL Server Interview-ready answer:

- File Restore is a recovery operation used to restore individual database files instead of restoring the entire database.

- For example, if a database contains multiple data files and one data file becomes corrupted or unavailable, we can restore the affected file from a valid backup.

---

### Filegroup Restore Interview-ready answer:

- A Filegroup Restore is the process of restoring one or more database files that belong to a particular filegroup.

- In SQL Server, a filegroup is a logical container used to organize database data files.

- If a particular filegroup becomes damaged, we can restore that filegroup instead of restoring the entire database, provided the database design and recovery requirements support it.

---

# Point-in-Time Recovery in SQL Server?

## Interview-ready answer:

- Point-in-Time Recovery is a restore operation that allows us to recover a database to a specific date and time instead of restoring it only to the latest available backup.

- We mainly use it when accidental data deletion, unwanted updates, or incorrect transactions occur in a production database.

- As a DBA, I identify the exact time before the incident, restore the full backup, followed by the latest differential backup if available, and then apply the transaction log backups using the STOPAT option.

- Finally, I bring the database online and validate the recovered data.



> Step 1: Restore Full Backup.

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Full.bak'
WITH NORECOVERY;
```

> Step 2: Restore Differential Backup (if available).

```sql
RESTORE DATABASE EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Diff.bak'
WITH NORECOVERY;
```

> Step 3: Restore Transaction Log Backup to the required time.

```sql
RESTORE LOG EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Log.trn'
WITH
    STOPAT = '2026-12-18T14:25:00',
    RECOVERY;
```

---

# STOPAT in SQL Server

- STOPAT is an option used with the RESTORE LOG command to specify the exact date and time up to which we want to restore the database.

- It is mainly used for point-in-time recovery when we need to recover a database before an accidental deletion or unwanted transaction.

>Example:

```sql
RESTORE LOG EmployeeDB
FROM DISK = 'D:\SQLBackups\EmployeeDB_Log.trn'
WITH
    STOPAT = '2026-12-18T14:25:00',
    RECOVERY;
```

# Fixed Database Roles in SQL Server

- Fixed Database Roles are predefined database-level roles available in SQL Server with a specific set of permissions.

- These roles help DBAs manage database permissions without granting individual permissions to every user.

- For example, if a user needs read-only access to a database, we can add that user to the db_datareader role instead of granting SELECT permission on every table individually.

| Role                | Purpose                                                           |
| ------------------- | ----------------------------------------------------------------- |
| `db_owner`          | Has full control over the database.                               |
| `db_securityadmin`  | Manages database permissions and role membership.       -          |
| `db_accessadmin`    | Adds or removes database access for logins.                       |
| `db_backupoperator` | Can back up the database.                                         |
| `db_ddladmin`       | Can execute DDL commands such as CREATE, ALTER and DROP.          |
| `db_datareader`     | Can read data from all user tables and views.                     |
| `db_datawriter`     | Can insert, update and delete data in all user tables and views.  |
| `db_denydatareader` | Denies SELECT access to user tables and views.                    |
| `db_denydatawriter` | Denies INSERT, UPDATE and DELETE access to user tables and views. |

---

## How to Assign a Fixed Database Role to a user?

### Example scenario:

- Suppose the client requests read-only access to the EmployeeDB database for a particular user.

> Step 1: Create a database user if it does not exist.

```sql
USE EmployeeDB;
GO

CREATE USER Rahul
FOR LOGIN Rahul;
GO
```

> Step 2: Add the user to the db_datareader role.

```sql
ALTER ROLE db_datareader
ADD MEMBER Rahul;
GO
```
> Now Rahul can read data from all user tables and views in EmployeeDB.

> To add a user to db_datawriter:

```sql
ALTER ROLE db_datawriter
ADD MEMBER Rahul;
```

> To remove a user from a role:

```sql
ALTER ROLE db_datareader
DROP MEMBER Rahul;
```

---

# User-Defined Database Roles in SQL Server

- User-Defined Database Roles are custom roles created by DBAs to manage database permissions according to business requirements.

- Unlike fixed database roles, user-defined roles allow us to define specific permissions based on application or user responsibilities.

- For example, if a client wants a user to have permission to read and insert records but not update or delete them, we can create a custom role and grant only SELECT and INSERT permissions.

## How do you create a User-Defined Database Role

### Example scenario:


> Step 1: Create a User-Defined Role.

```sql
USE EmployeeDB;
GO

CREATE ROLE Employee_Read_Insert;
GO
```

> Step 2: Grant SELECT Permission.

```sql
GRANT SELECT
ON dbo.Employee
TO Employee_Read_Insert;
GO
```

> Step 3: Grant INSERT Permission.

```sql
GRANT INSERT
ON dbo.Employee
TO Employee_Read_Insert;
GO
```

> Step 4: Create a User (if it does not exist).

```sql
CREATE USER Rahul
FOR LOGIN Rahul;
GO
```

> Step 5: Add the User to the Custom Role.

```sql
ALTER ROLE Employee_Read_Insert
ADD MEMBER Rahul;
GO
```

