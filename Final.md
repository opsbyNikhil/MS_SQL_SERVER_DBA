# Table Contents

- [Table Contents](#table-contents)
- [1. Full Database Backup](#1-full-database-backup)
  - [Interview question: What is a Full Database Backup?](#interview-question-what-is-a-full-database-backup)
    - [Interview-ready answer:](#interview-ready-answer)
- [Differential Database Backup](#differential-database-backup)
  - [Interview question: What is a Differential Backup?](#interview-question-what-is-a-differential-backup)
    - [Interview-ready answer:](#interview-ready-answer-1)
- [Transaction Log Backup](#transaction-log-backup)
  - [Interview question: What is a Transaction Log Backup?](#interview-question-what-is-a-transaction-log-backup)
    - [Interview-ready answer:](#interview-ready-answer-2)
- [Tail-Log Backup](#tail-log-backup)
  - [Interview question: What is a Tail-Log Backup?](#interview-question-what-is-a-tail-log-backup)
    - [Interview-ready answer:](#interview-ready-answer-3)
    - [Difference Between All Four Backup Types](#difference-between-all-four-backup-types)
- [Recovery Model?](#recovery-model)
  - [Interview question: What is a Recovery Model in SQL Server?](#interview-question-what-is-a-recovery-model-in-sql-server)
    - [Interview-ready answer:](#interview-ready-answer-4)
- [Simple Recovery Model](#simple-recovery-model)
  - [Interview question: What is the Simple Recovery Model?](#interview-question-what-is-the-simple-recovery-model)
    - [Interview-ready answer:](#interview-ready-answer-5)
- [Full Recovery Model](#full-recovery-model)
  - [Interview question: What is the Full Recovery Model?](#interview-question-what-is-the-full-recovery-model)
    - [Interview-ready answer:](#interview-ready-answer-6)
- [Bulk-Logged Recovery Model](#bulk-logged-recovery-model)
  - [Interview question: What is the Bulk-Logged Recovery Model?](#interview-question-what-is-the-bulk-logged-recovery-model)
    - [Interview-ready answer:](#interview-ready-answer-7)
- [Full Database Restore](#full-database-restore)
  - [Interview question: What is a Full Database Restore?](#interview-question-what-is-a-full-database-restore)
    - [Interview-ready answer:](#interview-ready-answer-8)
- [Differential Database Restore](#differential-database-restore)
  - [Interview question: What is a Differential Restore?](#interview-question-what-is-a-differential-restore)
    - [Interview-ready answer:](#interview-ready-answer-9)
- [Transaction Log Restore](#transaction-log-restore)
  - [Interview question: What is a Transaction Log Restore?](#interview-question-what-is-a-transaction-log-restore)
    - [Interview-ready answer:](#interview-ready-answer-10)
- [Tail-Log Restore](#tail-log-restore)
  - [Interview question: What is a Tail-Log Restore?](#interview-question-what-is-a-tail-log-restore)
    - [Interview-ready answer:](#interview-ready-answer-11)
- [WITH NORECOVERY](#with-norecovery)
  - [Interview question: What is WITH NORECOVERY in SQL Server?](#interview-question-what-is-with-norecovery-in-sql-server)
    - [Interview-ready answer:](#interview-ready-answer-12)
- [WITH RECOVERY](#with-recovery)
  - [Interview question: What is WITH RECOVERY in SQL Server?](#interview-question-what-is-with-recovery-in-sql-server)
    - [Interview-ready answer:](#interview-ready-answer-13)
- [INDEXES](#indexes)
  - [Index in SQL Server](#index-in-sql-server)
    - [Interview-ready answer:](#interview-ready-answer-14)
    - [Clustered Index Interview-ready answer:](#clustered-index-interview-ready-answer)
    - [Nonclustered Index Interview-ready answer:](#nonclustered-index-interview-ready-answer)
    - [Unique Index Interview-ready answer:](#unique-index-interview-ready-answer)
    - [Composite Index Interview-ready answer:](#composite-index-interview-ready-answer)
    - [Index Fragmentation Interview-ready answer:](#index-fragmentation-interview-ready-answer)
- [EXTENTS](#extents)
  - [Extents in SQL Server](#extents-in-sql-server)
- [PAGE RESTORE](#page-restore)
  - [Page Restore in SQL Server](#page-restore-in-sql-server)
    - [Interview-ready answer:](#interview-ready-answer-15)
- [FILE FILEGROUP RESTORE](#file-filegroup-restore)
  - [File Restore in SQL Server Interview-ready answer:](#file-restore-in-sql-server-interview-ready-answer)
    - [Filegroup Restore Interview-ready answer:](#filegroup-restore-interview-ready-answer)
- [Point-in-Time Recovery in SQL Server?](#point-in-time-recovery-in-sql-server)
  - [Interview-ready answer:](#interview-ready-answer-16)
- [STOPAT in SQL Server](#stopat-in-sql-server)
- [Fixed Database Roles in SQL Server](#fixed-database-roles-in-sql-server)
  - [How to Assign a Fixed Database Role to a user?](#how-to-assign-a-fixed-database-role-to-a-user)
    - [Example scenario:](#example-scenario)
- [User-Defined Database Roles in SQL Server](#user-defined-database-roles-in-sql-server)
  - [How do you create a User-Defined Database Role](#how-do-you-create-a-user-defined-database-role)
    - [Example scenario:](#example-scenario-1)
- [SQL Server Agent](#sql-server-agent)
  - [**SQL Server Agent Jobs**](#sql-server-agent-jobs)
  - [**SQL Server Agent Schedules**](#sql-server-agent-schedules)
  - [**SQL Server Agent Job Activity Monitor**](#sql-server-agent-job-activity-monitor)
  - [**SQL Server Agent Alerts**](#sql-server-agent-alerts)
  - [**SQL Server Agent Operators**](#sql-server-agent-operators)
  - [**SQL Server Agent Security**](#sql-server-agent-security)
- [Maintenance Plan in SQL Server](#maintenance-plan-in-sql-server)
- [Types of System Databases in SQL Server](#types-of-system-databases-in-sql-server)
  - [**1. Master Database**](#1-master-database)
  - [**2. Model Database**](#2-model-database)
  - [**3. MSDB Database**](#3-msdb-database)
  - [**4. TempDB Database**](#4-tempdb-database)
- [High Availability](#high-availability)
  - [What is High Availability in SQL Server?](#what-is-high-availability-in-sql-server)
- [Disaster Recovery](#disaster-recovery)
  - [What is Disaster Recovery in SQL Server?](#what-is-disaster-recovery-in-sql-server)
- [Recovery Time Objective](#recovery-time-objective)
  - [What is RTO?](#what-is-rto)
- [Recovery Point Objective](#recovery-point-objective)
  - [What is RPO?](#what-is-rpo)
- [Log Shipping](#log-shipping)
  - [What is Log Shipping in SQL Server?](#what-is-log-shipping-in-sql-server)
    - [**How do you configure Log Shipping**](#how-do-you-configure-log-shipping)
    - [**How do you troubleshoot Log Shipping**](#how-do-you-troubleshoot-log-shipping)
- [Secondary Database Modes](#secondary-database-modes)
  - [What are the secondary database modes in Log Shipping?](#what-are-the-secondary-database-modes-in-log-shipping)
    - [**1. NORECOVERY Mode**](#1-norecovery-mode)
    - [**2. STANDBY Mode**](#2-standby-mode)
- [Database Mirroring](#database-mirroring)
  - [What is Database Mirroring in SQL Server?](#what-is-database-mirroring-in-sql-server)
    - [**1. High Safety Mode with Automatic Failover**](#1-high-safety-mode-with-automatic-failover)
    - [**2. High Safety Mode without Automatic Failover**](#2-high-safety-mode-without-automatic-failover)
    - [**3. High Performance Mode**](#3-high-performance-mode)
- [Always On Availability Groups](#always-on-availability-groups)
  - [What is Always On Availability Groups in SQL Server?](#what-is-always-on-availability-groups-in-sql-server)
    - [**How do you configure Always On Availability Groups**](#how-do-you-configure-always-on-availability-groups)
    - [**How do you monitor Always On Availability Groups**](#how-do-you-monitor-always-on-availability-groups)
- [Availability Group Synchronization Modes](#availability-group-synchronization-modes)
  - [What are the synchronization modes in Always On Availability Groups?](#what-are-the-synchronization-modes-in-always-on-availability-groups)
- [Failover Cluster Instance (FCI)](#failover-cluster-instance-fci)
  - [What is Failover Cluster Instance in SQL Server?](#what-is-failover-cluster-instance-in-sql-server)
- [Deadlocks](#deadlocks)
  - [What is a Deadlock in SQL Server?](#what-is-a-deadlock-in-sql-server)
    - [**How do you troubleshoot deadlocks**](#how-do-you-troubleshoot-deadlocks)
- [Blocking](#blocking)
  - [What is Blocking in SQL Server?](#what-is-blocking-in-sql-server)
  - [**How do you troubleshoot blocking**](#how-do-you-troubleshoot-blocking)
- [Data Migrations](#data-migrations)
  - [What is Data Migration in SQL Server?](#what-is-data-migration-in-sql-server)
  - [**How do you perform Data Migration**](#how-do-you-perform-data-migration)
- [Server Patching](#server-patching)
  - [What is Server Patching in SQL Server?](#what-is-server-patching-in-sql-server)
- [Network Backup](#network-backup)
  - [What is Network Backup in SQL Server?](#what-is-network-backup-in-sql-server)
    - [**How do you perform Network Backup**](#how-do-you-perform-network-backup)
    - [**How do you troubleshoot Network Backup failures**](#how-do-you-troubleshoot-network-backup-failures)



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

# EXTENTS

## Extents in SQL Server

- In SQL Server, an extent is a collection of 8 physically continuous data pages. Each page is 8 KB in size, so one extent occupies 64 KB.

- SQL Server uses extents to manage the allocation of storage space for database objects such as tables and indexes.

> There are two types of extents:
- 1. Uniform Extent: All 8 pages belong to the same database object.
- 2. Mixed Extent: Pages can belong to different database objects.

> Important Points:
- 1 Page = 8 KB.
- 1 Extent = 8 Pages.
- 1 Extent = 64 KB.
- 1 MB = 16 Extents.

> If the interviewer asks: What is the difference between a page and an extent?

- A page is the smallest unit of data storage in SQL Server, whereas an extent is a collection of 8 pages used for space allocation.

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

---

# SQL Server Agent

## **SQL Server Agent Jobs**


- SQL Server Agent Jobs are used to automate routine database administration activities without manual intervention.

- As a DBA, I use SQL Server Agent Jobs to automate tasks such as database backups, index maintenance, database integrity checks, transaction log backups, and scheduled SQL scripts.

- A job consists of one or more steps, and each step performs a specific task.

> We can create jobs using two methods:

1. Graphical User Interface (SSMS).
2. T-SQL scripts using stored procedures in the msdb database.

| Stored Procedure   | Purpose                      |
| ------------------ | ---------------------------- |
| sp_add_job         | Creates a job                |
| sp_add_jobstep     | Adds a job step              |
| sp_add_schedule    | Creates a schedule           |
| sp_attach_schedule | Attaches a schedule to a job |
| sp_add_jobserver   | Assigns a job to a server    |
| sp_start_job       | Starts a job manually        |
| sp_stop_job        | Stops a running job          |

---

## **SQL Server Agent Schedules**

- SQL Server Agent Schedules define when and how frequently a SQL Server Agent Job should execute.

- Using schedules, we can configure jobs to run at specific times or recurring intervals without manual intervention.

> Types of Schedules:

1. **One-time:** Executes the job only once at a specified date and time.
2. **Recurring:** Executes the job repeatedly based on the configured frequency.
3. **Start whenever SQL Server Agent starts:** Executes the job when the SQL Server Agent service starts.
4. **Start whenever the CPUs become idle:** Executes the job when the CPU reaches the configured idle condition.

**Example:**

- If I want to take a full database backup every day at 12 AM, I create a SQL Server Agent Job, configure the backup command as a job step, and attach a daily schedule at midnight.

> If the interviewer asks: Can multiple jobs use the same schedule?

- Yes. SQL Server Agent allows a single schedule to be shared by multiple jobs.

---

## **SQL Server Agent Job Activity Monitor**

- SQL Server Agent Job Activity Monitor is used to monitor the execution status and activity of SQL Server Agent Jobs.

- As a DBA, I use Job Activity Monitor to check whether jobs are running, completed successfully, failed, or are scheduled to execute.

- It helps identify job failures and investigate issues related to automated database maintenance activities.

> What information can you check

- Job Name.
- Last Run Date and Time.
- Last Run Outcome.
- Next Run Date and Time.
- Current Execution Status.
- Whether the job is enabled or disabled.

> How do you access it?

In **SSMS:**
1. Connect to SQL Server.
2. Expand SQL Server Agent.
3. Right-click SQL Server Agent.
4. Select Job Activity Monitor.
5. Review the job execution status.

>If the interviewer asks: What will you do if a SQL Agent Job fails?

**I follow these troubleshooting steps:**

1. Open SQL Server Agent Job Activity Monitor.
2. Identify the failed job.
3. Check the job history for the failure message.
4. Identify the failed job step.
5. Verify the SQL query, permissions, disk space, and connectivity.
6. Fix the issue and execute the job again.
7. Monitor the job to confirm successful execution.

---

## **SQL Server Agent Alerts**

- SQL Server Agent Alerts are used to automatically notify DBAs when specific events or error conditions occur in SQL Server.

- Alerts can be configured based on SQL Server error numbers, severity levels, and performance conditions.

- They help DBAs proactively identify database issues and take corrective action before they affect application availability.

> Types of Alerts:
1. **SQL Server Event Alerts:** Triggered based on SQL Server error numbers or severity levels.
2. **Performance Condition Alerts:** Triggered when a specific performance counter reaches a configured threshold.
3. **WMI Event Alerts:** Triggered when a specific Windows Management Instrumentation event occurs.

>Examples:
- **Severity 16:** General errors that can be corrected by the user.
- **Severity 17:** Insufficient resources.
- **Severity 18:** Nonfatal internal errors.
- **Severity 19:** Resource-related errors.
- **Severity 20–25:** Serious errors that may affect database operations or server stability.

> If the interviewer asks: How do you configure an alert?

1. Expand SQL Server Agent in SSMS.
2. Right-click Alerts.
3. Select New Alert.
4. Provide the alert name.
5. Select the alert type.
6. Configure the error number or severity.
7. Configure the notification.
8. Save the alert.

---

## **SQL Server Agent Operators**

- SQL Server Agent Operators are individuals or groups configured to receive notifications from SQL Server Agent.

- As a DBA, I configure operators to receive email notifications when a SQL Server Agent Job fails, succeeds, or when a specific alert is triggered.

- Operators help ensure that the responsible DBA or support team is informed about critical database events.

**Example:**

- Suppose a scheduled transaction log backup job fails at midnight.

- I configure an operator with an email address and associate that operator with the job's failure notification.

- When the job fails, SQL Server Agent automatically sends an email notification to the configured operator.

> How do you configure an Operator?

1. Expand SQL Server Agent.
2. Right-click Operators.
3. Select New Operator.
4. Enter the operator name.
5. Provide the email address.
6. Save the configuration.

---

## **SQL Server Agent Security**

- SQL Server Agent Security controls who can access, manage, execute, and administer SQL Server Agent Jobs.

- SQL Server provides three fixed database roles in the msdb database to manage SQL Server Agent permissions.

**Types of SQL Server Agent Roles:**

| Role                 | Description                                                             |
| -------------------- | ----------------------------------------------------------------------- |
| SQLAgentUserRole     | Can create and manage their own jobs.                                   |
| SQLAgentReaderRole   | Can view all jobs and job history, and manage their own jobs.           |
| SQLAgentOperatorRole | Can view and execute jobs, stop running jobs, and manage job execution. |

---

# Maintenance Plan in SQL Server

- A Maintenance Plan is a graphical tool in SQL Server Management Studio used to automate routine database maintenance activities.

- As a DBA, I use maintenance plans to schedule and automate tasks such as database backups, index maintenance, database integrity checks, and cleanup of old backup files.

- Maintenance Plans internally use SQL Server Integration Services (SSIS) packages and SQL Server Agent Jobs to execute scheduled maintenance activities.

**Common Maintenance Plan Tasks:**

| Maintenance Task                   | Purpose                                                                    |
| ---------------------------------- | -------------------------------------------------------------------------- |
| Check Database Integrity           | Checks the logical and physical integrity of databases using DBCC CHECKDB. |
| Back Up Database (Full)            | Takes a complete database backup.                                          |
| Back Up Database (Differential)    | Backs up changes since the last full backup.                               |
| Back Up Database (Transaction Log) | Backs up transaction log records.                                          |
| Rebuild Index                      | Rebuilds indexes to address fragmentation.                                 |
| Reorganize Index                   | Reorganizes index pages to reduce fragmentation.                           |
| Update Statistics                  | Updates statistics used by the query optimizer.                            |
| History Cleanup                    | Removes old SQL Server Agent and maintenance history.                      |
| Maintenance Cleanup                | Deletes old backup and maintenance files.                                  |


**If the interviewer asks: How do you create a Maintenance Plan?**

1. Connect to SQL Server Management Studio.
2. Expand Management.
3. Right-click Maintenance Plans.
4. Select Maintenance Plan Wizard.
5. Provide a maintenance plan name.
6. Select the required maintenance tasks.
7. Configure the task properties.
8. Configure the schedule.
9. Finish the wizard.

---

# Types of System Databases in SQL Server

- SQL Server contains four main system databases: master, model, msdb, and tempdb.

- These databases store important system-level information and support SQL Server operations.

- There are also Resource and Distribution databases, which serve specific purposes.

> Let's discuss the main four system databases.

## **1. Master Database**

- The master database stores the system-level information required for SQL Server to operate.

> It contains information about:

- Server-level logins.
- Database information and file locations.
- Linked servers.
- System configuration settings.
- Endpoints.

> Interview Point:

- If the master database becomes corrupted or unavailable, SQL Server may not start properly because it depends on master database information.

## **2. Model Database**

- The model database acts as a template for creating new user databases.

- Whenever we create a new database, SQL Server uses the model database as the template for its initial structure and settings.

>Interview Point:

- If we create objects or configure settings in the model database, those changes can be inherited by newly created databases.

## **3. MSDB Database**
- The msdb database stores information related to SQL Server Agent and database maintenance activities.

> It contains:

- SQL Server Agent Jobs.
- Job Schedules.
- Job History.
- Alerts.
- Operators.
- Backup and Restore History.
- Maintenance Plan Information.
- Database Mail Information.

> Interview Point:

- If the msdb database is unavailable, SQL Server Agent functionality and job execution can be affected.

## **4. TempDB Database**

- TempDB is a temporary system database used to store temporary objects and intermediate results during SQL Server operations.

> It is commonly used for:

- Temporary Tables.
- Table Variables.
- Temporary Stored Procedures.
- Sorting Operations.
- Hash Operations.
- Intermediate Query Results.
- Row Versioning.

>Interview Point:

- TempDB is recreated every time SQL Server starts, and all temporary objects and data stored in it are lost when the SQL Server service restarts.

---

# High Availability

## What is High Availability in SQL Server?

- High Availability is a mechanism used to minimize database downtime and ensure that SQL Server databases remain accessible to users and applications with minimal interruption.

> In SQL Server, we implement High Availability using different technologies:

1. Failover Cluster Instance (FCI)
2. Always On Availability Groups (AG)
3. Database Mirroring
4. Log Shipping

> Real-time example:

- Suppose we have a production SQL Server running on Server A. If Server A experiences hardware failure, we need to make the database available with minimal downtime.

- Depending on the HA technology configured, SQL Server can automatically or manually fail over to another server.

> My responsibility as a DBA:
- Monitor the health of the primary and secondary servers.
- Monitor synchronization and replication status.
- Perform failover testing.
- Ensure databases are accessible after failover.
- Monitor SQL Server services and cluster health.

---

# Disaster Recovery

## What is Disaster Recovery in SQL Server?

- Disaster Recovery is a process of recovering SQL Server databases and infrastructure after a major disaster, such as server failure, data center failure, hardware failure, or data corruption.

- The main objective of DR is to restore business operations with minimum data loss and downtime.

> In SQL Server, we implement Disaster Recovery using:

1. Log Shipping
2. Always On Availability Groups
3. Database Backups and Restore
4. Database Mirroring
Real-time example:

- Suppose our production database is running in Hyderabad, and due to a data center failure, the entire production environment becomes unavailable.

- In this situation, we use our DR server located at another geographical location and restore or fail over the databases to resume business operations.

> My responsibility as a DBA:

- Monitor DR synchronization.
- Verify backup availability.
- Perform DR drills.
- Validate database consistency.
- Ensure applications can connect to the DR server after recovery.

---

# Recovery Time Objective

## What is RTO?

- RTO stands for Recovery Time Objective. It defines the maximum acceptable time within which a database or application must be restored after a failure.

- In simple terms, RTO tells us how much downtime the business can tolerate.

**Example:**

- Suppose the business defines an RTO of 30 minutes.

- If a production database goes down, we must restore database availability within 30 minutes.

**Remember:**
- RTO = Maximum acceptable downtime.
- Lower RTO means faster recovery is required.

---

# Recovery Point Objective

## What is RPO?

- RPO stands for Recovery Point Objective. It defines the maximum amount of data loss that a business can tolerate, measured in time.

- In simple terms, RPO tells us how much data the business can afford to lose.

**Example:**

- Suppose the business defines an RPO of 15 minutes.

- It means we should be able to recover the database with no more than 15 minutes of data loss.

- We can achieve the required RPO through frequent transaction log backups or suitable HA/DR technologies.

**Remember:**
- RPO = Maximum acceptable data loss.
- Lower RPO means less data loss is acceptable.

| RTO                                 | RPO                               |
| ----------------------------------- | --------------------------------- |
| Recovery Time Objective             | Recovery Point Objective          |
| Focuses on downtime                 | Focuses on data loss              |
| Defines how quickly we must recover | Defines how much data we can lose |
| Measured in time                    | Measured in time                  |

---

# Log Shipping

## What is Log Shipping in SQL Server?


- Log Shipping is a Disaster Recovery technology in SQL Server that automatically backs up transaction log files from the primary database, copies them to a secondary server, and restores them on the secondary database.

- It works based on transaction log backups.

> Log Shipping involves three main operations:

**1. Backup Operation**
- SQL Server Agent takes transaction log backups on the primary server.
- Backup files are stored in a shared network location or backup location.

**2. Copy Operation**
- The copy job copies transaction log backup files from the primary server to the secondary server.
- It maintains the transaction log backup sequence.

**3. Restore Operation**
- The restore job restores transaction log backups on the secondary database.
- The secondary database is maintained in either NORECOVERY or STANDBY mode.
Real-time example:

> Suppose we have:

- Primary Server: SQLPROD01
- Secondary Server: SQLDR01

- If we configure Log Shipping, transaction log backups are taken on SQLPROD01, copied to SQLDR01, and restored on the secondary database.

- If the primary server fails, we can manually bring the secondary database online.

Components of Log Shipping

**1. Primary Database:** The production database from which transaction log backups are taken.

**2. Secondary Database:** The database that receives and restores transaction log backups.

**3. Monitor Server:** An optional server used to monitor backup, copy, and restore operations.
**4. Backup Job:** Takes transaction log backups on the primary server.

**5. Copy Job:** Copies backup files to the secondary server.

**6. Restore Job:** Restores transaction log backups on the secondary server.

**7. SQL Server Agent:** Executes and schedules Log Shipping jobs.

**8. Shared Network Location:** Stores and transfers backup files between servers.

### **How do you configure Log Shipping**

- First, I make sure the primary database is using the FULL or BULK_LOGGED recovery model and take an initial full backup:

1. Restore the full backup on the secondary server using NORECOVERY or STANDBY.
2. Open the primary database properties in SSMS.
3. Navigate to Transaction Log Shipping.
4. Enable Log Shipping.
5. Configure transaction log backup settings.
6. Configure the secondary server and restore settings.
7. Configure the monitor server if required.
8. Configure backup, copy, and restore job schedules.
9. Verify that all SQL Server Agent jobs are running successfully.

### **How do you troubleshoot Log Shipping**

1. Check SQL Server Agent service status.
2. Check backup job status on the primary server.
3. Check copy job status on the secondary server.
4. Check restore job status.
5. Verify network share permissions.
6. Verify available disk space.
7. Check SQL Server error logs and Log Shipping monitor history.
8. Check backup and restore latency.

---

# Secondary Database Modes

## What are the secondary database modes in Log Shipping?

- In Log Shipping, the secondary database supports two operating modes.

### **1. NORECOVERY Mode**

- In this mode, the secondary database remains in a restoring state.

- Users cannot access the database because SQL Server keeps it ready to receive additional transaction log backups.

- Whenever new transaction log backups arrive, we can restore them without bringing the database online.

**Example:**

- If we want to continuously apply transaction log backups and use the secondary database only for DR, we use NORECOVERY mode.

### **2. STANDBY Mode**

- In this mode, the secondary database remains in read-only mode between restore operations.

- Users can access the database for reporting purposes, but during the restore operation, active connections may be disconnected.

**Example:**

- If the business wants to use the secondary database for reporting while maintaining DR synchronization, we can use STANDBY mode.

---

# Database Mirroring

## What is Database Mirroring in SQL Server?

- Database Mirroring is a High Availability and Disaster Recovery technology in SQL Server that maintains a copy of a database on another SQL Server instance.

- It works by transferring transaction log records from the principal server to the mirror server.

- Database Mirroring operates at the individual database level.

> It has three main components:

**1. Principal Server:** The primary server that handles read and write operations.

**2. Mirror Server:** Maintains a copy of the principal database by receiving and applying transaction log records.

**3. Witness Server:** An optional server used in high-safety mode to support automatic failover.

**Real-time example:**

- Suppose SQLPROD01 is the principal server and SQLDR01 is the mirror server.

- If the principal server fails and a witness is configured with high-safety mode, automatic failover can occur.
Database Mirroring Operating Modes
There are three operating modes.

### **1. High Safety Mode with Automatic Failover**

- Uses synchronous data transfer.
- Requires a witness server for automatic failover.
- Transactions are committed on the principal after the mirror acknowledges the log record.
- Provides automatic failover when the required conditions are met.

### **2. High Safety Mode without Automatic Failover**
- Uses synchronous data transfer.
- Does not require a witness server.
- Failover is performed manually.
- Provides high data protection.

### **3. High Performance Mode**
- Uses asynchronous data transfer.
- Does not require a witness server.
- Transactions do not wait for the mirror to acknowledge log records.
- Manual failover may result in data loss.

---

# Always On Availability Groups

## What is Always On Availability Groups in SQL Server?

- Always On Availability Groups is a High Availability and Disaster Recovery technology in SQL Server that protects a group of user databases by maintaining multiple replicas across different SQL Server instances.

- It provides database-level protection and supports automatic or manual failover depending on the configuration.

- Unlike Database Mirroring, Availability Groups can protect multiple databases within an availability group.

**Real-time example:**

> Suppose we have three SQL Server instances:

- SQLPROD01 – Primary Replica
- SQLDR01 – Secondary Replica
- SQLDR02 – Secondary Replica

- The primary replica handles read and write operations, while secondary replicas maintain copies of the availability databases.

- If the primary replica fails, an eligible secondary replica can become the new primary through automatic or manual failover.

>Components of Always On Availability Groups

**1. Availability Group:**
A logical container that groups multiple user databases for HA/DR protection.

**2. Primary Replica:**
The primary replica handles read and write operations and sends transaction log records to secondary replicas.

**3. Secondary Replica:**
Maintains copies of availability databases by receiving and applying transaction log records.

- Secondary replicas can also support read-only workloads and backups, depending on configuration.

**4. Availability Database:**
A user database that is part of an Availability Group.

**5. Availability Group Listener:**
A virtual network name that allows applications to connect to the current primary replica without knowing the physical server name.

**6. Windows Server Failover Clustering (WSFC):**
Provides cluster infrastructure and health monitoring for automatic failover in supported configurations.

**7. Database Mirroring Endpoint:**
An endpoint used for communication between availability replicas.

**8. SQL Server Agent:**
Used for scheduled jobs, monitoring, backups and other administrative tasks. It is not itself an Availability Group component.

### **How do you configure Always On Availability Groups**

- First, I verify that the SQL Server edition, Windows Server configuration and infrastructure meet the Availability Group requirements.

Then:

1. Configure Windows Server Failover Clustering.
2. Install SQL Server on all participating nodes.
3. Enable the Always On Availability Groups feature through SQL Server Configuration Manager.
4. Restart SQL Server services.
5. Configure database mirroring endpoints.
6. Ensure the databases are using the FULL recovery model.
7. Take full and transaction log backups.
8. Restore the databases on secondary replicas using NORECOVERY.
9. Create the Availability Group.
10. Add secondary replicas.
11. Configure synchronization and failover settings.
12. Configure the Availability Group Listener.
13. Verify synchronization and perform failover testing.

### **How do you monitor Always On Availability Groups**

- Check Availability Group dashboard in SSMS.
- Monitor synchronization health.
- Check primary and secondary replica status.
- Monitor data synchronization state.
- Check SQL Server error logs.
- Monitor WSFC health.
- Verify listener connectivity.
- Check failover events.

---

# Availability Group Synchronization Modes

## What are the synchronization modes in Always On Availability Groups?

> Always On Availability Groups support two main data availability modes.

**1. Synchronous Commit Mode**

- In this mode, the primary replica sends transaction log records to the secondary replica and waits for acknowledgment that the log records have been hardened to the secondary transaction log before committing the transaction on the primary.

- It provides better data protection and supports automatic failover when the required conditions are satisfied.

**Example:**

- If the primary server is in Hyderabad and the secondary server is in the same data center or a low-latency network location, we can use synchronous commit mode.

**2. Asynchronous Commit Mode**

- In this mode, the primary replica does not wait for acknowledgment from the secondary replica before committing transactions.

- It provides better performance over long-distance networks but may result in data loss during forced failover.

**Example:**

- If the primary server is in Hyderabad and the DR server is in another geographical location, we generally use asynchronous commit mode.

| Synchronous Commit                                       | Asynchronous Commit                          |
| -------------------------------------------------------- | -------------------------------------------- |
| Waits for secondary log hardening acknowledgment         | Does not wait for secondary acknowledgment   |
| Better data protection                                   | Possible data loss during forced failover    |
| Supports automatic failover with eligible configurations | Supports manual or forced failover           |
| Suitable for low-latency networks                        | Suitable for geographically distant DR sites |
| Can increase transaction latency                         | Lower impact on primary transaction latency  |

---

# Failover Cluster Instance (FCI)

## What is Failover Cluster Instance in SQL Server?

- Failover Cluster Instance is a High Availability technology in SQL Server that provides instance-level protection using Windows Server Failover Clustering.

- It allows multiple Windows servers, called nodes, to share a SQL Server instance configuration.

- At any point, the SQL Server instance runs on only one active node. If the active node fails, the SQL Server instance can automatically move to another available node.

**Real-time example:**

> Suppose we have:
- Node 1 – Active Node
- Node 2 – Passive Node

*SQL Server is running on Node 1.*

- If Node 1 experiences hardware failure, WSFC detects the failure and moves the SQL Server instance to Node 2.

- Applications reconnect to the same SQL Server virtual network name.
Components of FCI

**1. Active Node**

- The node currently running the SQL Server instance.

**2. Passive Node**

- The node available to take over the SQL Server instance during failover.

**3. Windows Server Failover Clustering (WSFC)**

- Manages cluster nodes, resources, health monitoring and failover.

**4. Shared Storage**

- Storage accessible by the cluster nodes, containing SQL Server database and log files.

**5. Cluster Network Name**

- Provides a virtual network identity for the SQL Server instance.

**6. Cluster IP Address**

Provides the virtual IP address associated with the SQL Server instance.

**7. SQL Server Cluster Resources**

Includes SQL Server services, SQL Server Agent and associated cluster resources.

>How do you monitor FCI?

1. Check Failover Cluster Manager.
2. Verify cluster node status.
3. Check SQL Server service status.
4. Verify shared storage availability.
5. Check cluster resource status.
6. Check Windows Event Viewer.
7. Monitor SQL Server error logs.
8. Perform planned failover testing.

---

# Deadlocks

## What is a Deadlock in SQL Server?

- A deadlock occurs when two or more sessions block each other by holding locks on resources that the other sessions need.

- As a result, none of the sessions can proceed.

- SQL Server automatically detects deadlocks and selects one transaction as the deadlock victim. It terminates that transaction and rolls it back, allowing the other transaction to continue.

The victim session receives error 1205.

**Real-time example:**

> Suppose:
- Session A locks Table A and requests Table B.
- Session B locks Table B and requests Table A.

Now both sessions are waiting for resources held by each other.

- This creates a deadlock. Types of Deadlocks In SQL Server interviews, you can explain these common deadlock categories:

**1. Resource Deadlock**

- Occurs when two or more sessions compete for resources such as rows, pages, keys or tables in conflicting lock sequences.

**2. Worker Thread Deadlock**

- Occurs when sessions require worker threads to continue processing, but available worker threads are exhausted or occupied in a way that prevents progress.

**3. Memory Deadlock**

Occurs when queries require memory resources to execute, but memory grant dependencies prevent them from progressing.

**4. Parallelism Deadlock**

Can occur during parallel query execution when worker threads involved in parallel operations wait on each other.

**5. Exchange Deadlock**

A type of parallelism deadlock involving exchange operators used to distribute rows between parallel workers.

### **How do you troubleshoot deadlocks**

- When a deadlock occurs, I investigate the deadlock graph to identify the participating sessions, queries, resources and locks.

My troubleshooting approach:
1. Check SQL Server error logs.
2. Check Extended Events, especially the system_health session.
3. Capture and analyze the deadlock graph.
4. Identify the deadlock victim and participating queries.
5. Identify the resources and lock types involved.
6. Analyze execution plans.
7. Check indexes and query performance.
8. Review transaction scope and transaction isolation levels.
9. Work with developers to optimize queries and maintain consistent object access order.
10. Retest the application to verify that the deadlock is resolved.

---

# Blocking

## What is Blocking in SQL Server?

- Blocking occurs when one session holds a lock on a database resource, and another session requests an incompatible lock on the same resource.

- The second session must wait until the first session releases the lock.

- Unlike a deadlock, blocking is not necessarily an issue because it is a normal part of SQL Server concurrency control.

- However, long-running blocking can affect application performance.

**Real-time example:**

- Suppose Session A starts a transaction and updates an employee record but does not commit the transaction.

- Session B tries to update the same employee record.

- Session B must wait until Session A commits or rolls back its transaction.

> Types of Blocking

**1. Normal Blocking**

Occurs when one session temporarily holds a lock and another session waits for that lock.

**2. Long-Running Blocking**

Occurs when a transaction holds locks for an extended period, causing other sessions to wait.

**3. Head Blocker**

The session at the beginning of the blocking chain that is causing other sessions to wait.

**4. Blocking Chain**

Occurs when multiple sessions are waiting for resources held by other sessions.

## **How do you troubleshoot blocking**

- When blocking occurs, I first identify the blocking session and the sessions waiting behind it.

My troubleshooting approach:

1. Identify blocking sessions using Activity Monitor or DMVs.
2. Check the blocking session ID.
3. Identify the head blocker.
4. Check the running query and open transaction.
5. Review the execution plan.
6. Check indexes and query performance.
7. Review transaction duration and isolation levels.
8. Coordinate with developers to optimize queries.
9. If required, terminate the blocking session after evaluating the business impact and transaction rollback implications.

| Blocking                                                                         | Deadlock                                                        |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| One session waits for another session                                            | Two or more sessions wait on each other                         |
| Can be normal SQL Server behavior                                                | Represents a circular resource dependency                       |
| SQL Server does not automatically terminate a session just because it is blocked | SQL Server automatically selects a deadlock victim              |
| Can continue until the blocking session releases the lock                        | Resolved by terminating and rolling back the victim transaction |

---

# Data Migrations

## What is Data Migration in SQL Server?

- Data Migration is the process of transferring databases, tables or data from one SQL Server environment to another server or database.

- It may be required when upgrading SQL Server versions, changing infrastructure, moving databases to new servers or migrating from on-premises environments to the cloud.

**Real-time example:**

- Suppose our organization is running SQL Server 2016, and the business wants to migrate the production database to SQL Server 2019.

As a DBA, I plan and execute the migration while ensuring data integrity and minimum application downtime.

Different Methods of Data Migration

1. Backup and Restore.
2. Detach and Attach.
3. Copy Database Wizard.
4. Import and Export Wizard.
5. SQL Server Integration Services (SSIS).
6. Log Shipping.
7. Database Migration Assistant (DMA), where applicable.

## **How do you perform Data Migration**

First, I understand the migration requirements, source and target SQL Server versions, database size, downtime window and application dependencies.

My migration approach:

**1. Pre-Migration Activities**
- Check source and target SQL Server versions.
- Check database compatibility.
- Check database size and available disk space.
- Identify logins, jobs, linked servers and dependencies.
- Check database consistency using DBCC CHECKDB.
- Take a full database backup.

**2. Migration Activities**
- Prepare the target SQL Server.
- Restore the database on the target server.
- Migrate logins, SQL Agent jobs and other required objects.
- Configure permissions and database settings.
- Perform differential or transaction log restores if required to reduce downtime.

**3. Post-Migration Activities**
- Verify database status.
- Check database consistency.
- Validate row counts and critical application data.
- Check logins and permissions.
- Test SQL Agent jobs.
- Validate application connectivity.
- Monitor database performance.

---

# Server Patching

## What is Server Patching in SQL Server?

- Server Patching is the process of applying Microsoft security updates, cumulative updates, General Distribution Releases (GDRs), and other approved updates to Windows Server and SQL Server.

- The main objective is to fix security vulnerabilities, bugs and stability issues while keeping the SQL Server environment secure and supported.

> Types of SQL Server Updates

**1. Service Packs:** Historically used to deliver consolidated updates. Microsoft no longer releases traditional service packs for modern SQL Server versions.

**2. Cumulative Updates (CU):** Include previously released fixes and additional improvements.

**3. General Distribution Releases (GDR):** Primarily contain security and critical reliability fixes.

**How do you perform Server Patching**

- Before applying patches, I check the maintenance window, business approval and application dependencies.

My patching approach:

**1. Pre-Patching Activities**
- Obtain approval through the change management process.
- Check the current SQL Server version and build number.
- Review the patch release notes.
- Check server health and available disk space.
- Verify recent full and transaction log backups.
- Check HA/DR configuration.
- Notify application and infrastructure teams.

**2. Patching Activities**
- Apply patches to the passive or secondary node first, where the HA architecture and patching procedure permit.
- Validate the patched node.
- Perform planned failover if required.
- Patch the remaining node.
- Restart services or servers if required.

**3. Post-Patching Activities**
- Verify SQL Server services.
- Check the updated SQL Server build number.
- Check database status.
- Verify SQL Agent jobs.
- Validate application connectivity.
- Check HA/DR synchronization.
- Monitor SQL Server error logs and Windows Event Viewer.

---

# Network Backup

## What is Network Backup in SQL Server?


- Network Backup is the process of taking SQL Server database backups directly to a shared network location instead of storing them on the local SQL Server drive.

- It allows DBAs to store backup files on centralized storage, making them easier to manage and access for recovery purposes.

**Real-time example:**

- Suppose our SQL Server is running on Server A, and we have a shared backup location on Server B.

- We can configure SQL Server to take database backups directly to that shared network folder.

### **How do you perform Network Backup**

**Step 1: Create a Shared Folder**

> For example:

- \\BackupServer\SQLBackups

**Step 2: Provide Permissions**

- Grant the SQL Server Database Engine service account the required share and NTFS permissions to write to the network folder.

**Step 3: Take Database Backup**

```sql
BACKUP DATABASE EmployeeDB
TO DISK = '\\BackupServer\SQLBackups\EmployeeDB.bak'
WITH INIT, COMPRESSION, STATS = 10;
```

**Step 4: Verify Backup**
```sql
RESTORE VERIFY ONLY
FROM DISK = '\\BackupServer\SQLBackups\EmployeeDB.bak';
```

**Step 5: Monitor Backup**

- Verify the backup job status.
- Check network connectivity.
- Check available storage.
- Verify backup file creation.
- Monitor SQL Server Agent job history.

### **How do you troubleshoot Network Backup failures**

1. Check network connectivity between SQL Server and the backup server.
2. Verify the shared folder path.
3. Check SQL Server service account permissions.
4. Verify share and NTFS permissions.
5. Check available disk space.
6. Check Windows Event Viewer.
7. Check SQL Server error logs.
8. Verify that the network share is accessible.

---