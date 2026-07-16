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

<img width="1567" height="991" alt="image" src="https://github.com/user-attachments/assets/cb98a107-6d51-4595-bd67-d85d8ad30fc9" />

Will keep name as LISTENER

<img width="1446" height="1146" alt="image" src="https://github.com/user-attachments/assets/a98c489b-c137-43e5-8672-3c4a795b62da" />

Will add address of Primary which is 192.168.56.22 and will keep port as it is

Then will go to add database and will update the database

<img width="1503" height="1257" alt="image" src="https://github.com/user-attachments/assets/10a5ab46-14d2-4d57-9313-c2b48924d341" />

Will create TNS also, will go to service naming

Net service name: orcl

Add host name

<img width="1355" height="800" alt="image" src="https://github.com/user-attachments/assets/f6a07eee-bb7b-493a-942a-df6f65943ec9" />

Will keep this page as it is and will go standby machine

<img width="1555" height="1188" alt="image" src="https://github.com/user-attachments/assets/8fc8b824-fde1-4a7b-89e8-e6efe908bafd" />

<img width="1503" height="1216" alt="image" src="https://github.com/user-attachments/assets/e6e7b2de-d7a1-4c7c-8c51-9b2d11bd43b1" />

IN STANDBY WE CREATED BOTH TNS

<img width="1654" height="1206" alt="image" src="https://github.com/user-attachments/assets/f6e60474-293e-48d1-87dc-7648d09ac78f" />

Will go to primary and will configure prod tns also

Now both machines having both tns prod and orcl

Will run lsnrctl start command in standby

<img width="1895" height="1218" alt="image" src="https://github.com/user-attachments/assets/825e74f9-3a51-4b53-9e0a-db4bd8a8bcbc" />

Will do tnsping prod and orcl from standby machine

<img width="2854" height="1030" alt="image" src="https://github.com/user-attachments/assets/671c7f2d-f15e-4376-bf35-dcc7341e0c2b" />

 Will do same ping from primary machine

Means Network part is finished here

Time to move into Database

Will go in Primary machine and will set the Environment

<img width="1294" height="844" alt="image" src="https://github.com/user-attachments/assets/abdea787-30e3-4396-a9dc-03762f7fcc3f" />

Its time to refer EXCEL SHEET 

[Datagurd Configuration_MWF (1).xlsx](https://github.com/user-attachments/files/29655268/Datagurd.Configuration_MWF.1.xlsx)

Run commands one by one

<img width="1049" height="220" alt="image" src="https://github.com/user-attachments/assets/78f253b5-7760-4d09-862d-9d43ad2036e8" />

<img width="2545" height="1376" alt="image" src="https://github.com/user-attachments/assets/f3acfd66-a463-45d1-99f3-e4e23c2dd73a" />

now will create group

<img width="2176" height="529" alt="image" src="https://github.com/user-attachments/assets/a61f9ea3-84a9-4e5d-9a7b-5d3cdef3411b" />

<img width="1152" height="560" alt="image" src="https://github.com/user-attachments/assets/0d9e0ab8-5f40-4b4d-a8bb-63bb17ff571d" />

<img width="2422" height="929" alt="image" src="https://github.com/user-attachments/assets/60e85b05-1cac-491d-b690-6eb96685c9ed" />

<img width="1389" height="439" alt="image" src="https://github.com/user-attachments/assets/0f2686a6-fee6-4452-a020-e97bf5a3266e" />

Now will go to RMAN /TARGET

<img width="1756" height="1282" alt="image" src="https://github.com/user-attachments/assets/458df456-cc04-41f3-973b-362cb6922f40" />

Open the another terminal and go to dbs location and will scp the password file

<img width="2469" height="723" alt="image" src="https://github.com/user-attachments/assets/4ca3d5ea-f2e7-4ee9-bf65-4d31ff75f698" />

*** Primary Machine work is done will go to Standby Machine ***

You will see passwork file from Primary machine

<img width="1405" height="687" alt="image" src="https://github.com/user-attachments/assets/a841ca94-7e4d-468c-81f2-a1865d63d5d6" />

* you will see both password file here

<img width="1369" height="673" alt="image" src="https://github.com/user-attachments/assets/046e1d2a-97fd-48ba-91e4-939a00ba4648" />

Will create Parameter File by vi initprod.ora

<img width="1112" height="118" alt="image" src="https://github.com/user-attachments/assets/465ae8a9-c745-46e2-8072-cc340df8b7f8" />
 
Now we need to create location for control and adump file

<img width="1464" height="235" alt="image" src="https://github.com/user-attachments/assets/8b8ed995-20cc-4cb1-973b-3fa63b623982" />

Will go to sql promt by setting environment and will start as nomount

<img width="881" height="348" alt="image" src="https://github.com/user-attachments/assets/be8c061b-0540-4221-a244-981cf9211a6e" />

Will go to !rman target 

<img width="1728" height="1320" alt="image" src="https://github.com/user-attachments/assets/95359208-b19f-4ea1-b140-c5775f2d0e83" />

Now will run the script

 run
{
DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE
SPFILE
PARAMETER_VALUE_CONVERT='orcl','prod'
SET DB_NAME='orcl'
SET DB_UNIQUE_NAME='prod'
SET STANDBY_FILE_MANAGEMENT='AUTO'
set audit_file_dest ='/u01/app/oracle/admin/prod/adump'
set db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
set fal_server='orcl'
set control_files='/u01/app/oracle/oradata/ORCL/control01.ctl','/u01/app/oracle/fast_recovery_area/ORCL/control02.ctl'
NOFILENAMECHECK;
}

IF EVERYTHING WILL GO FINE YOU WILL GET YOUR DUPLICATE BACKUP LIKE,

<img width="1974" height="843" alt="image" src="https://github.com/user-attachments/assets/b1a0a8e7-cdaa-4faa-ab8e-eb257daa118f" />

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

<img width="1815" height="542" alt="image" src="https://github.com/user-attachments/assets/9e4c0a14-d24e-471e-be7c-4fb75622edd2" />

Repeat same for standby machine too

*  Need to set environment in both machines

<img width="1677" height="515" alt="image" src="https://github.com/user-attachments/assets/9e3b28e4-a991-43b3-afef-57045ff42288" />

Need to register the listener 

Primary: 

<img width="1741" height="183" alt="image" src="https://github.com/user-attachments/assets/7f09c1bf-84c1-4f1e-a322-37abdb973616" />

Standby:

<img width="2227" height="219" alt="image" src="https://github.com/user-attachments/assets/2bfbf618-7582-433c-bf48-10e28949cd92" />

Now need to connect with DGMGRL. 

<img width="1246" height="336" alt="image" src="https://github.com/user-attachments/assets/5641bb16-c196-4036-b6e0-bfb046122aa2" />

<img width="1574" height="379" alt="image" src="https://github.com/user-attachments/assets/edc700b4-13d9-4489-b37d-db13a867613b" />

* Now need to configure 

Priamry:

<img width="1451" height="180" alt="image" src="https://github.com/user-attachments/assets/ee366fd6-dbcf-4da9-8a23-c87704565e66" />

<img width="606" height="554" alt="image" src="https://github.com/user-attachments/assets/8da298ea-acb3-4738-a8b7-e3a6f8324491" />

Standby:

<img width="921" height="677" alt="image" src="https://github.com/user-attachments/assets/f4e450df-ef97-4d30-b715-9611771a2a6a" />

** SwitchOver FailOver

<img width="1019" height="1404" alt="image" src="https://github.com/user-attachments/assets/463fa2f3-d937-404d-bd02-505fde7da091" />


## Day -3 - Maximum Performance:

* Open both Machines - Primary and Standby

* Run Command 

<img width="1921" height="1480" alt="image" src="https://github.com/user-attachments/assets/98fd3bee-7534-4964-9e74-53ce2d37f5c1" />

* Now go in Primary:

<img width="1500" height="980" alt="image" src="https://github.com/user-attachments/assets/44d440b0-a83b-44bc-94bf-6cb588552797" />

* In Standby:

<img width="1514" height="906" alt="image" src="https://github.com/user-attachments/assets/3276769a-9e00-4c25-b116-943498a0efc5" />




























































