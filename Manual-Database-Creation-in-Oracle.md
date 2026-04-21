1. Login to VM as oracle user

login: oracle
password: <your oracle password>

2. Go to ORACLE_HOME/dbs directory

cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs
ls -ltr
<img width="1416" height="480" alt="image" src="https://github.com/user-attachments/assets/3a941af4-73cf-43ae-81ed-22d962e394d0" />

3. Copy the sample init.ora and create your own init file

* View the sample:  cat init.ora

<img width="1614" height="930" alt="image" src="https://github.com/user-attachments/assets/64cc139e-6c09-4a4e-aad8-e0d7ebe28c20" />

** Type vi /etc/oratab - Then edit the name 

* Create your new init file: vi initsayali.ora

Paste the content of init.ora into this file and modify the following:

Modify parameters:

modify <oracle_base> to /u01/app/oracle

*.db_name='sayali'
*.db_domain='sayali'
*.db_recovery_file_dest_size=4G
*.db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
*.compatible='19.0.0'

Modify controlfiles:

*.control_files=('/u01/app/oracle/oradata/SAYALI/control01.ctl',
                 '/u01/app/oracle/fast_recovery_area/SAYALI/control02.ctl')

<img width="2434" height="740" alt="image" src="https://github.com/user-attachments/assets/435225c5-048c-4732-ae13-4886010203e9" />



Save the file: :wq!

4. Verify your new init file

cat initsayali.ora

<img width="1663" height="411" alt="image" src="https://github.com/user-attachments/assets/23129b9f-e2d7-45f4-9791-e07861bbaaf6" />

5. Create required directory structure

mkdir -p /u01/app/oracle/admin/orcl/adump

mkdir -p /u01/app/oracle/oradata/SAYALI

mkdir -p /u01/app/oracle/fast_recovery_area/SAYALI

<img width="2816" height="125" alt="image" src="https://github.com/user-attachments/assets/622a4c76-d825-4c8b-9b26-4e217fa7fdcc" />


6. Set environment for new database

<img width="1481" height="540" alt="image" src="https://github.com/user-attachments/assets/4c84b810-1196-4ecf-8ec0-4b53b13e12f7" />


9.Start up in NOMOUNT stage

<img width="955" height="472" alt="image" src="https://github.com/user-attachments/assets/f88eb6d4-4218-4161-abed-25c1988d4e83" />


10. Prepare the CREATE DATABASE script

Open second terminal → go to same DBS directory:

cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs

** Then type vi createsayali.sql

<img width="2689" height="869" alt="image" src="https://github.com/user-attachments/assets/bad77add-50f2-450c-8c02-156518ba5f4a" />

Save the file: :wq!

11. Give permission

<img width="2670" height="1029" alt="image" src="https://github.com/user-attachments/assets/d4def7bc-4fc5-41ec-961c-e926352df871" />

12. Execute the file

go in terminal 1 

@/u01/app/oracle/product/19.0.0/dbhome_1/dbs/createdbsayali.sql

<img width="1411" height="148" alt="image" src="https://github.com/user-attachments/assets/09f44b82-dcaa-4354-815c-d334a6bc4af2" />
 
*** IF EVERYTHING WILL BE CORRECT THEN YOU WILL GET DATABASE CREATED MESSAGE

13. Run dictionary creation scripts

@?/rdbms/admin/catalog.sql

It will take some time

<img width="2658" height="1507" alt="image" src="https://github.com/user-attachments/assets/7252bdda-39a2-4cc9-b626-196ea81b550c" />


14. Load PL/SQL packages

@?/rdbms/admin/catproc.sql






