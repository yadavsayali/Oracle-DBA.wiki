**Role:**

1. Create a role named as SHAR1.

Ans: create role shar1;

<img width="497" height="265" alt="image" src="https://github.com/user-attachments/assets/0f9116f1-1917-4348-985c-318e3b635908" />

2. Grant create session, create tablespace privs to role SHAR1.

Ans: grant create session, create tablespace to shar1;

<img width="1003" height="273" alt="image" src="https://github.com/user-attachments/assets/0c267fc6-f2be-407c-a45d-ecaae4db22a9" />

3. Grant role SHAR1 to user SHAUSR.

Ans: grant shar1 to shausr;

<img width="535" height="267" alt="image" src="https://github.com/user-attachments/assets/578dce98-dfc0-4967-8ade-6c441f3cb982" />

4. Revoke role SHAR1 to user SHAUSR.

Ans: revoke shar1 from shausr;

5. How to check what privs is present in specific roles?

Ans: desc dba_sys_privs;

select role, privilege
from dba_sys_privs
where role = '<ROLE_NAME>';


desc dba_tab_privs;

select role, owner, table_name, privilege
from dba_tab_privs
where role = '<ROLE_NAME>';

6. How to check how many roles are created at DB level?

Ans: select COUNT(*) from dba_roles;

<img width="686" height="296" alt="image" src="https://github.com/user-attachments/assets/e2fbd0f0-efb4-4f3d-acd4-ed0d267ce852" />

**Profile:**

1. How to check what is the default profile associated with Database?

Ans: select profile, resource_name, limit
from dba_profiles
where profile = 'DEFAULT';

<img width="2728" height="1063" alt="image" src="https://github.com/user-attachments/assets/c59a8e58-0d06-4374-a1cc-a0208d16954a" />

2. How to create profile SHA_PR?

Ans: create profile sha_pr limit
SESSIONS_PER_USER 3
IDLE_TIME 30
FAILED_LOGIN_ATTEMPTS 3
;

<img width="869" height="375" alt="image" src="https://github.com/user-attachments/assets/88725a31-1316-4285-9ea9-8361f8deca02" />



3. Create a profile with password limits: PASSWORD GRACE TIME 10.

Ans: create profile sha_gt limit
PASSWORD_GRACE_TIME 10;

<img width="1048" height="218" alt="image" src="https://github.com/user-attachments/assets/fc679877-1622-4a1d-9235-2bfefee11236" />

4. Create a profile with resource limits: SESSIONS PER USER UNLIMITED.

Ans: create profile sha_spu limit
SESSIONS_PER_USER unlimited;

<img width="1148" height="220" alt="image" src="https://github.com/user-attachments/assets/b940df97-f977-4e95-8d70-25ce5183928c" />

5. How to assign a profile SHA_PR to user SHAUSR.

Ans: alter user shausr profile sha_pr;

<img width="804" height="195" alt="image" src="https://github.com/user-attachments/assets/f920be34-9c53-456d-a482-976993b3e4df" />






