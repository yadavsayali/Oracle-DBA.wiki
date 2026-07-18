# DAY- 1 DataGuard Setup:

We need to create 2 machines in VM Box for practical

1st is Primary and 2nd is Standby

* Will set the manual network for both machines

1. Primary - 192.168.56.22

2. standby - 192.168.56.21

* Will do ping both addresses in both machines

Now network is set for both machines

*** Will Configure Listener Now

* In Primary machine will go to netmgr

Will keep name as LISTENER

Will add address of Primary which is 192.168.56.22 and will keep port as it is

Then will go to add database and will update the database

Will create TNS also, will go to service naming

Net service name: prod

Add host name

<img width="1495" height="1003" alt="image" src="https://github.com/user-attachments/assets/94d2be37-00dd-4c44-8e6b-e8d9b37a86fa" />



IN STANDBY WE CREATED BOTH TNS

Now both machines having both tns prod and prods

Will run lsnrctl start command in standby

<img width="1713" height="1130" alt="image" src="https://github.com/user-attachments/assets/bfb2fbc1-28c2-409e-957b-04f84fcdffca" />

Will do tnsping PROD and PRODS from PRIMARY machine

<img width="2324" height="787" alt="image" src="https://github.com/user-attachments/assets/8d16102c-f7fa-4da5-967a-fc46df88b211" />

Will do same ping from STANDBY machine

Means Network part is finished here. 

Time to move into Database

Will go in Primary machine and will set the Environment

<img width="1372" height="589" alt="image" src="https://github.com/user-attachments/assets/23b4fa98-9cd9-474f-b1d1-cf8d80f5051c" />

Its time to refer EXCEL SHEET 

[Datagurd Configuration_MWF (1).xlsx](https://github.com/user-attachments/files/29655268/Datagurd.Configuration_MWF.1.xlsx)

Run commands one by one

<img width="1305" height="711" alt="image" src="https://github.com/user-attachments/assets/1a1c7a73-2722-4604-82cc-d7978125b883" />

now will create group

<img width="2547" height="1032" alt="image" src="https://github.com/user-attachments/assets/71984992-29a7-424f-abd7-73bea1a76b95" />

<img width="2475" height="1239" alt="image" src="https://github.com/user-attachments/assets/0e9e49e3-e7bf-4127-a98f-d9feb9a94cf5" />

<img width="1409" height="1111" alt="image" src="https://github.com/user-attachments/assets/990c5192-7894-4b6e-964f-65f5ecb268b9" />

Now will go to RMAN /TARGET

<img width="1452" height="325" alt="image" src="https://github.com/user-attachments/assets/9635c10e-6a4f-481a-8b37-968ce001dc25" />

Open the another terminal and go to dbs location and will scp the password file

<img width="2458" height="138" alt="image" src="https://github.com/user-attachments/assets/80103fd2-90e4-4ed5-b747-e1b7b5676982" />

*** Primary Machine work is done will go to Standby Machine ***

You will see password file from Primary machine

* you will see both password file here

<img width="1281" height="592" alt="image" src="https://github.com/user-attachments/assets/7d6d29b1-2fd1-4f47-96a3-30c054c3d36c" />

Will create Parameter File by vi initprod.ora

<img width="1112" height="118" alt="image" src="https://github.com/user-attachments/assets/465ae8a9-c745-46e2-8072-cc340df8b7f8" />
 
Now we need to create location for control and adump file

<img width="1380" height="314" alt="image" src="https://github.com/user-attachments/assets/34cec189-c10a-4103-81a4-8f71f3bed09c" />

Will go to sql promt by setting environment and will start as nomount

<img width="1118" height="315" alt="image" src="https://github.com/user-attachments/assets/d1f1d937-5ad6-489d-b5a7-59df18b1cc32" />

Will go to !rman target 

<img width="1454" height="408" alt="image" src="https://github.com/user-attachments/assets/3575072f-ae2a-4ab3-b951-f00e7aa7b18e" />

Now will run the script

 run
{
DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE
SPFILE
PARAMETER_VALUE_CONVERT='prod','prods'
SET DB_NAME='prod'
SET DB_UNIQUE_NAME='prods'
SET STANDBY_FILE_MANAGEMENT='AUTO'
set audit_file_dest ='/u01/app/oracle/admin/prods/adump'
set db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
set fal_server='prod'
set control_files='/u01/app/oracle/oradata/prod/control01.ctl','/u01/app/oracle/fast_recovery_area/prod/control02.ctl'
NOFILENAMECHECK;
}

IF EVERYTHING WILL GO FINE YOU WILL GET YOUR DUPLICATE BACKUP LIKE,

<img width="1767" height="1413" alt="image" src="https://github.com/user-attachments/assets/49171d16-ad91-4092-957a-851ce8bbb5af" />

** Now will go to SQL promt by writing the exit command

<img width="1539" height="608" alt="image" src="https://github.com/user-attachments/assets/bb271bbb-605e-449e-a2ec-52d754d40a70" />

Run all commands one by one to make open mode on read only

<img width="1516" height="696" alt="image" src="https://github.com/user-attachments/assets/f1db960f-0443-46a6-83cb-a48cb66f527d" />

Now check same with primary machine

<img width="1378" height="357" alt="image" src="https://github.com/user-attachments/assets/878d85e6-5595-4674-ab90-954300a4e495" />

Will check sequence no from both machines

for primary its,

<img width="868" height="282" alt="image" src="https://github.com/user-attachments/assets/4a14d6a4-b954-4b8b-a048-19ad1e788d82" />

for standby its,

<img width="989" height="237" alt="image" src="https://github.com/user-attachments/assets/215f917a-1de3-431f-a50a-4c754f056359" />

Both machines have sequence no 9 now go to primary machine for log switch

Mistakenly i have run alter switch logfile command two times hence system altered 2 times so sequence siz also increased by 2 initially it was 9 now its 11 

<img width="935" height="408" alt="image" src="https://github.com/user-attachments/assets/62a77f3a-007b-46a1-a63d-e40c9de22689" />

Need to chk same from standby machine

<img width="989" height="341" alt="image" src="https://github.com/user-attachments/assets/bc13e246-3ed7-4cfa-bde7-686c50ebdcb3" />

Lets create one table now from primary machines run all commands

<img width="1493" height="1411" alt="image" src="https://github.com/user-attachments/assets/6935075d-f5f1-4ac3-9a63-f3e7154a428e" />

<img width="732" height="363" alt="image" src="https://github.com/user-attachments/assets/9bcae550-b235-464c-b63e-182cdbd89f23" />

Check in Primary machine sequence no is increased by 1 

<img width="926" height="503" alt="image" src="https://github.com/user-attachments/assets/78c06f38-f126-4bac-abb2-eddb13fbb393" />

Now will check from standby its also showing same like primary

<img width="998" height="329" alt="image" src="https://github.com/user-attachments/assets/b25b4881-4052-453f-ad71-7fd5cdd83954" />

Now when we are checking standby machine its giving redo transfer whatever we have done in primary machine

<img width="488" height="474" alt="image" src="https://github.com/user-attachments/assets/51771abe-b509-4ca3-aec1-e9938c4a4422" />

Means whatever will do in primary machine all redo entries will come in standby machine!!!


## Day -02 DataGuard DGMGRL:

* First of all start both the machines and start the database normally

* Run lsnrctl command in both machines

<img width="1203" height="283" alt="image" src="https://github.com/user-attachments/assets/da32193d-c9be-4400-a6e2-d9a9089d6058" />

* Now will run tnsping (sid) in both machines

* From Primary

<img width="2544" height="1070" alt="image" src="https://github.com/user-attachments/assets/a270c2ac-8b7b-457b-85a4-7fdcce974a8e" />

* From Standby

<img width="2854" height="1032" alt="image" src="https://github.com/user-attachments/assets/ee1ee105-cdd9-4aae-8995-b8a0db8fd684" />

* Run this command in both machines

<img width="873" height="236" alt="image" src="https://github.com/user-attachments/assets/64ba4aa4-a2b3-4ead-b0c4-497ff61a8229" />

From stndby machine we need to cancel the process if available// if its not there leave as it is

<img width="1235" height="351" alt="image" src="https://github.com/user-attachments/assets/db95d991-fe58-4b1e-a159-8905542024f9" />

* Now in both Machine need to do archive dest null need to run same commands in both machine

<img width="1435" height="400" alt="image" src="https://github.com/user-attachments/assets/641386e5-022d-4569-a14c-9fd4615a4c13" />

* Now check redo log by running same command in both machines: select * from v$logfile;

<img width="1667" height="494" alt="image" src="https://github.com/user-attachments/assets/739e4a26-be58-4888-8406-497f027c5e3b" />

<img width="2084" height="1024" alt="image" src="https://github.com/user-attachments/assets/f77cdb4f-f7fc-4ef8-9637-427b64e0b839" />

* Open second terminal

*Primary

<img width="1546" height="383" alt="image" src="https://github.com/user-attachments/assets/99bed123-2553-4d51-b542-a41e137e04e2" />

Now just change global_dbname and save

<img width="1999" height="792" alt="image" src="https://github.com/user-attachments/assets/9d23e779-94d7-4438-aeb9-59a687d6519b" />

Repeat same for standby machine too

*  Need to set environment in both machines

<img width="1677" height="515" alt="image" src="https://github.com/user-attachments/assets/9e3b28e4-a991-43b3-afef-57045ff42288" />

Need to register the listener 

Primary: 

<img width="1741" height="183" alt="image" src="https://github.com/user-attachments/assets/7f09c1bf-84c1-4f1e-a322-37abdb973616" />

Standby:

<img width="2227" height="219" alt="image" src="https://github.com/user-attachments/assets/2bfbf618-7582-433c-bf48-10e28949cd92" />

Now need to connect with DGMGRL. 

<img width="1516" height="356" alt="image" src="https://github.com/user-attachments/assets/c833c1dc-63f8-44dc-b72d-172b891101e6" />

<img width="1431" height="373" alt="image" src="https://github.com/user-attachments/assets/698362b9-b90e-44f5-8f0a-7e9d1d682a26" />

* Now need to configure 

Priamry:

<img width="1647" height="213" alt="image" src="https://github.com/user-attachments/assets/db3b24ca-b49a-4051-9f0e-359d81674322" />

<img width="786" height="580" alt="image" src="https://github.com/user-attachments/assets/5350040d-dde8-42dc-86d1-da479c7f6443" />


Standby:

<img width="1320" height="663" alt="image" src="https://github.com/user-attachments/assets/df748238-ae59-4aec-a0bf-2514b1af0610" />

** SwitchOver FailOver

<img width="2636" height="1473" alt="image" src="https://github.com/user-attachments/assets/0ebf1b60-3ee0-484d-9cfc-ffa8816c44f1" />

<img width="685" height="486" alt="image" src="https://github.com/user-attachments/assets/419418f4-e77e-4522-9e07-9525439715ee" />



## Day -3 - Maximum Performance:

* Open both Machines - Primary and Standby

* Run Command 

<img width="1921" height="1480" alt="image" src="https://github.com/user-attachments/assets/98fd3bee-7534-4964-9e74-53ce2d37f5c1" />

* Now go in Primary:

<img width="1500" height="980" alt="image" src="https://github.com/user-attachments/assets/44d440b0-a83b-44bc-94bf-6cb588552797" />

* In Standby:

<img width="1514" height="906" alt="image" src="https://github.com/user-attachments/assets/3276769a-9e00-4c25-b116-943498a0efc5" />




























































