****  

An index is a schema object that improves the speed of data retrieval by allowing Oracle to locate rows without scanning the entire table. It enhances the performance of SELECT, JOIN, ORDER BY, and GROUP BY operations, reduces disk I/O, and can enforce uniqueness through unique indexes. However, indexes consume additional storage and slightly slow down INSERT, UPDATE, and DELETE operations because the index must also be maintained.

Benefits of Indexes in Oracle

An index is a database object that helps Oracle find rows faster without scanning the entire table.

1. Faster Data Retrieval

2. Improves Query Performance

3. Reduces Disk I/O

4. Faster Sorting

5. Faster Joins

6. Enforces Uniqueness

Disadvantages of Indexes

Interviewers often ask this after the benefits.

Extra disk space is required.

Slower INSERT, UPDATE, and DELETE operations because Oracle must update both the table and the index.

Too many indexes can reduce DML performance.

****. Types of Indexes *****

1. B-Tree Index (Default Index) ⭐ Most Important. (High-cardinality columns, OLTP systems)

2. Unique Index. (Prevent duplicate values)

3. Composite (Concatenated) Index. (Searches using multiple columns)

4. Bitmap Index. (Low-cardinality columns, Data Warehouse)

5. Function-Based Index. (Queries using functions (UPPER, LOWER, etc.))

6. Reverse Key Index. (Reduce index block contention in RAC)

7. Invisible Index. (Test index impact without dropping it)

8. Descending Index. (Optimize ORDER BY ... DESC queries)

Indexes

Step 1: set the environment:

<img width="1411" height="948" alt="image" src="https://github.com/user-attachments/assets/2c35d806-2e6c-4dd8-9647-aed43916e440" />

Open 2nd Terminal as connect from scott/tiger and run command select * from emp;

<img width="1809" height="987" alt="image" src="https://github.com/user-attachments/assets/927e10a9-5bdc-46e3-8006-e00a64aa7249" />

Run the command desc user_indexes; you will see index and table name,

<img width="1889" height="1061" alt="image" src="https://github.com/user-attachments/assets/ea94a3d4-ee3c-432f-8567-9a684b62a40b" />

run

<img width="1532" height="76" alt="image" src="https://github.com/user-attachments/assets/a70acf33-1dc2-44e0-8612-195703b06fc3" />

you will get

<img width="722" height="381" alt="image" src="https://github.com/user-attachments/assets/acb290f5-ae96-47a8-8798-10c6d9faef0f" />

Now go to terminal 1. Took empno from Terminal 2

<img width="2854" height="1603" alt="image" src="https://github.com/user-attachments/assets/defd058b-4af7-46a8-89b4-49fdb521e38c" />

Run same query in different manner

<img width="2854" height="1488" alt="image" src="https://github.com/user-attachments/assets/5ae1fd42-95cf-479c-a8c3-0ca720510e2d" />

Now go to Terminal 2

<img width="2854" height="529" alt="image" src="https://github.com/user-attachments/assets/062c2b8b-cdf8-4cb5-ae5c-1948a2d06c47" />

Create Table

<img width="1367" height="229" alt="image" src="https://github.com/user-attachments/assets/a63710e2-e4db-4b19-b176-6838fd7e8c50" />

<img width="1097" height="1174" alt="image" src="https://github.com/user-attachments/assets/5fcfd663-c134-477d-a28e-89487c18e4fe" />

<img width="576" height="623" alt="image" src="https://github.com/user-attachments/assets/de45222d-a232-4b81-997f-b36718c0f36f" />

Go to Terminal 2 and create index

<img width="783" height="155" alt="image" src="https://github.com/user-attachments/assets/f7de7f6e-12f8-4fb6-b74b-4e6b3fee6414" />

NOW SEARCH FOR ROW ID

<img width="724" height="456" alt="image" src="https://github.com/user-attachments/assets/904681fe-7611-4809-b31b-224a4eb500a9" />

<img width="2854" height="473" alt="image" src="https://github.com/user-attachments/assets/2b865d45-4a58-49d6-b08b-19fbcb9d93e0" />

<img width="830" height="614" alt="image" src="https://github.com/user-attachments/assets/a552030e-0cc3-4082-ad89-c37054d26342" />

<img width="847" height="838" alt="image" src="https://github.com/user-attachments/assets/4fe66e7b-b7f7-4b05-828d-5d3ce2c2d3d2" />

<img width="652" height="606" alt="image" src="https://github.com/user-attachments/assets/b7312bc3-f631-48ec-8e80-1643b7e49a98" />

now go to terminal 1

<img width="1504" height="1304" alt="image" src="https://github.com/user-attachments/assets/f238bb30-164f-4fd4-be5f-1f7c2d374f0d" />

Now Terminal 2 Create Index

<img width="1075" height="148" alt="image" src="https://github.com/user-attachments/assets/cae43949-c29c-4d6e-8cc4-032b0f41ffea" />

Now in terminal 1 you will see index value

<img width="1637" height="1349" alt="image" src="https://github.com/user-attachments/assets/515f7615-7a8d-44b1-b521-fc306781393a" />



















