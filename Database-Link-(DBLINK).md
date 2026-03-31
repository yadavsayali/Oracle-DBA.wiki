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





