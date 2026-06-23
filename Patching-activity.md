## At first we have to check the alert.log is there any error we received or its clean, if any then have to resolve and processed.

We have to know the alert log location, as in different company have different alert log location path not all the same . We will find the location and check last 50 lines.

Find the alert log location comm:

# find /u01 -name alert*.log

<img width="1888" height="1532" alt="image" src="https://github.com/user-attachments/assets/09507ef3-82c6-4f69-9619-39c834f447fe" />

Here we not received any error, alert log its clean.

**** Now we have to take full DB backup with archivelog.

<img width="1431" height="924" alt="image" src="https://github.com/user-attachments/assets/14a17984-f9c3-4caa-abb9-a0676f3397c7" />

Now we have to check the backup details its completed or not from ‘v$rman_backup_job_details’

<img width="1637" height="735" alt="image" src="https://github.com/user-attachments/assets/f4c316ed-5ab7-473d-b11a-b68faaefcadd" />

After that we have to check any invalid objects are there or not by views ‘all_objects’,’dba_objects’if there we have to do valid then processes.

<img width="787" height="368" alt="image" src="https://github.com/user-attachments/assets/f9359fde-6f88-4b31-8ea5-7be9948116e8" />

Here no invalid objects.

Again we will check by another view 'dba_objects'. query:

<img width="831" height="460" alt="image" src="https://github.com/user-attachments/assets/38990b72-b8a7-4b67-b0f6-c25c38bbb4a9" />

No invalid objects.

However no invalid objects are there, but for safety we will run ‘utlrp.sql’ for make valid the objects

<img width="1109" height="187" alt="image" src="https://github.com/user-attachments/assets/8e9e8d6b-2d4a-4db7-b24d-99d5cc9734f5" />

Its completed with zero errors.

<img width="869" height="675" alt="image" src="https://github.com/user-attachments/assets/df8ef6d1-e4e6-44d1-ad95-4eae66dbcbef" />

Now we have to check our actual DB version:

<img width="1422" height="347" alt="image" src="https://github.com/user-attachments/assets/20a8cd0d-8d9e-4614-8d47-57fdd723b1da" />

We have to check our OPatch version as its need to match with readme.html file with our path details else it will through error, also have to check ‘lsinventory’ and ‘lspatches’

OPatch is there in our home location we have to go there.

<img width="1344" height="907" alt="image" src="https://github.com/user-attachments/assets/43bf9daa-6a35-4cb4-b0da-cd0dd5397e9b" />

Checked the version its also reflecting.

<img width="1236" height="92" alt="image" src="https://github.com/user-attachments/assets/53580a5b-f546-435a-9f66-7ed37f894d8a" />

Checked the inventory details,there interim patches two reflecting.

<img width="2854" height="1263" alt="image" src="https://github.com/user-attachments/assets/801023dd-5e08-495d-a6ff-59466b74d5ea" />

<img width="2054" height="235" alt="image" src="https://github.com/user-attachments/assets/5ad10e91-f254-4aac-9da6-5919d3fc0ff8" />

Now we have to check proper available space in fra location, by view ‘v$recovery_file_dest’ here space available.

its reflecting available space is there in my /u01 where database installed.

<img width="2854" height="495" alt="image" src="https://github.com/user-attachments/assets/c199b332-8f48-47cb-aebb-01255bce20f1" />

Now we have to check carefully the ‘readme.html’ file there mention all the prerequisite and installation steps as well, now we are doing only for oracle not grid or any.

Whatever zip file we downloaded for patch and OPatch we have to unzip that.

So here I unzipped it in separate directory /u02






