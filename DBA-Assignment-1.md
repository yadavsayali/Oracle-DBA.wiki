1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'
Ans: 
![WhatsApp Image 2026-02-10 at 18 28 07](https://github.com/user-attachments/assets/0ae72246-9aa9-40e4-8d26-5ba76cc7e248)

2. Create password file with sys password as oracle1
Ans:

3.Create parameterfile in different location /u01 & start the DB to up and
running condition.
Ans: SQL> startup;

SQL> create pfile='/u01/initprod.ora' from spfile;

SQL> shut immediate;

SQL> startup pfile='/u01/initprod.ora';
![WhatsApp Image 2026-02-10 at 18 38 58](https://github.com/user-attachments/assets/8b1f5471-4983-451e-ab84-cb35a168b6b9)
![WhatsApp Image 2026-02-10 at 18 39 24](https://github.com/user-attachments/assets/75d8635a-4bea-4a1d-88b0-6b4a7ad09849)
![WhatsApp Image 2026-02-10 at 18 39 32](https://github.com/user-attachments/assets/67ff064e-56dd-41c4-b5bb-efb6547c9f98)

4. How to check all parameters associated with database?
Ans: SQL> desc v$parameter;

![WhatsApp Image 2026-02-10 at 18 43 46](https://github.com/user-attachments/assets/ea355850-a743-4946-92d5-535fdd985cf2)


5. How to change specific parameters with Scope=both/spfile/memory?
Ans: 

Temp and Undo tablespace -

1. create tablespace sha_tb01
Ans - 
![iScreen Shoter - VirtualBox VM - 260311163950](https://github.com/user-attachments/assets/f6560941-2753-460e-99bf-5087ba08206b)
