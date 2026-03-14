**User Administration:**

1. Create a user named as SHAUSR
Ans: 
<img width="884" height="583" alt="image" src="https://github.com/user-attachments/assets/c2aa8cd7-c1f5-4a21-ba39-f1ad27d06620" />

2.How to check number of user and their account status at DB level?

Ans: desc dba_users;
select count(*) from dba_users;
select username, account_status from dba_users;

<img width="1503" height="1118" alt="image" src="https://github.com/user-attachments/assets/1d31e9cb-dbc2-4ce2-8d31-6401f8c9ff28" />
<img width="731" height="291" alt="image" src="https://github.com/user-attachments/assets/69920efc-1107-41a2-94bf-a3f804a5c62a" />
<img width="1119" height="1238" alt="image" src="https://github.com/user-attachments/assets/7802c28a-200b-4616-898f-a24186f8c9c5" />

3.How to lock user account?

Ans: alter user shausr account lock;

<img width="1560" height="667" alt="image" src="https://github.com/user-attachments/assets/f1d4819b-3daf-4ab9-8911-419f912f36f7" />

4.How to unlock user account?

Ans: alter user shausr account unlock;

<img width="1655" height="453" alt="image" src="https://github.com/user-attachments/assets/37755cc4-0ff2-49c3-b1e0-c28f8e8917aa" />

5.How to identify the default tablespace allocated to particular user?

Ans: select username, default_tablespace from dba_users where username='SHAUSR';

<img width="1647" height="335" alt="image" src="https://github.com/user-attachments/assets/7c53014a-237b-4a12-a992-f4cadee2742a" />

6.How to drop a user normally and with cascade option?

Ans: to drop a user normally

<img width="724" height="243" alt="image" src="https://github.com/user-attachments/assets/694b9e66-2f4f-48b2-82a6-2eca9a75266a" />
To drop a user with cascade option
<img width="910" height="324" alt="image" src="https://github.com/user-attachments/assets/3e17be5d-a43f-48d6-8c08-a804bb9ff766" />

7.How to check system privileges assigned to a user?

Ans: select grantee, privilege from dba_sys_privs;

<img width="1115" height="1165" alt="image" src="https://github.com/user-attachments/assets/c83bc76e-82fb-4e08-a2c0-04f50466fd4b" />

8.How to check object privileges assigned to a user?

Ans: select grantee, privilege from dba_tab_privs;

9.How to check what roles is assigned to a user?

Ans: select grantee, granted_role from dba_role_privs;

<img width="1129" height="1267" alt="image" src="https://github.com/user-attachments/assets/e7944f49-b834-41ec-8943-041a645bb182" />

10.Create a script to kill all session of a specific user?
Ans: 

Privileges::::

1. Grant system privs(create session, create tablespace) to user SHAUSR.

Ans: grant create session to shausr;
grant create tablespace to shausr;

<img width="756" height="212" alt="image" src="https://github.com/user-attachments/assets/c9187692-97b0-4eb8-88b5-2227d56be7de" />
<img width="804" height="221" alt="image" src="https://github.com/user-attachments/assets/f5d6985e-621c-40de-b84b-48a5ff00c159" />

2.Grant system privs(create session, create tablespace) to user SHAUSR1 with admin option.

Ans: create user shausr1 identified by sha;
grant create session to shausr1 with admin option;
grant create tablespace to shausr1 with admin option;

<img width="1212" height="519" alt="image" src="https://github.com/user-attachments/assets/64c62e57-2632-4a85-bfc4-dd52d3f87031" />

3. How to check which user had admin privs?

Ans: select grantee, privilege from dba_sys_privs where admin_option='YES';

<img width="2880" height="935" alt="image" src="https://github.com/user-attachments/assets/391ce7f2-983f-44bd-8b96-bad05f594553" />

4. Grant object privs (Select, Insert) to user SHAUSR to access and insert HR.Employees table.

Ans: grant select, insert on hr.employees to shausr;

<img width="1094" height="210" alt="image" src="https://github.com/user-attachments/assets/1e15076f-5b2e-4ee4-892a-c9ae5df34739" />

5. Grant object privs (Select, Update) to user SHAUSR1 to access and append HR.Employees tables with Grant option.

Ans: grant select, update on hr.employees to shausr1 with grant option;

<img width="1312" height="225" alt="image" src="https://github.com/user-attachments/assets/cf5066e4-9e08-4bbe-85b9-17c69b8a83d5" />

6. Create a read user "SHA_READ" and grant Select privs to access all HR schemas database objects. (with script

Ans:

7.Revoke system privs (Create Session, Create Tablespace) from user SHAUSR.

Ans: revoke create session, create tablespace from shausr;

<img width="1086" height="279" alt="image" src="https://github.com/user-attachments/assets/91ec761b-02aa-4da3-84b8-5e238c640457" />

8.Revoke object privs (Select, Insert) from user SHAUSR to restrict access HR.Employees tables.

Ans: revoke select, insert on hr.employees from shausr;

<img width="1028" height="272" alt="image" src="https://github.com/user-attachments/assets/bf84b093-ec08-4d12-b7eb-1cc4ebab4246" />




