# 1. FRA utilization concept
The FRA is a disk location for recovery-related files (archived logs, backups,control file and redo autobackups). It is governed by two parameters:

**SHOW PARAMETER db_recovery_file_dest **

**SHOW PARAMETER db_recovery_file_dest_size**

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

# 2. Monitoring queries

To monitor the space usage and reqired space (if use% more than 90%)

SELECT name, space_limit/1024/1024/1024 as total_gb, space_used/1024/1024/1024 as used_gb, space_reclaimable/1024/1024/1024 as reclaimable_gb, number_of_files from v$recovery_file_dest

<img width="795" height="129" alt="image" src="https://github.com/user-attachments/assets/a7b66004-2946-43df-bfac-98449f95f213" />


