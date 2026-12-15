# SQL Server DBA -- Interview-Ready Notes (5 Years Experience)

These notes cover deadlocks, blocking, data migration, SQL Server
patching, NetWorker backup, and ServiceNow. Answers are written in a
concise production-DBA interview style.

------------------------------------------------------------------------

## 1. Deadlocks

### Q1. What is a deadlock?

A deadlock occurs when two or more sessions block each other by holding
locks on resources that the other sessions need. SQL Server
automatically detects the deadlock and selects one transaction as the
victim to resolve it.

The victim transaction is rolled back, allowing the remaining transaction to continue.

## Example

Consider two transactions.

| Transaction 1 | Transaction 2 |
|---|---|
| Locks Table A | Locks Table B |
| Requests Table B | Requests Table A |

Transaction 1 waits for Transaction 2.

Transaction 2 waits for Transaction 1.

This creates a circular dependency, resulting in a deadlock.



### Q2. What are the types of deadlocks?

Common deadlock categories based on resources or execution mechanisms
include:

1.  **Key/row-level deadlock:** Two sessions hold locks on different
    keys or rows and request each other's resources.
2.  **Page-level deadlock:** Sessions hold locks on different data pages
    and request resources held by each other.
3.  **Object-level deadlock:** Sessions request conflicting locks on
    database objects such as tables.
4.  **Conversion deadlock:** Two sessions hold shared locks and both try
    to convert them into exclusive locks.
5.  **Parallelism deadlock:** A deadlock involving parallel query
    execution and worker threads.
6.  **Worker-thread deadlock:** Sessions wait for worker threads that
    cannot become available because of other waits.

### Q3. How do you identify deadlocks?

I use SQL Server Extended Events and the `system_health` session to
capture and analyze deadlock graphs. I identify the involved sessions,
queries, tables, and resources.

### Q4. How do you resolve deadlocks?

I analyze the deadlock graph, check execution plans and indexes,
optimize queries, maintain a consistent order of accessing resources,
and reduce transaction duration.

### Q5. What is a deadlock victim?

A deadlock victim is the transaction selected by SQL Server to be rolled
back to break the deadlock.

### Q6. How do you troubleshoot deadlocks?

**Interview answer:**

When a deadlock occurs, I investigate the deadlock graph to identify the
participating sessions, queries, resources, and locks.

My troubleshooting approach is:

1. Check SQL Server error logs.
2. Check Extended Events, especially the `system_health` session.
3. Capture and analyze the deadlock graph.
4. Identify the victim and participating queries.
5. Analyze the execution plans.
6. Check indexes and transaction behavior.
7. Work with the development team to optimize queries where required.
8. Retest the application workload to confirm that the deadlock is resolved.

### Q7. What is the difference between blocking and deadlock?

| Blocking | Deadlock |
|---|---|
| One session waits for another session holding an incompatible lock. | Two or more sessions wait on each other in a cycle. |
| It can be temporary and may clear when the blocking transaction completes. | SQL Server detects the cycle and resolves it by choosing a victim. |
| It does not necessarily terminate a transaction. | The victim transaction is rolled back. |
| It can involve one or multiple waiting sessions. | It requires a circular wait dependency between sessions. |

------------------------------------------------------------------------

## 2. Blocking

### Q1. What is blocking?

Blocking occurs when one session holds a lock on a database resource and
another session requests an incompatible lock on the same resource. The
second session must wait until the first session releases the lock.

### Q2. How do you identify blocking?

I use DMVs such as `sys.dm_exec_requests` and `sys.dm_exec_sessions` to
identify blocked sessions, blocking session IDs, wait types, and wait
times.

### Q3. How do you resolve blocking?

I identify the head blocker, analyze its query and transaction status,
check why it is holding locks, and take corrective action after
evaluating the impact.

------------------------------------------------------------------------

## 3. Data Migration

### Q1. What is database migration?

Database migration is the process of moving databases from one SQL
Server instance or server to another while maintaining data integrity
and minimizing downtime.

### Q2. Explain the database migration process.

I follow these steps:

1.  Check source and destination SQL Server versions.
2.  Check database size and dependencies.
3.  Take database backups.
4.  Transfer backup files to the destination.
5.  Restore the database.
6.  Migrate logins, users, jobs, and linked servers as required.
7.  Validate database consistency and application connectivity.

------------------------------------------------------------------------

## 4. SQL Server Patching

### Q1. What is SQL Server patching?

SQL Server patching is the process of applying Microsoft updates to fix
security vulnerabilities, bugs, and performance-related issues.

### Q2. Explain the patching process.

I follow three stages:

-   **Pre-checks:** Check SQL Server version, database backups, disk
    space, services, and HA health.
-   **Implementation:** Apply the approved patch during the maintenance
    window.
-   **Post-checks:** Verify SQL Server services, database availability,
    updated build number, application connectivity, and Always On
    health.

### Q3. What is the difference between CU, GDR, and Service Pack?

-   **CU (Cumulative Update):** A package of fixes for a SQL Server
    version and servicing branch.
-   **GDR (General Distribution Release):** An update primarily
    containing security and critical fixes.
-   **Service Pack:** A major update package used in older SQL Server
    servicing models.

**Version note:** SQL Server 2016 had Service Packs, with SP3 as its
final service pack. SQL Server 2017, 2019, and 2022 use CU/GDR servicing
rather than traditional service packs.

------------------------------------------------------------------------

## 5. NetWorker Backup

### Q1. What is NetWorker Backup?

Dell NetWorker is an enterprise backup and recovery solution used to
protect databases, servers, and other infrastructure.

### Q2. How do you monitor NetWorker backups?

I monitor backup job status, database name, backup duration, backup
size, and error messages through the NetWorker management console or the
configured monitoring interface.

### Q3. What do you do if a NetWorker backup fails?

I check the backup job logs, SQL Server connectivity, permissions,
storage availability, and NetWorker integration services. After
identifying and resolving the issue, I coordinate a backup retry and
verify successful completion.

------------------------------------------------------------------------

## 6. ServiceNow -- IT Service Management

### Q1. What is ServiceNow?

ServiceNow is an IT Service Management (ITSM) platform used to manage
incidents, service requests, problems, and changes.

As a SQL Server DBA, I use ServiceNow to handle database-related
tickets, document troubleshooting activities, track changes, and
maintain SLA requirements.

### Q2. What types of tickets do you handle in ServiceNow?

1. **Incident:** An unexpected database issue, such as database
   unavailability, blocking, or performance problems.
2. **Service Request:** A request such as database creation, login
   creation, access permissions, or database restoration.
3. **Change Request:** A planned production activity such as SQL Server
   patching, database migration, or configuration changes.
4. **Problem:** Investigation of recurring incidents to identify and
   eliminate the root cause.

### Q3. What is an SLA?

SLA stands for Service Level Agreement. It defines the agreed response
and resolution targets for incidents and service requests.

### Q4. What is the difference between Priority and Severity?

-   **Severity:** Describes the technical impact of an issue.
-   **Priority:** Determines how quickly the issue should be addressed
    based on impact and urgency.

### Q5. How do you handle a production incident in ServiceNow?

I follow these steps:

1.  Receive and review the incident ticket.
2.  Understand the issue and business impact.
3.  Check priority and SLA.
4.  Investigate the database issue.
5.  Identify the root cause.
6.  Implement the approved resolution.
7.  Validate database and application functionality.
8.  Update work notes and resolution details.
9.  Close the ticket after confirmation.

### Q6. What is the difference between Work Notes and Additional Comments?

-   **Work Notes:** Used for internal technical updates and
    communication between support teams.
-   **Additional Comments:** Used for communication with the requester
    or customer.

### Q7. What is a Change Request?

A Change Request is a formal approval process used to implement planned
changes in production environments.

It includes:

-   Description of the change.
-   Business impact.
-   Implementation plan.
-   Maintenance window.
-   Risk assessment.
-   Rollback plan.
-   Validation steps.

### Q8. What is an emergency change?

An emergency change is an urgent production change required to resolve a
critical issue or prevent significant business impact. It follows the
organization's emergency approval process.

### Q9. What do you monitor in production DBA support?

In production DBA support, we monitor:

- Incident response time.
- Incident resolution time.
- Database availability.
- Backup success and failure.
- Database performance.
- Disk space.
- SQL Server service availability.
- HA/DR synchronization health.

We use tools such as SCOM for infrastructure and SQL Server monitoring,
and ServiceNow for incident, request, and change management.

### Q10. What happens if an SLA is breached?

**Interview answer:**

If an incident is approaching its SLA deadline, we prioritize it based
on its severity and business impact. We investigate the issue, involve
the required teams, and provide regular updates. If the issue cannot be
resolved within the agreed timeline, we follow the escalation process
and document the reason for the delay.

### Q11. How do you prioritize production incidents?

Incidents are generally prioritized based on business impact and
urgency, following the organization's priority matrix. A typical
example is:

| Priority | Example |
|---|---|
| **P1 – Critical** | Production database completely unavailable. |
| **P2 – High** | Major application functionality affected. |
| **P3 – Medium** | Performance degradation affecting some users. |
| **P4 – Low** | General request or minor issue. |

The exact priority definitions and response targets depend on the
organization's ServiceNow configuration and SLA policy.

### Q12. How do you write work notes in ServiceNow?

I document the investigation, troubleshooting steps, actions performed,
and results in a clear and professional manner.

**Example -- Work Notes:**

-   Investigated the reported production database issue.
-   Identified the root cause.
-   Performed the required corrective action.
-   Validated database availability and application connectivity.
-   Monitored the environment after resolution.

**Resolution:** Issue resolved successfully and services are functioning
normally.

------------------------------------------------------------------------

## 7. Quick Revision -- Important Terms

| Term | Interview-ready meaning |
|---|---|
| SPID | SQL Server session identifier |
| Head blocker | Session causing other sessions to wait |
| Deadlock victim | Transaction selected for rollback |
| CU | Cumulative Update |
| GDR | General Distribution Release |
| SLA | Service Level Agreement |
| ITSM | IT Service Management |
| RCA | Root Cause Analysis |
| CAB | Change Advisory Board |
| Rollback | Reverting a change to a previous working state |

------------------------------------------------------------------------

## Interview Preparation Reminder

For every topic, explain what it is, how you identify or investigate it,
what action you take, and how you validate the result. Describe only
activities you have actually performed; distinguish hands-on work from
monitoring or coordination.