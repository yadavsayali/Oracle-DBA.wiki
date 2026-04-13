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

* Create your new init file: vi initsayali.ora

Paste the content of init.ora into this file and modify the following:

Modify parameters:

<img width="1461" height="331" alt="image" src="https://github.com/user-attachments/assets/115bbe59-3de1-4908-9744-c946d2b45be4" />

Modify controlfiles:

<img width="1297" height="164" alt="image" src="https://github.com/user-attachments/assets/7b545ff3-2b76-4742-8c5c-ddbc51795ad0" />

Save the file: :wq!
