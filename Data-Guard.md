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











