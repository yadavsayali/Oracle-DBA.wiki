----------------------------------------------------------------------------------------------------------------------------------------------

# PARAMETER & PASSWORDFILE:

1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'

My sid name is PROD, so created pfile in different location.

<img width="1370" height="242" alt="image" src="https://github.com/user-attachments/assets/7706df25-1995-42d1-8cb8-c0847ab97650" />

2. Create password file with sys password as oracle1

<img width="2854" height="100" alt="image" src="https://github.com/user-attachments/assets/9a9e1135-7fb8-4349-adef-7118704085ab" />

3. Create parameterfile in different location /u01 & start the DB to up and running condition

* At first will create parameter file in /u01 location.

<img width="1416" height="736" alt="image" src="https://github.com/user-attachments/assets/2e395c66-f3b5-4247-894e-05351540c80e" />

Now we start the database with this pfile, its working fine.

<img width="1106" height="484" alt="image" src="https://github.com/user-attachments/assets/aaf8d788-fb0b-4e82-b45b-a7a92109ac56" />

4. How to check all parameters associated with database?

<img width="1686" height="1283" alt="image" src="https://github.com/user-attachments/assets/93880ec5-6720-4fb4-932a-fec082650b6a" />

5 How to change specific parameters with Scope=both/spfile/memory?

6. How to check which parameter files required DB bounce for the changes to get reflected?

<img width="1462" height="831" alt="image" src="https://github.com/user-attachments/assets/3d68a01f-4ac2-48a4-b71b-bdae475fcab6" />

7. How to check which parameter files which can be change dynamically ?

To check which Oracle parameters can be changed dynamically (without restarting the database), query the V$PARAMETER view.

8. How to check which parameter files cannot be changed?

By v$parameter view in column ‘issys_modifiable’ value is showing ‘false’ we cant change DB need to downtime.

---------------------------------------------------------------------------------------------------------------------------------------------

# PROCESS & SESSION:

----------------------------------------------------------------------------------------------------------------------------------------------

1. How to check total/active/inactive session?

By v$session view we can check active and inactive session. 

** Total Session **

<img width="1102" height="357" alt="image" src="https://github.com/user-attachments/assets/fee2c84a-8525-4580-8d5e-a23e198ecedb" />

** Total Active Session **

<img width="1551" height="317" alt="image" src="https://github.com/user-attachments/assets/8f7a4896-4844-486f-9835-0228caa11630" />

** Total inactive session **

<img width="1776" height="305" alt="image" src="https://github.com/user-attachments/assets/10c6f06d-50eb-4915-809a-94f48e7e714f" />

2. How to identify and kill inactive session?

This is the inactive session.

### ARCHIVELOG:

1.How to set recovery file destination to '/u01/app/oracle/FRA'

<img width="1573" height="821" alt="image" src="https://github.com/user-attachments/assets/3ed22677-072a-46ff-ad83-8205331ebfa7" />

2.How to set recovery file destination Size to 8900MB

My current recovery file size 10G, have to change it to 8900M

<img width="1398" height="416" alt="image" src="https://github.com/user-attachments/assets/0ce0fa4e-fcc7-4801-a503-28de893b475f" />

3.How to enable and disable archivelog?

<img width="1147" height="329" alt="image" src="https://github.com/user-attachments/assets/3b25912a-cda3-4774-be04-81987badd927" />

*** How to Disable ARCHIVELOG Mode

<img width="1191" height="1093" alt="image" src="https://github.com/user-attachments/assets/009419ef-01aa-4951-87b2-d678af528a97" />

4.How to Check size of archive generation per day

SELECT ROUND(SUM(blocks*block_size)/1024/1024/1024,2) AS "GB Generated"
FROM v$archived_log
WHERE trunc(first_time)=trunc(sysdate);

<img width="2854" height="1092" alt="image" src="https://github.com/user-attachments/assets/d193c789-3fd8-4e96-aec7-fa97793225fe" />

5.How to check FRA Usage?

<img width="1719" height="124" alt="image" src="https://github.com/user-attachments/assets/9d2daa40-5188-4117-9c42-0cd659dd22bc" />

<img width="1705" height="552" alt="image" src="https://github.com/user-attachments/assets/e4cf855e-6578-4d7d-a59b-72d70351bc52" />

### DB CREATE/DROP & MULTIPLEXING:

1. Multiplexing of Controlfile to location '/u02/app/control03.ctl'

Currently I have only two control files ‘control01’ and ‘control02’.

<img width="1621" height="345" alt="image" src="https://github.com/user-attachments/assets/ac2fd812-8cd2-49b4-93d0-c39d75272962" />

Now we have to set another control another location /u02/app, already we have to create that path and set the control file.

<img width="2854" height="443" alt="image" src="https://github.com/user-attachments/assets/06936e8e-7d81-4d85-a0ab-2a1815813b6a" />

After shutdown just do startup you will be able to see third control file

<img width="1674" height="432" alt="image" src="https://github.com/user-attachments/assets/38c1d6bc-3d8d-4843-9fe5-c565448d36e8" />

2. Multiplexing of Group & Member of Redologfile to different location.

Currently I have three groups and each group has only one member and location also same.

SELECT group#, member FROM v$logfile ORDER BY group#;

<img width="1349" height="275" alt="image" src="https://github.com/user-attachments/assets/930a039a-807e-4804-8179-75a3c07e995d" />

Now I will create another one member for group 1 in different location. Inside /u02/app created.

Now showing for group 1 two members two different logfile location.

<img width="1358" height="145" alt="image" src="https://github.com/user-attachments/assets/229e1ad0-6499-4b5b-a0a5-6abb335a308c" />

<img width="1279" height="368" alt="image" src="https://github.com/user-attachments/assets/fa0fe50d-9ce8-4c53-904c-9dcd2b188e1e" />

3. How to resize relogfile (say from 50MB to 100MB)

We cant resize the existing online logs, we have to create another group and provide the size accordingly like current size is for each group 200MB if we want to size 300MB the have to create another group 4.

## Startup & Shutdown Stages:

1. How to start DB in restricted mode.

* Login as SYSDBA:

* Shutdown database:

* Start database in restricted mode:

<img width="1191" height="339" alt="image" src="https://github.com/user-attachments/assets/0d1a16a0-b20a-4612-b673-87860b3e291f" />

Now only users having RESTRICTED SESSION privilege can connect.

* Verify restricted mode:

<img width="662" height="262" alt="image" src="https://github.com/user-attachments/assets/afe94f66-7d67-4a7b-927d-d9db22c1daa6" />

Allow normal users again:

Disable restricted mode:

<img width="846" height="464" alt="image" src="https://github.com/user-attachments/assets/ba7a0012-8860-4fc5-ab0f-9043897d04a5" />

2. How to bring DB to no restricted mode.

As my db currently running as restricted mode.

Query: alter system disable restricted session;

<img width="888" height="375" alt="image" src="https://github.com/user-attachments/assets/78116c1c-9845-42dd-8976-53f5509ffaef" />

<img width="807" height="523" alt="image" src="https://github.com/user-attachments/assets/db39855c-86be-4b63-acea-70bd5f4f0232" />

## Listener & TNSnames:

1. Create listener with port 1721 via netmgr.

<img width="1467" height="199" alt="image" src="https://github.com/user-attachments/assets/6a65760c-f9eb-45fe-b5f0-d74802576430" />

*. Oracle Net Configuration
        |
        └── Local
             |
             └── Listeners

*. Right-click Listeners

*. Select:  Create

*.Give listener name: Lsnr

Click OK.

*.Configure Listener Address

*. Protocol : TCP
Host     : primary
Port     : 1721

*.Add Database Service

Global Database Name : ORCL
SID                  : ORCL
Oracle Home          : /u01/app/oracle/product/19.0.0/dbhome_1

*. Save Configuration - File → Save Network Configuration

Exit netmgr and run:

<img width="1676" height="516" alt="image" src="https://github.com/user-attachments/assets/a5f7e798-c7a8-4914-acc3-7300b73fe029" />

2.Create TNSnames file with manual method.

For manually create tnsnames we have go tns location $ORACLE_HOME/network/admin location have to open the file by vi editor and inserted the details.

3. Perform DB connectivity using service name:

  -> When Listener is down.

  -> When Listener is up.

Ans: 





























