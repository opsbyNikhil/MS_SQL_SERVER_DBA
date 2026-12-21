**How many years of experience do you have**

- I have over 5 years of experience working as a SQL Server DBA, primarily focusing on database administration, backup and restore operations, database monitoring, performance troubleshooting and production support.

---

**Which company are you currently working for**

- Currently, I am working with Naaima Technologies.

---

**Are you working in the same company for the last 5 years**

- Yes, I have been associated with the same organization, Naaima Technologies, where I have been involved in SQL Server database administration and production support activities.

---

**For which client are you working**

- I am currently working for Standard Life Phoenix as a client, where I am involved in SQL Server database administration and operational support activities.

---

**What are your daily activities as a SQL Server DBA**

- My daily responsibilities involve managing and maintaining SQL Server databases and ensuring database availability, performance and reliability.

**My major responsibilities include:**

**1. Backup and Restore Management:** Performing and monitoring Full, Differential and Transaction Log backups. I also handle database restoration whenever required.

**2. Database Monitoring:** Monitoring database health, SQL Server services, CPU, memory, disk space and database availability.

**3. SQL Server Agent Jobs:** Monitoring scheduled SQL Server Agent jobs and troubleshooting failed jobs.

**4. Performance Monitoring:** Identifying slow-running queries, checking execution plans and monitoring database performance.

**5. Blocking and Deadlock Troubleshooting:** Identifying blocking sessions, analyzing deadlock graphs and coordinating with development teams to resolve performance issues.

**6. Database Maintenance:** Performing index maintenance, updating statistics and executing DBCC CHECKDB to maintain database consistency.

**7. User and Permission Management:** Creating SQL Server logins, database users and managing database-level permissions.

**8. Production Support:** Handling database-related incidents, troubleshooting production issues and ensuring SLA compliance.

**9. HA and DR Monitoring:** Monitoring database synchronization and availability through technologies such as Always On Availability Groups and Log Shipping, depending on the environment.

---

**If they ask: Explain your backup schedule.**

- We follow a scheduled backup strategy based on business requirements and the recovery objectives.

- Generally, Full backups are performed weekly, Differential backups daily and Transaction Log backups every 15 or 30 minutes, depending on the database criticality.

- We also monitor backup job status and investigate failures to ensure backups are available for recovery."

---

**Tell me about yourself**

- I have over 5 years of experience in SQL Server Database Administration. Currently, I am associated with Naaima Technologies, supporting the client Standard Life Phoenix.

- My responsibilities include database administration, backup and restore operations, database monitoring, SQL Server Agent job monitoring, performance troubleshooting, blocking and deadlock analysis, user management and production support.

- I am also involved in database maintenance activities, monitoring database health, ensuring backup availability and supporting SLA requirements.

- My primary focus is maintaining database availability, performance, security and reliability.

---

**How do you perform daily database health checks***

- During daily health checks, I verify whether all SQL Server databases and services are functioning properly.

**My approach includes:**

1. Checking whether SQL Server services are running.
2. Checking database status, ensuring databases are online.
3. Monitoring CPU, memory and disk space utilization.
4. Checking SQL Server Agent job execution status.
5. Verifying Full, Differential and Transaction Log backup completion.
6. Checking database growth and transaction log utilization.
7. Monitoring blocking sessions and long-running queries.
8. Checking Always On or Log Shipping synchronization status, if configured.
9. Reviewing SQL Server error logs for critical errors.

---

**Explain your backup strategy**

- We follow a scheduled backup strategy based on business requirements and RPO and RTO objectives.

> Generally, we use three major types of backups.

**1. Full Backup:**

- A Full Backup captures the entire database, including the data required to restore the database to the backup point.

**2. Differential Backup:**

- A Differential Backup captures the data that has changed since the most recent Full Backup.

**3. Transaction Log Backup:**

- A Transaction Log Backup captures transaction log records since the previous transaction log backup. It helps restore the database to a specific point in time, provided the required log backup chain is available.

- We schedule backups according to database criticality. We also monitor backup jobs, investigate failures and periodically validate the restoration process to ensure recoverability.

| **Backup Type**            | **Example Schedule**    |
| ---------------------- | ------------------- |
| Full Backup            | Weekly              |
| Differential Backup    | Daily               |
| Transaction Log Backup | Every 15–30 minutes |

---

**How do you troubleshoot backup failures**

- When a backup job fails, my first step is to identify the failure reason.

**My troubleshooting approach includes:**

1. Checking SQL Server Agent job history.
2. Identifying the failed job step and error message.
3. Checking whether the backup destination has sufficient disk space.
4. Verifying folder permissions and SQL Server service account access.
5. Checking whether the backup disk or network location is accessible.
6. Reviewing SQL Server error logs for additional information.
7. Correcting the issue and rerunning the backup job.
8. Verifying that the backup completed successfully.

---

