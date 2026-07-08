

***. Crontab is a Linux scheduling utility used to automate repetitive tasks. In Oracle databases, it is commonly used for RMAN backups, archive log cleanup, monitoring scripts, health checks, and export/import jobs, ensuring tasks run automatically at scheduled times.

<img width="1625" height="694" alt="image" src="https://github.com/user-attachments/assets/2f2a65e3-a8f6-4c09-b304-5304a70a24b4" />

Open one terminal and check whether you have u02 directory

<img width="1128" height="229" alt="image" src="https://github.com/user-attachments/assets/f511e483-7749-44b6-90bc-aac6901d4995" />

Also check proper SID is working 

<img width="1395" height="865" alt="image" src="https://github.com/user-attachments/assets/4480a954-6f82-4db3-9a46-a57e59f0a969" />

Now will write script by tying vi rmanbackup.sh in u02 directory like,

<img width="1205" height="457" alt="image" src="https://github.com/user-attachments/assets/cd49bf26-ae5a-458a-8050-35442b55711a" />

Now will check by ls -ltr and will grant the permission

<img width="1278" height="431" alt="image" src="https://github.com/user-attachments/assets/28472ef7-3ae4-4f77-b622-848082c6069f" />

Now will check the file by running ./rmanbackup.sh to check whether we have write correct script or not

<img width="1921" height="905" alt="image" src="https://github.com/user-attachments/assets/06a8b3c3-b81f-4b7f-aeae-115c232e8765" />

it gave complete instruction it means we are going good

Now will go to Terminal 1 and will type crontab -e

<img width="1784" height="769" alt="image" src="https://github.com/user-attachments/assets/c861f14f-97e3-4ec8-bf4f-2ec770a9e1da" />

Now will add he backup instruction by 5 star like,

<img width="981" height="200" alt="image" src="https://github.com/user-attachments/assets/8be500ba-1962-4f71-885e-e2aa43c5ad16" />

Backup is reflecting check ls -ltr

<img width="1236" height="308" alt="image" src="https://github.com/user-attachments/assets/282d3f02-ae0f-41ba-9d0a-6c7ce77c1c82" />

Now will read that like,

<img width="1924" height="619" alt="image" src="https://github.com/user-attachments/assets/ce50b712-fd5c-4c2e-929b-905e66cf7dea" />

Physical CRONTAB is Done

Now will go for logical CRONTAB

** Create expdp directory

<img width="1294" height="292" alt="image" src="https://github.com/user-attachments/assets/f91fe0fa-de6b-475d-8386-51a5ff7c348e" />

Will check in expdp and will make sure it will empty

<img width="719" height="228" alt="image" src="https://github.com/user-attachments/assets/3f618bdd-a895-4f05-bf11-53a18053590d" />

Now Go to terminal 2 and create directory and grant the read,write permission

<img width="1109" height="358" alt="image" src="https://github.com/user-attachments/assets/f5b9c1aa-69f1-4b25-ab34-17594c6988da" />

Now will write the script with expbkp.sh

<img width="1940" height="252" alt="image" src="https://github.com/user-attachments/assets/dfe8f2b8-387a-4b86-931f-e92a4f4458d1" />

Give permission to expbkp.sh

<img width="1344" height="618" alt="image" src="https://github.com/user-attachments/assets/abed216f-d3b6-4855-827f-cfa54614f173" />

Now will check whether expbkp.sh is running correctly or not

<img width="2854" height="1240" alt="image" src="https://github.com/user-attachments/assets/d59ca3cf-90fe-4d31-8429-ab990c7e9a8d" />

Now will go to terminal 1 and set the instruction for expbkp.sh in crontab -e

To deactivate first instruction will add only # in left side

<img width="1193" height="213" alt="image" src="https://github.com/user-attachments/assets/249c69fc-a60e-460e-9102-fd1170b7191d" />

We can see the backup

<img width="1291" height="389" alt="image" src="https://github.com/user-attachments/assets/c48bffd0-c78c-4213-9a9b-d19398cdc2e4" />
 
Now will run this file to check whether backup is done properly or not

<img width="2200" height="430" alt="image" src="https://github.com/user-attachments/assets/51b56e5f-7a55-42ae-852d-39df2e40179a" />
















