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

# 10. Quick Interview Revision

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

# 11. Important DBA Points to Remember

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
