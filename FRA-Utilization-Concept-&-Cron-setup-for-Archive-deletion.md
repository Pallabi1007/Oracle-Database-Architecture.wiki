# 1. FRA utilization concept
The FRA is a disk location for recovery-related files (archived logs, backups,control file and redo autobackups). It is governed by two parameters:

**SHOW PARAMETER db_recovery_file_dest **

**SHOW PARAMETER db_recovery_file_dest_size**

<img width="760" height="100" alt="FRA monitoring 1" src="https://github.com/user-attachments/assets/cdba8727-3b1e-4054-a8f2-c02baf8ea488" />

_**How space is managed**_

 - Oracle tracks usage against db_recovery_file_dest_size, not the actual filesystem.
 - At about 85% usage Oracle raises a warning alert, and at about 97% a critical alert.
 - At 100% with no reclaimable files, archiving stops and the database hangs

In Oracle DBA administration, FRA (Fast Recovery Area) management is an important daily monitoring and maintenance activity.

The main objective is to:
1. Monitor FRA utilization.
2. Identify what is consuming FRA space.
3. Prevent FRA from reaching 100%.
4. Configure automatic archive log cleanup.
5. Use RMAN and Linux Cron for scheduled maintenance.

Let's understand the concepts first and then will perform the practical implementation in Oracle 19c environment.

**What is FRA (Fast Recovery Area)?**

FRA stands for Fast Recovery Area. It is a dedicated storage location used by Oracle Database to store recovery-related files.

FRA can contain:
- Archived redo log files.
- RMAN backup pieces.
- Flashback logs.
- Control file autobackups.
- Multiplexed control files and online redo logs, if configured there.
- Other recovery-related files.

**Why is FRA required?**

FRA helps DBAs manage backup and recovery files in a centralized location. It also helps Oracle manage recovery-related storage automatically according to configured policies.


# 2. Monitoring FRA

To monitor the space usage and reqired space (if use% more than 90%)

SELECT name, space_limit/1024/1024/1024 as total_gb, space_used/1024/1024/1024 as used_gb, space_reclaimable/1024/1024/1024 as reclaimable_gb, number_of_files from v$recovery_file_dest

<img width="795" height="129" alt="image" src="https://github.com/user-attachments/assets/a7b66004-2946-43df-bfac-98449f95f213" />

Check FRA Utilization by File Type

To identify which files are consuming FRA space:

SELECT FILE_TYPE, PERCENT_SPACE_USED, PERCENT_SPACE_RECLAIMABLE, NUMBER_OF_FILES FROM V$RECOVERY_AREA_USAGE

<img width="728" height="208" alt="image" src="https://github.com/user-attachments/assets/77bdcd4d-823b-46c5-ba77-2986bf77eec8" />

Again to check FRA utilization one more query can be run

<img width="764" height="197" alt="FRA utilization 1" src="https://github.com/user-attachments/assets/578f8ca4-6207-458f-9cf0-0de50205c119" />

If **used%** is more than 80% to reduce the percentage or increase the available space, archivelog before 24 hours needs to be deleted

RMAN is the recommended method for deleting archive logs because it maintains synchronization between physical files and the RMAN repository.

<img width="791" height="323" alt="FRA utilization 2" src="https://github.com/user-attachments/assets/aa4351f7-ec5e-45ba-9d66-c84fe7abff6f" />

If nothing found then go before last 18 hours

To check the archivelog of 18 hours before now,

<img width="781" height="204" alt="FRA utilization 3" src="https://github.com/user-attachments/assets/090ad308-a003-4928-aa4f-fcc48e0e9679" />

In this case also if archivelogs are not sufficient, we can go before 12 hours according to the retention policy which is decided from the clients' end.

If there is not sufficient archivelog found within the retention policy, or else the DBA is not permitted to delete the archivelog, DBA needs to increase the size of **db_recovery_file_dest_size**

<img width="735" height="206" alt="FRA utilization 4" src="https://github.com/user-attachments/assets/205384b3-51d2-4f77-b508-682aefe8abb7" />

# 3. Linux Cron Setup for Automatic Archive Log Deletion

Now let's configure automatic archive log cleanup using Linux Cron.

**What is Cron?**

Cron is a Linux scheduling utility that executes scripts or commands automatically at a specified time.

For example:
- Every day at 1 AM.
- Every 6 hours.
- Every Sunday.
- Every month.

**Why Cron?**

For example, 
Suppose a full backup was taken on 20/09/2026 and incremental backup were taken on 23rd, 24th and 25/09/2026. 

If the database will get currupted, as backup of 21st and 22nd are missing, the backup of next 3 days also can not get restored.

To overcome this problem, linux introduced an utility tool named cron tab which helps the user to do some tasks automated

To set the crontab,

**Step 1: Create an RMAN cleanup script**

<img width="788" height="444" alt="cron setup (script)" src="https://github.com/user-attachments/assets/bbc27d43-b1d6-424b-a598-c6f201854322" />

This script:
- Checks archive log availability.
- Removes expired archive log records.
- Deletes eligible archive logs older than 2 days that have been backed up at least once to disk.

**Step 2: Give execution permission**

<img width="745" height="105" alt="cron setup 1(script) " src="https://github.com/user-attachments/assets/9d682146-8923-446c-9c40-c681d7786fec" />

**Step 3: Configure Cron job**

To configure cron job the time should be configured inside the file with _**crontab -e**_ 

<img width="614" height="446" alt="cron setup 2(script)" src="https://github.com/user-attachments/assets/e03c138a-36dd-4197-9db4-54dd8437c362" />

<img width="689" height="92" alt="cron setup 3(script)" src="https://github.com/user-attachments/assets/7b6254db-2b27-4a09-850d-40ae2f2c6cef" />

_**crontab -l**_  verifies the cronsetup which can be seen in the list.

**Step 4: Understand Cron timing**

Cron expression

_**30 1 * * * means Every day at 1:30 AM**_

_****0 */6 * * * means Every 6 hours****_

_**0 2 * * 0 means Every Sunday at 2 AM**_

_**0 3 * * * means Every day at 3 AM**_


Cron setup for archive deletion is the process of scheduling an RMAN shell script through Linux Crontab to automatically crosscheck and delete eligible, backed-up archive logs at a predefined time to maintain FRA space and avoid archive destination full errors.


As backup is session depandant, noone can kill the session or close the system at the time of backup.  

But crontab is not session dependant but server dependant. The process will run in the background with a beautiful command named **'nohup sh'**

<img width="791" height="302" alt="cron setup 4(script)" src="https://github.com/user-attachments/assets/531827da-ee2e-41f7-ba14-2fb415676ea5" />



