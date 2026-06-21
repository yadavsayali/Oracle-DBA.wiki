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





