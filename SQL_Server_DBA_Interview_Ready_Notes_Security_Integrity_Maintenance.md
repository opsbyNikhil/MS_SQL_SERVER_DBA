# SQL Server DBA Interview-Ready Notes
## DBCC CHECKDB, Master Database Recovery, Maintenance Plans, and SQL Server Security
**Interview level:** 5 years of experience  
**Purpose:** Concise, speakable answers with practical DBA examples and essential commands.

---

# 1. DBCC CHECKDB

### Interview answer
`DBCC CHECKDB` is a SQL Server database integrity-checking command. It checks the logical and physical consistency of database objects and helps identify corruption, allocation errors, damaged pages, and structural inconsistencies.

Internally, it performs checks equivalent to `DBCC CHECKALLOC`, `DBCC CHECKTABLE`, and `DBCC CHECKCATALOG`. As a DBA, I schedule integrity checks as part of regular database maintenance. If corruption is reported, I investigate the errors and prefer restoring from a valid backup rather than immediately attempting a repair.

### Related DBCC commands

- **DBCC CHECKALLOC:** Checks the consistency of disk-space allocation structures.
- **DBCC CHECKTABLE:** Checks the integrity of pages and structures belonging to a table or indexed view.
- **DBCC CHECKCATALOG:** Checks catalog consistency in the database.


### Syntax

```sql
DBCC CHECKDB ('DatabaseName');
```

### Common options

| Option | Interview explanation |
|---|---|
| `NO_INFOMSGS` | Suppresses informational messages. |
| `PHYSICAL_ONLY` | Performs physical checks of database pages, record headers, and allocation structures. |
| `NOINDEX` | Skips certain intensive checks of nonclustered indexes on user tables. |
| `TABLOCK` | Uses database locks instead of an internal database snapshot; this can affect concurrency. |
| `DATA_PURITY` | Checks whether column values contain invalid or out-of-range data. |

### Examples

```sql
DBCC CHECKDB ('AdventureWorks2016')
WITH NO_INFOMSGS;
GO

DBCC CHECKDB ('AdventureWorks2016')
WITH PHYSICAL_ONLY;
GO

DBCC CHECKDB ('AdventureWorks2016')
WITH TABLOCK;
GO

DBCC CHECKDB ('AdventureWorks2016')
WITH DATA_PURITY;
GO
```

### What do you do if DBCC CHECKDB reports corruption?

**Interview answer:**

First, I review the DBCC error messages to identify the affected database objects, pages, and type of corruption. I also check the SQL Server error logs and investigate possible storage or hardware issues.

My first preference is to restore the database from a valid, uncorrupted backup. Depending on the backup strategy, I restore the full backup, the latest differential backup, and subsequent transaction log backups in the correct sequence.

If a valid backup is unavailable, I evaluate the repair options. `REPAIR_REBUILD` can fix certain issues without data loss, while `REPAIR_ALLOW_DATA_LOSS` may remove damaged data and is considered only as a last resort. After restoration or repair, I run `DBCC CHECKDB` again to verify database integrity.

### Repair options

- **REPAIR_REBUILD:** Repairs certain issues, such as some index-related inconsistencies, without the possibility of data loss.
- **REPAIR_ALLOW_DATA_LOSS:** Attempts to repair corruption but may cause permanent data loss. Use only as a last resort, after evaluating the risks and recovery options.

---

# 2. Restoring the Master Database

### Interview answer
The `master` database stores instance-level information, including system configuration, logins, and database-related metadata. The recovery approach depends on whether the SQL Server service can start.

If the service can start, I stop it and restart the instance in single-user mode. Then I connect using SQLCMD and restore the `master` database from a valid full backup using `RESTORE DATABASE` with `REPLACE`. After the restore, SQL Server shuts down automatically. I restart the service normally and verify the instance.

If SQL Server cannot start because the `master` database is severely damaged, I rebuild the system databases using SQL Server Setup. After the instance starts, I restore available system database backups and recover the required server-level configurations.

### Two recovery situations

1. **SQL Server service can start:** Start the instance in single-user mode, connect through SQLCMD, and restore the `master` database from a valid backup.
2. **SQL Server service cannot start:** Rebuild the system databases using SQL Server Setup, then restore available system database backups and recover the required configuration.

**Remember:** The `master` database is critical because SQL Server needs it to start and manage the instance.

---

# 3. Maintenance Plan in SQL Server

### Interview answer
A Maintenance Plan is a collection of automated database administration tasks used to maintain database health, support performance, and ensure regular backups.

We can create Maintenance Plans through the Maintenance Plan Wizard in SSMS. Common tasks include database backups, database integrity checks, index rebuilds, index reorganizations, statistics updates, and cleanup activities.

Internally, SQL Server creates an SSIS package for the plan, and a SQL Server Agent job executes it according to the configured schedule. As a DBA, I use Maintenance Plans to automate routine maintenance and monitor execution through SQL Server Agent job history.

### Common Maintenance Plan tasks

- Database backup.
- Database integrity check.
- Rebuild indexes.
- Reorganize indexes.
- Update statistics.
- Clean up old backup and maintenance files.

### How does a Maintenance Plan execute?

1. Create the plan using the Maintenance Plan Wizard in SSMS.
2. Select the maintenance tasks.
3. Configure the task order and schedule.
4. SQL Server creates the underlying SSIS package and SQL Server Agent job.
5. The SQL Server Agent job runs the plan according to its schedule.
6. Monitor the result through SQL Server Agent job history.

---

# 4. SQL Server Security Model

### Interview answer
The SQL Server security model controls who can connect to a SQL Server instance, which databases and objects they can access, and what operations they can perform.

It mainly involves two concepts: **authentication** and **authorization**. Authentication verifies the identity of the user, while authorization determines the permissions available to that authenticated user.

At the instance level, we create a login. At the database level, we create a database user mapped to that login. We then assign permissions on database objects using `GRANT`, `DENY`, and `REVOKE`.

### Authentication vs Authorization

- **Authentication:** Verifies the identity of a user or application connecting to SQL Server.
- **Authorization:** Determines which databases, tables, and other resources the authenticated identity can access and what actions it can perform.

### Three security levels

1. **Instance level – Login:** A login is created at the SQL Server instance level and is used to authenticate a connection.
2. **Database level – User:** A database user provides access within a particular database.
3. **Object level – Permissions:** Permissions control actions on objects such as tables, views, schemas, and stored procedures.

### Practical example: Read-only access

If I need to provide read-only access to `EmployeeDB` for a user named John, I create a server login, create a corresponding database user in `EmployeeDB`, and grant `SELECT` permission on the required table or schema. John can then read the permitted data but cannot modify it unless additional permissions are granted.

---

# 5. Authentication Modes in SQL Server

SQL Server supports two authentication modes.

## 5.1 Windows Authentication

### Interview answer
Windows Authentication, also known as Integrated Security, uses Windows local accounts or Windows domain accounts to connect to SQL Server. SQL Server validates the Windows security credentials through the Windows security token.

Users do not need separate SQL Server usernames and passwords because authentication is managed through Windows. Windows Authentication is generally preferred because it supports centralized security management.

**Example:** A user signs in to a company laptop with a domain account and uses the same Windows identity to connect to SQL Server.

## 5.2 SQL Server and Windows Authentication (Mixed Mode)

### Interview answer
Mixed Mode Authentication supports both Windows Authentication and SQL Server Authentication. Users can connect either through Windows accounts or through SQL Server-managed login credentials.

**Example:** A DBA may use Windows Authentication to manage SQL Server, while an application may use a SQL Server login when required.

### Interview sequence to remember

1. SQL Server Security.
2. Authentication.
3. Authorization.
4. Windows Authentication.
5. SQL Server Authentication.
6. Mixed Mode Authentication.

---

# 6. Security Components: Principals, Securables, and Permissions

### Interview answer
SQL Server security is based on three main components: **Principals, Securables, and Permissions**. They work together to control who can access SQL Server resources and what actions they can perform.

## 6.1 Principals – WHO

Principals are entities that can request access to SQL Server resources.

Examples:
- Logins.
- Database users.
- Windows groups.
- Database roles.
- Server roles.

## 6.2 Securables – WHAT

Securables are the SQL Server resources that need protection.

Examples:
- SQL Server instance.
- Databases.
- Schemas.
- Tables.
- Views.
- Stored procedures.

## 6.3 Permissions – HOW

Permissions define which actions a principal is allowed or denied to perform on a securable.

Examples:
- `SELECT` – Retrieve data.
- `INSERT` – Insert records.
- `UPDATE` – Modify existing records.
- `DELETE` – Delete records.
- `EXECUTE` – Execute stored procedures.

### Permission commands

| Command | Meaning |
|---|---|
| `GRANT` | Gives a permission. |
| `DENY` | Explicitly denies a permission. |
| `REVOKE` | Removes a previously granted or denied explicit permission. |

**Easy way to remember:** Principal = WHO, Securable = WHAT, Permission = HOW.

---

# 7. Server Logins

### Interview answer
A login is a server-level security principal used to authenticate a user or application to a SQL Server instance. Logins are managed at the instance level, and `CREATE LOGIN` is used to create them.

SQL Server supports Windows logins, SQL Server logins, certificate-mapped logins, and asymmetric-key-mapped logins. Windows and SQL Server logins are the commonly used authentication types.

### Types of logins

1. Windows Login.
2. SQL Server Login.
3. Certificate-Mapped Login.
4. Asymmetric Key-Mapped Login.

## 7.1 Create a Windows Login

A Windows login is associated with a local Windows account or a Windows domain account.

```sql
USE master;
GO

CREATE LOGIN [COMPUTERNAME\windows_user]
FROM WINDOWS
WITH
    DEFAULT_DATABASE = master,
    DEFAULT_LANGUAGE = us_english;
GO
```

**Explanation:**
- `FROM WINDOWS` – Specifies Windows Authentication.
- `DEFAULT_DATABASE` – Sets the default database after login.
- `DEFAULT_LANGUAGE` – Sets the default language.

### Create a Windows domain login

```sql
CREATE LOGIN [domain_name\windows_account]
FROM WINDOWS;
GO
```

### Create a Windows group login

```sql
CREATE LOGIN [COMPUTERNAME\windows_group]
FROM WINDOWS;
GO
```

Adding a Windows group allows its members to use the SQL Server permissions assigned to that group, subject to the applicable security configuration.

## 7.2 Create a SQL Server Login

A SQL Server login is managed by SQL Server and uses a SQL Server username and password. It is not directly associated with a Windows account.

```sql
CREATE LOGIN sqluser01
WITH
    PASSWORD = 'Use_A_Strong_Password',
    CHECK_EXPIRATION = ON,
    DEFAULT_DATABASE = master,
    DEFAULT_LANGUAGE = us_english;
GO
```

**Important options:**

| Option | Purpose |
|---|---|
| `PASSWORD` | Specifies the login password. |
| `MUST_CHANGE` | Requires the user to change the password at the next login when used with the applicable password policy settings. |
| `CHECK_EXPIRATION` | Enables password expiration policy. |
| `DEFAULT_DATABASE` | Specifies the default database. |
| `DEFAULT_LANGUAGE` | Specifies the default language. |

Example using `MUST_CHANGE`:

```sql
CREATE LOGIN sqluser01
WITH
    PASSWORD = 'Temporary_Strong_Password' MUST_CHANGE,
    CHECK_EXPIRATION = ON,
    DEFAULT_DATABASE = master,
    DEFAULT_LANGUAGE = us_english;
GO
```

## 7.3 Grant a server-level permission to logins

```sql
GRANT IMPERSONATE ANY LOGIN
TO [COMPUTERNAME\windows_user], sqluser01;
GO
```

This grants the specified logins permission to impersonate other logins, subject to the permission's scope and SQL Server security rules.

## 7.4 Verify logins and server permissions

Important system catalog views:

| System view | Purpose |
|---|---|
| `sys.server_principals` | Displays server-level principals, including logins and server roles. |
| `sys.server_permissions` | Displays explicit server-level permissions. |

```sql
SELECT
    pr.principal_id,
    pr.name,
    pe.state_desc,
    pe.permission_name
FROM sys.server_principals AS pr
INNER JOIN sys.server_permissions AS pe
    ON pr.principal_id = pe.grantee_principal_id
WHERE pr.principal_id = SUSER_ID('COMPUTERNAME\windows_user')
   OR pr.principal_id = SUSER_ID('sqluser01');
GO
```

This query displays the principal ID, login name, permission state, and permission name for the specified logins where explicit server permissions are recorded.

---

# 8. Server Roles

### Interview answer
A Server Role is a server-level security principal that groups multiple logins so that server-level permissions can be managed efficiently. Instead of assigning permissions individually to every login, a DBA can add logins to an appropriate server role.

Server roles operate at the SQL Server instance level. SQL Server provides fixed server roles and also supports user-defined server roles.

### Types of server roles

1. **Fixed Server Roles:** Predefined roles provided by SQL Server. Their permissions cannot be modified.
2. **User-Defined Server Roles:** Custom roles created by DBAs. Permissions can be assigned according to organizational requirements.

## 8.1 Fixed Server Roles

| Server role | Interview explanation |
|---|---|
| `sysadmin` | Members can perform any activity on the SQL Server instance. |
| `serveradmin` | Members can change server-wide configuration options and shut down the SQL Server instance. |
| `securityadmin` | Members manage logins, login properties, and server-level permissions. They can also reset SQL Server login passwords. |
| `processadmin` | Members can terminate processes running in the SQL Server instance. |
| `setupadmin` | Members can add and remove linked servers using Transact-SQL. |
| `bulkadmin` | Members can execute the `BULK INSERT` statement. |
| `diskadmin` | A legacy role intended for managing disk files; rarely used in modern SQL Server administration. |
| `dbcreator` | Members can create, alter, drop, and restore databases. |
| `public` | Every SQL Server login belongs to this role. It provides permissions available to all logins. |

**Interview point:** Grant only the server role required for the person's job. Avoid assigning `sysadmin` when a more limited role or permission is sufficient.

## 8.2 User-Defined Server Roles

### Interview answer
A user-defined server role is a custom server-level role created by a DBA to group logins and assign permissions according to organizational responsibilities. It helps avoid granting unnecessary administrative privileges and simplifies permission management.

### Workflow

1. Create a server role.
2. Grant the required server-level permissions to the role.
3. Add the required logins to the role.
4. Verify role membership and permissions.

The login can also be added before permissions are granted; the final configuration works the same way.

### Step 1: Create a custom server role

```sql
CREATE SERVER ROLE devops;
GO
```

### Step 2: Grant permissions to the role

```sql
GRANT ALTER ANY DATABASE TO devops;
GO
```

This permission allows members of the role to alter databases at the instance level.

### Step 3: Add a login to the role

```sql
ALTER SERVER ROLE devops
ADD MEMBER [COMPUTERNAME\windows_user];
GO
```

The login becomes a member of the role and receives the permissions assigned to that role.

### Step 4: Verify the role exists

```sql
SELECT name
FROM sys.server_principals
WHERE name = 'devops';
GO
```

### Step 5: Verify role membership

```sql
SELECT
    RoleName = r.name,
    LoginName = m.name
FROM sys.server_role_members AS rm
JOIN sys.server_principals AS r
    ON rm.role_principal_id = r.principal_id
JOIN sys.server_principals AS m
    ON rm.member_principal_id = m.principal_id
WHERE r.name = 'devops';
GO
```

### Step 6: Verify permissions assigned to the role

```sql
SELECT
    class_desc,
    permission_name,
    state_desc,
    grantee_principal_id
FROM sys.server_permissions
WHERE grantee_principal_id = (
    SELECT principal_id
    FROM sys.server_principals
    WHERE name = 'devops'
);
GO
```

### Remove a login from a user-defined server role

```sql
ALTER SERVER ROLE devops
DROP MEMBER [COMPUTERNAME\windows_user];
GO
```

This removes the login's role membership; it does not delete the login itself.

### Drop a user-defined server role

```sql
DROP SERVER ROLE devops;
GO
```

Before dropping the role, remove its members and resolve permissions or other dependencies.

---

# 9. Database Users

### Interview answer
A database user is a database-level security principal created inside a particular database. It controls what a login can access and do within that database.

A database user is generally mapped to a server-level login. The login authenticates the connection to the SQL Server instance, while the database user provides access inside a specific database. Creating a login does not automatically create a database user in every database.

### Login vs Database User

| Login | Database user |
|---|---|
| Exists at the SQL Server instance level. | Exists inside a particular database. |
| Used for authentication. | Used for database-level access and authorization. |
| Created using `CREATE LOGIN`. | Created using `CREATE USER`. |
| One login can be mapped to users in multiple databases. | A login can map to only one user in a particular database. |

### Practical example

Suppose the SQL Server instance contains three databases:

- `AdventureWorks`
- `EmployeeDB`
- `SalesDB`

A developer needs access to `AdventureWorks`. The DBA creates a server-level login and then creates a database user in `AdventureWorks` mapped to that login. The DBA grants only the permissions required by the developer.

The same login can map to different database usernames in different databases.

## 9.1 Create a database user for a Windows login

Assume the Windows login already exists.

```sql
USE AdventureWorks;
GO

CREATE USER [COMPUTERNAME\windows_user];
GO
```

When the login and database user have the same name, SQL Server can map the user to the existing login.

### Grant permission to the database user

```sql
GRANT ALTER ON SCHEMA::Sales
TO [COMPUTERNAME\windows_user];
GO
```

**Explanation:**
- `GRANT` – Assigns a permission.
- `ALTER` – Allows modification of the specified securable.
- `ON` – Specifies the securable.
- `SCHEMA::Sales` – Identifies the `Sales` schema.
- `TO` – Specifies the database user receiving the permission.

## 9.2 Create a database user with a different name

Sometimes the server login and database username need different names. In that case, use `FOR LOGIN`.

Assume the existing server login is `COMPUTERNAME\windows_user`, and the required database username is `winuser03`.

```sql
USE AdventureWorks;
GO

CREATE USER winuser03
FOR LOGIN [COMPUTERNAME\windows_user];
GO
```

Grant a permission:

```sql
GRANT ALTER ON SCHEMA::Sales
TO winuser03;
GO
```

The Windows login is now mapped to the database user `winuser03` in this database.

### Important rule: One user per login per database

A login can be mapped to only one database user within a particular database. However, the same login can have different database usernames in different databases.

| Database | Database username |
|---|---|
| `AdventureWorks` | `winuser03` |
| `EmployeeDB` | `Nikhil` |
| `SalesDB` | `SalesDeveloper` |

All three database users can map to the same server-level login.

## 9.3 Create a database user for a SQL Server login

First, create the SQL Server login if it does not already exist:

```sql
CREATE LOGIN sqluser01
WITH PASSWORD = 'Use_A_Strong_Password';
GO
```

Then create the database user:

```sql
USE AdventureWorks;
GO

CREATE USER sqluser01;
GO
```

Alternatively, explicitly map the database user to the login:

```sql
CREATE USER sqluser01
FOR LOGIN sqluser01;
GO
```

### What permissions does a newly created database user receive?

Creating a database user does not automatically grant permissions to read, insert, update, or delete application data. A user normally has the ability to connect to the database through the `CONNECT` permission available through the `public` database role by default. Additional permissions must be granted according to the user's responsibilities.

Example: Grant read access to the Sales schema.

```sql
GRANT SELECT ON SCHEMA::Sales
TO sqluser01;
GO
```

This allows the user to read data from objects in the `Sales` schema, subject to applicable security restrictions.

## 9.4 Verify database user permissions

Important system catalog functions and views:

| System catalog/function | Purpose |
|---|---|
| `sys.database_principals` | Contains database users, roles, and other database-level principals. |
| `sys.database_permissions` | Contains explicit database permission information. |
| `USER_ID()` | Returns the principal ID of the specified database user. |

```sql
SELECT
    pe.state_desc,
    pe.permission_name
FROM sys.database_principals AS pr
INNER JOIN sys.database_permissions AS pe
    ON pr.principal_id = pe.grantee_principal_id
WHERE pr.principal_id = USER_ID('sqluser01');
GO
```

This query displays explicit permissions recorded for the specified database user.

---

# SQL Server DBA Interview-Ready Notes
## Database Roles, Permissions, SQL Server Agent, Database Mail & Job Monitoring
**Interview level:** 5 years of experience  
**Purpose:** Professional, easy-to-speak answers with practical DBA scenarios and key commands.

---

# 10. Database Roles

### Interview answer
A Database Role is a security principal that groups multiple database users and assigns them a common set of database-level permissions. Instead of granting permissions individually to every user, a DBA can create or use database roles and add users to those roles.

Database roles simplify permission management, support Role-Based Access Control (RBAC), and improve database security. Their scope is limited to the database in which they are created.

### Example
Suppose an instance contains `AdventureWorks`, `EmployeeDB`, and `SalesDB`. If a user is added to `db_datareader` in `AdventureWorks`, that membership does not automatically provide read access to `EmployeeDB` or `SalesDB`. Role membership and permissions must be configured separately in each database.

### Types of database roles

1. **Fixed Database Roles:** Predefined by SQL Server. Their permissions cannot be modified, but users can be added to or removed from them.
2. **User-Defined Database Roles:** Custom roles created by DBAs. Their permissions can be customized according to organizational requirements.

## 10.1 Fixed Database Roles

| Fixed database role | Interview explanation |
|---|---|
| `db_owner` | Can perform all configuration and maintenance activities in the database and can drop the database. |
| `db_securityadmin` | Can manage permissions and role membership for custom database roles. Its privileges can potentially be escalated. |
| `db_accessadmin` | Can add or remove database access for Windows logins, Windows groups, and SQL Server logins. |
| `db_backupoperator` | Can back up the database. |
| `db_ddladmin` | Can execute DDL commands within the database. |
| `db_datawriter` | Can INSERT, UPDATE, and DELETE data in all user tables. |
| `db_datareader` | Can read data from all user tables and views. |
| `db_denydatawriter` | Is denied INSERT, UPDATE, and DELETE operations on user tables. |
| `db_denydatareader` | Is denied read access to user tables and views. |

### Important permission concepts shown by the fixed roles

- `db_datareader` provides database-wide read access.
- `db_denydatareader` denies database-wide read access.
- `db_datawriter` provides INSERT, UPDATE, and DELETE access to user tables.
- `db_denydatawriter` denies INSERT, UPDATE, and DELETE access to user tables.
- `db_backupoperator` supports database backup operations.
- `db_ddladmin` provides a broad set of database DDL capabilities.

**DBA point:** Fixed database roles have predefined permissions. Choose the least-privileged role that meets the user's responsibility; do not assign `db_owner` unnecessarily.

## 10.2 User-Defined Database Roles

### Interview answer
A User-Defined Database Role is a custom security principal created by a DBA to group database users and assign specific database-level permissions. Unlike fixed database roles, custom roles allow permissions to be tailored to business requirements.

They simplify permission management, avoid repeated individual grants, and support role-based access control.

### Example: Give developers read-only access

Suppose the development team needs read-only access to the `WideWorldImporters` database. Instead of granting `SELECT` individually to every developer, create a role named `dbdev`, grant the required permission to the role, and add the developers as members.

### Step 1: Select the database

```sql
USE WideWorldImporters;
GO
```

### Step 2: Create the role

```sql
CREATE ROLE dbdev;
GO
```

### Step 3: Grant SELECT permission to the role

```sql
GRANT SELECT TO dbdev;
GO
```

This grants `SELECT` at database scope to the `dbdev` role. Members can read objects for which this permission applies, subject to other applicable permissions and restrictions.

### Step 4: Add database users to the role

```sql
ALTER ROLE dbdev
ADD MEMBER [win10b\winuser01];
GO

ALTER ROLE dbdev
ADD MEMBER sqluser01;
GO
```

Both database users inherit the permissions assigned to `dbdev`.

### Step 5: Verify database roles

```sql
SELECT name
FROM sys.database_principals
WHERE type = 'R';
GO
```

### Step 6: Verify members of dbdev

```sql
SELECT
    RoleName = r.name,
    UserName = m.name
FROM sys.database_role_members AS rm
JOIN sys.database_principals AS r
    ON rm.role_principal_id = r.principal_id
JOIN sys.database_principals AS m
    ON rm.member_principal_id = m.principal_id
WHERE r.name = 'dbdev';
GO
```

### Step 7: Verify permissions assigned to dbdev

```sql
SELECT
    class_desc,
    permission_name,
    state_desc
FROM sys.database_permissions
WHERE grantee_principal_id = USER_ID('dbdev');
GO
```

### Remove a user from the custom role

```sql
ALTER ROLE dbdev
DROP MEMBER sqluser01;
GO
```

This removes the user's membership from the role. It does not delete the database user or the server login.

### Drop the custom database role

```sql
DROP ROLE dbdev;
GO
```

Remove members and resolve dependencies before dropping a role.

---

# 11. Permissions in SQL Server

### Interview answer
Permissions in SQL Server define what actions a security principal, such as a login, database user, or role, is allowed or denied to perform on a securable object.

Examples include `SELECT` to read data, `INSERT` to add records, `UPDATE` to modify records, `DELETE` to remove records, `ALTER` to modify database objects, and `EXECUTE` to run stored procedures or functions.

SQL Server provides three main statements to manage permissions: `GRANT`, `DENY`, and `REVOKE`.

### Common permissions

| Permission | Purpose |
|---|---|
| `SELECT` | Read data. |
| `INSERT` | Insert records. |
| `UPDATE` | Modify existing records. |
| `DELETE` | Delete records. |
| `ALTER` | Modify a securable or database object, according to its scope. |
| `EXECUTE` | Execute stored procedures and functions. |

## 11.1 GRANT

### Interview answer
`GRANT` is used to provide a permission to a login, database user, or role so that it can perform a specific operation on a securable.

**Syntax:**

```sql
GRANT permission_name
ON securable
TO principal_name;
```

**Example:**

```sql
USE EmployeeDB;
GO

GRANT SELECT
ON dbo.Employee
TO Developer01;
GO
```

This grants `SELECT` permission on `dbo.Employee` to the database user `Developer01`.

The user can then run:

```sql
SELECT *
FROM dbo.Employee;
```

## 11.2 DENY

### Interview answer
`DENY` explicitly prevents a security principal from performing a particular operation on a securable.

**Syntax:**

```sql
DENY permission_name
ON securable
TO principal_name;
```

**Example:**

```sql
DENY SELECT
ON dbo.Employee
TO Developer01;
GO
```

This explicitly denies `SELECT` permission on the `Employee` table to `Developer01`.

**Important rule:** `DENY` generally takes precedence over `GRANT` in SQL Server's permission evaluation. There are special cases, including ownership and certain higher-level permission paths, so the complete permission hierarchy must be considered.

## 11.3 REVOKE

### Interview answer
`REVOKE` removes an explicit `GRANT` or `DENY` permission assignment from a security principal. It does not itself grant or deny access; it removes that explicit assignment.

**Syntax:**

```sql
REVOKE permission_name
ON securable
FROM principal_name;
```

**Example:**

```sql
REVOKE SELECT
ON dbo.Employee
FROM Developer01;
GO
```

This removes the explicit `SELECT` permission assignment. However, if `Developer01` receives `SELECT` through another role or permission path, the user may still be able to read the table.

### GRANT vs DENY vs REVOKE

| Statement | Meaning |
|---|---|
| `GRANT` | Gives a permission. |
| `DENY` | Explicitly denies a permission. |
| `REVOKE` | Removes an explicit grant or deny assignment. |

---

# 12. SQL Server Agent

### Interview answer
SQL Server Agent is a SQL Server component used to automate administrative tasks and execute scheduled jobs with minimal manual intervention. It helps DBAs automate repetitive activities such as database backups, transaction log backups, index maintenance, database integrity checks, and ETL operations.

In simple terms, SQL Server Agent is the job scheduling and automation service in SQL Server.

### Why do we need SQL Server Agent?

In production environments, DBAs perform recurring tasks. SQL Server Agent can automate activities such as:

| Task | Purpose |
|---|---|
| Database backups | Automatically take daily or weekly backups. |
| Transaction log backups | Schedule regular log backups. |
| Delete old log files | Remove unnecessary files and manage disk space. |
| Index maintenance | Rebuild or reorganize indexes as required. |
| Database integrity checks | Execute `DBCC CHECKDB`. |
| ETL operations | Run extract, transform, and load processes. |
| Data processing | Execute stored procedures to process data. |
| Database maintenance | Perform routine maintenance activities. |

### Main SQL Server Agent components

SQL Server Agent mainly uses four components:

1. Jobs.
2. Schedules.
3. Alerts.
4. Operators.

---

# 13. SQL Server Agent Jobs

### Interview answer
A SQL Server Agent Job is a collection of one or more steps that SQL Server Agent executes to perform a specific administrative or scheduled task. A job can run once or repeatedly, and its execution status can be monitored as success or failure.

Job steps can execute T-SQL scripts, PowerShell scripts, operating system commands, SSIS packages, and other supported task types.

### Common job-step types

- Transact-SQL script (T-SQL).
- PowerShell.
- Operating system command (CmdExec).
- SQL Server Integration Services (SSIS) package.
- Replication-related tasks.

### Production example: Daily database backup

Suppose a DBA needs to take a full backup of `EmployeeDB` every day at midnight. Instead of manually running the backup command, the DBA creates a SQL Server Agent job and configures a daily schedule.

```sql
BACKUP DATABASE EmployeeDB
TO DISK = 'C:\SQLBackups\EmployeeDB.bak'
WITH INIT, COMPRESSION;
GO
```

SQL Server Agent executes the job according to its configured schedule.

### How can a job be triggered?

A job can be triggered in three ways:

1. **Schedule:** Runs automatically at a predefined time.
2. **Alert:** Runs in response to a configured SQL Server event or condition.
3. **Manual:** A user starts the job manually, for example by using `sp_start_job`.

```sql
EXEC msdb.dbo.sp_start_job
    @job_name = 'YourJobName';
GO
```

### Job steps and security context

Every job step runs under a security context.

- **T-SQL job steps:** Can use an appropriate execution context, including `EXECUTE AS` where supported and configured.
- **Other job steps:** CmdExec, PowerShell, and SSIS steps can use SQL Server Agent proxies when a different security context is required.

A proxy allows a job step to use specific credentials and permissions instead of relying on the SQL Server Agent service account.

---

# 14. SQL Server Agent Job Schedules

### Interview answer
A Schedule defines when and how frequently a SQL Server Agent job should execute. It controls the timing of the job, while the job itself contains the steps or commands to be executed.

### Examples of schedules

| Schedule | Example |
|---|---|
| Daily | Every day at midnight. |
| Weekly | Every Sunday at 1 AM. |
| Monthly | First day of every month. |
| One-time | Runs once at a specified date and time. |
| Recurring | Runs repeatedly at configured intervals. |
| Agent startup | Runs when SQL Server Agent starts. |
| Idle CPU | Runs when the configured idle-CPU condition is met. |

### Production backup schedule example

A DBA can configure:

- Full backup: Every Sunday at 12 AM.
- Differential backup: Monday to Saturday at 12 AM.
- Transaction log backup: Every 15 minutes.

SQL Server Agent runs the associated jobs according to their schedules.

**Important interview point:** A schedule determines when a job runs. It does not contain the actual backup or maintenance commands.

---

# 15. SQL Server Agent Alerts

### Interview answer
An Alert in SQL Server Agent is an automatic response to a specific SQL Server event, performance condition, or Windows Management Instrumentation (WMI) event. Alerts help DBAs identify and respond to important database events without continuously monitoring SQL Server manually.

### Types of alerts

| Alert type | Description | Example |
|---|---|---|
| SQL Server events | Triggered by a specific SQL Server error or event. | Error 50000 or a configured severity error. |
| Performance conditions | Triggered when a performance counter reaches a configured threshold. | A CPU-related performance counter exceeds its threshold. |
| WMI events | Triggered by a specified Windows Management Instrumentation event. | A matching Windows system event occurs. |

### Actions performed by alerts

When an alert is triggered, SQL Server Agent can:

1. **Notify operators:** Send configured notifications, such as email.
2. **Execute a job:** Run a predefined SQL Server Agent job to perform a response or corrective activity.

### Production example

Suppose a critical SQL Server error occurs or a monitored performance counter crosses its configured threshold. The DBA can configure an alert to notify the responsible operator or execute a predefined job.

### How SQL Server Agent alerts work

1. SQL Server generates an event.
2. The event information is made available through the configured event-monitoring mechanism.
3. SQL Server Agent monitors the relevant event information.
4. SQL Server Agent checks whether the event matches a configured alert.
5. The matching alert is triggered.
6. SQL Server Agent performs the configured action, such as notifying an operator or executing a job.

---

# 16. SQL Server Agent Operators

### Interview answer
An Operator represents an individual or group responsible for receiving SQL Server Agent notifications. An operator generally contains contact information, such as an email address.

When a configured alert or job notification occurs, SQL Server Agent can send a notification to the appropriate operator.

### Production example

| Operator | Responsibility |
|---|---|
| `DBA_Team` | Database backup failures. |
| `DevOps_Team` | Deployment-related failures. |
| `Infrastructure_Team` | Infrastructure-related alerts. |

The DBA can configure job notifications and alerts to notify the appropriate operator.

---

# 17. SQL Server Agent Security

### Interview answer
SQL Server Agent security controls who can create, view, execute, or stop jobs and which security context a job step uses. For users who are not members of the `sysadmin` fixed server role, SQL Server Agent provides fixed database roles in the `msdb` database. Proxies can also be configured to run certain job steps under a specified security context.

Two important concepts are:

1. Fixed database roles in `msdb`.
2. Subsystems and proxies.

## 17.1 Fixed SQL Server Agent roles in msdb

SQL Server Agent uses three important fixed database roles in `msdb` to control access for users who are not members of the `sysadmin` fixed server role.

| Role | Interview explanation |
|---|---|
| `SQLAgentUserRole` | Provides the most limited access. Members can create, manage, execute, and view history for their own jobs. |
| `SQLAgentReaderRole` | Members can view all jobs, job history, and job activity, and can manage their own jobs. |
| `SQLAgentOperatorRole` | Provides the highest access among these three roles. Members can view and manage job execution across the instance, including starting, stopping, enabling, and disabling jobs. |

### SQLAgentUserRole – Example

A developer needs to create a job to execute a stored procedure but should not be able to view other teams' jobs. The DBA can add the developer's database user to `SQLAgentUserRole`.

### SQLAgentReaderRole – Example

A junior DBA needs to monitor backup jobs and check whether they succeeded or failed. The DBA can assign `SQLAgentReaderRole`.

### SQLAgentOperatorRole – Example

A production support DBA needs permission to restart failed jobs but should not have full `sysadmin` access. The DBA can assign `SQLAgentOperatorRole`.

### Add a user to SQLAgentReaderRole

```sql
USE msdb;
GO

ALTER ROLE SQLAgentReaderRole
ADD MEMBER [Developer01];
GO
```

### Remove a user from SQLAgentReaderRole

```sql
USE msdb;
GO

ALTER ROLE SQLAgentReaderRole
DROP MEMBER [Developer01];
GO
```

---

# 18. Subsystems and Proxies

## 18.1 Subsystems

### Interview answer
A Subsystem is a predefined SQL Server Agent component that provides a particular type of functionality for executing a job step. In simple terms, a subsystem determines what type of task a job step can execute.

Examples of job-step functionality include T-SQL, PowerShell, CmdExec, and SSIS.

## 18.2 Proxies

### Interview answer
A Proxy is a SQL Server Agent security object that allows a job step to execute under a specified security context instead of using the SQL Server Agent service account. It is useful when a job step needs permissions that the Agent service account does not have.

### Scenario without a proxy

Suppose SQL Server Agent runs under a service account. A DBA creates a PowerShell job that needs access to:

`D:\BackupFiles`

If the SQL Server Agent service account does not have permission to access that folder, the job may fail because of insufficient Windows permissions.

### Scenario with a proxy

The DBA can configure a Windows account that has the required folder permissions, create the appropriate credential and SQL Server Agent proxy, and associate the proxy with the required subsystem and job step.

Example account from the source notes:

`Domain\BackupUser`

The job step can then run under the configured proxy security context.

**Important interview point:** A proxy helps a job step run with the minimum required permissions rather than granting unnecessary access to the SQL Server Agent service account.

---

# 19. Database Mail Architecture in SQL Server

### Interview answer
Database Mail is a SQL Server feature used to send email notifications to DBAs and other users. It uses a queued architecture and Service Broker technology.

When a user executes `sp_send_dbmail`, SQL Server places the email information in the Database Mail queue. The external `DatabaseMail.exe` process reads the queued message and sends it to the configured SMTP mail server. The result is recorded in the status queue and the delivery status is updated.

Database Mail stores its configuration, message information, and logging information in the `msdb` database. It also records relevant events in the Windows Application Event Log.

### How Database Mail works

1. A user executes the `sp_send_dbmail` stored procedure.
2. SQL Server inserts the email information into the Mail Queue.
3. The Database Mail external process, `DatabaseMail.exe`, is activated.
4. `DatabaseMail.exe` reads the email information from the queue.
5. The external process sends the email to the configured SMTP mail server.
6. The result is inserted into the Status Queue.
7. An internal process reads the status information and updates the email delivery status.

### Four major Database Mail components

**1. Configuration and Security Components**

Database Mail stores configuration and security information in the `msdb` database. These components are used to create mail accounts and profiles and manage user access.

**2. Messaging Components**

The `msdb` database acts as the Database Mail host database. It stores messaging objects, including the `sp_send_dbmail` stored procedure and the data structures required to store outgoing messages.

**3. Database Mail Executable**

`DatabaseMail.exe` is an external program that reads email messages from a queue in the `msdb` database and sends them to the configured mail servers.

**4. Logging and Auditing Components**

Database Mail records logging information in the `msdb` database and the Microsoft Windows Application Event Log.

### Important Database Mail points

- `sp_send_dbmail` is used to send email from SQL Server.
- Database Mail uses a queue-based architecture.
- `DatabaseMail.exe` is the external process that sends messages.
- SMTP is used to communicate with the configured mail server.
- Database Mail configuration and message information are maintained in `msdb`.

---

# 20. Configure SQL Server Agent to Use Database Mail

### Interview answer
SQL Server Agent can be configured to use Database Mail to send email notifications to DBAs and predefined operators. This is useful for receiving automatic notifications when jobs succeed or fail and when configured alerts are triggered.

### Two common notification scenarios

**1. Alert notifications**

When a configured SQL Server event or performance condition occurs, SQL Server Agent can send an email notification to the configured operator.

**2. Job completion notifications**

When a scheduled job, such as a database backup or replication job, succeeds or fails, SQL Server Agent can send an email notification to the DBA or operator.

Additionally, a T-SQL job step can use `sp_send_dbmail` to send query results through email.

### Example: Send an email using Database Mail

```sql
EXEC msdb.dbo.sp_send_dbmail
    @profile_name = 'DBA_Mail_Profile',
    @recipients = 'dba@example.com',
    @subject = 'SQL Server Notification',
    @body = 'This is a test email from SQL Server.';
GO
```

Replace the example profile and recipient with the actual configured values in your environment.

---

# 21. SQL Server Agent Job Activity Monitor

### Interview answer
SQL Server Agent Job Activity Monitor is an SSMS feature that allows DBAs to monitor the activity and execution status of SQL Server Agent jobs.

Using Job Activity Monitor, we can view configured jobs, identify jobs that are currently running or idle, check their last execution status, and review job history. We can also start or stop jobs, view job properties, and refresh the activity information.

As a DBA, I use it to monitor production jobs, investigate failures, and identify jobs that were running when the SQL Server Agent service stopped unexpectedly.

### Activities performed through Job Activity Monitor

1. **Start and Stop Jobs:** Manually start or stop a SQL Server Agent job.
2. **View Job Properties:** Check and modify the properties of a job.
3. **View Job History:** Check execution history and identify success or failure.
4. **Filter and Sort Jobs:** Filter jobs and sort them by columns such as Last Run Date.
5. **Refresh Activity:** Manually refresh the monitor or configure automatic refresh intervals.

### Stored procedure to view job activity

```sql
USE msdb;
GO

EXEC dbo.sp_help_jobactivity;
GO
```

This stored procedure returns SQL Server Agent job activity information.

### Production DBA usage

When a job fails, I check its job history and activity status to identify the failure. I review the failing step and error message, investigate the underlying issue, correct it, and then rerun the job if appropriate.

---

# 22. Quick Interview Revision

| Interview question | Short answer to remember |
|---|---|
| What is a database role? | It groups database users and assigns common database-level permissions. |
| What is the scope of a database role? | It operates within the database where it is created. |
| What are fixed database roles? | Predefined SQL Server roles whose permissions cannot be modified. |
| What are user-defined database roles? | Custom roles created by DBAs with permissions tailored to requirements. |
| What is db_datareader? | It provides read access to all user tables and views in the database. |
| What is db_datawriter? | It provides INSERT, UPDATE, and DELETE access to all user tables. |
| What is db_owner? | It provides broad database ownership permissions, including the ability to drop the database. |
| What is a permission? | It defines what action a principal can perform on a securable. |
| What is GRANT? | It gives a permission to a principal. |
| What is DENY? | It explicitly denies a permission. |
| What is REVOKE? | It removes an explicit grant or deny assignment. |
| What is SQL Server Agent? | It automates and schedules administrative tasks in SQL Server. |
| What is a job? | A collection of one or more steps executed by SQL Server Agent. |
| What is a job step? | An individual action within a job. |
| What is a schedule? | It defines when and how frequently a job runs. |
| What is an alert? | It responds automatically to a configured SQL Server event or condition. |
| What is an operator? | An individual or group that receives SQL Server Agent notifications. |
| What are the SQL Server Agent components? | Jobs, schedules, alerts, and operators. |
| What is SQLAgentUserRole? | It allows users to manage their own jobs and view their own job history. |
| What is SQLAgentReaderRole? | It allows users to view all jobs, job history, and job activity. |
| What is SQLAgentOperatorRole? | It allows users to manage job execution across the instance, within the role's capabilities. |
| What is a subsystem? | It defines the type of task a SQL Server Agent job step can execute. |
| What is a proxy? | It lets a job step run under a specified security context. |
| What is Database Mail? | A SQL Server feature used to send email notifications. |
| What is DatabaseMail.exe? | The external process that reads queued messages and sends them to the SMTP server. |
| Which database stores Database Mail configuration? | The `msdb` system database. |
| What is Job Activity Monitor? | An SSMS feature used to monitor SQL Server Agent job activity and status. |
| Which stored procedure shows job activity? | `msdb.dbo.sp_help_jobactivity`. |

---

# 23. Important DBA Points to Remember

1. Database roles operate within an individual database; membership in one database does not automatically grant access in another.
2. Use custom database roles to manage common permissions for groups of users.
3. Grant permissions to roles where practical, then add users to those roles.
4. Use least privilege when assigning fixed database roles.
5. `DENY` generally takes precedence over `GRANT`, but evaluate the full permission hierarchy.
6. `REVOKE` removes an explicit permission assignment; it does not guarantee that access is removed if another permission path exists.
7. SQL Server Agent automates backups, integrity checks, index maintenance, and other scheduled tasks.
8. A job contains steps; a schedule controls when the job runs.
9. Alerts respond to configured events or conditions; operators receive notifications.
10. SQL Server Agent's three important non-sysadmin database roles are in `msdb`.
11. Use a proxy when a job step requires a security context different from the SQL Server Agent service account.
12. Database Mail uses `sp_send_dbmail`, queues, `DatabaseMail.exe`, and an SMTP server.
13. Use Job Activity Monitor and job history to investigate production job failures.
14. After resolving a failure, rerun a job only after checking its impact and ensuring that rerunning it is safe.

---

**End of notes — SQL Server DBA Interview Preparation**

# 24. Quick Interview Revision

| Interview question | Short answer to remember |
|---|---|
| What is DBCC CHECKDB? | It checks the logical and physical integrity of a SQL Server database and identifies corruption. |
| What do you do when CHECKDB reports corruption? | Investigate the errors, check logs and storage, restore from a valid backup where possible, and use repair only as a last resort. |
| What is REPAIR_ALLOW_DATA_LOSS? | It attempts to repair corruption but may cause permanent data loss. |
| What is the master database? | It is a critical system database that stores instance-level information and is required for SQL Server operation. |
| How do you recover master? | If the service can start, use single-user mode and restore the backup. If it cannot start, rebuild system databases and then restore available backups. |
| What is a Maintenance Plan? | It automates routine tasks such as backups, integrity checks, index maintenance, statistics updates, and cleanup. |
| What is authentication? | It verifies the identity of the user connecting to SQL Server. |
| What is authorization? | It determines what the authenticated user is allowed to access and do. |
| What is Windows Authentication? | It uses Windows or domain credentials to authenticate users. |
| What is Mixed Mode? | It supports both Windows Authentication and SQL Server Authentication. |
| What is a principal? | An identity that can request access, such as a login, user, or role. |
| What is a securable? | A protected SQL Server resource, such as a database, schema, table, or stored procedure. |
| What is a permission? | It defines what action a principal can perform on a securable. |
| What is a login? | A server-level principal used to authenticate to a SQL Server instance. |
| What is a database user? | A database-level principal that controls access inside a particular database. |
| What is a server role? | A group of logins used to manage server-level permissions. |
| What is a user-defined server role? | A custom role created by a DBA to assign specific server-level permissions to a group of logins. |
| What is the difference between GRANT, DENY, and REVOKE? | GRANT gives permission, DENY explicitly denies it, and REVOKE removes an explicit grant or deny. |

---

# 25. Important DBA Points to Remember

1. A login is created at the server level; a database user is created inside a database.
2. Creating a login does not automatically create a user in every database.
3. A login can be mapped to different database usernames in different databases.
4. Use least privilege: grant only the access required for the user's job.
5. Avoid granting `sysadmin` when a narrower role or permission is sufficient.
6. Prefer restoring from a valid backup when database corruption is detected.
7. Treat `REPAIR_ALLOW_DATA_LOSS` as a last resort because it can remove data.
8. Monitor Maintenance Plan execution through SQL Server Agent job history.
9. Run and review database integrity checks as part of a planned maintenance process.
10. Verify permissions and role membership instead of assuming that a login or user has the intended access.

---

**End of notes — SQL Server DBA Interview Preparation**
