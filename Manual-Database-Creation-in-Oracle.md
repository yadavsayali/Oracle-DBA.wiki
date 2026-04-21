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

<img width="2528" height="1495" alt="image" src="https://github.com/user-attachments/assets/335ce295-7a9c-4678-9961-74ca318d4a80" />


Save the file: :wq!

4. Verify your new init file

cat initsayali.ora

<img width="1663" height="411" alt="image" src="https://github.com/user-attachments/assets/23129b9f-e2d7-45f4-9791-e07861bbaaf6" />

5. Create required directory structure

mkdir -p /u01/app/oracle/admin/orcl/adump

mkdir -p /u01/app/oracle/oradata/SAYALI

mkdir -p /u01/app/oracle/fast_recovery_area/SAYALI

6. Add new SID in /etc/oratab

vi /etc/oratab

Add this line at the bottom:

sayali:/u01/app/oracle/product/19.0.0/dbhome_1:N

Save & exit: esc & :wq!

7. Set environment for new database

<img width="1021" height="172" alt="image" src="https://github.com/user-attachments/assets/58413e6a-860c-454c-9285-9a189f340032" />

8. Connect to SQLPlus

sqlplus / as sysdba

9.Start up in NOMOUNT stage

10. Prepare the CREATE DATABASE script

Open second terminal → go to same DBS directory:

cd /u01/app/oracle/product/19.0.0/dbhome_1/dbs

