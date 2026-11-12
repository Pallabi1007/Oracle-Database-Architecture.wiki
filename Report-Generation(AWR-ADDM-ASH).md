# Oracle DBA – Report Generation (AWR / ADDM / ASH)
In Oracle Database 19c, AWR, ADDM, and ASH are performance-monitoring and diagnostic tools used by DBAs to identify database performance issues, troubleshoot slow SQL queries etc.

An Oracle DBA should know how to generate these reports, interpret them, and identify performance issues.

Let's cover the concepts and practical commands step by step for Oracle 19c database.

# Difference between AWR, ADDM and ASH

Feature	AWR	ADDM	ASH
Full form	Automatic Workload Repository	Automatic Database Diagnostic Monitor	Active Session History
Function	Collects statistics	Analyzes statistics	Tracks active sessions
Data	Historical	Analysis findings	Session activity
Frequency	Snapshot-based	After AWR snapshots	Approximately 1 second
Main use	Performance analysis	Root cause recommendations	Session-level troubleshooting

# 1. AWR - Automatic Workload Repository

AWR collects and stores database performance statistics over time using snapshots.

**Purpose: Analyze database workload and identify performance bottlenecks**.

# 1.1 AWR Report Generation – Practical

Set the environment for the DB then go to the required location for report generation and search for the **awr file** needs to be executed with the command **ls -ltrh** i.e. **awrrpt.sql**

<img width="687" height="452" alt="AWR report generation" src="https://github.com/user-attachments/assets/c1016105-3a7a-47b0-8619-b3e8f0448454" />

Run the .sql file along with the location and specify the required queries

<img width="773" height="459" alt="AWR report generation1" src="https://github.com/user-attachments/assets/a73088c9-22ea-48f5-ad4d-eff275f45d28" />

<img width="723" height="456" alt="AWR report generation3" src="https://github.com/user-attachments/assets/25bb8084-b4a1-41a0-bee3-d1d032839aba" />

After following the above steps the report starts generating and the end of the process will look like the following image

<img width="788" height="239" alt="AWR report generation5" src="https://github.com/user-attachments/assets/7fe44d2e-b9fa-4380-badf-75d56160ebdb" />
 
Now the report needs to be copied inside shared folder to be read.

<img width="763" height="282" alt="AWR report generation6" src="https://github.com/user-attachments/assets/da748609-e7d8-4509-b790-431706a69e8c" />

Finally the report looks like the following given image

<img width="808" height="502" alt="AWR report" src="https://github.com/user-attachments/assets/ac14a629-7acb-4079-9483-15138ae11848" />

At the end of the AWR report ASH and ADDM reports are also present

<img width="542" height="446" alt="ADDM report at the buttom of awr report" src="https://github.com/user-attachments/assets/b50e17e0-89e8-46d2-957f-b0a1415463f2" />

<img width="644" height="438" alt="ASH report buttom of awr report" src="https://github.com/user-attachments/assets/c0e43360-bd70-4e70-8f5d-2a4b39c97b77" />


