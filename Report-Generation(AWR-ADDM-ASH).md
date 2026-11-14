# Oracle DBA – Report Generation (AWR / ADDM / ASH)
In Oracle Database 19c, AWR, ADDM, and ASH are performance-monitoring and diagnostic tools used by DBAs to identify database performance issues, troubleshoot slow SQL queries etc.

An Oracle DBA should know how to generate these reports, interpret them, and identify performance issues.

Let's cover the concepts and practical commands step by step for Oracle 19c database.

# Difference between AWR, ADDM and ASH

- AWR = What happened?

- ADDM = Why did it happen?

- ASH = Which sessions were active and what were they doing?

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

**ASH and ADDM reports can also be generated specifically.**

# 2. ASH - Active Session History

ASH samples active sessions approximately once per second and records their activity.

**Purpose: Identify what active sessions were doing during a particular time period.**

# 2.1 ASH Report Generation – Practical

To genarate ASH report the following steps should be followed

<img width="778" height="439" alt="ASH report generation" src="https://github.com/user-attachments/assets/4f1a2b1b-6901-4b6d-949e-8062df8b2a35" />

<img width="759" height="442" alt="ASH report generation1" src="https://github.com/user-attachments/assets/0516a5e6-38fa-433b-9801-8257ad1d9bc6" />

<img width="755" height="367" alt="ASH report generation2" src="https://github.com/user-attachments/assets/8c72cb68-b7ea-4ce1-94b1-9f16ffce513f" />

<img width="777" height="230" alt="ASH report generation3" src="https://github.com/user-attachments/assets/c0866b0b-f58f-4bf5-bcc1-1f86dfe50f1d" />

<img width="789" height="333" alt="ASH report generation4" src="https://github.com/user-attachments/assets/2c4f20cd-0a73-417c-8e39-67e4264d35c4" />

Final look of the ASH report is given in the following image 

<img width="561" height="503" alt="ASH report" src="https://github.com/user-attachments/assets/b348f5ab-b65b-4ab1-b7c8-7e775a2e5433" />

# 3. ADDM - Automatic Database Diagnostic Monitor

ADDM analyzes AWR data and provides recommendations to improve database performance.

**Purpose: Identify root causes and suggest corrective actions.**

# 3.1 ADDM Report Generation – Practical

To genarate ASH report the following steps should be followed

<img width="794" height="439" alt="ADDM report generation 1" src="https://github.com/user-attachments/assets/ce21b0e8-898e-4e4c-8a39-d3141a9eff0e" />

<img width="791" height="436" alt="ADDM report generation 2" src="https://github.com/user-attachments/assets/71fd6187-66d1-43aa-a81d-2b3e04eea8ae" />

<img width="670" height="344" alt="ADDM report generation 3" src="https://github.com/user-attachments/assets/f436c4e7-7e3f-42bb-acda-20b837e4f039" />

<img width="598" height="164" alt="ADDM report generation 4" src="https://github.com/user-attachments/assets/eba86298-9c9c-4ae2-acf3-4eadd3432e5e" />

**Now the ADDM report can be read from the windows shared folder which is a text file.**

<img width="695" height="355" alt="ADDM report" src="https://github.com/user-attachments/assets/532bab89-1508-43f8-94d5-c0310e4ab0cc" />

