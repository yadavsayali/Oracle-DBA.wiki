<img width="1016" height="515" alt="say" src="https://github.com/user-attachments/assets/5998f93c-2371-4397-861c-f5d3b514d02d" />

1. User sends query → User Process forwards it to Server Process.
2. Parsing happens:

>Syntax check
>Semantic check
>Privileges check
3. Parsing type:
.Hard Parsing → First time query runs, Oracle builds everything from scratch.

.Soft Parsing → Query already exists in cache, Oracle can reuse it.

4. Statement goes into Redo Buffer Cache (to record changes in case of crash).


* Important Memory Areas

PGA (Program Global Area) → Private memory for each server process.

SGA (System Global Area) → Shared memory, contains:

Shared Pool → Holds parsed SQL (for soft parses).

Database Buffer Cache → Holds copies of data blocks.

Redo Buffer → Stores change records before writing to log files.

**Understanding Connection, Logs, Buffer Cache & Startup**_

How connection is established

When we connect to Oracle using a command like

sqlplus username/password@tns

the User Process starts first and sends this connection request to the Listener.

The Listener checks:

Is the IP address correct?

Is the port number correct?

Is the database name valid?

Then, the listener decides what type of Server Process to create:

Dedicated Server → one user = one server process (default)

Shared Server → many users share a single server process

Once the connection is approved, the listener hands control to the Server Process, and we get the SQL prompt:

SQL>

* Redo buffer cache | LGWr | RedoLog file

Redo logs record all database changes. Store all committed transactions for recovery purposes. There are multiple groups:

Group 1 (G1)

Group 2 (G2)

Group 3 (G3)

: When does LGWR write to redo log files?

When user commits

When 1/3rd of redo buffer is full

when 1mb is full

Every 3 seconds automatically

Before DBWn writes data to disk

After Group 1 is full, writing shifts to Group 2 — this is called a Log Switch. When one redo log file group becomes full, LGWR switches to the next group automatically.

: Data Buffer Cache | DBWn | Datafile

a. Data Block Read into Memory

b. Old Value Copied to Undo Tablespace

c. Modification Happens in Buffer Cache

d. DBWR Writes to Disk (Later)

The Database Writer Process (DBWR) is responsible for writing these modified (dirty) blocks from Data Buffer Cache to the Data Files on disk. It doesn’t do this immediately — only during certain events like:

* A Checkpoint occurs

Table-space goes offline or becomes read-only

Database shutdown

DROP TABLE or TRUNCATE TABLE commands

So the actual disk gets updated later, not instantly.

Checkpoint Process (CKPT)

* CKPT’s responsibility:

Update Control File and Datafile headers with the latest checkpoint info.

### Types of Checkpoints:

1. Full Checkpoint → happens during shutdown or manually using

ALTER SYSTEM CHECKPOINT;

(updates both Control File and Datafile headers)

2. Incremental Checkpoint → happens automatically every 3 seconds

(updates only Control File)

Checkpoint info includes:

SCN (System Change Number)

Log Switch number

Checkpoint position

RBA (Redo Byte Address)

*** Database Startup Stages ***

When a DBA starts the database, it happens in 3 stages:

1. NOMOUNT →

Reads spfile

Allocates SGA and starts background processes

Command: STARTUP NOMOUNT;

Check running processes using: ps -ef | grep prod

2. MOUNT →

Reads Control File

Command: ALTER DATABASE MOUNT;

Output: Database altered (means control file read successfully)

3. OPEN →

Reads Datafiles

Database becomes fully accessible to users

Command: ALTER DATABASE OPEN;

If the database was not closed properly earlier, a short recovery process runs automatically before opening.

**_Listener, PMON, ARCH, SPFILE, PFILE, Startup Process_**

1. Listener Process

The Listener establishes communication between the user process and the database instance.

Flow: USER → LISTENER → DATABASE (Instance)

Once the session is connected, if the Listener process fails, existing users continue to work. However, new connections cannot be established until the Listener restarts.

After the connection is made, PMON (Process Monitor) registers the instance with the listener, so even if the listener fails, current sessions are safe.

2. PMON (Process Monitor)

Responsibilities:

a. PMON monitors processes and handles cleanup.

It also helps the listener know which services (databases) are available.

If any user process fails or is idle, PMON releases that process’s memory (CPU, RAM usage) so system performance improves.

b. After the connection is made, PMON (Process Monitor) registers the instance with the listener, so even if the listener fails, current sessions are safe.

3. ARCn (Archiver Process)

When a log switch occurs (e.g., from Redo Log Group 1 → Group 2), ARCH copies the contents of the filled redo log into an Archive Log File.

Purpose: Enables Media Recovery in case of system failure.

Command to check mode: ARCHIVE LOG LIST; If archive mode = enabled → old redo logs are saved safely. If disabled → redo logs are overwritten (no recovery possible).

4. Database Startup Stages

NOMOUNT -> reads SPFILE/PFILE -> Memory allocated (SGA + background processes start)

MOUNT -> reads Control File -> Control file read; database structure known

OPEN -> reads all the Datafiles -> Datafiles verified, consistency checked

Commands: STARTUP NOMOUNT; ALTER DATABASE MOUNT; ALTER DATABASE OPEN;

5. Parameter Files
SPFILE (Server Parameter File)
Q1. When SPfile is created?

→ when we did ( ./dbca )
→ it gets created when we created Database
Q2. What’s the location of SPfile?

SQL> show parameter spfile;
the location is: $ORACLE_HOME/dbs
Example: /u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileprod.ora
Q3. What information is stored in SPfile?

SPfile stores many parameters in it, here are few of them:
size of sga

size of pga

controlfile location

database_name = prod

db_block_size = 8kb (by default)

adumpfile location

FRA location

undo_tablespace = undotbs01

and many more…

Q4. Whats the default name for spfile?

→ spfilesid.ora ,i.e,

→ spfileprod.ora

Example: /u01/app/oracle/product/19.0.0/dbhome_1/dbs/spfileprod.ora
SPfile is a binary file (can’t be edited directly) and dynamic file.

Check if instance started with SPFILE:

SHOW PARAMETER spfile;

If path is shown → started with SPFILE. If blank → started with PFILE.

Modify SPFILE parameters using:

ALTER SYSTEM SET parameter_name = value 

SCOPE = SPFILE;

scope could be = spfile or memory or both

2.Pfile ( Parameter File )

We can create a Pfile from SPfile, we create it manually.

Pfile is a text file, editable manually.

the default name for Pfile:

initsid.ora i.e.,

initprod.ora

Location is same as SPfile: $ORACLE_HOME/dbs

We can view or edit it:

cat initprod.ora

vi initprod.ora

SPfile and Pfile:

Convert between them:

CREATE PFILE FROM SPFILE;

CREATE SPFILE FROM PFILE;

If both exist in $ORACLE_HOME/dbs, the instance starts with SPFILE by default.

If SPFILE not found → starts with PFILE.

If neither found → instance won’t start.

6. Control File

Contains: • Database name • Locations of datafiles & redo log files • Checkpoint info • Log switch numbers • Recovery details

During Mount Stage: Control file is read to identify all physical datafile locations.

7. Datafile and Checkpoint Relation (in OPEN stage)

At open mode, Oracle verifies that checkpoint data (from control file and datafile header) match. 

If consistent → database opens successfully.






