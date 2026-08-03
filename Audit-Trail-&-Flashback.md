##  What is Auditing?

Auditing is the process of tracking and recording user activities in the Oracle database such as:

. Who accessed the database

.What action they performed

.On which object

.When it happened

Oracle provides multiple auditing mechanisms depending on the depth of monitoring required.

## Types of Auditing Covered

1. Standard Audit

2. Value-Based Audit (Trigger-based)

3. Fine-Grained Audit (FGA)

## 1. Standard Audit

Standard audit tracks statement-level activity, such as:

.SELECT

.INSERT

.UPDATE

.DELETE

Terminal 1:

<img width="1404" height="1122" alt="image" src="https://github.com/user-attachments/assets/7666662b-e487-427e-b432-94f5e255853d" />

<img width="1473" height="971" alt="image" src="https://github.com/user-attachments/assets/a96f41f4-cdf8-44c1-bf21-9775261cc1fc" />

<img width="1479" height="1318" alt="image" src="https://github.com/user-attachments/assets/c35f4b88-bebb-4275-b0c6-b1057de5c730" />

<img width="2636" height="1364" alt="image" src="https://github.com/user-attachments/assets/519b3757-36dd-4e1b-a4cb-4f906adcd533" />

* Terminal 2:

<img width="1508" height="1321" alt="image" src="https://github.com/user-attachments/assets/e6e3fb4e-dc3c-425a-bc77-30c2f65ee783" />

* Terminal 3;

<img width="1557" height="1050" alt="image" src="https://github.com/user-attachments/assets/db114293-fccc-4bda-ab25-d77e38f57dc4" />

## Value-Based Audit (Trigger-based)

<img width="1509" height="1205" alt="image" src="https://github.com/user-attachments/assets/d87567c8-ecd1-49ae-b36e-aa2a82ab7dc4" />

## Fine-Grained Audit (FGA);

* Terminal 1:

<img width="1223" height="1175" alt="image" src="https://github.com/user-attachments/assets/497f2d7c-3151-49f5-a90f-bcf54d2f2bc8" />

* Terminal 2;

<img width="769" height="990" alt="image" src="https://github.com/user-attachments/assets/26f9fe15-0bb1-463c-ad6e-138f73db51a2" />

<img width="1566" height="1257" alt="image" src="https://github.com/user-attachments/assets/9bd0ba71-0111-4f9b-aa9d-19724f74e9a9" />

<img width="1575" height="1232" alt="image" src="https://github.com/user-attachments/assets/62e5f2f6-3795-4b59-b22f-ffe2c0237eb9" />

<img width="1738" height="862" alt="image" src="https://github.com/user-attachments/assets/87e5a849-704d-4fc0-90bf-d8269427600b" />


## FlashBack:

Flashback is an Oracle feature that allows you to view or recover old data without restoring a backup. It helps recover from accidental changes like DELETE, UPDATE, DROP, or TRUNCATE.

In simple words:

Flashback is a recovery feature that lets you go back to a previous point in time and recover lost or modified data.

Uses of Flashback::: 

Recover accidentally deleted rows.

Undo incorrect UPDATE operations.

Recover dropped tables.

Compare old and current data.

Recover the entire database to an earlier time.

Investigate who changed data and when.

Reduce dependency on RMAN backups for logical errors.


