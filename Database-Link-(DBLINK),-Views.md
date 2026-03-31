* Database link is a Schema Object : 

*Purpose: We can access data from one  Databse to another Databse remotly



![WhatsApp Image 2026-03-30 at 11 43 10 PM](https://github.com/user-attachments/assets/d60166ed-5855-4f65-b87e-21a35967ec76)

-> Components Required:

* Listener configured on remote DB

* TNS entry configured on local DB

* User credentials on remote DB

*** Types of DB Links

1. Private DB Link

Accessible only by creator.

CREATE DATABASE LINK <dblinkname>
CONNECT TO <username> IDENTIFIED BY <password>
USING 'tnsname';

2. Public DB Link

Accessible by all users.

CREATE PUBLIC DATABASE LINK <dblinkname>
CONNECT TO <username> IDENTIFIED BY <password>
USING 'tnsname';

## Testing DBLINK ##

SELECT SYSDATE FROM dual;

SELECT SYSDATE FROM dual@dblink;

SELECT * FROM scott.emp@dblink;

______________________________________________________________________________________________________________________________________________


Views:
----------------------------------------

A view is a virtual table that displays data from one or more base tables. A view does not store data, it only stores the query.

Syntax with Example:

CREATE VIEW emp_v AS

SELECT empno, ename, sal FROM emp;

*** Characteristics: 

Depends on base table

Does not store data

If base table changes → view changes

DML (insert/update/delete) on view affects the base table

Dropping base table → view becomes INVALID

# Check View Definition

SELECT owner, view_name, text 

FROM dba_views 

WHERE view_name='EMP_V';

# Check View Status

SELECT object_name, status 

FROM dba_objects 

WHERE object_name='EMP_V';

&&&&& How View Becomes INVALID &&&&&&&

## Any structural change in base table:

ALTER TABLE emp MODIFY ename VARCHAR2(20);

View status becomes INVALID.

Fix Invalid Views

Run recompilation script:

@?/rdbms/admin/utlrp.sql

Check again → status becomes VALID.








