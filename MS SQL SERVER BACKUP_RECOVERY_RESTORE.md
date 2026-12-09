# SQL Server DBA Interview Notes

## Database Backup and Recovery – Theory

**Level:** 5 Years' Experience

---

## 1. What Is a Database Backup?

A database backup is a copy of database data and the transaction log information required to recover the database to a consistent state.

Backups protect databases against:

- Accidental deletion or incorrect data changes.
- Database corruption.
- Hardware or storage failures.
- Server or site disasters.
- Failed deployments or operational mistakes.

A backup strategy must be designed around business recovery requirements, available storage, database size, workload, and acceptable downtime/data loss.

> **Interview Answer:**
> As a DBA, I consider backup and recovery a critical part of database availability and data protection. I plan backup schedules based on business RPO and RTO, monitor backup jobs and storage, maintain retention, and regularly perform restore tests. I do not consider a backup successful from the job status alone; I also verify that the database can actually be restored.

---

## 2. Types of SQL Server Database Backups

### A. Full Database Backup

A full backup captures the database's data pages and the transaction log records required to make the backup transactionally consistent.

**Key points:**

- It provides the base for differential backups.
- It can be used as the starting point for a restore operation.
- A full backup does not truncate the transaction log.
- A full backup can be restored by itself to the point represented by that backup.
- The time required depends on database size, storage performance, and workload.

> **Interview Answer:**
> A full backup is a complete database backup containing the data and the log information required for consistency. It is the base for differential backups. In production, I schedule full backups according to database size, business requirements, and the recovery strategy.

**Full backup**

```sql
BACKUP DATABASE AdventureWorks TO DISK = 'C:\AdventureWorks.BAK'
```

**File level backup**

```sql
BACKUP DATABASE TestBackup FILE = 'TestBackup' TO DISK = 'C:\TestBackup_TestBackup.FIL'
```

**File group backup**

```sql
BACKUP DATABASE TestBackup FILEGROUP = 'ReadOnly' TO DISK = 'C:\TestBackup_ReadOnly.FLG'
```

**Full backup – multiple files**

```sql
BACKUP DATABASE AdventureWorks
TO DISK = 'C:\AdventureWorks_1.BAK',
   DISK = 'D:\AdventureWorks_2.BAK',
   DISK = 'E:\AdventureWorks_3.BAK'
```

**Full backup with password**

```sql
BACKUP DATABASE AdventureWorks TO DISK = 'C:\AdventureWorks.BAK' WITH PASSWORD = '0IW@EaR$'
```

**Full backup with stats**

```sql
BACKUP DATABASE AdventureWorks TO DISK = 'C:\AdventureWorks.BAK' WITH STATS
```

**Full backup with description**

```sql
BACKUP DATABASE AdventureWorks TO DISK = 'C:\AdventureWorks.BAK' WITH DESCRIPTION = 'Full backup for AdventureWorks'
```

**Full backup with mirror**

```sql
BACKUP DATABASE AdventureWorks
TO DISK = 'C:\AdventureWorks.BAK'
MIRROR TO DISK = 'D:\AdventureWorks_mirror.BAK'
WITH FORMAT
```

### B. Differential Database Backup

A differential backup captures data extents that have changed since the most recent full backup that established its differential base.

**Key points:**

- It is dependent on its base full backup.
- It is cumulative; each differential backup includes changes since that base full backup.
- As time passes after a full backup, a differential backup may become larger.
- During restore, restore the base full backup first, followed by the selected latest differential backup.
- You do not need to restore every earlier differential backup.

> **Interview Answer:**
> A differential backup contains all changed extents since the differential base, which is normally the most recent full backup. It is cumulative, so during recovery I restore the base full backup and then the latest required differential backup. This can reduce restore time compared with restoring a full backup followed by many log backups.

```sql
BACKUP DATABASE AdventureWorks
TO DISK = 'C:\Temp\DatabaseBackups\AdventureWorks_Diff_1.bak'
WITH DIFFERENTIAL
```

### C. Transaction Log Backup

A transaction log backup captures transaction log records generated since the previous log backup, subject to the log backup chain.

**Key points:**

- It is supported in FULL and BULK_LOGGED recovery models.
- It supports point-in-time recovery, subject to the limitations of the BULK_LOGGED recovery model.
- Regular log backups allow eligible inactive portions of the transaction log to be reused.
- The log backup sequence must be maintained for point-in-time recovery.
- A full database backup does not replace transaction log backups and does not truncate the log.
- If log backups are not taken regularly in FULL recovery, the transaction log can continue growing.

> **Interview Answer:**
> A transaction log backup captures log records since the previous log backup and is used for point-in-time recovery. In FULL recovery, I schedule log backups based on the business RPO, for example Example:

> Suppose
> - 10:00 AM – Full Backup taken.
> - 11:00 AM – Transaction Log Backup 1 taken.
> - 12:00 PM – Transaction Log Backup 2 taken.
> - 12:30 PM – Database failure occurs.

```sql
BACKUP LOG AdventureWorks2016
TO DISK = 'C:\SQL_BACKUPS\Adventureworks_log1.trn'
WITH FORMAT, INIT;
GO
```

### D. Tail-Log Backup

> **Interview Answer:**
> A Tail-Log Backup is the backup of the transaction log records that have not yet been backed up. It is generally taken before restoring a damaged or failed database to capture the latest transactions and minimize data loss.

**Tail-log backup**

```sql
BACKUP LOG AdventureWorks2016
TO DISK = 'C:\SQL_BACKUPS\Adventureworks_TailLog.trn'
WITH NORECOVERY;
GO
```

**Tail-log backup without NORECOVERY**

```sql
BACKUP LOG AdventureWorks2016
TO DISK = 'C:\SQL_BACKUPS\Adventureworks_TailLog.trn'
WITH NO_TRUNCATE, NORECOVERY;
GO
```

**Restore tail-log backup**

```sql
RESTORE LOG AdventureWorks2016
FROM DISK = 'C:\SQL_BACKUPS\Adventureworks_TailLog.trn'
WITH RECOVERY;
GO
```

### E. Copy-Only Backup

A copy-only backup is an independent backup that does not interfere with the normal backup sequence.

**Key points:**

- A copy-only full backup does not change the differential base.
- It is useful when an ad hoc full backup is required without affecting the regular differential backup strategy.
- A copy-only log backup does not affect the normal log backup sequence.

> **Interview Answer:**
> A copy-only backup is used when we need an additional backup outside the regular schedule. It does not disturb the normal backup strategy. For example, before a major deployment, I can take a copy-only full backup without changing the differential base.

---

## 3. SQL Server Recovery Models

The recovery model controls how transactions are logged and which backup and restore options are available.

### A. SIMPLE Recovery Model

- SQL Server automatically reuses inactive transaction log space when it is no longer required.
- Transaction log backups are not supported.
- Point-in-time recovery using transaction log backups is not available.
- Recovery is generally limited to the most recent available data backup.
- Suitable for databases where the business accepts the corresponding data-loss exposure.

> **Interview Answer:**
> In SIMPLE recovery, SQL Server automatically manages reuse of inactive log space, and transaction log backups are not supported. Point-in-time recovery through log backups is not available. I use it only when the business recovery requirements allow that level of data protection.

### B. FULL Recovery Model

- All relevant transactions are logged for complete recovery.
- Transaction log backups are supported and should be scheduled regularly.
- Supports point-in-time recovery when an unbroken log backup chain is available.
- Log backups allow eligible inactive log space to be reused.
- If log backups are not taken, the transaction log can grow and consume disk space.

> **Interview Answer:**
> In FULL recovery, transaction log backups are required to maintain the log backup chain and support point-in-time recovery. I schedule log backups according to the RPO, monitor backup status and log space, and investigate any log-reuse blockers.

### C. BULK_LOGGED Recovery Model

- It is similar to FULL recovery but minimally logs certain bulk operations.
- It can reduce log space consumption for supported bulk operations.
- Transaction log backups are supported.
- Point-in-time recovery has limitations when a log backup contains minimally logged operations; recovery may require restoring to the end of that log backup.

> **Interview Answer:**
> "Bulk-Logged Recovery Model minimizes transaction log usage for certain bulk operations by logging less information about those operations. It helps improve the performance of bulk data operations while still supporting transaction log backups."

> **Important – Log-Chain Point:**
> If a database is changed from FULL to SIMPLE, the existing log backup chain is broken. If it is later changed back to FULL, take a data backup to start a new log backup chain before relying on log backups for recovery.

---

## 4. What Is a Backup Strategy?

A backup strategy defines what backups are taken, how frequently they run, where they are stored, how long they are retained, and how recovery will be performed.

A production backup strategy considers:

- Database criticality and business recovery requirements.
- Full, differential, and transaction log backup frequency.
- RPO and RTO.
- Backup storage capacity and performance.
- Retention period and deletion policy.
- Secure access and encryption requirements.
- Off-site or separate failure-domain copies.
- Backup job monitoring, alerts, and failure handling.
- Regular restore testing and recovery documentation.

**Example schedule (not a universal rule):**

| Backup type | Frequency |
|---|---|
| Full backup | Daily |
| Differential backup | Every few hours, if it helps meet recovery objectives |
| Transaction log backup | Every 5–15 minutes, if required by the RPO |

The actual schedule must be based on database activity, database size, recovery objectives, and infrastructure capacity.

---

## 5. What Are RPO and RTO?

**RPO – Recovery Point Objective:**
The maximum acceptable amount of data loss, measured in time.
*Example:* If the RPO is 15 minutes, the business is prepared to lose no more than approximately 15 minutes of data.

**RTO – Recovery Time Objective:**
The target maximum time within which the service must be restored after an incident.
*Example:* If the RTO is 2 hours, the database service should be recovered within 2 hours.

> **Interview Answer:**
> "RPO defines how much data loss the business can tolerate, whereas RTO defines how quickly the service must be restored. I use these requirements to decide the backup frequency, recovery design, storage, and restore procedures."

---

## 6. Backup Restore Sequence

For a typical FULL recovery model restore involving a full, differential, and log backups:

1. Restore the required full backup using `NORECOVERY`.
2. Restore the latest applicable differential backup using `NORECOVERY`.
3. Restore each required transaction log backup in the correct sequence using `NORECOVERY`.
4. If point-in-time recovery is required, use `STOPAT` on the appropriate log restore, following the correct sequence.
5. After the final required backup has been applied, restore with `RECOVERY` to bring the database online.

**Important:**

- A differential backup depends on its base full backup.
- Log backups must be restored in sequence without gaps.
- `NORECOVERY` leaves the database in a restoring state so more backups can be applied.
- `RECOVERY` completes the restore sequence and brings the database online.
- Do not run `RECOVERY` until all required backups have been applied.

> **Interview Answer:**
> "For recovery, I identify the latest valid backup chain based on the recovery objective. I restore the full backup first, then the latest applicable differential backup, and then the required transaction log backups in sequence. I use NORECOVERY while additional backups are pending and RECOVERY only after the final backup has been applied."

---

## 7. Database Restore in SQL Server

> **Interview Answer:**
> Database restoration is the process of recovering a SQL Server database from previously taken backups when a database failure, accidental data loss, corruption, or disaster occurs.
>
> As a DBA, I perform database restores using Full, Differential, and Transaction Log backups in the correct sequence to maintain database consistency and minimize data loss.
>
> Depending on the failure, SQL Server supports Full Database Restore, File Restore, and Page Restore.

### Types of Database Restore

SQL Server supports three major types of restore operations:

**1. Full Database Restore**

- Restores the entire database from a full backup.
- Commonly used when the complete database is lost, corrupted, or unavailable.

**2. File Restore**

- Restores specific database files or filegroups instead of restoring the entire database.
- Useful when individual data files or filegroups are damaged.

**3. Page Restore**

- Restores individual damaged database pages.
- Useful when only specific pages are corrupted.
- Supported under Full and Bulk-Logged recovery models, subject to SQL Server restrictions.

### Full Database Backup Restore

> **Interview Answer:**
> A Full Database Restore is the process of restoring an entire database using a previously taken full database backup.
>
> It restores all the data and database objects captured in that backup. If the database already exists, we can overwrite it using the appropriate restore options. If the database does not exist, SQL Server creates it during the restore process.



**Restore full backup with NORECOVERY**

> When I restore a full database backup using WITH NORECOVERY, SQL Server keeps the database in the RESTORING state. It allows me to apply additional differential or transaction log backups before completing the restoration.

```sql
RESTORE DATABASE AdventureWorks2016
FROM DISK = 'C:\SQL_BACKUPS\Adventureworks_full.bak'
WITH NORECOVERY;
```

**Restore full backup with RECOVERY**

> When I restore a full database backup using WITH RECOVERY, SQL Server completes the restoration process and brings the database online. It is used when I only need to restore the full backup and don't have any additional differential or transaction log backups to apply

```sql
RESTORE DATABASE AdventureWorks2016
FROM DISK = 'C:\SQL_BACKUPS\Adventureworks_full.bak'
WITH RECOVERY;
```

### Differential Backup Restore

> **Interview Answer:**
> A Differential Backup contains all the data changes made since the most recent full database backup.
>
> As a DBA, I first restore the corresponding Full Backup using WITH NORECOVERY, followed by the latest Differential Backup.
>
> We don't need to restore previous differential backups because every differential backup is cumulative and contains all changes since the last full backup.

**Restore sequence:**

1. Full Backup – `WITH NORECOVERY`.
2. Latest Differential Backup – `WITH RECOVERY`.

If additional transaction log backups need to be applied, use `WITH NORECOVERY` for the differential restore as well.

**Restore differential backup with RECOVERY**

```sql
RESTORE DATABASE AdventureWorks2016
FROM DISK = 'C:\SQL_BACKUPS\AdventureWorks_diff.dif'
WITH RECOVERY;
```

**Restore differential backup with NORECOVERY**

```sql
RESTORE DATABASE AdventureWorks2016
FROM DISK = 'C:\SQL_BACKUPS\AdventureWorks_diff.dif'
WITH NORECOVERY;
```

### Transaction Log Backup Restore

> **Interview Answer:**
> A Transaction Log Backup captures transaction log records and allows us to recover a database to a specific point in time.
>
> As a DBA, I first restore the Full Backup, followed by the latest applicable Differential Backup, and then restore all required Transaction Log Backups in the correct sequence.
>
> I use WITH NORECOVERY for intermediate restores and WITH RECOVERY for the final restore to bring the database online.

**Restore sequence:**

1. Full Backup – `WITH NORECOVERY`.
2. Differential Backup – `WITH NORECOVERY` (if available).
3. First Transaction Log Backup – `WITH NORECOVERY`.
4. Subsequent Transaction Log Backups – `WITH NORECOVERY`.
5. Final Transaction Log Backup – `WITH RECOVERY`.

**Restore last transaction log backup with RECOVERY**

```sql
RESTORE LOG AdventureWorks2016
FROM DISK = 'C:\SQL_BACKUPS\Adventureworks_log2.trn'
WITH RECOVERY;
```

---

## 8. What Is the Difference Between WITH RECOVERY and WITH NORECOVERY?

**WITH NORECOVERY:**

- Restores the backup but keeps the database in the RESTORING state.
- Allows additional differential or transaction log backups to be restored.
- Database remains unavailable to users.

**WITH RECOVERY:**

- Completes the restore sequence.
- Performs the required recovery operations.
- Brings the database online and makes it accessible to users.
- No additional backups can be applied to that restore sequence without starting another restore sequence.

---

## 9. Point-in-Time Recovery

Point-in-time recovery means restoring a database to a specific date and time before an unwanted change, accidental deletion, or failure.

**Requirements:**

- The database must have an appropriate recovery model, normally FULL.
- A valid full backup and any required differential backup must be available.
- All required transaction log backups must be available in an unbroken sequence up to the target time.
- The restore sequence must be followed correctly.

**Example scenario:**
A user accidentally deletes important records at 10:30 AM. If the required backup chain is available, the DBA can restore the database to a point just before 10:30 AM, often to a separate database first, validate the required records, and then plan a controlled recovery of the data.

> **Interview Answer:**
> "If data is accidentally deleted, I first identify the time of the incident and the required recovery point. I restore the full, differential, and log backups to a separate database, using point-in-time recovery where supported. After validating the missing data, I coordinate the safest way to recover it into production."

---

## 10. Backup Validation and Restore Testing

A successful backup job does not guarantee that the database can be recovered.

A DBA should:

- Monitor SQL Server Agent backup job history and alerts.
- Check that backup files exist and are of expected size.
- Use `RESTORE VERIFYONLY` as an additional media-readability check.
- Perform actual test restores on a regular schedule.
- Run `DBCC CHECKDB` on restored databases according to the integrity-check plan.
- Validate database objects and application connectivity.
- Record restore duration and compare it with the RTO.
- Confirm that the restored data meets the required recovery point.

> **Interview Answer:**
> "I validate backups through job monitoring, backup-file checks, and RESTORE VERIFYONLY, but I do not treat VERIFYONLY as a complete restore test. I periodically restore backups to a test environment, run integrity checks, validate application access, and record the recovery time."

---

## 11. Where Should Backups Be Stored?

Backups should be stored securely and separately from the primary database storage wherever possible.

**Common storage options:**

- Dedicated backup disk or backup server.
- Network-attached storage.
- Approved cloud or off-site storage.
- Separate location or failure domain for disaster recovery copies.

**Production considerations:**

- Restrict access to backup files.
- Encrypt backups when required by security policy.
- Apply retention and deletion policies.
- Monitor available storage and backup growth.
- Keep copies away from the same failure domain as the production server.
- Protect backup credentials and encryption keys.

> **Interview Answer:**
> "I avoid keeping the only backup copy on the same storage as the production database. I use approved backup storage with access controls, encryption where required, retention policies, and off-site or separate failure-domain copies. I also monitor storage capacity and verify that backups are available for recovery."

---

## 12. Common Backup Interview Questions

**Q1. Does a full backup truncate the transaction log?**

> "No. A full database backup does not truncate the transaction log. In FULL recovery, regular transaction log backups are required to make eligible inactive log space reusable."

**Q2. What is the difference between a full and differential backup?**

> "A full backup captures the database data and required log information for consistency. A differential backup captures extents changed since the differential base, normally the most recent full backup. A differential backup is cumulative."

**Q3. Do we need every differential backup during restore?**

> "No. I restore the base full backup and then the latest applicable differential backup. The latest differential already contains the changes since its base."

**Q4. Why is the transaction log growing continuously?**

> "I check the recovery model, log backup status, log space usage, and `sys.databases.log_reuse_wait_desc`. I also investigate long-running transactions and other log-reuse blockers. I resolve the cause instead of blindly shrinking the log file."

**Q5. What happens if a transaction log backup fails?**

> "I check the SQL Server Agent job history and the exact error, verify backup destination access and available storage, and check the log backup chain. I resolve the failure and ensure the required log backups are taken so the recovery objectives are maintained."

**Q6. What is the difference between log truncation and log shrinking?**

> "Log truncation makes inactive virtual log file space reusable inside the existing log file. Shrinking reduces the physical size of the log file. Truncation is normal log management; repeated shrinking is not a substitute for regular log backups or fixing log-reuse blockers."

**Q7. Is RESTORE VERIFYONLY enough to confirm a backup?**

> "No. RESTORE VERIFYONLY checks backup media readability and some backup-header information, but it does not prove that the database can be fully restored and used. I perform actual test restores and validation."

**Q8. What is a copy-only backup?**

> "It is an ad hoc backup that does not interfere with the normal backup sequence. A copy-only full backup does not change the differential base."

**Q9. How do you decide backup frequency?**

> "I work from the business RPO and RTO, database size and change rate, workload, storage capacity, and restore time. The schedule is agreed with the business and validated through restore testing."

**Q10. What do you do if a production database is corrupted?**

> "I assess the scope and impact, preserve the available backups and logs, and follow the approved recovery plan. I check backup integrity and restore the required backup chain to a recovery environment where possible. I validate database consistency and application functionality before coordinating the production recovery."

---

## 13. Strong 60-Second Interview Answer

> "SQL Server backup and recovery is one of the most important DBA responsibilities. I understand full, differential, transaction log, and copy-only backups. A full backup is the base for differential backups, a differential backup contains changes since its base full backup, and transaction log backups support point-in-time recovery in FULL and BULK_LOGGED recovery models.
>
> I design the backup schedule based on business RPO and RTO. I monitor SQL Server Agent jobs, backup storage, retention, and log backup failures. For recovery, I restore the full backup, the latest applicable differential backup, and the required transaction log backups in sequence. I use NORECOVERY while applying additional backups and RECOVERY at the end.
>
> I also understand that a successful backup job is not enough. I perform regular test restores, integrity checks, and application validation to make sure the recovery process meets the business requirements."

---

*End of Backup and Recovery Theory*