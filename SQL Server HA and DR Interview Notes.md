# 1. HIGH AVAILABILITY (HA)

### What is High Availability?

**Interview Answer:**

High Availability (HA) is a mechanism used to keep SQL Server databases and applications accessible with minimum downtime, even when hardware, software, or server failures occur.

It helps maintain business continuity by providing failover capabilities to another available server or replica when the primary server experiences a failure.

### Why do we need High Availability?

- To minimize database downtime.
- To ensure continuous application availability.
- To protect against hardware and server failures.
- To maintain business continuity.
- To reduce financial losses caused by database unavailability.

### Example:

Consider an organization running its production database on SQL Server in Hyderabad.

If the primary SQL Server experiences a hardware failure, an HA solution can fail over to another available server so that business applications can continue operating with minimum interruption.

### SQL Server HA Technologies

1. Failover Cluster Instance (FCI).
2. Always On Availability Groups.
3. Database Mirroring (Deprecated).
4. Log Shipping (Primarily used for DR).

**Interview Summary:**

High Availability focuses on minimizing downtime and maintaining database accessibility during server or component failures.

---

# 2. DISASTER RECOVERY (DR)

### What is Disaster Recovery?

**Interview Answer:**

Disaster Recovery (DR) is a process of restoring database services and IT infrastructure at a secondary location when the primary datacenter becomes unavailable due to a major disaster.

It helps organizations recover their databases, minimize data loss, and resume business operations.

### Why do we need Disaster Recovery?

- To protect databases against major disasters.
- To recover data after unexpected failures.
- To maintain business continuity.
- To minimize data loss.
- To restore business applications at a secondary location.

### Example:

Consider an organization with two datacenters:

1. Primary Datacenter – Hyderabad.
2. Secondary Datacenter – Bangalore.

Suppose the Hyderabad datacenter becomes unavailable due to a major disaster.

In this situation:

1. The primary SQL Server becomes unavailable.
2. The organization activates its DR site.
3. The secondary SQL Server is brought online.
4. Applications are redirected to the secondary server.
5. Business operations resume.

### RTO – Recovery Time Objective

**Interview Answer:**

RTO defines the maximum acceptable time required to restore a database or application after a failure.

**Example:** If the RTO is 15 minutes, the organization aims to restore database services within 15 minutes.

### RPO – Recovery Point Objective

**Interview Answer:**

RPO defines the maximum acceptable amount of data loss, measured in time, that an organization can tolerate after a failure.

**Example:** If the RPO is 5 minutes, the organization can tolerate losing up to 5 minutes of data.

### HA vs DR

| High Availability (HA) | Disaster Recovery (DR) |
|---|---|
| Focuses on minimizing downtime. | Focuses on recovering services after a disaster. |
| Protects against server and component failures. | Protects against major disasters and site failures. |
| Generally operates within the same site or datacenter. | Generally involves a geographically separate location. |
| Provides rapid failover. | Provides recovery at a secondary location. |
| Example: FCI and Availability Groups. | Example: Log Shipping and Availability Groups. |

**Interview Summary:**

HA focuses on keeping databases available with minimum downtime, whereas DR focuses on recovering databases and business operations after a major disaster.

---

# 3. LOG SHIPPING

### What is Log Shipping?

**Interview Answer:**

Log Shipping is a SQL Server Disaster Recovery (DR) technology that automatically transfers transaction log backups from a Primary Server to one or more Secondary Servers and restores them on the secondary databases.

It helps maintain a standby copy of the production database for recovery purposes.

### Why do we use Log Shipping?

- To maintain a secondary copy of the production database.
- To recover databases after primary server failures.
- To support Disaster Recovery.
- To minimize data loss.
- To maintain database availability at a secondary location.

### Example:

Consider an organization with two SQL Server instances:

- Primary Server: Hyderabad.
- Secondary Server: Bangalore.

The production database runs on the Hyderabad server.

Log Shipping automatically transfers transaction log backups to the Bangalore server and restores them there.

If the Hyderabad server fails, the DBA can manually bring the secondary database online and redirect applications to it.

### How Does Log Shipping Work?

Log Shipping works through three main operations:

**1. Backup:**

The SQL Server Agent backup job takes transaction log backups on the Primary Server and stores them in a shared backup folder.

**2. Copy:**

The copy job transfers transaction log backup files from the shared folder to the Secondary Server.

**3. Restore:**

The restore job restores the transaction log backups on the Secondary Server in the correct sequence.

**Working Flow:**

Primary Server → Transaction Log Backup → Copy → Secondary Server → Restore

### Important Components

1. Primary Server – Contains the production database.
2. Secondary Server – Contains the standby database.
3. Monitor Server – Optional server used to monitor Log Shipping operations.
4. Backup Job – Takes transaction log backups.
5. Copy Job – Copies backup files to the secondary server.
6. Restore Job – Restores transaction log backups on the secondary server.

### Secondary Database Modes

**1. Standby Mode**

**Interview Answer:**

In Standby Mode, the secondary database is available in read-only mode. Users can execute SELECT queries for reporting purposes, but the database must be temporarily unavailable during log restoration.

It uses an UNDO file to manage uncommitted transactions during restoration.

**2. No Recovery Mode**

**Interview Answer:**

In No Recovery Mode, the secondary database remains in the RESTORING state. Users cannot access the database until the DBA performs the final recovery operation.

It is commonly used when the secondary database is maintained purely for Disaster Recovery.

### Standby vs No Recovery

| Standby Mode | No Recovery Mode |
|---|---|
| Database is read-only between restores. | Database remains in RESTORING state. |
| Supports reporting queries. | Does not support user queries. |
| Uses an UNDO file. | Does not use an UNDO file. |
| Users may need to disconnect during restoration. | No user access during the restoring state. |

### Advantages of Log Shipping

1. Easy to configure and maintain.
2. Supports multiple secondary servers.
3. Cost-effective DR solution.
4. Maintains a secondary database copy.
5. Can support reporting through Standby Mode.

### Disadvantages of Log Shipping

1. Failover is manual.
2. Secondary database may have data latency.
3. Users cannot access the database during No Recovery Mode.
4. Standby Mode requires users to disconnect during log restoration.
5. Recovery depends on the availability of the required transaction log backups.

### How Do You Configure Log Shipping?

**Interview Answer:**

To configure Log Shipping, first take a full backup of the primary database and restore it on the secondary server using NORECOVERY or STANDBY.

Then, enable Log Shipping from the primary database properties and configure the backup, copy, and restore jobs.

Finally, configure monitoring alerts to identify backup, copy, or restore failures.

### What Happens During Log Shipping Failover?

**Interview Answer:**

When the primary server fails, the DBA verifies the last restored transaction log backup on the secondary server.

If any available log backups have not yet been restored, the DBA restores them. If possible, the tail-log backup is also restored.

Finally, the DBA brings the secondary database online using WITH RECOVERY and redirects the application connections to the secondary server.

### Important Interview Points

- Log Shipping uses transaction log backups.
- It has three main operations: Backup, Copy, and Restore.
- It supports one primary database and multiple secondary databases.
- Failover is manual.
- It is primarily a DR technology.
- It does not require database replication.
- The primary and secondary databases must use the Full or Bulk-Logged recovery model for transaction log backups.

**Interview Summary:**

Log Shipping is a reliable and cost-effective DR technology that maintains a secondary copy of the production database through automated transaction log backup, copy, and restore operations. However, failover must be performed manually.

---

# 4. DATABASE MIRRORING

### What is Database Mirroring?

**Interview Answer:**

Database Mirroring is a SQL Server High Availability and Disaster Recovery technology that maintains a copy of a principal database on another SQL Server instance called the Mirror Server.

It continuously transfers transaction log records from the Principal Server to the Mirror Server to keep the databases synchronized.

**Important:** Database Mirroring is deprecated in SQL Server. Microsoft recommends Always On Availability Groups for modern HA/DR implementations.

### Why do we use Database Mirroring?

- To maintain a secondary copy of the production database.
- To protect databases against server failures.
- To provide automatic or manual failover, depending on the operating mode.
- To minimize downtime.
- To support database recovery.

### Example:

Consider an organization with two SQL Server instances:

- Principal Server: Hyderabad.
- Mirror Server: Bangalore.

The production database runs on the Principal Server.

Database Mirroring continuously transfers transaction log records to the Mirror Server.

If the Principal Server fails, the Mirror Server can take over depending on the configured operating mode.

### How Does Database Mirroring Work?

1. The Principal Server processes database transactions.
2. Transaction log records are sent to the Mirror Server.
3. The Mirror Server receives and applies the log records.
4. The mirror database remains in the RESTORING state.
5. If the Principal Server fails, the Mirror Server can take over through failover.

### Components of Database Mirroring

**1. Principal Server:**

The Principal Server contains the production database and handles read and write operations.

**2. Mirror Server:**

The Mirror Server maintains a copy of the principal database and receives transaction log records.

**3. Witness Server:**

The Witness Server participates in automatic failover by helping determine whether the Principal Server is unavailable.

It is used in configurations that support automatic failover.

### Operating Modes of Database Mirroring

**1. High Safety Mode – Synchronous**

**Interview Answer:**

High Safety Mode uses synchronous data transfer between the Principal and Mirror Servers. The principal waits for the mirror to harden the transaction log before confirming the transaction commit.

It provides strong data protection and can support automatic failover when a Witness Server is configured.

**2. High Performance Mode – Asynchronous**

**Interview Answer:**

High Performance Mode uses asynchronous data transfer. The Principal Server does not wait for the Mirror Server to harden the transaction log before confirming the transaction commit.

It provides better transaction performance over longer distances, but some data loss may occur during failover.

### Database Mirroring Modes

| Mode | Synchronization | Witness Required | Automatic Failover |
|---|---|---|---|
| High Safety with Automatic Failover | Synchronous | Yes | Yes |
| High Safety without Automatic Failover | Synchronous | No | No |
| High Performance | Asynchronous | No | No |

### Advantages of Database Mirroring

1. Provides database-level protection.
2. Supports synchronous and asynchronous modes.
3. Can provide automatic failover.
4. Maintains a secondary database copy.
5. Helps minimize downtime.

### Disadvantages of Database Mirroring

1. Deprecated feature in SQL Server.
2. Supports only one mirror database for each principal database.
3. Mirror database is not available for normal read operations.
4. Does not support multiple secondary replicas like Availability Groups.
5. Requires separate mirroring configuration for individual databases.

### Important Interview Points

- Principal Server handles production transactions.
- Mirror Server maintains the secondary database.
- Witness Server helps with automatic failover.
- High Safety Mode uses synchronous transfer.
- High Performance Mode uses asynchronous transfer.
- Database Mirroring is deprecated.

**Interview Summary:**

Database Mirroring maintains a synchronized copy of a database on another SQL Server instance. It supports synchronous and asynchronous operating modes and can provide automatic failover using a Witness Server. However, it is deprecated, and Always On Availability Groups are recommended for modern implementations.

---

# 5. ALWAYS ON AVAILABILITY GROUPS

### What is Always On Availability Groups?

**Interview Answer:**

Always On Availability Groups is a SQL Server High Availability and Disaster Recovery technology that protects a group of user databases by maintaining copies of those databases across multiple SQL Server instances called replicas.

It provides database-level protection, supports automatic or manual failover depending on the configuration, and does not require shared storage.

### Why do we use Always On Availability Groups?

- To provide High Availability.
- To support Disaster Recovery.
- To minimize database downtime.
- To maintain secondary database replicas.
- To support readable secondary replicas for reporting.
- To provide automatic failover when configured appropriately.

### Example:

Consider an organization with three SQL Server instances:

1. Primary Replica – Hyderabad.
2. Secondary Replica – Bangalore.
3. Secondary Replica – Chennai.

The production databases run on the Primary Replica.

Availability Groups maintain copies of the databases on the Secondary Replicas.

If the Primary Replica fails, an eligible synchronized secondary replica can take over through automatic failover when the required configuration is in place.

### How Does Always On Availability Groups Work?

1. Configure Windows Server Failover Clustering (WSFC).
2. Enable the Always On Availability Groups feature on SQL Server instances.
3. Create an Availability Group.
4. Add the required user databases to the Availability Group.
5. Configure primary and secondary replicas.
6. Configure data synchronization between replicas.
7. Configure an Availability Group Listener for application connectivity.

When the primary replica fails, an eligible secondary replica can become the new primary based on the configured failover mode.

### Important Components

**1. Primary Replica:**

The Primary Replica contains the primary copies of the Availability Group databases and handles read and write operations.

**2. Secondary Replica:**

The Secondary Replica maintains copies of the primary databases by receiving and applying transaction log records.

**3. Availability Group:**

An Availability Group is a logical group of related user databases that fail over together.

**4. Availability Group Listener:**

A Listener provides a virtual network name and connection endpoint through which applications connect to the Availability Group.

When failover occurs, the Listener redirects connections to the new primary replica.

**5. Windows Server Failover Clustering (WSFC):**

WSFC provides the underlying cluster infrastructure used by traditional Always On Availability Groups to manage cluster membership, health, and failover coordination.

### Availability Group Synchronization Modes

**1. Synchronous Commit Mode**

**Interview Answer:**

In Synchronous Commit Mode, the Primary Replica waits for the Secondary Replica to harden the transaction log before confirming the transaction commit.

It provides strong data protection and supports automatic failover when the replicas are synchronized and the required configuration is in place.

**2. Asynchronous Commit Mode**

**Interview Answer:**

In Asynchronous Commit Mode, the Primary Replica does not wait for the Secondary Replica to harden the transaction log before confirming the transaction commit.

It provides better performance over long-distance connections and is commonly used for Disaster Recovery, but data loss may occur during failover.

### Failover Modes

**1. Automatic Failover:**

SQL Server automatically fails over to an eligible synchronized secondary replica when the primary replica becomes unavailable and the required cluster and failover conditions are satisfied.

**2. Manual Failover:**

The DBA manually initiates failover to a secondary replica.

### Advantages of Always On Availability Groups

1. Provides database-level High Availability and Disaster Recovery.
2. Supports multiple secondary replicas.
3. Does not require shared storage.
4. Supports automatic and manual failover.
5. Supports readable secondary replicas, depending on configuration.
6. Provides an Availability Group Listener for application connectivity.
7. Supports synchronous and asynchronous data synchronization.

### Disadvantages of Always On Availability Groups

1. Requires careful configuration and monitoring.
2. Requires Windows Server Failover Clustering for traditional Availability Groups.
3. Requires additional server and infrastructure resources.
4. Synchronous replication can increase transaction latency.
5. Some advanced features require specific SQL Server editions and versions.

### Important Interview Points

- Provides database-level HA and DR.
- Uses Primary and Secondary Replicas.
- Does not require shared storage.
- Supports synchronous and asynchronous commit modes.
- Supports automatic and manual failover.
- Uses an Availability Group Listener.
- Traditional Availability Groups use WSFC.
- Multiple databases can be grouped into one Availability Group.

**Interview Summary:**

Always On Availability Groups is a modern SQL Server HA/DR solution that maintains secondary database replicas across multiple SQL Server instances. It supports synchronous and asynchronous data synchronization, automatic and manual failover, and readable secondary replicas.

---

# 6. FAILOVER CLUSTER INSTANCE (FCI)

### What is Failover Cluster Instance?

**Interview Answer:**

Failover Cluster Instance (FCI) is a SQL Server instance-level High Availability solution that uses Windows Server Failover Clustering (WSFC) and shared storage to provide protection against server or node failures.

When the active node fails, the SQL Server instance automatically moves to another available node in the cluster, making the same SQL Server instance available on the new node.

### Why do we use FCI?

- To provide instance-level High Availability.
- To protect against hardware and operating system failures.
- To minimize SQL Server instance downtime.
- To automatically move the SQL Server instance to another available node.
- To maintain business continuity.

### Example:

Consider an organization with two Windows Server nodes:

1. Node 1 – Active Node (Hyderabad).
2. Node 2 – Passive Node (Hyderabad).

Both nodes are connected to shared storage.

The SQL Server instance is running on Node 1.

If Node 1 experiences a hardware failure, WSFC detects the failure and moves the SQL Server instance to Node 2.

The SQL Server instance comes online on Node 2 using the same instance name and shared database storage.

### How Does FCI Work?

1. Configure Windows Server Failover Clustering.
2. Add multiple Windows Server nodes to the cluster.
3. Configure shared storage accessible to the cluster nodes.
4. Install SQL Server as a Failover Cluster Instance.
5. Configure the SQL Server cluster network name and resources.
6. Keep the SQL Server instance running on the active node.
7. If the active node fails, WSFC moves the SQL Server instance resources to another available node.

### Important Components

**1. Active Node:**

The Active Node is the server currently running the SQL Server instance and handling database requests.

**2. Passive Node:**

The Passive Node is another available cluster node that can take over the SQL Server instance during failover.

**3. Shared Storage:**

Shared Storage contains the SQL Server database files and is accessible to the cluster nodes.

**4. Windows Server Failover Clustering (WSFC):**

WSFC monitors cluster nodes and manages failover when a node or critical resource becomes unavailable.

### Advantages of FCI

1. Provides instance-level High Availability.
2. Protects against server and hardware failures.
3. Supports automatic failover.
4. Applications can continue connecting through the same SQL Server network name.
5. Protects all databases hosted by the clustered SQL Server instance.
6. Does not require database-level data synchronization between nodes because they use shared storage.

### Disadvantages of FCI

1. Requires shared storage.
2. Shared storage infrastructure must be highly available.
3. Does not independently protect against shared storage failure.
4. Requires Windows Server Failover Clustering.
5. Failover can involve SQL Server instance startup and database recovery time.
6. It does not provide a geographically independent database copy by itself.

### Important Interview Points

- FCI provides instance-level High Availability.
- Uses Windows Server Failover Clustering.
- Requires shared storage.
- Supports automatic failover.
- Uses Active and Passive nodes in a typical two-node configuration.
- All databases in the SQL Server instance move together during failover.
- Does not require database-level replication between nodes.

**Interview Summary:**

Failover Cluster Instance is an instance-level HA solution that uses WSFC and shared storage. When the active node fails, the SQL Server instance moves to another available cluster node, minimizing downtime.

---

# 7. IMPORTANT INTERVIEW COMPARISON

## FCI vs Always On Availability Groups

| FCI | Always On Availability Groups |
|---|---|
| Instance-level HA. | Database-level HA and DR. |
| Requires shared storage. | Does not require shared storage. |
| Uses WSFC. | Traditional Availability Groups use WSFC. |
| Entire SQL Server instance fails over. | Configured Availability Group databases fail over together. |
| Uses shared database files. | Maintains separate database copies on replicas. |
| Does not provide readable secondary database copies through the FCI mechanism. | Can support readable secondary replicas. |
| Primarily protects against node failures. | Can protect against instance, server, and site failures, depending on configuration. |

## Log Shipping vs Database Mirroring

| Log Shipping | Database Mirroring |
|---|---|
| Primarily used for DR. | Used for database-level HA and DR. |
| Uses transaction log backups. | Transfers transaction log records. |
| Uses Backup, Copy, and Restore jobs. | Uses Principal, Mirror, and optional Witness. |
| Failover is manual. | Supports manual or automatic failover, depending on mode. |
| Secondary can be read-only in Standby Mode. | Mirror database is not available for normal read access. |
| Supports multiple secondary servers. | Supports one mirror database per principal database. |
| Supported technology. | Deprecated technology. |

## Always On Availability Groups vs Database Mirroring

| Availability Groups | Database Mirroring |
|---|---|
| Modern HA/DR technology. | Deprecated technology. |
| Supports multiple secondary replicas. | Supports one mirror database. |
| Can group multiple databases. | Configured individually for each database. |
| Supports readable secondary replicas. | Mirror database is not normally accessible for reading. |
| Supports synchronous and asynchronous commit. | Supports High Safety and High Performance modes. |
| Uses an Availability Group Listener. | Does not provide an Availability Group Listener. |

---

# 8. QUICK INTERVIEW REVISION

| Technology | Main Purpose | Important Mechanism | Failover |
|---|---|---|---|
| High Availability | Minimize downtime | HA architecture | Depends on technology |
| Disaster Recovery | Recover after a disaster | Secondary site/server | Manual or automatic, depending on technology |
| Log Shipping | Disaster Recovery | Backup → Copy → Restore | Manual |
| Database Mirroring | Database-level HA/DR | Principal → Mirror | Manual or automatic |
| Always On AG | Database-level HA/DR | Primary → Secondary Replicas | Manual or automatic |
| FCI | Instance-level HA | WSFC + Shared Storage | Automatic |

# 9. MOST IMPORTANT INTERVIEW QUESTIONS

1. What is High Availability?
2. What is Disaster Recovery?
3. What is the difference between HA and DR?
4. What are RTO and RPO?
5. What is Log Shipping?
6. How does Log Shipping work?
7. What are the three main Log Shipping jobs?
8. What is the difference between Standby and No Recovery modes?
9. How do you configure Log Shipping?
10. What happens when the primary server fails in Log Shipping?
11. What is Database Mirroring?
12. What are Principal, Mirror, and Witness Servers?
13. What is the difference between High Safety and High Performance modes?
14. Is Database Mirroring still recommended?
15. What are Always On Availability Groups?
16. What are Primary and Secondary Replicas?
17. What is an Availability Group Listener?
18. What is the difference between Synchronous and Asynchronous Commit?
19. What is the difference between Automatic and Manual Failover?
20. What is Failover Cluster Instance?
21. What is the role of WSFC?
22. Why does FCI require shared storage?
23. What is the difference between FCI and Always On Availability Groups?
24. Can FCI and Always On Availability Groups be configured together?

**Final Interview Tip:**

For every HA/DR technology, remember these five points:

1. What is it?
2. Why do we use it?
3. How does it work?
4. What happens during failover?
5. What are its advantages and limitations?

If you can explain these five points clearly, you can handle most fundamental SQL Server HA/DR interview questions.