# 1. Create pfile from spfile to location '/home/oracle/init<sid.ora>'
<img width="1920" height="1012" alt="q1 1" src="https://github.com/user-attachments/assets/ebb2fbb6-6188-4cf6-8793-1bf41e9c2c5a" />
<img width="1920" height="1012" alt="q1 2" src="https://github.com/user-attachments/assets/a8f20563-44ed-4f9c-9aa3-735980d25cc7" />

# 2. Create password file with sys password as oracle1
<img width="1920" height="1012" alt="q2" src="https://github.com/user-attachments/assets/d6a9acc9-5f1e-48bb-ba3c-f3bce21b778e" />

# 3. Create parameterfile in different location /u01 & start the DB to up and running condition.
<img width="1920" height="847" alt="q3 1" src="https://github.com/user-attachments/assets/7c3b4b6f-bcc4-4d88-b2db-32f902ca7861" />

# 4. How to check all parameters associated with database?
<img width="1920" height="1012" alt="q4 1" src="https://github.com/user-attachments/assets/d448cd9c-3973-42a9-b557-8c27f613ca3d" />
<img width="1920" height="815" alt="q4 2" src="https://github.com/user-attachments/assets/5e0d27a6-9187-4819-9e23-9f2f360f2704" />

# 5. How to change specific parameters with Scope=both/spfile/memory?
In Oracle 19c, parameters can be changed by using ALTER SYSTEM SET command with three different scope options:
1. scope=spfile
2. scope=both
3. scope=memory
1. SCOPE=SPFILE
Changes the parameter only in the SPFILE.
- Does not affect the currently running instance.
- Takes effect after the next database restart.
- The change is permanent.
<img width="1920" height="562" alt="q5 1" src="https://github.com/user-attachments/assets/49ac10d9-104e-45c6-a13c-f96ccc92d277" />
<img width="1920" height="714" alt="q5 2" src="https://github.com/user-attachments/assets/702612ac-26a5-4e52-b707-3c21bee78762" />
2. SCOPE=BOTH
Changes the parameter in both memory and SPFILE.
- Takes effect immediately (if the parameter is modifiable).
- The change remains permanent after database restart.
<img width="1920" height="606" alt="q5 3" src="https://github.com/user-attachments/assets/237f63d9-3ee6-4d29-aa87-04a242cb8b41" />
3. SCOPE=MEMORY
Changes the parameter only in the running instance's memory.
- Takes effect immediately (if modifiable).
- Does not update the SPFILE.
- The change is lost after restarting the database.
<img width="1920" height="1012" alt="q5 4" src="https://github.com/user-attachments/assets/d8bed49b-91e5-4db4-9c6f-c673b84f4dc6" />

# 6. How to check which parameter files required DB bounce for the changes to get reflected?
In Oracle 19c, parameters can be identified which one requires a database restart (DB bounce) by checking the ISSYS_MODIFIABLE column in V$parameter.

The ISSYS_MODIFIABLE column has three possible values:

IMMEDIATE -- Can be changed immediately  --  NO

FALSE  --  Cannot be changed dynamically  --  YES

DEFERRED  --  Change applies to future sessions  --  NO

Statement to execute:
SELECT NAME, VALUE, ISSYS_MODIFIABLE FROM V$PARAMETER ORDER BY NAME;

# 7. How to check which parameter files which can be change dynamically ?

select name,value,issys_modifiable from v$parameter where issys_modifiable in ('IMMEDIATE', 'DEFERRED'); 

IMMEDIATE – The parameter can be changed immediately without restarting the database.

DEFERRED – The parameter can be changed dynamically, but the change takes effect only for new sessions.
<img width="1920" height="1012" alt="q7 1" src="https://github.com/user-attachments/assets/3835d3f0-3cf2-4630-9fd1-64ad559c504b" />

# 8. How to check which parameter files cannot be changed?

FALSE – Cannot be changed dynamically; requires a database restart
<img width="1920" height="1012" alt="q8" src="https://github.com/user-attachments/assets/f892c47e-aaf8-45f3-bf17-34262c9e81c1" />

# 9. How to check total/active/inactive session?

In Oracle 19c, you can check Total, Active, and Inactive database sessions using the **V$SESSION view**

<img width="338" height="65" alt="total sessions" src="https://github.com/user-attachments/assets/aa580d37-9b04-4d03-9bc2-6975aeea17a1" />

<img width="527" height="72" alt="image" src="https://github.com/user-attachments/assets/ee519ba7-218a-4f64-92c7-52d53c9b0cdf" />

<img width="641" height="70" alt="image" src="https://github.com/user-attachments/assets/937ca0ea-9caa-4623-80e6-26d4fbf331b3" />

# 10. How to identify and kill inactive session?

In Oracle 19c, inactive sessions can be identified and killed using the V$SESSION view.

To identify the inactive session  the command is **select sid, serial#, username, status from v$session where status ='INACTIVE';**

<img width="726" height="69" alt="q10 1" src="https://github.com/user-attachments/assets/a9af2f2e-d574-47cd-8d95-92d9627a996c" />

To kill the session command is **alter system kill session 'SID, SERIAL#' immediate**


# 11. How to kill multiple inactive session via script?





# 12. Commands to check blocking session?

In Oracle Database 19c, blocking sessions and blocked sessions can be identified using the view v$session

<img width="586" height="67" alt="image" src="https://github.com/user-attachments/assets/488991a2-676f-4b3f-8365-804ed914a913" />





# 13. How to increase process parameters?

As the issys status is 'FALSE' the alteration will come to effect after restart only

<img width="794" height="443" alt="q13" src="https://github.com/user-attachments/assets/040492ee-a1c3-47c1-bf2a-5617c352c679" />

#
