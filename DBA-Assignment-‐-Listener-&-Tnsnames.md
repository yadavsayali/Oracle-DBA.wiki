***************.      Listener & Tnsnames. *********************

1. Create listener with port 1721 via netmgr.
Ans: 
![a](https://github.com/user-attachments/assets/52c9c6a6-cb52-4ba9-9ac3-47ed09369a5f)

2.Create Tnsnames file with manual method
Ans: 

3.Perform DB connectivity using service name:
Ans: ➝ when Listener is down.
lsnrctl stop listener_sha;
tnsping prod_sha;
sqlplus scott/tiger@prod_sha;
![b](https://github.com/user-attachments/assets/74ef93c7-7bcb-4bf6-a9b2-b34c92b575a5)

➝ when Listener is up.
lsnrctl start listener_sha;
tnsping prod_sha;
sqlplus scott/tiger@prod_sha;
![c](https://github.com/user-attachments/assets/dbade8e8-4eb7-4024-8440-8ae1314e4c6c)


4.List out some ORA error if user is not able to do connectivity using service name due to listener issues?
Ans: 
![d](https://github.com/user-attachments/assets/bffd2fdf-1887-4422-83d6-3a86c9d70b6c)
TNS-12541: TNS:no listener---- It means Listener is down or not running.
ORA-12541: TNS:no listener-----t also means Listener is down or not running but shown by Sqlplus.

5.How to stop, start the listener process?
Ans: To stop- lsnrctl stop listener_sha;
To start- lsnrctl start listener_sha;

6.How to check status of listener?
Ans: lsnrctl status listener_sha;

7.What command you will use to reload listener?
Ans: lsnrctl reload listener_sha;

8.How to check listener status from OS prompt?
Ans: lsnrctl status <listenername>

9.How to kill listener process (PID) from OS prompt?
Ans: step1: we need to verify the listener process ID using:
ps -ef | grep tns
or, 
ps -ef | grep inherit


10. How to check listener logs?

