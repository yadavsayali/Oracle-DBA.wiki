----------------------------------------------------------------------------------------------------------------------------------------------

Backup & Recovery – Day 1

----------------------------------------------------------------------------------------------------------------------------------------------

1. First login

<img width="1090" height="207" alt="image" src="https://github.com/user-attachments/assets/2e1a8be1-d474-44e3-8135-fcb303f43f3e" />

2. The you will get RMAN, So now type startup

<img width="1249" height="493" alt="image" src="https://github.com/user-attachments/assets/4d2550d0-ac88-49c9-bfbf-5826a786cd21" />

3. Then type list backup; to check whether there is any previous backup available

<img width="1239" height="219" alt="image" src="https://github.com/user-attachments/assets/2beae50b-c3df-425b-8863-c3666dbf1dd6" />

** There is no backup available hence leave as it, if you are able to see any previous backups you can type delete backup; and then give confirmation YES

4. Now time to take backup type backup database;

<img width="1637" height="954" alt="image" src="https://github.com/user-attachments/assets/8dddbb33-d375-4cf6-a98f-a91202ad1697" />

5. Now go into backup set to backup -- Open new terminal and check

<img width="2651" height="335" alt="image" src="https://github.com/user-attachments/assets/96e89717-0995-4e9f-9858-5f2307bdeca9" />

6. same go into autobackup to check control file spfile backup

<img width="1977" height="233" alt="image" src="https://github.com/user-attachments/assets/429e1a74-cf99-4c4a-a7e6-e2163cbe5991" />

7. To take user tablespace backup will type - backup tablespace tablespace name

<img width="2880" height="751" alt="image" src="https://github.com/user-attachments/assets/610dd393-8d56-4e3a-ab8e-193d85435e7f" />

8. To take backup of datafile 

<img width="2879" height="763" alt="image" src="https://github.com/user-attachments/assets/c9bbabfc-7649-400e-8d60-b664fc714f7b" />

9. To take spfile backup just simply need to type backup spfile;

10. To take Control file  backup just simply need to type backup current controlfile;

<img width="2880" height="775" alt="image" src="https://github.com/user-attachments/assets/e53e9365-7ebc-4ed0-a14c-5360f7165822" />

11. How to take level 0 backup

<img width="2878" height="888" alt="image" src="https://github.com/user-attachments/assets/ffedfbaf-f1d6-4914-ae5c-ff3e9b6f021c" />

----------------------------------------------------------------------------------------------------------------------------------------------

### Backup – Day 2 ** Level 0 backup, Incremental Backup, Cumulative Incremental

1. Level 0 Backup

Level 0 = Full Backup + Tag mark

* This is the base backup.

* RMAN stores all blocks required to rebuild the database.

* future incremental backups (Level 1) use this as the baseline.

* Command: 

BACKUP INCREMENTAL LEVEL 0 DATABASE;

2. Incremental Backup

RMAN supports two types of incremental backups:

*******.    2.1 Differential Incremental

Backs up only the blocks changed since the last Level 0 OR last Level 1

This is space-efficient but has multiple dependency chains.

Command: BACKUP INCREMENTAL LEVEL 1 DATABASE;

Differential Backup Example (Mon–Sat)

Sun⇒ Level 0 (full backup)

Mon⇒ L1 → changes from Sun to Mon

Tue⇒ L1 → changes from Mon to Tue

Wed⇒ L1 → changes from Tue to Wed

Thu⇒ L1 → changes from Wed to Thu

Fri⇒ L1 → changes from Thu to Fri

Sat⇒ L1 → changes from Fri to Sat

Sun⇒ New L0

** Dependency: If Monday’s backup is missing, Tuesday cannot be recovered. Advantage: Takes less space. **

<img width="2872" height="680" alt="image" src="https://github.com/user-attachments/assets/a55df1b8-40b8-4acf-8275-0ab388a054ce" />
 

2.2 Cumulative Incremental

Backs up all blocks changed since the last Level 0 only.

Command:

BACKUP INCREMENTAL LEVEL 1 CUMULATIVE DATABASE;

Cumulative Example (Mon–Sat)

Sun⇒ Level 0

Mon⇒ L1 (Sun → Mon)

Tue⇒ L1 (Sun → Tue)

Wed⇒ L1 (Sun → Wed)

Thu⇒ L1 (Sun → Thu)

Fri⇒ L1 (Sun → Fri)

Sat⇒ L1 (Sun → Sat)

Sun⇒ New L0

Advantage: If a Tue/Thu backup is missing → recovery still possible using Sat backup. Reliable & easier recovery. Disadvantage: Takes more storage.

<img width="2865" height="869" alt="image" src="https://github.com/user-attachments/assets/7591c63f-71e6-49b1-bff1-6d3b5a15c6f1" />

<img width="1600" height="833" alt="image" src="https://github.com/user-attachments/assets/709a2a10-d5f2-47f7-8e7a-4efb497ec65e" />


-------------------------------------------------------------------------------------------------------------------------------------------

### Backup Day -3 RESTORE AND RECOVERY ### = spfile, controlfile and datafile


<img width="1600" height="813" alt="image" src="https://github.com/user-attachments/assets/2594e69e-8790-407a-88c8-eba6d7e9fc18" />

1. How to Restore spfile.?

* spfile restore will happen with nomount

<img width="725" height="584" alt="image" src="https://github.com/user-attachments/assets/5a2f2032-cda7-479f-8568-930e67a64b01" />

open Terminal one login with rman target/
RMAN- First delete backup; then type backup database plus archivelog;

<img width="1992" height="1129" alt="image" src="https://github.com/user-attachments/assets/a2c41221-354b-46ed-a8b8-b79d4632030a" />
 
Open terminal 2 = 

<img width="1834" height="1081" alt="image" src="https://github.com/user-attachments/assets/b57f9304-aa76-4c4c-88a7-5cac4d31e54c" />

Open terminal 3= Remove spfile and pfile

<img width="1818" height="800" alt="image" src="https://github.com/user-attachments/assets/9f657e16-f54f-49b8-86d4-08bef05461cd" />

Now when we are gong into Terminal 2 to do startup will et this error as spfile and pfile are deleted

<img width="1985" height="197" alt="image" src="https://github.com/user-attachments/assets/8948ef13-18d5-4638-83c4-95e5dcaad30a" />

Now go into RMAN 

<img width="1999" height="1153" alt="image" src="https://github.com/user-attachments/assets/5d7d7de9-d0e3-47ff-ad58-0970374b892f" />

Instance given in Terminal 2 hence we can restore spfile 

* First will get restore finished then,

will do shutdown immediate; and then startup

<img width="2831" height="1496" alt="image" src="https://github.com/user-attachments/assets/ed2521b2-9645-44f6-9d64-1b202f5bc65e" />


2. How to Restore Controlfile ?

<img width="866" height="806" alt="image" src="https://github.com/user-attachments/assets/47016c83-e135-4e1d-85e1-e8d9717be9db" />

* First will check control file location by typing select name from v$controlfile; then will do shutdown immediate;

<img width="1255" height="816" alt="image" src="https://github.com/user-attachments/assets/e2946664-22be-40c2-b55e-2c30f375110a" />

Now will delete controlfile manually

Go to terminal 3 

<img width="1488" height="893" alt="image" src="https://github.com/user-attachments/assets/f833c784-4439-4cac-9a74-25dbb4e6de32" />

*** Now come in terminal 2

<img width="2621" height="1267" alt="image" src="https://github.com/user-attachments/assets/37eb6cf1-cf20-43d5-83c3-db728097d20b" />

Will do restore and recover Database

<img width="2880" height="1308" alt="image" src="https://github.com/user-attachments/assets/a5b3d844-3cb0-4fc9-a0e1-15b7d0766418" />

<img width="2880" height="810" alt="image" src="https://github.com/user-attachments/assets/2b2ee933-32d8-4fea-855c-35140a38f25c" />

3. How to Restore Datafile ?

<img width="1059" height="216" alt="image" src="https://github.com/user-attachments/assets/3abfa6e2-38be-40f4-9857-5efdb3e3729d" />

* First will go to sql promt 

<img width="1466" height="706" alt="image" src="https://github.com/user-attachments/assets/a481847c-5f7a-4713-a561-654940b32338" />

Then will check our datafile location

<img width="1185" height="446" alt="image" src="https://github.com/user-attachments/assets/7d97945e-7b83-48dc-83ae-ca51bb11d7a3" />

Now will delete datafile, For that will go to terminal 3

<img width="1396" height="809" alt="image" src="https://github.com/user-attachments/assets/1930cc13-84d3-4025-ae49-51ca6944a3ad" />

** Now ill go to Termainl 2 in RMAN prompt 

<img width="1626" height="1016" alt="image" src="https://github.com/user-attachments/assets/1c338372-33b5-4803-8a1c-de7cd9bb6b7b" />

No will do restore database; recover database; and alter database open;

<img width="2880" height="1506" alt="image" src="https://github.com/user-attachments/assets/e9b6d6d4-5b50-4270-807b-70ae331d129e" />

----------------------------------------------------------------------------------------------------------------------------------------------

### Backup Day : 4 
---------------------------------------------------------------------------------------------------------------------------------------------

When a datafile becomes missing, corrupted, or accidentally deleted, a DBA should restore only that affected file while keeping the database running as much as possible.

1. USER Datafiles (Example: users01.dbf)

These can be taken offline while DB is running.

If USERS datafile is missing

* Offline the datafile (DB stays open)

Terminal 1: 

<img width="1427" height="1005" alt="image" src="https://github.com/user-attachments/assets/566ff134-f3ec-4b19-9ca9-ed105e572086" />

Terminal 2:

<img width="1490" height="1018" alt="image" src="https://github.com/user-attachments/assets/45ac4083-8c00-4d90-b923-1c628f65658f" />

Terminal 3: Copy the file from terminal 2

<img width="1501" height="1025" alt="image" src="https://github.com/user-attachments/assets/f21353a0-7397-4818-a1db-b2465f3ed051" />

----------------------------------------------------------------------------------------------------------------------------------------------

### Backup Day : 5 ** Database Restore/Refresh from One Server to Another

----------------------------------------------------------------------------------------------------------------------------------------------

** A refresh means restoring a production database (PROD) backup taken from Server-1 onto Server-2.

1.1 Environment Setup- Open 1 Terminal

<img width="1350" height="780" alt="image" src="https://github.com/user-attachments/assets/fbd2f617-8853-4996-8cbf-892ce7972b8b" />

On this server we perform:

<img width="1437" height="544" alt="image" src="https://github.com/user-attachments/assets/f843e8d2-db1f-44b3-acf4-c44db07f2690" />

* This backup must then be transferred to Server-2.

Open Terminal 2:

We are checking the packup and moving it to shared folder

<img width="1756" height="1171" alt="image" src="https://github.com/user-attachments/assets/c06e68e4-571e-447a-98e1-5f6e827342a6" />

Ways to transfer:

SCP (secure copy)

Shared folder

Pen drive

Google Drive / cloud

* I Am doing by using SHARED FOLDER way:

<img width="2684" height="1497" alt="image" src="https://github.com/user-attachments/assets/03ac9935-cbf2-45f6-906f-3faabeb7cc9b" />

<img width="1856" height="691" alt="image" src="https://github.com/user-attachments/assets/91461e1a-841c-47fd-ae54-1cb9384f21cb" />

<img width="1986" height="915" alt="image" src="https://github.com/user-attachments/assets/6d041c59-4a83-44fb-9a1c-23c71bf228e5" />

Now go to gmail through FIREFOX OF VM and then open drive and make new shared folder and paste the download folder into it

It means your backup is saved in SHARED FOLDER 

<img width="1815" height="381" alt="image" src="https://github.com/user-attachments/assets/ee2601a3-b5d7-4011-8d38-1fc59cae1330" />

Now close this Machine and open another one

* First go to the root user and create directory by using mkdir-p /u03/backup

Then open gmail through FIREFOX and Downlaod the backup which is there in drive so that it will directly come in Downloads folder of machine

<img width="1522" height="782" alt="image" src="https://github.com/user-attachments/assets/e5da6bf2-4ee2-49c6-9f02-135bf8bcf1ed" />

Now time to give permission to newly created Directory which is /u03/backup

<img width="1561" height="411" alt="image" src="https://github.com/user-attachments/assets/57a0e231-f693-4fae-aaeb-92f2f0da0cbf" />

Now in Terminal one copy the backup which is available in Download folder to /u03/backup 

<img width="1202" height="47" alt="image" src="https://github.com/user-attachments/assets/d4b8597e-54a1-4429-90e3-26e08e0fbf9b" />
<img width="1643" height="140" alt="image" src="https://github.com/user-attachments/assets/db185c6f-3e10-4219-be65-4de3fbf6fa2d" />


Edit the SID by clicking vi /etc/oratab ---- Add PROD SID of another system

<img width="1496" height="1051" alt="image" src="https://github.com/user-attachments/assets/258176ca-cbd0-4d03-870f-0d4db086e7a3" />

* Open terminal 2 set the environment and then go to RMAN  And do Startup nomonut;

<img width="1589" height="847" alt="image" src="https://github.com/user-attachments/assets/54937c62-f782-4db8-9c1d-d72ff01e2ac7" />

Now restore 

<img width="1798" height="958" alt="image" src="https://github.com/user-attachments/assets/b3e04819-6f8b-4a40-91f5-2b2564c32abd" />

Create pfile from spfile

<img width="1493" height="404" alt="image" src="https://github.com/user-attachments/assets/0f814b9c-8b37-48b6-95c9-9adde72bd17f" />

Now go to dbs location 

<img width="1425" height="805" alt="image" src="https://github.com/user-attachments/assets/508d72ef-85e2-4087-8a99-17c21c857b3b" />

Now you will be able to see initprod.ora file go to that cat initprod.ora and then make directories as below

<img width="2880" height="1519" alt="image" src="https://github.com/user-attachments/assets/bc336ac3-c9c5-4938-84e6-be4ba366d01e" />

* Now go to the RMAN

<img width="1252" height="661" alt="image" src="https://github.com/user-attachments/assets/dc9de6f1-9c44-4a5d-b69b-aab2f2a072df" />

Now start the catalog

<img width="2320" height="1031" alt="image" src="https://github.com/user-attachments/assets/681c8b06-93ed-43c8-a5ec-0c6537231103" />

* Now do the restore and recover database

<img width="2502" height="673" alt="image" src="https://github.com/user-attachments/assets/f191dd54-0414-4b80-938d-971c779eca61" />

<img width="1636" height="705" alt="image" src="https://github.com/user-attachments/assets/7b7105d9-566a-44e7-82ac-7e7cb0a18c59" />

NOW

<img width="797" height="240" alt="image" src="https://github.com/user-attachments/assets/0a8be5e5-f4ad-449a-b0a3-d54d8f47f877" />

Then go to sql you will able to see all database it means we have done with : Database Restore/Refresh from One Server to Another

<img width="1696" height="1334" alt="image" src="https://github.com/user-attachments/assets/e27bc833-6c24-43ef-a9bd-6e6e8c28ce07" />

----------------------------------------------------------------------------------------------------------------------------------------------

### Backup Day : 5 ** Clone Database (Duplicate Database)

* Will require again 2 machine for clone process- First set the network and ram 

<img width="2392" height="1249" alt="image" src="https://github.com/user-attachments/assets/fbd82668-dd79-45b2-8aff-1187f915dd1f" />

Now set the network manually in both system like,

<img width="1760" height="1238" alt="image" src="https://github.com/user-attachments/assets/cf66f379-28ff-4564-94cf-634a87956ff9" />

Now will open terminal will go to ifconfig where we can see our manual network will do ping action there

<img width="1617" height="1060" alt="image" src="https://github.com/user-attachments/assets/47dbb5d9-94b5-4c84-85f2-d4c7d966cdfc" />

Do same with another machine both machine will run PING Command stop by pressing CTL+C

Now in one machine will open Termianl 2 and will try to set environment with available sid if it works fine will process with that system

<img width="1559" height="1075" alt="image" src="https://github.com/user-attachments/assets/24e01a97-1477-44e5-a5ee-37edf40e83bd" />

Here prod SID is working fine hence will work with this machine first

Will configure listener -  !netmgr

<img width="1658" height="350" alt="image" src="https://github.com/user-attachments/assets/c87ce743-e423-443e-a2bf-cfd8d2acc599" />

Will start the listener

<img width="814" height="93" alt="image" src="https://github.com/user-attachments/assets/19ebaf93-865e-4d22-a948-280be7a1a1b7" />

Now will take backup by going init RMAN

<img width="1626" height="994" alt="image" src="https://github.com/user-attachments/assets/19f2e4ab-f23e-4ee7-ab57-364322cb9e08" />

Now will work on password file - will go to dbs location-Will check for password file

If password file is missing create it manually 

export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1

export ORACLE_SID=prod

export PATH=$ORACLE_HOME/bin:$PATH

export LD_LIBRARY_PATH=$ORACLE_HOME/lib

export ORACLE_BASE=/u01/app/oracle

verify = env | grep ORACLE

Then run  - cd $ORACLE_HOME/bin

and from bin run 

./orapwd file=$ORACLE_HOME/dbs/orapwPROD password=oracle entries=10

Now check in dbs location by pressing ll you will get your password file

<img width="1633" height="854" alt="image" src="https://github.com/user-attachments/assets/d26cc9b9-ca31-4222-94c6-8050ac6ad703" />

We are in 192.168.56.10 loction will send password file to 192.168.56.11 location

<img width="2263" height="586" alt="image" src="https://github.com/user-attachments/assets/eea7570b-337f-46c5-ade5-427c0dd9d984" />

*** NOW WILL GO TO ANOTHER MACHINE 192.168.56.11 ***

Will go to vi /etc/oratab and will add new SID=PRODC

<img width="1571" height="865" alt="image" src="https://github.com/user-attachments/assets/ca5267bd-0ebd-4692-8616-7a54148a6313" />

** Now go to netmgr and then in service naming

* service naming : net service name-prod -> tcp/ip -> host name = 192.168.56.10 -> service name-prod -> Finish -> save network config

<img width="1692" height="847" alt="image" src="https://github.com/user-attachments/assets/78b469ba-e600-440b-9d07-6ee3731f0423" />

Now run tnsping prod command

Go to dns location - you will able to see both password files

<img width="1417" height="410" alt="image" src="https://github.com/user-attachments/assets/0305b93b-2a66-4610-81ea-12682bb35926" />

Now go to vi initprodc.ora and wil add db_name=prod

<img width="465" height="185" alt="image" src="https://github.com/user-attachments/assets/9d980884-6f9d-40ee-ac5a-08cc7689e12e" />

Now will make directories

<img width="2137" height="334" alt="image" src="https://github.com/user-attachments/assets/e0e9c628-f696-4e12-aecc-f2b9a0873fca" />

will set enviornment and then will do startup nomount 

<img width="1482" height="803" alt="image" src="https://github.com/user-attachments/assets/802e9d9e-aedb-42f5-894c-034041b49d0d" />

Now will go to SYS

<img width="1599" height="429" alt="image" src="https://github.com/user-attachments/assets/8d0a118e-5118-4865-89e7-32ad5c53dcb0" />

Now run the command

<img width="1140" height="494" alt="image" src="https://github.com/user-attachments/assets/2c0b4631-fa04-4bf1-b67f-d029c114e7c1" />


----------------------------------------------------------------------------------------------------------------------------------------------
## Backup Logical Day -1 

----------------------------------------------------------------------------------------------------------------------------------------------

<img width="1600" height="834" alt="image" src="https://github.com/user-attachments/assets/5d2b0cc8-f657-4e20-8228-9b76ee4c7d45" />

Open the terminal and start the instance 

<img width="1455" height="996" alt="image" src="https://github.com/user-attachments/assets/bfe0ad71-8d2d-4917-9fed-8490958436f0" />

Now go in 2nd Terminal and create directory u02 and grant permission

<img width="1534" height="531" alt="image" src="https://github.com/user-attachments/assets/e7405f26-6522-41ef-ac5c-20910541423d" />

Now in terminal 1 create physical directory 

<img width="1146" height="139" alt="image" src="https://github.com/user-attachments/assets/c6590f1f-679c-457c-a767-8c5a1ba3c5fb" />

And grant the permission

<img width="1105" height="252" alt="image" src="https://github.com/user-attachments/assets/aa35fc8d-1639-44a7-8ba0-8e2416b66ba0" />

Now take backup go in terminal 3

<img width="2635" height="834" alt="image" src="https://github.com/user-attachments/assets/873be9bc-c07f-4ccd-be65-9840e4cd0717" />

now check backup from terminal 2

<img width="1747" height="680" alt="image" src="https://github.com/user-attachments/assets/cdbd27e7-c723-4d72-acff-42b568974dfe" />

Now will take user table spaces backup

<img width="2474" height="788" alt="image" src="https://github.com/user-attachments/assets/97042dc9-d700-441c-b153-1093d8149857" />

Now will take schema level backup

<img width="2342" height="902" alt="image" src="https://github.com/user-attachments/assets/1f60873f-a855-44aa-b6c0-2415cd4461f1" />

Now will take full backup it will take some more time as we are taking full backup

<img width="2504" height="488" alt="image" src="https://github.com/user-attachments/assets/85c3fb6f-da99-4c35-82ab-3bed9409ee2e" />

*** Our All Backup ***

<img width="1779" height="968" alt="image" src="https://github.com/user-attachments/assets/b23898a5-395d-45fb-b19e-c3e86c4f2dee" />


----------------------------------------------------------------------------------------------------------------------------------------------
## Backup- Logical Day -2  ** RESTORE **

----------------------------------------------------------------------------------------------------------------------------------------------
Terminal 1: start the database

<img width="1517" height="985" alt="image" src="https://github.com/user-attachments/assets/f93c73d6-a219-4a0a-8c1d-dcf47a4e24e8" />

Terminal 2 - Clear the taken backup

<img width="1592" height="922" alt="image" src="https://github.com/user-attachments/assets/ec686a35-0b29-4a6a-b754-c8a0b6e78c3a" />

Terminal 1 - create and give permission to directory 

<img width="1491" height="367" alt="image" src="https://github.com/user-attachments/assets/da3ef8a0-86ee-43d3-ba9f-a0a27b00279a" />
 
Now take backup

<img width="2340" height="1052" alt="image" src="https://github.com/user-attachments/assets/67c99e8a-4148-420c-90ed-4a8385929d50" />

** Now check user status

<img width="589" height="96" alt="image" src="https://github.com/user-attachments/assets/c531ed10-b3b2-4d6c-9cc9-f73051d43336" />

<img width="1530" height="549" alt="image" src="https://github.com/user-attachments/assets/c8cd242e-4897-4c6d-9a40-c22b44af5103" />

Now drop the user

<img width="581" height="469" alt="image" src="https://github.com/user-attachments/assets/9c888463-3a20-41e5-9d5a-e127e4323f10" />

Now will do RESTORE using IMPDP

<img width="2443" height="1046" alt="image" src="https://github.com/user-attachments/assets/1608ca6b-e613-453a-857d-cdcffe52be39" />

Now will use remap command to change the name of schema,tablespace

<img width="1876" height="661" alt="image" src="https://github.com/user-attachments/assets/19c85b66-bc5f-40a3-b678-f9276f3a45a4" />

Parameter File (PARFILE)- PAR BACKUP

A parameter file .par stores EXPDP parameters in a file instead of typing a long command.

This is recommended in real projects.

Go in vi scott_emp.par  and write

<img width="845" height="510" alt="image" src="https://github.com/user-attachments/assets/3f70b09a-d59e-437a-81e8-75f798384e0b" />

give permission

<img width="1166" height="133" alt="image" src="https://github.com/user-attachments/assets/efdc443e-1573-4888-b58a-45e93bd1f571" />

Now take backup through expdp

<img width="2175" height="863" alt="image" src="https://github.com/user-attachments/assets/e2280f55-3956-42ea-bb37-ae2949370ad6" />

** expdp job start or stop

<img width="1747" height="851" alt="image" src="https://github.com/user-attachments/assets/4397bc11-b0ee-45c9-bcc0-735325a7cbd6" />

Now open another Terminal 

<img width="2591" height="621" alt="image" src="https://github.com/user-attachments/assets/1b67936b-236e-4f7d-81da-a7eaad2bd5ad" />

Now check previous terminal 

<img width="1342" height="549" alt="image" src="https://github.com/user-attachments/assets/b491311e-ce25-4caf-8d55-5d75e7c3c63a" />

----------------------------------------------------------------------------------------------------------------------------------------------

#### Migration ## 

<img width="1740" height="665" alt="image" src="https://github.com/user-attachments/assets/ec639bdb-f36a-47d7-af05-c64f2b4f4624" />


Open one machine and 1 Terminal - start the instance

<img width="919" height="959" alt="image" src="https://github.com/user-attachments/assets/f68d71ac-ca54-4013-ba73-5470474c5811" />

Now create one user 

<img width="1487" height="470" alt="image" src="https://github.com/user-attachments/assets/62b659a3-cc99-42d2-adf4-b94b822b8079" />
 
And one table

<img width="1458" height="236" alt="image" src="https://github.com/user-attachments/assets/3952552e-d3bf-4edf-a81b-e5f77f620dfc" />

<img width="1088" height="827" alt="image" src="https://github.com/user-attachments/assets/0446cde1-9632-4666-9004-182d690cf6d7" />


Open 2nd Terminal

<img width="1520" height="664" alt="image" src="https://github.com/user-attachments/assets/745e8902-14df-452b-80c0-1dda739dfbc8" />

open terminal 1 and take full backup as we have created new user and table

<img width="2549" height="1110" alt="image" src="https://github.com/user-attachments/assets/16926fa8-b005-4181-aee8-90b99bba9065" />

Now move the backup file full_prod.dmp to downloads folder 

<img width="1391" height="74" alt="image" src="https://github.com/user-attachments/assets/75a1e194-a8e7-455c-827a-c24e84514cd3" />

Now will start the another machine

Terminal 1 - start the instance

Terminal 2 create a directory /u02/impdp and give permission

<img width="775" height="171" alt="image" src="https://github.com/user-attachments/assets/0bfa6796-7792-4231-81bc-a3caeba403ff" />

Now copy full_prod.dmp to /u02/impdp

<img width="1600" height="993" alt="image" src="https://github.com/user-attachments/assets/0bc71652-23e3-4193-a94c-05b6f82190a4" />

Now check backup is reflecting in /u02/impdp

<img width="1312" height="210" alt="image" src="https://github.com/user-attachments/assets/9dd53051-e3f5-4c85-9b6d-54bf2a718e9a" />

Now go in Termianl 1

<img width="1595" height="975" alt="image" src="https://github.com/user-attachments/assets/c0f2de7f-6cfd-4de7-8fa4-6fe4bae64441" />

Once completed then run the command

<img width="1429" height="942" alt="image" src="https://github.com/user-attachments/assets/fc0b3155-3ac3-466a-958b-b02eed48d6cd" />

cHECK HOW MANY OBJECTS AND VALID AND INVALID

Successfully we have taken backup from on machine to another for which we called as 'MIGRATION'

---------------------------------------------------------------------------------------------------------------------------------------------

## ASM - Automatic Storage Management**. USING UTM 

Create one machine normally

1. * dnf update -y

* dnf install -y oracle-database-preinstall-19c

Run both commands first

This Creates 

required groups

Sets kernel parameters

Configures limits

2. Installing ASM Library (ASMLib)

Since this is OL 8.9 (lab), ASMLib was used.

Downloaded manually via: https://www.oracle.com/linux/downloads/linux-asmlib-v8-downloads.html#

dnf install -y oracleasm-support

dnf localinstall oracleasmlib-3.1.1-1.el8.aarch64.rpm

Verify:

rpm -qa | grep oracleasm

3. User & Group Configuration

groupadd -g 54327 asmdba

groupadd -g 54328 asmoper

groupadd -g 54329 asmadmin

Add users:

usermod -a -G asmdba oracle

useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid

Set password:

passwd oracle

passwd grid

4. Directory Structure:

mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1

mkdir -p /u01/app/grid/product/19.0.0/grid_home

chown -R oracle:oinstall /u01

chown -R grid:oinstall /u01/app/grid

chmod -R 775 /u01

5. ASM Disk Configuration:

* Add New ASM Disk, In left menu:

Drives

<img width="1730" height="800" alt="image" src="https://github.com/user-attachments/assets/000676c9-d632-46c6-9900-3e03539ab1ad" />

Use NVMe Interface - ON

Use Apple Sparse Image Format - ON

Size - 10GiB

Click Save

Start VM again

** Verify New Disk in Oracle Linux

lsblk

Now you should see a new disk like: -- nvme0n1

If You Enabled NVMe

Disk name may become: /dev/nvme0n1

Switch to root user

Open fdisk on ASM disk

#bash-- fdisk /dev/nvme0n1

Step 3: Create partition

n

p

1

Press Enter for First sector.

Press Enter for Last sector.

Then type: w

Step 4: Verify partition created

lsblk

You should now see: 

nvme0n1
└─nvme0n1p1

Step 5: Configure ASM disk

oracleasm configure -i

Default user to own the driver interface []: oracle

Default group to own the driver interface []: oinstall

Start Oracle ASM library driver on boot (y/n) [n]: y

Scan for Oracle ASM disks on boot (y/n) [y]: y

Step 6: Initialize ASM

#bash- oracleasm init

Step 7: Create ASM disk

oracleasm createdisk DATA /dev/nvme0n1p1

Step 8: Verify ASM disk

oracleasm listdisks

Output should show:

DATA

Your ASM disk setup will be complete.

6.    Grid Infrastructure Installation

Oracle 19c ASM/ Grid software Link   :  


https://www.oracle.com/database/technologies/oracle19c-linux-arm64-downloads.html?utm_source=chatgpt.com

Download this and Unzip in location /home/grid/Downloads=== unzip /home/grid/Downloads/LINUX.ARM64_1919000_grid_home.zip

* After closing the machine start from GRID user

go to cd /u01/app/grid/product/19.0.0/grid_home/ location and do ll

you will able to see 

<img width="1280" height="387" alt="image" src="https://github.com/user-attachments/assets/f5115618-be50-4529-b712-84f29de242b6" />

Now will install grid software

./gridSetup.sh

Complete all steps and you will get final page like, 

<img width="1630" height="1236" alt="image" src="https://github.com/user-attachments/assets/dc9b383f-8f0c-4545-8eb5-d1c9060566ad" />










































































































