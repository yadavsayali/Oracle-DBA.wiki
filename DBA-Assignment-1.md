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

1. create tablespace sha_01
Ans - 
![iScreen Shoter - VirtualBox VM - 260311163950](https://github.com/user-attachments/assets/f6560941-2753-460e-99bf-5087ba08206b)

2. Create a datafile named as sha01.dbf in ‘/opt/stage/sha01.dbf’ with size 2GB?
Ans:

3. How to resize datafile shadb01 to 4G?
Ans: 

4.How to check list of datafiles and tablespaces in
database?
Ans :
To views these information, we have two views i.e “v$” view and
“dba” view.
Here we are using “dba” view to check list of datafiles.
For Datafile, we need to use “dba_data_files”
![1](https://github.com/user-attachments/assets/e76489bd-cca4-4afa-9eff-6f838e58e31d)

For Tablespace, we need to use “dba_tablespaces”
![2](https://github.com/user-attachments/assets/162b4465-60ec-47c5-add4-6189a0496c9a)
 
5. Command to check tablespace utilization (%free,%used)?
Ans: For this, we can use another view where we can get these details i.e “dba_tablespace_usage_metrics”
![3](https://github.com/user-attachments/assets/3fb96316-0270-40a7-b129-84d48abef949)

6. How will you check the number of datafile and its size which belongs to specific tablespace?
Ans: There are basically 2 questions. First let us check for the total number of datafile.
![4](https://github.com/user-attachments/assets/11dad463-c0ac-4832-982a-a8582b3bece1)
 
Now, let us check datafile size for each tablespace
![6](https://github.com/user-attachments/assets/bcab45ec-81f0-4cb1-9f20-6ae55f4795e4)

7.How to Drop non default datafile?
Ans
