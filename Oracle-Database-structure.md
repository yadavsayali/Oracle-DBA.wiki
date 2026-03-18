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

5.Oracle fetches the block where empno=500 is stored:

< Old value (SMITH) is copied into Undo (for rollback if needed).

< New value (SMITH1) is written into Buffer Cache.

< That block in memory is now called a Dirty Buffer (changed but not yet written to disk).

6. If user issues:
. COMMIT → Changes are written from Redo Buffer → Redo Log File and later the Dirty Buffer is eventually flushed to the Datafile.

. ROLLBACK → The Undo copy restores the old value.

Important Memory Areas

PGA (Program Global Area) → Private memory for each server process.

SGA (System Global Area) → Shared memory, contains:

Shared Pool → Holds parsed SQL (for soft parses).

Database Buffer Cache → Holds copies of data blocks.

Redo Buffer → Stores change records before writing to log files.



